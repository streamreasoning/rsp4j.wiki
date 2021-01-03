

[[/images/lifecycle.png]]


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