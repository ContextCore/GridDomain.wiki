# Motivation
 Aggregate are changing with time, and issued events can have field renames, additions, or even been renamed.
As domain event will never change in persistence, it is critical to be able to make it new versions. 
If you want to update an event, please do following: 

### Copy event class to new event type with suffix _V<x>. 
For example BalanceChangedEvent will be copied to BalanceChangedEvent_V2. All code must be identical, and origin event will be updated, and copy will stay forever for deserialization and update. Full type name with assembly of event must not be changed. 
 
### Change all usages of old event to new one. 
Check aggregates, sagas, projection builders. Old version of event should be known only by event adapter. 

### Create event adapter as a implementation of DomainEventAdapter<TFrom, TTo>
Inside this class you will create new version of event based on information from old one. 
We can use any kind of dependency injection here, if need. But in most times it will be trivial update.

    class BalanceChangedDomainEventAdapter1 : DomainEventAdapter<BalanceChangedEvent_V0, BalanceChangedEvent_V1>
    {
        public override IEnumerable<BalanceChangedEvent_V1> ConvertEvent(BalanceChangedEvent_V0 evt)
        {
            yield return new BalanceChangedEvent_V1(evt.AmplifiedAmountChange, evt.SourceId);
        }
    }
### Register adapter in GridDomainNode.EventAdaptersCatalog
Event catalog contains all adapters available in Node, and You can have only one adapter per TFrom type. 
Register several adapter as chain, V1->V2, V2->V3 and so on to do several updates for old events. 

    ...
       GridNode.EventAdaptersCatalog.Register(new BalanceChangedDomainEventAdapter1());
    ...

Remember to copy all required fields, including saga id. 
You can find examples [here](https://github.com/andreyleskov/GridDomain/blob/master/GridDomain.Domain.Tests/EventsUpgrade/Given_aggregate_with_upgraded_event_with_new_field.cs)

##Under the hood
  EventAdaptersCatalog will be attached to aggregate load pipeline and it will process all incoming messages. If no adapter for will be found for income event, it is returned as is. Overwise adapter will be called and lookup will be started again by result event type. Order of registration does not matter, as lookup is performed only by type of event. 
 
