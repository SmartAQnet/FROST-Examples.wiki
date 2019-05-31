Source of query language: 

https://github.com/FraunhoferIOSB/FROST-Server/wiki/Features

http://docs.oasis-open.org/odata/odata/v4.01/cs01/part2-url-conventions/odata-v4.01-cs01-part2-url-conventions.html

***



### Get all Observations ordered by phenomenonTime in descending order with feature of interest location inlined:

"http://smartaqnet.teco.edu/v1.0/Observations?$expand=featureofinterest&$count=true&$orderby=phenomenontime%20desc":http://smartaqnet.teco.edu/v1.0/Observations?$expand=featureofinterest&$count=true&$orderby=phenomenontime%20desc


### Get the Thing whose name ends with the substring "14341128)" _(note the bracket at the end of the substring!)_

"http://smartaqnet.teco.edu/v1.0/Things?$filter=endswith(name,'14341128)')":http://smartaqnet.teco.edu/v1.0/Things?$filter=endswith(name,%2714341128)%27)%20


### Get all Datastreams whose names end with the substring "14341128)" _(note the bracket at the end of the substring!)_

"http://smartaqnet.teco.edu/v1.0/Datastreams?$filter=endswith(name,'14341128)')":http://smartaqnet.teco.edu/v1.0/Datastreams?$filter=endswith(name,%2714341128)%27)%20


### Get all Datastreams whose names start with "PM10 Datastream of Crowdsensing Node (SDS011," and hide everything but name and phenomenontime

"http://smartaqnet.teco.edu/v1.0/Datastreams?$filter=startswith(name,'PM10%20Datastream%20of%20Crowdsensing%20Node%20(SDS011,')&$select=name,phenomenontime":http://smartaqnet.teco.edu/v1.0/Datastreams?$filter=startswith(name,%27PM10%20Datastream%20of%20Crowdsensing%20Node%20(SDS011,%27)&$select=name,phenomenontime


### For a given Thing, get all Datastreams hiding everything but the iot.id and the ObservedProperty; also expand the Observedproperty inline and show only the iot.id

http://smartaqnet.teco.edu/v1.0/Things('saqn:t:f081359')/Datastreams?$select=observedproperty,@iot.id&$expand=observedproperty($select=@iot.id)

### Give count of active things of the past 24 hours

http://smartaqnet.teco.edu/v1.0/Things?$filter=datastreams/Observations/phenomenontime%20gt%20now()%20sub%20duration%27P1d%27&$count=true