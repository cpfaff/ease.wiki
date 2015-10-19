### The owl Ontology

The owl ontology in the repository is based on the ontology design pattern of
the extensible observation ontology. The design pattern has been developed to
serve as a backbone describing ecological data along distinct observations.

<!-- This comes from the readme of the repository and needs to be merged in. -->

<!-- The CAS ontology is an OWL ontology that follows the design pattern of the -->
<!-- Extensible Observation Ontology (OBOE). It extends OBOE with concepts suitable -->
<!-- to describe observations in the ecological context. The concepts that are added -->
<!-- to OBOE are structured hierarchically and do not add any further ontological -->
<!-- modelling. Many of the concepts in the ontology contain links to existing -->
<!-- ontologies of interest modelling concepts in more detail. This link thus is -->
<!-- providing additional information on the concepts. For a use case of the -->
<!-- ontology see the wiki (WIKILINK). -->

<!-- [issues](https://github.com/cpfaff/cas/issues) -->


#### Usecase

Requirements:

1. [SemFacet](http://www.cs.ox.ac.uk/isg/tools/SemFacet/)

Describing observations with the ontology can be employed in a discovery via a
facetted approach along the observations described. A nice tool that has been
written to allow for a dynamic generation of facets based on any ontology is
SemFacet. It takes

2. The [CAS ontology](https://github.com/cpfaff/cas/blob/master/owlOntology/cas.owl)

The CAS ontology can be retrieved from the repository.

3. Annotations as n-triple format

Observations in ecology.  This can be utilized in a semantic facetted using an
approach like the SemFacet tool. To test the SemFacet tool it requires the CAS
ontology itself and an annotation containing observations which has to be in
the n-triples format (see example below).

```
<china_dataset_id_457_observation_1> rdf:type	<http://ecoinformatics.org/oboe/oboe.1.0/oboe-core.owl#Observation> .
<china_dataset_id_457_observation_1> <comment> "Abundances of arthropod morphospecies, orders and feeding guilds captured on yellow sticky traps in the coparative study plots in the BEF-China experiment"@en .
<china_dataset_id_457_observation_1> <hasContext> <China> .
<china_dataset_id_457_observation_1> <hasContext> <Zoosphere> .
<china_dataset_id_457_observation_1> <hasMeasurement> <china_dataset_id_457_obs1_measurement1> .
<china_dataset_id_457_observation_1> <ofEntity> <AnimalOrganism> .
<china_dataset_id_457_observation_1> <hasWebsite> <http://china.befdata.biow.uni-leipzig.de/datasets/457> .
<china_dataset_id_457_observation_1> <lat> "29.3" .
<china_dataset_id_457_observation_1> <long> "118.2" .

<china_dataset_id_457_obs1_measurement1> rdf:type <http://ecoinformatics.org/oboe/oboe.1.0/oboe-core.owl#Measurement> .
<china_dataset_id_457_obs1_measurement1> <ofCharacteristic> <http://ecoinformatics.org/oboe/oboe.1.0/oboe-characteristics.owl#Count> .
<china_dataset_id_457_obs1_measurement1> <usesStandard> <http://ecoinformatics.org/oboe/oboe.1.0/oboe-standards.owl#Number> .
<china_dataset_id_457_obs1_measurement1> <usesProtocol> <http://terminologies.gfbio.org/cas#YellowStickyTrap> .
```
