## Single structure RDF file
URL pattern: `https://glyconavi.org/glycoabun/{ID}.ttl`<br/>
Example: [https://glyconavi.org/glycoabun/RC1.ttl](https://glyconavi.org/glycoabun/RC1.ttl)<br/>

## SPARQL endpoint
Example: [https://sparql.glyconavi.org/sparql](https://sparql.glyconavi.org/sparql)<br/>

### Sample of SPARQL Quety
```
SELECT *
FROM <http://glyconavi.org/database/glycoabun>
WHERE { ?s ?p ?o . } KIMIT 10
```