[[/images/r2s.png]]

Enumeration [```it.polimi.deib.sr.rsp.api.enums.StreamOperator```](https://github.com/streamreasoning/rsp4j/blob/master/api/src/main/java/it/polimi/deib/sr/rsp/api/enums/StreamOperator.java)

- DSTREAM
- ISTREAM
- RSTREAM

## Relation To Stream 

```java
public interface RelationToStreamOperator<T> {

    T eval(SolutionMapping<T> sm, long ts);

    default Stream<T> eval(Stream<SolutionMapping<T>> sml, long ts) {
        return sml.map(sm -> eval(sm, ts));
    }
}
```

### Solution Mappings 

```java
public interface SolutionMapping<I> {
    long getCreationTime();

    I get();

    SolutionMapping<I> difference(SolutionMapping<I> r);

    SolutionMapping<I> intersection(SolutionMapping<I> new_response);
}
```

### RStream

```java
public class Rstream<T> implements RelationToStreamOperator<T> {

    public static RelationToStreamOperator get() {
        return new Rstream();
    }

    @Override
    public T eval(SolutionMapping<T> last_response, long ts) {
        return last_response.get();
    }
}
```

### IStream

```java
public class Istream<T> implements RelationToStreamOperator<T> {
    private final int i;
    private SolutionMapping<T> last_response;

    public Istream(int i) {
        this.i = i;
    }

    public static RelationToStreamOperator get() {
        return new Istream(1);
    }

    @Override
    public T eval(SolutionMapping<T> new_response, long ts) {
        if (last_response == null) {
            last_response = new_response;
            return last_response.get();
        } else {
            SolutionMapping<T> diff = new_response.difference(last_response);
            last_response = new_response;
            return diff.get();
        }
    }

}
```

### DStream

```java
public class Dstream<I> implements RelationToStreamOperator<I> {
    private final int i;
    private SolutionMapping<I> last_response;

    public Dstream(int i) {
        this.i = i;
    }

    public static RelationToStreamOperator get() {
        return new Dstream(1);
    }

    @Override
    public I eval(SolutionMapping<I> new_response, long ts) {
        SolutionMapping<I> diff = last_response.difference(new_response);
        last_response = new_response;
        return diff.get();
    }

}
```