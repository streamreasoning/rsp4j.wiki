RSP-QL is a reference model for explaining the semantics of RSP dialects and the execution semantics RSP engines.
The RSP W3C working group is still working on a standard syntax. Nevertheless, the community already reached an agreement
on the language pillars.

### Background on Continuous Queries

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
the SPARQL's Dataset Clause to include Window Operators
(Line [\[lst:example1:ln:win\]](#lst:example1:ln:win){reference-type="ref"
reference="lst:example1:ln:win"} in
Listing [\[lst:example1\]](#lst:example1){reference-type="ref"
reference="lst:example1"}); it introduces the `WINDOW` keywords for
referring to stream in the Where Clause
(Line [\[lst:example1:ln:tpwing\]](#lst:example1:ln:tpwing){reference-type="ref"
reference="lst:example1:ln:tpwing"} in
Listing [\[lst:example1\]](#lst:example1){reference-type="ref"
reference="lst:example1"}), and it adds the REGISTER clause to name the
R2S operators and the output streams
(Line [\[lst:example1:ln:reg\]](#lst:example1:ln:reg){reference-type="ref"
reference="lst:example1:ln:reg"} in
Listing [\[lst:example1\]](#lst:example1){reference-type="ref"
reference="lst:example1"}). Notably, the output of an RSP-QL query with
the register clause (named RSP-QL query) is not necessarily an RDF
Stream. It depends on the Query Form.

### 
