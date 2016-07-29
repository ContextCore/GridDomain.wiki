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

#### Uninitialized behavior
    If saga will be created without initial state by any reason, it will not change state by incoming events, but only log received messages with Warning level. Such situation can occur if we will try to handle a message by saga before start message.  
