[[/images/cql.png]]


```java
public interface StreamToRelationOp<I, O> extends Consumer<I> {

    String iri();

    default boolean named() {
        return iri() != null;
    }

    Report report();

    Tick tick();

    Time time();
    
    Content<I, O> compute(long t_e, Window w);

    Content<I, O> getContent(long now);

    List<Content<I, O>> getContents(long now);

    TimeVarying<O> set(SDS<O> sds);

}
```

In RSP-QL syntax, an iri can be used to
name the pair windowOp-stream.
The methods iri() and named() of the ```StreamToRelationOp``` relates to this language feature.

The methods report(), tick(), time() relates to the engine [[Execution Semantics]], and how it refelcts on the Operators implementation.

 * I represents the variable type of the input, e.g., RDF TRIPLE, RDF GRAPHS OR TUPLE
 * O represents the variable type of the maintained status, e.g., BAG of RDF Triple, RDF Graph (set) or RELATION
 
