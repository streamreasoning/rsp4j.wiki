While writing an RSP application, you might want to configure your RSP engine.



```java
   EngineConfiguration ec = EngineConfiguration.loadConfig("/default.properties");
```
Custom properties can be passed to the EngineConfiguration in the form key=value
In the following, we list some existing configuration values that we identified
studying existing engines.

```properties
rsp_engine.query_class=it.polimi.deib.sr.rsp.api.querying.ContinuousQuery
rsp_engine.tbox_location=""
rsp_engine.sds.mantainance=NAIVE
rsp_engine.query.recursion=false
rsp_engine.reasoning=true
rsp_engine.reasoning.entailment=None
rsp_engine.time=EventTime
rsp_engine.partialwindow=true
rsp_engine.response_format=TTL
```

- rsp_engine.query_class indicates the class to use for parsing, allowing custom parsing and syntax extensions
- tbox_location allows specifying a engine-wide background knowledge 
- sds.maintenace NAIVE, INCREMENTAL allows configuring the SDS content maintance at engine level
- partial-window enable/disable querying partial windows as explained by [Tommasini et Della Valle](http://ceur-ws.org/Vol-1936/paper-04.pdf)
- query.recursion enable/disable the consumption of the outputstream in a query
- reasoning enable/disable the use of reasoning (we plan to refactor this according with Graph-Level/Window-Level/Stream-Level)
- entailment specify which entailment to use of reasoning (RDFS,OWL2QL...)
- time specify what timestamp to use when processing, event-time requires to specify a timestamp extractor
- response_format globally sets the format of the output stream