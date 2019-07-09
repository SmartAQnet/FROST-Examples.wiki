Source of query language: 

https://github.com/FraunhoferIOSB/FROST-Server/wiki/Features

http://docs.oasis-open.org/odata/odata/v4.01/cs01/part2-url-conventions/odata-v4.01-cs01-part2-url-conventions.html

***



### Get all Observations ordered by phenomenonTime in descending order with feature of interest location inlined:

http://smartaqnet.teco.edu/v1.0/Observations?$expand=featureofinterest&$count=true&$orderby=phenomenontime%20desc


### Get the Thing whose name ends with the substring "14341128)" _(note the bracket at the end of the substring!)_

http://smartaqnet.teco.edu/v1.0/Things?$filter=endswith(name,%2714341128)%27)


### Get all Datastreams whose names end with the substring "14341128)" _(note the bracket at the end of the substring!)_

http://smartaqnet.teco.edu/v1.0/Datastreams?$filter=endswith(name,%2714341128)%27)


### Get all Datastreams whose names start with "PM10 Datastream of Crowdsensing Node (SDS011," and hide everything but name and phenomenontime

http://smartaqnet.teco.edu/v1.0/Datastreams?$filter=startswith(name,%27PM10%20Datastream%20of%20Crowdsensing%20Node%20(SDS011,%27)&$select=name,phenomenontime


### For a given Thing, get all Datastreams hiding everything but the iot.id and the ObservedProperty; also expand the Observedproperty inline and show only the iot.id

http://smartaqnet.teco.edu/v1.0/Things('saqn:t:f081359')/Datastreams?$select=observedproperty,@iot.id&$expand=observedproperty($select=@iot.id)

### Give count of active things of the past 24 hours

http://smartaqnet.teco.edu/v1.0/Things?$filter=datastreams/Observations/phenomenontime%20gt%20now()%20sub%20duration%27P1d%27&$count=true

### For the given datastream, get all observations within the specified time interval sorted by phenomenontime, displaying only result and phenomenontime and the total count

http://api.smartaq.net/v1.0/Datastreams('saqn:ds:6a233eb')/Observations?$orderby=phenomenontime%20asc&$select=phenomenontime,result&$filter=phenomenontime%20ge%202019-04-04T11:29:38.000Z%20and%20phenomenontime%20le%202019-04-05T11:29:28.000Z&$count=True


### All observations within the first 10 seconds of each hour
https://api.smartaq.net/v1.0/Observations?$top=10&$skip=30&$filter=%28%28second%28resultTime%29+add+%2860+mul+minute%28resultTime%29%29%29+lt+10%29


### For all Datastreams within the last hour, which measure PM10, return 1 observation with feature of interest expanded

http://api.smartaq.net/v1.0/Datastreams?$filter=not%20PhenomenonTime%20lt%20now()%20sub%20duration%27P1D%27%20and%20ObservedProperty/@iot.id%20eq%20%27saqn:op:mcpm10%27&$expand=Observations($top=1;$expand=FeatureOfInterest)&$top=999999


***

### Schnelle query: ohne andvergleich
http://api.smartaq.net/v1.0/Datastreams?%24filter=not%20PhenomenonTime%20lt%20now()%20sub%20duration%27PT1m%27%20and%20ObservedProperty/@iot.id%20eq%20%27saqn:op:mcpm10%27&%24expand=Observations($filter=phenomenonTime%20gt%20now()%20sub%20duration%27PT1m%27;$top=1;%24expand=FeatureOfInterest)

### langsame query: mit and vergleich
http://api.smartaq.net/v1.0/Datastreams?%24filter=not%20PhenomenonTime%20lt%20now()%20sub%20duration%27PT1m%27%20and%20ObservedProperty/@iot.id%20eq%20%27saqn:op:mcpm10%27&%24expand=Observations($filter=phenomenonTime%20gt%20now()%20sub%20duration%27PT1m%27%20and%20phenomenonTime%20lt%20now();$top=1;%24expand=FeatureOfInterest)

***

Brutal langsame query! 

https://api.smartaq.net/v1.0/ObservedProperties('saqn%3Aop%3Amcpm2p5')/Datastreams?$expand=Observations($top=1;$orderby=phenomenonTime%20desc),Observations/FeatureOfInterest