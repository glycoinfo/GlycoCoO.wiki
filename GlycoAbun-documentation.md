## Single structure RDF file
URL pattern: `https://glyconavi.org/glycoabun/{ID}.ttl`<br/>
Example: [https://glyconavi.org/glycoabun/RC1.ttl](https://glyconavi.org/glycoabun/RC1.ttl)<br/>

## SPARQL endpoint
Example: [https://sparql.glyconavi.org/sparql](https://sparql.glyconavi.org/sparql)<br/>

### Sample of SPARQL Quety
```
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX dcterms: <http://purl.org/dc/terms/>
PREFIX glycan: <http://purl.jp/bio/12/glyco/glycan#>
PREFIX sio: <http://semanticscience.org/resource/>
PREFIX gs: <http://glyconavi.org/glycosample/>
PREFIX ga: <http://glyconavi.org/glyabun/>
PREFIX exterms: <http://www.example.org/terms/>
PREFIX chebi: <http://bio2rdf.org/chebi:>
PREFIX faldo: <http://biohackathon.org/resource/faldo#>
PREFIX up: <http://purl.uniprot.org/core/>

SELECT distinct ?position ?per ?glytoucan ?uniprotid ?seq
from <http://glyconavi.org/database/glycoabun/ws2018>

WHERE {
    VALUES ?uniprotid { "P01218" }

    ?br sio:has-component-part ?rdfpep .
    ?rdfpep glycan:has_protein ?pep .
    ?pep ga:aa_sequence ?seq .
    ?pep dcterms:identifier ?uniprotid .
    ?pep rdf:type glycan:Glycoprotein .

    ?rc glycan:has_attached_glycan ?refglycan .
    ?refglycan rdf:type glycan:ReferencedSaccharide .
     ?refglycan glycan:has_glycan ?glycan .
     ?glycan rdf:type glycan:Saccharide .
     ?glycan dcterms:identifier ?glytoucan .

    # abundance
   ?refglycan exterms:percentage ?percentage . 
    ?percentage rdf:type glycan:RelativeAbundance .
    ?percentage sio:has-value ?per .
    ?percentage rdf:type sio:SIO_001018 .

   ?rdfpep glycan:is_glycosylated_at ?loc .
   ?loc rdf:type  glycan:Glycosylation_site .

  ?loc faldo:location ?pos .
   ?pos rdf:type faldo:ExactPosition .
  ?pos faldo:position ?position .
}
```