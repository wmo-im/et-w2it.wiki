A/ Global Cache data volume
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

