[[/images/r2s.png]]

RSP-QL defines three R2S operators, adopting those from CQL. 
Given two consecutive time instants &tau; - 1 and &tau; we formally
define R2S operators as follows:

-   The *insert stream* operator that streams out all new entries w.r.t.
    the previous instant. More formally, The insert stream operator applied to a relation R emits an element 
    <s,&tau;> if and only if the tuple s is in R(&tau;) - R(&tau; - 1) at time &tau; 

![f1]


-   The *delete stream* operator that streams out all deleted entries
    w.r.t the previous instant. More formally, the delete stream operator applied to a relation R emits an element
<s,&tau;> if and only if the tuple s is in R(&tau; - 1)
- R(&tau;) at time &tau; :

![f2]

-   The *relation stream* operator that streams out all elements at a
    certain instant in the source relation. More formally, the relation stream operator applied to a relation R emits an element
<s,&tau;> if and only if the tuple s is in R(&tau;) at
time &tau;:

![f3]


[f3]: http://chart.apis.google.com/chart?cht=tx&chl=Rstream(R)=\bigcup_{\tau\geq0}(R(\tau))\times\{\tau\}
[f2]: http://chart.apis.google.com/chart?cht=tx&chl=Dstream(R)=\bigcup_{\tau\geq0}((R(\tau-1)-R(\tau))\times\{\tau\}
[f1]: http://chart.apis.google.com/chart?cht=tx&chl=Istream(R)=\bigcup_{\tau\geq0}((R(\tau)-R(\tau-1))\times\{\tau\}


In RS4J, we use an Enumeration [```it.polimi.deib.sr.rsp.api.enums.StreamOperator```](https://github.com/streamreasoning/rsp4j/blob/master/api/src/main/java/it/polimi/deib/sr/rsp/api/enums/StreamOperator.java) to enlist the default operator in for parsing.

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

## YASPER Implementations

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
