GridDomain supports snapshots for aggregates, instance and states sagas. 
By default snapshotting is disabled. 
To enable it add SnapshotsSavePolicy parameter to according ContainerConfiguration. 

       new AggregateConfiguration<SampleAggregate, SampleAggregatesCommandHandler>(
                                            new SnapshotsSaveAfterEachMessagePolicy())

If you are using container extensions RegisterAggregate, consider switching to explicit call to AggregateConfiguration

     c.RegisterAggregate<BalanceAggregate,BalanceAggregatesCommandHandler>() => 
     c.Register(new AggregateConfiguration<SampleAggregate, SampleAggregatesCommandHandler>(
                                            new SnapshotsSaveAfterEachMessagePolicy()))





  
