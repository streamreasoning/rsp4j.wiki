RSP-QL is a reference model for explaining the semantics of RSP dialects and the execution semantics RSP engines.
The RSP W3C working group is still working on a standard syntax. Nevertheless, the community already reached an agreement
on the language pillars.

### Background on Continuous Queries


Continuous queries, also known as persistent or standing queries, are a special
class of queries that allow interested users to
receive new results as soon as data becomes available. Differently from traditional database queries, CQ run repeatedly over the input streams and provide updated answers. 

To understand CF, we need to understand the notion of *continuous semantics*, i.e.,
the processing of an infinite input produces an infinite
output [@DBLP:conf/sigmod/TerryGNO92].

*Under continuous semantics, the result of
a query is the set of results that would be returned if the query were
executed at every instant in time.*

Many continuous query languages have been designed for
to this extent. RSP-QL, and its fragments, are based upon the Continuous Query Language
(CQL) [@DBLP:journals/vldb/ArasuBW06]. CQL passed the test of time for what
concerns relational data Stream Processing.

### RSP-QL Primer

SP-QL extends SPARQL 1.1 syntax and semantics to define streaming
transformations over RDF Streams. The RSP-QL semantic is inspired by [CQL]()
and [SECRET](). The formal framework
includes operator classes (like CQL), and primitives to describe the
operational semantics (like SECRET).


```sparql
1 PREFIX foaf:  <http://xmlns.com/foaf/0.1/>
2 REGISTER RSTREAM <sout> AS 
3 SELECT ?name ?email
4 FROM <http://www.w3.org/People/Berners-Lee/card>
5 FROM NAMED WINDOW <w> ON <stream1> [RANGE PT15S STEP PT5S] 
6 WHERE {
7     ?person foaf:name ?name ;
8             foaf:age ?age . 
9     FILTER (?age > 18)
10    WINDOW <w> { ?person ?p ?o .} 
11 } 
12 ORDER BY ?name
```

The query above is an example of RSP-QL query. Like a SPARQL query, an RSP-QL query
consists of a Dataset Clause, a Query Form, and a Where Clause. RSP-QL extends 
the SPARQL's Dataset Clause to include Window Operators (Line 5); it introduces the `WINDOW` keywords for
referring to stream in the Where Clause
(Line 10), and it adds the REGISTER clause to name the
R2S operators and the output streams
(Line 2). Notably, the output of an RSP-QL query with
the register clause (named RSP-QL query) is not necessarily an RDF
Stream. It depends on the Query Form.

### 
