GridDomain supports snapshots for aggregates, instance and states sagas. 
By default snapshotting is disabled. 
To enable it add SnapshotsSavePolicy parameter to according ContainerConfiguration. 

       new AggregateConfiguration<SampleAggregate, SampleAggregatesCommandHandler>(
                                            new SnapshotsSaveAfterEachMessagePolicy())

If you are using container extensions RegisterAggregate, consider switching to explicit call to AggregateConfiguration

     c.RegisterAggregate<BalanceAggregate,BalanceAggregatesCommandHandler>() 
     => 
     c.Register(new AggregateConfiguration<SampleAggregate, SampleAggregatesCommandHandler>(
                                            new SnapshotsSaveAfterEachMessagePolicy()))

Snapshots can be saved by each several message and by time passed from last activity. 
Messages are counted only within actor lifetime, and it is not persisted between grid node restarts.
To configure you own parameters, use SnapshotsSavePolicy class.
GridDomain comes with two predefined snapshots save policies: 
 
 NoSnapshotsSavePolicy - default one, to disable snapshotting
 EachMessageSnapshotsSavePolicy - will save snapshot after each message

You can find difference examples of snapshots behavior in GridDomain.Tests.Acceptance.Snapshots folder

Consider your aggregates are serializable and deserializable to use snapshotting. You can test it by implementing you test with base class GridDomain.Tests.Framework.TypesDeserializationTest. 
 
 



  
