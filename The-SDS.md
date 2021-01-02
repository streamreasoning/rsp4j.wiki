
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

    private final StreamToRelationOp<Graph, Graph> wa;
    private IRI name;
    private Graph graph;

    /**
     * The setTimestamp function merges the element
     * in the content into a single graph
     * and adds it to the current dataset.
     **/
    @Override
    public void materialize(long ts) {
        graph = wa.getContent(ts).coalesce();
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
        //TODO here applies the consolidation strategies
        //Default consolidation coaleces all the current
        //content graphs and produces the SDS to who execute the query.

        //I need to readd all the triples because the dataset works on quads
        //Altenrativelt one can wrap it into a graph interface and update it directly within the tvg
        // this way there's no need to readd after materialization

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