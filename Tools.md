 #Overview
  Using event sourcing and cqrs in production opens new problems for support teams. Now engineers can not go to the 
database and fix some data in tables. Change user money balance or change its name, for example. Read models can be built wrong due to events lost or out-of order. People cannot understand where the problem is - in read model build, or in aggregates and internal business state.
  To fight this issues GridDomain provides simple and powerful support tools. 

#Aggregate diagnostics 
 
 One of the top question is "what is the domain state? how can I view it since everything is in event store and serialized?" GridDomain provides read-only access to aggregates via IRepository interface and default AkkaRepository implementation. It loads aggregate from akka persistence and allowing to view aggregate state as it is on production. 

    public interface IRepository : IDisposable
    {
        void Save<T>(T aggr) where T : IAggregate;
        T Load<T>(Guid id)   where T : AggregateBase;
    }