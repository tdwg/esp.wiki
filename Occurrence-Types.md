## Status 
!! UNREVIEWED DRAFT TEXT !! Do not cite or reference until marked as reviewed.
## Identifiers [URI]
http://purl.org/dc/terms/type  
http://rs.tdwg.org/dwc/terms/basisOfRecord
## Comments
The Darwin Core terms dcterms:type and basisOfRecord together work to define the type of Occurrence recorded. The term dcterms:type defines the general nature of the occurrence using the [DCMI type vocabulary](http://dublincore.org/documents/dcmi-type-vocabulary/) which includes: PhysicalObject, etc. The basisOfRecord term further refines the type of occurrence using the Dwc categories as described in the term definition.  

Paleobiology occurrences differ from neontological applications of Darwin Core in that fossils and other traces provides the primary basis for the occurrence, and thus occurrences are intimately connected to preserved physical objects. One challenge this creates is disambiguating whether a Darwin Core term references the fossil specimen or the resource describing the specimen. For example many of the Record-level terms such as dcterms:modified, dcterms:language, dcterms:license etc. reference the resource rather than the physical object.