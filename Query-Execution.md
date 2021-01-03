

[[/images/lifecycle.png]]


#### Legend

- S2R = [[Stream to Relation Operators]]
- R2R = [[Relation to Relation Operators]]
- R2S = [[Relation to Stream Operators]]
- TVG = [[Time-Varying Graph| The-Time-Varying-Graph-and-Streaming-Data-Set#time-varying-graph]]
- SDS = [[Streaming Data Set| The-Time-Varying-Graph-and-Streaming-Data-Set#streaming-data-set]]

```java
public interface ContinuousQueryExecution<I, E1, E2> {

    WebDataStream<E2> outstream();

    ContinuousQuery query();

    SDS<E1> sds();

    StreamToRelationOp<I, E1>[] s2rs();

    RelationToRelationOperator<E2> r2r();

    RelationToStreamOperator<E2> r2s();

    void add(StreamToRelationOp<I, E1> op);

    Stream<SolutionMapping<E2>> eval(Long now);
}
```