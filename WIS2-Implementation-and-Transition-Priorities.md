## A/ Global Cache data volume
[Jeremy] Data volume growth in the (UK/USA) Global Cache. The Tech Regs suggest 100 GB volume. But as of May-2025, we're on > 500 GB.
Here are some statistics for how much data is coming from each WIS2 Node ...
Here are some statistics for how much data is coming from each WIS2 Node ...

![Picture1](https://github.com/user-attachments/assets/1d504ec4-18fe-4107-a10c-fb713fcdaaad)
We have 7 centres shipping more than 500 MB (I didn't include the rest). 
Canada is by WAAAAAY the biggest at 416 GB. Interesting to see that it's 10x the size of the GTS feed published by Germany!
ca-eccc-msc sets cache=false for NWP and model data already.
Tech Regs allow for the possibility for the GC not to cache data that should be cached (core and cache: true or nothing) and inform the originating centre about this. Currently the UK/USA GC doesn't have this functionality implemented yet. 
I think not caching stuff on "experimental" topics is fair game. They shouldn't be used for operational purposes anyway?
Not caching anything in "prediction" feels a little blunt to me. 
Maybe a blacklist of topics (with wildcards) would be better? So we could filter out from a particular WIS2 Node, and maybe be a bit more specific on which sub-type of data is a volume problem. e.g.,
origin/a/wis2/ca-eccc-msc/data/core/weather/prediction/forecast/+/probabilistic/ +
This would catch all the ensemble data irrespective of forecast type. 
Thinking out loud on metrics, it would be useful to generate another metric for the total volume of data cached for a given centre-id. With prometheus we could easily work out the change over previous 24-hours. E.g. "wmo-wis2-gc-cached-volume-total", labels "centre_id|report_by", description: "cumulative volume (in bytes) of data cached from a given centre-id". This might me an interesting metric to see from all Global Caches and would also allow a quick comparison to see if there are big differences in volume from one GC to another? +
A GC should capture metrics about messages/topic/centre-id, to be able to sort descending, to trigger communication to a WIS2 Node (monitor/a/wis2/...).  This metric can then be used by a GC to determine whether or not to discard voluminous data that is not properties.cache=false bound (and emit a message via monitor/a/wis2/...).
Values could be reported back to WIS2 Nodes via monitor/a/wis2/$GLOBAL_CACHE/$WIS2NODE

## B/ Implementation of Global Replay service(s). 

[Remy]approve the specification Who to implement?
Step1: endorse the spec (PR:htps://github
Step2:official SG request Members to provide this GS
Step3: Canada and South Korea offer to run
Step 4: encourage Members to use the G replay Service- particularly ECMWF and other NWP centres
Canada can do this with an official request from SG? Remy, normally the request comes from Members
See also: https://github.com/wmo-im/wis2-grep 
## C/ WIS2 Node backup possibility 

[Remy] Add backup option for WIS2 Node: 

As you know, at the moment, with the agreed specifications for the WIS2 Node, and for a given centre-id, it is not possible to define more that one MQTT address for the local broker of the WIS2 Node.
It means that all Global Brokers are subscribing to this unique mqtt(s) address. If, for whatever reason, this mqtt(s) address is not reachable any more, then the WIS2 Node is "disconnected" from WIS 2.0.
We even have an alert for that !
In the FAQ that is currently being developed, we have the question of this aspect of "backup" WIS2 Node.
I have been in contact with our colleague from Belize who is really interested by this feature. I also had exchanges on this subject with Poland when they implemented their WIS2 Node.
Do we want to define a standard backup option ?
If yes, how to do it ?
Usage of the DNS and switching from one IP address to another looks tempting. However, DNS has not been designed for that and, from my experience, it doesn't work at all or at best badly.
Considering the nature of MQTT, the Global Broker always have a connection to the local broker of a WIS2 Node. It means that it is possible to detect the loss of this connection and somehow (NOT using the DNS !!) switch to a secondary mqtt(s) endpoint.
And if the connection to the first broker is reestablished, it is possible to revert back to it.
A NC/DCPC willing to use this option would need to operate two brokers and very likely two webservers. They would have to manage both of them, providing data to both, notification message on each broker...
Global Brokers would have to ensure that only one of the two is effectively "active". in an upcoming ET-W2IT meeting, and with the agreement of the Chair, I would like to table this discussion, whether having a standard way to improve the overall redundancy level of the WIS2 Node is useful. If yes, how to do it...

GitHub Issue #2 [Add backup option for WIS2 Node · Issue #2 · wmo-im/wis2-implementation-transition](https://github.com/wmo-im/wis2-implementation-transition/issues/2) 
Possibly draft a cookbook section on WIS2 Node backup

## D/ Change management for Global Services

[Jeremy] Notifying stakeholders of changes etc. For example, GDC OGC-API Records end-points from Canada and Germany functionality has been unstable over the last month (as tested by EUMETNET RODEO/MeteoGate).

## E/ Clear Guidance needed on whether data should be marked as Core or Recommended

[Jeremy] Core vs Recommended decision shouldn’t be conflated with the open licensing

| | License Type |  |  |
| :--------------- |:---------------:| :-----:| :-----:|
| Data Policy |     |  Open |Restricted |
| Aligné à gauche  | Core|   Yes | No|
| Aligné à gauche  | Recommended          |   Yes |Yes |








