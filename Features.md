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
exception from it. 

            
##Aggregate async methods
##Aggregate future events
##Raising notification from projection builder
##Aggregates dependency injection
 

