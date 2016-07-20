##Message routing
##Projection groups
##Command execution

 GridDomain supports command execution in two modes: fully asynchronous non-blocking and synchronous, waiting for given event by timeout. In both cases interface IGridDomainNode is used. 
###Command synchronous execution
Common way to execute commands is fire-and forget

            var syncCommand = new OperationCommand(42, Guid.NewGuid());
            GridNode.Execute(syncCommand);
            var aggregate = LoadAggregate<SampleAggregate>(syncCommand.AggregateId);
            Assert.AreNotEqual(syncCommand.Parameter, aggregate.Value);

Command results can be obtained only from read model after some period of time. 
Any command fault will be ignored.
You can find example in [unit test](https://github.com/andreyleskov/GridDomain/blob/e81f7b66eec68e3d111084a27f5d047925b6806b/GridDomain.Domain.Tests/SynchroniousCommandExecute/InMemory_Async_execute_dont_wait.cs)

###Command asynchronous execution

Sometimes it is very useful to execute command and wait for some results, or command fault. 
GridDomain thinks about command results as messages, commonly it will be Domain events or projection builder notifications. To wait for command execution we need ExpectedMessage class instance, describing message we want to wait. 
ExpectedMessage instance can be created by constructor or by one of static factory [methods ](https://github.com/andreyleskov/GridDomain/blob/e81f7b66eec68e3d111084a27f5d047925b6806b/GridDomain.Node/AkkaMessaging/Waiting/ExpectedMessage.cs).

Having ExpectedMessage and declaring Timeout, you can execute command following way: 

     var syncCommand = new LongOperationCommand(42, Guid.NewGuid());
     var expectedMessage = GetExpectedMessage();
     GridNode.Execute(syncCommand,Timeout,expectedMessage);
     var aggregate = LoadAggregate<SampleAggregate>(syncCommand.AggregateId);
     Assert.AreEqual(syncCommand.Parameter.ToString(), aggregate.Value);

IGridDomain node have a lot of extension methods for different kinds of command sync execution, you can find them [here](https://github.com/andreyleskov/GridDomain/blob/e81f7b66eec68e3d111084a27f5d047925b6806b/GridDomain.Node/GridNodeExtensions.cs) with [usage detailed examples](https://github.com/andreyleskov/GridDomain/tree/e81f7b66eec68e3d111084a27f5d047925b6806b/GridDomain.Domain.Tests/SynchroniousCommandExecute)
 
If command will fail in synchronious execution mode, GridDomainNode will [deliver](https://github.com/andreyleskov/GridDomain/blob/master/GridDomain.Domain.Tests/SynchroniousCommandExecute/In_Memory_When_SyncExecute_until_projection_build_event_wait_by_Node.cs) fault back to caller and raise initial 
exception from it. Stack trace also will be kept to show initial source of exception. 

            
##Aggregate async methods
   Most aggregate methods are synchronious, as it implement domain logic. But sometimes long asynchronious calls are required, for example when aggregate need to call exteral service via http. In this case aggregate could execute other commands not been blocked until external call finished.
   As any other method, async method in aggregate should produce events. But result is Task with set of events, whitch will be available after Task complete. It is important for async method to be pure, e.g. not modifing any aggregate state in async manner. It will corrupt aggregate state. Async method invocations will not be persisted, and if aggregate instance will be crashed before async method call finish, all results will be lost. To persist invocations, use FutureEvents instead.
  
 To use async calls aggreagate shoud be inherited from Aggregate class, and use RaiseEventsAsync method. 
 Example: 

            var aggregateId = Guid.NewGuid();
            var asyncCommand = new AsyncMethodCommand(43, Guid.NewGuid(),Guid.NewGuid(),TimeSpan.FromSeconds(3));
            var syncCommand = new ChangeAggregateCommand(42, aggregateId);

           var asyncCommandTask = GridNode.Execute<AggregateChangedEvent>(asyncCommand,
                                                    ExpectedMessage.Once<AggregateChangedEvent>(nameof(AggregateChangedEvent.SourceId),
                                                    asyncCommand.AggregateId));

            GridNode.Execute<AggregateChangedEvent>(syncCommand, Timeout,
                                                    ExpectedMessage.Once<AggregateChangedEvent>(nameof(AggregateChangedEvent.SourceId),
                                                    syncCommand.AggregateId)
                                                    );

            var sampleAggregate = LoadAggregate<SampleAggregate>(syncCommand.AggregateId);
            Assert.AreEqual(syncCommand.Parameter.ToString(), sampleAggregate.Value);

            var asyncResult = asyncCommandTask.Result;
            Assert.AreEqual(asyncCommand.Parameter.ToString(), asyncResult.Value); 

You can find more detailed examples at https://github.com/andreyleskov/GridDomain/tree/master/GridDomain.Domain.Tests/AsyncAggregates

If async method will fall, exception will be passed back to caller keeping stack trace. 

##Sagas

###Overview
 To orchestrate logic using several aggregates, you should use Saga mechanism. Simetimes it is also called "Process Manager" for short-living sagas. GridDomain use only one term "Saga" both for short- and long-living processes.
Saga consist of two pats: behavior, or flow, and data. 
    Behavior is determined by state machine based on Automatonymous state machine. 
    Data is any poco class available in all machine states both for reading and writing. 
It is highly recommended to read how to configure Automatonymous in it [quick start guide](http://automatonymous.readthedocs.io/en/latest/configuration/quickstart.html)

###Creating saga
To create saga first we have to create saga data class, for example: 

       class SoftwareProgrammingSagaData: ISagaState<State>
       {
           public Guid PersonId { get; set; }
           public State CurrentState { get; set; }
           public Guid CoffeeMachineId { get; }
           public Guid SofaId { get; }
       }

Only restriction to saga data classes is to implement ISagaState<State> interface. It allow data to store machine current state, and persist it between saga incarnations. 
 
Second we have to create saga behavior as a state machine. Keep in mind that saga itself does not contain any data or current state, it fully relieves on external data state. Use base class [InstanceSagas.Saga<TData>](https://github.com/andreyleskov/GridDomain/blob/master/GridDomain.EventSourcing.Sagas/InstanceSagas/Saga.cs) for your sagas, where TDAta is type of saga data class.

    class SoftwareProgrammingSaga: Saga<SoftwareProgrammingSagaData>
    {
        public SoftwareProgrammingSaga():base(typeof(GotTiredDomainEvent))
        { 
            Event(() => GotTired);
            Event(() => CoffeReady);
            Event(() => SleptWell);
            Event(() => CoffeNotAvailable);

            State(() => Coding);
            State(() => MakingCoffee);
            State(() => Sleeping);

            Command<MakeCoffeCommand>();
            Command<GoSleepCommand>();

            During(Coding,
                When(GotTired).Then(context =>
                {
                    var sagaData = context.Instance;
                    var domainEvent = context.Data;
                    sagaData.PersonId = domainEvent.SourceId;
                    var soloLogger = LogManager.GetLogger();
                    soloLogger.Trace("Hello trace string");
                    Dispatch(new MakeCoffeCommand(domainEvent.SourceId,sagaData.CoffeeMachineId));
                })
                .TransitionTo(MakingCoffee));

            During(MakingCoffee, 
                When(CoffeNotAvailable)
                    .Then(context => 
                        Dispatch(new GoSleepCommand(context.Data.ForPersonId, context.Instance.SofaId)))
                    .TransitionTo(Sleeping),
                When(CoffeReady)
                    .TransitionTo(Coding));

             During(Sleeping,
                When(SleptWell).TransitionTo(Coding));
        }

        public Event<GotTiredDomainEvent>      GotTired      { get; private set; } 
        public Event<CoffeMadeDomainEvent>      CoffeReady      { get; private set; }
        public Event<SleptWellDomainEvent>     SleptWell     { get; private set; } 
        public Event<CoffeMakeFailedDomainEvent> CoffeNotAvailable { get; private set; }

        public State Coding       { get; private set; }
        public State MakingCoffee { get; private set; }
        public State Sleeping  { get; private set; }
    }
###Saga instances
  To run sagas GridDomain use special abstraction - saga instance. It is pair of saga and saga data with some infrastructure, allowing saga to have a individual Id, produce commands for external world and receive events to transit itself. 
  To simplify work with sagas, GridDomain uses terms: 
* **saga **- process that orchestrates several aggregates. Implemented as state machine. Change state by receiving external messages, in common - domain events from aggregates. Can produce commands in response.
* **saga state** - state of saga internal state machine 
* **saga data** - poco class used to store saga progress and information, must implement ISagaState interface to store saga state. Does not have unique id.  
* **saga instance** - pair of saga and saga data with identity. Determines concrete process by storing it identity and binds saga with it data. Stores saga data as aggregate.  It is common practice to mention saga instance as just "saga" in text or conversation. It may be confusing, but right meaning is usually quite clear based on context. 

  Saga instance is represented by two interfaces : ISagaInstance and ISagaInstance<TSaga,TData>. To create saga instance, use SagaInstance.New static method. 

###Saga conventions
Saga<TData> class has three conventions: 
1.  Pass type of saga start message in base constructor. It will be used by infrastructure to understand when to create new saga instance. 
2.  Map all external messages received by saga to machine events one-by-one. Do it by declaring Event<TMessage> Properties
3.  Register all commands saga will dispatch via Command<T>() method. This information will be ised to deliver commands faults to saga. 

###Saga data management
Inside event handlers in state machine we are free to modify saga data without any additional event raising or notifications. GridDomain stores all saga data inside an aggregate, using SagaDataAggregate<T> class for it. 
It will store all incoming messages, and any saga transition. Saga data is saved as snapshot after any transition. 

###Integrating saga in GridDomain
  To integrate new saga in GridDomain, we have to create saga factories, register saga in message routing and DI container. 
####Saga factories
  To support sagas creation in runtime, GridDomain need to know how to create saga instance from saga start message and from existing saga data. To pass this information we have to implement two interfaces: ISagaFactory<TSagaInstance<TSaga,TData>,TStartMessage> and ISagaFactory<TSagaInstance<TSaga,TData>, SagaDataAggregate<TData>>. It is handy to implement both interfaces in one class. 
Example factory can looks like: 

         class SoftwareProgrammingSagaFactory:
             ISagaFactory<ISagaInstance<SoftwareProgrammingSaga, SoftwareProgrammingSagaData>, SagaDataAggregate<SoftwareProgrammingSagaData>>,
             ISagaFactory<ISagaInstance<SoftwareProgrammingSaga, SoftwareProgrammingSagaData>, GotTiredDomainEvent>,
             ISagaFactory<ISagaInstance<SoftwareProgrammingSaga, SoftwareProgrammingSagaData>, Guid> 
    {
        private readonly AggregateFactory _emptyAggregateFactory;

        public SoftwareProgrammingSagaFactory(AggregateFactory emptyAggregateFactory)
        {
            _emptyAggregateFactory = emptyAggregateFactory;
        }

        public ISagaInstance<SoftwareProgrammingSaga, SoftwareProgrammingSagaData> Create(SagaDataAggregate<SoftwareProgrammingSagaData> message)
        {
           return SagaInstance.New(new SoftwareProgrammingSaga(), message);
        }

        public ISagaInstance<SoftwareProgrammingSaga, SoftwareProgrammingSagaData> Create(GotTiredDomainEvent message)
        {
            var saga = new SoftwareProgrammingSaga();
            var data = new SagaDataAggregate<SoftwareProgrammingSagaData>(message.SagaId,
                                                new SoftwareProgrammingSagaData(saga.Coding));
            return SagaInstance.New(saga, data);
        }

        public ISagaInstance<SoftwareProgrammingSaga, SoftwareProgrammingSagaData> Create(Guid id)
        {
            var saga = new SoftwareProgrammingSaga();
            var data = _emptyAggregateFactory.Build<SagaDataAggregate<SoftwareProgrammingSagaData>>(id);
            return SagaInstance.New(saga,data);
        }

    }

Pay attention to way you create an aggregate inside factory method - any domain events produced during this process will be persisted. So if we will create a saga data in example view new in Create(Guid id) method, it will raise a created event. In most cases it is undesirable, as we need only an empty aggregate, "dummy" to apply events to, as a result of 
Create(Guid)


####Saga routing 
   Saga routing is registered using common IMessageRouter class in special configuration, called RouteMap implementing IMessageRouteMap. 
    public class SoftwareProgrammingSagaRoutes : IMessageRouteMap
    {
        public void Register(IMessagesRouter router)
        {
            router.RegisterSaga<SoftwareProgrammingSaga,SoftwareProgrammingSagaData>();
        }
    }

   To deliver messages to and from saga, we should provide GridDomain information in what messages saga is interested and  what it can produce. This information is stored in [ISagaDescriptor]( https://github.com/andreyleskov/GridDomain/search?utf8=%E2%9C%93&q=ISagaDescriptor) instance. It can be obtained by [SagaExtensions.GetDescriptor](https://github.com/andreyleskov/GridDomain/blob/ea7f15f0fcda58a0c117a45336852760df18bf10/GridDomain.EventSourcing.Sagas/InstanceSagas/SagaExtensions.cs) method. 
Having ISagaDescriptor we can register saga using IMessageRouter.RegisterSaga method. 

Good thing is after saga is declared with all conventions, ISagaDescriptor can be obtained fully automatically. 
So to register saga you only have to call extensions method for IMessageRouter : MessageRouterExtensions.RegisterSaga<TSaga,TData>

####Saga container registrations 
   Saga execution in runtime relies on ISaga<TSaga, TData> implementation, so it should be registered in container. 
Use extension method for it from ContainerExtensions.RegisterSaga
##Aggregate future events
##Raising notification from projection builder
##Aggregates dependency injection
 

