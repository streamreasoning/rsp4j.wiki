
```java
public interface TimeVarying<E> {

    void materialize(long ts);

    E get();

    String iri();

    default boolean named() {
        return iri() != null;
    }

}
```

```java
public interface SDS<E> {

    Collection<TimeVarying<E>> asTimeVaryingEs();

    void add(IRI iri, TimeVarying<E> tvg);

    void add(TimeVarying<E> tvg);

    default void materialize(long ts) {
        asTimeVaryingEs().forEach(eTimeVarying -> eTimeVarying.materialize(ts));
    }
}
```


### In YASPER

```java
@AllArgsConstructor
@RequiredArgsConstructor
public class TimeVaryingGraph implements TimeVarying<Graph> {

    private final StreamToRelationOp<Graph, Graph> op;
    private IRI name;
    private Graph graph;

    /**
     * The setTimestamp function merges the element
     * in the content into a single graph
     * and adds it to the current dataset.
     **/
    @Override
    public void materialize(long ts) {
        graph = op.getContent(ts).coalesce();
    }

    @Override
    public Graph get() {
        return graph;
    }

    @Override
    public String iri() {
        return name.getIRIString();
    }

 

}
```
For the SDS, let's focus on the ```materialize``` method.

```java
@Override
    public void materialize(final long ts) {
        this.clear();

        defs.stream().map(g -> {
            g.materialize(ts);
            return (Graph) g.get();
        }).flatMap(Graph::stream)
                .forEach(t -> this.add(def, t.getSubject(), t.getPredicate(), t.getObject()));

        tvgs.entrySet().stream()
                .map(e -> {
                    e.getValue().materialize(ts);
                    return new NamedGraph(e.getKey(), e.getValue().get());
                }).forEach(n -> n.g.stream()
                .forEach(o -> this.add(n.name, o.getSubject(), o.getPredicate(), o.getObject())));
    }
```

Default SDS coaleces all the content of the time-varying graphs and produces the SDS to who execute the query.

- First the engine clears up the old quads collection (RDF common bias)
- Second, the SDS propagates the materialization to the Time-Varying Graphs (named and default), which in turn ask the StreamToRelation operator the content at time t.
  - In general, the content of the operator is a set of graphs identified by a certain window instance [[Stream to Relation Operators]].
  - However, the time-varying graph is a function and must return a single element in its co-domain. Hence, the ```coalesce``` method.
