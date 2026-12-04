Markdown documentation created by [pyLODE](http://github.com/rdflib/pyLODE) 2.4

# TWIN4Energy Sensor Data Ontology

## Metadata
* **IRI**
  * `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#sensor`
* **Creators(s)**
  * [Markus König](https://orcid.org/0000-0002-2729-7743)
    [[ORCID]](https://orcid.org/0000-0002-2729-7743)
    (<koenig@inf.bi.rub.de></a>) of Ruhr University Bochum
* **Contributor(s)**
  * Götz Vollmann of Ruhr University Bochum
  * Zuzan Azad
    (<zuzan.azad@rub.de></a>) of Ruhr University Bochum
  * [Abdulaziz Baghdadi](https://orcid.org/0009-0004-9993-8265)
    [[ORCID]](https://orcid.org/0009-0004-9993-8265)
    (<abdulaziz.baghdadi@rub.de></a>) of Ruhr University Bochum
  * [Philipp Hagedorn](https://orcid.org/0000-0002-6249-243X)
    [[ORCID]](https://orcid.org/0000-0002-6249-243X)
    (<philipp.hagedorn-n6v@rub.de></a>) of Ruhr University Bochum
* **Created**
  * 2026-12-04
* **Version Information**
  * 1.0.0
* **Version IRI**
  * [https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors/](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors/)
* **Imports**
  * [http://qudt.org/2.1/schema/qudt](http://qudt.org/2.1/schema/qudt)
  * [http://www.w3.org/2006/time](http://www.w3.org/2006/time)
  * [http://www.w3.org/ns/prov-o](http://www.w3.org/ns/prov-o)
  * [sosa:](http://www.w3.org/ns/sosa/)
* **License**
  * [https://creativecommons.org/licenses/by/4.0/](https://creativecommons.org/licenses/by/4.0/)
* **Source**
  * [https://github.com/RUB-Informatik-im-Bauwesen/twin4energy](https://github.com/RUB-Informatik-im-Bauwesen/twin4energy)
* **Ontology RDF**
  * RDF ([sensor.ttl](turtle))
### Description
<p>Die Ontologie beschreibt, welche Größen im Tunnelbetrieb erfasst werden, woher die Messwerte stammen und wie sie zu interpretieren sind.</p>

## Table of Contents
1. [Classes](#classes)
1. [Object Properties](#objectproperties)
1. [Named Individuals](#namedindividuals)
1. [Namespaces](#namespaces)
1. [Legend](#legend)


## Overview

**Figure 1:** Ontology overview
## Classes
[DataChannel](#DataChannel),
[Messstelle](#Messstelle),
[ProcessingMethod](#ProcessingMethod),
[Qualitätsstatus](#QualityStatus),
[ValueSemantics](#ValueSemantics),
### DataChannel
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#DataChannel`
In domain of |[t4e-sensors:channelUnit](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#channelUnit) (op)<br />[t4e-sensors:hasValueSemantics](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#hasValueSemantics) (op)<br />[t4e-sensors:channelQuantity](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#channelQuantity) (op)<br />
In range of |[t4e-sensors:hasChannel](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#hasChannel) (op)<br />[t4e-sensors:observationChannel](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#observationChannel) (op)<br />
### Messstelle
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#MeasurementPoint`
In domain of |[t4e-sensors:hasChannel](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#hasChannel) (op)<br />
In range of |[t4e-sensors:hasMeasurementPoint](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#hasMeasurementPoint) (op)<br />
### ProcessingMethod
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#ProcessingMethod`
In range of |[t4e-sensors:hasProcessingMethod](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#hasProcessingMethod) (op)<br />
### Qualitätsstatus
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#QualityStatus`
In range of |[t4e-sensors:hasQualityStatus](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#hasQualityStatus) (op)<br />
### ValueSemantics
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#ValueSemantics`
In range of |[t4e-sensors:hasValueSemantics](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#hasValueSemantics) (op)<br />

## Object Properties
[Messgröße des Kanals](#MessgredesKanals),
[Einheit des Kanals](#EinheitdesKanals),
[hat Datenkanal](#hatDatenkanal),
[hat Messstelle](#hatMessstelle),
[Verarbeitungsmethode](#Verarbeitungsmethode),
[Qualitätsstatus](#Qualittsstatus),
[Größengattung](#Grengattung),
[Wertsemantik](#Wertsemantik),
[Beobachtungskanal](#Beobachtungskanal),
[Referenzeinheit](#Referenzeinheit),
[](MessgredesKanals)
### Messgröße des Kanals
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#channelQuantity`
Domain(s) |[t4e-sensors:DataChannel](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#DataChannel) (c)<br />
Range(s) |[sosa:ObservableProperty](http://www.w3.org/ns/sosa/ObservableProperty) (c)<br />
[](EinheitdesKanals)
### Einheit des Kanals
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#channelUnit`
Domain(s) |[t4e-sensors:DataChannel](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#DataChannel) (c)<br />
Range(s) |[qudt:Unit](http://qudt.org/schema/qudt/Unit) (c)<br />
[](hatDatenkanal)
### hat Datenkanal
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#hasChannel`
Domain(s) |[t4e-sensors:MeasurementPoint](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#MeasurementPoint) (c)<br />
Range(s) |[t4e-sensors:DataChannel](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#DataChannel) (c)<br />
[](hatMessstelle)
### hat Messstelle
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#hasMeasurementPoint`
Domain(s) |[sosa:Sensor](http://www.w3.org/ns/sosa/Sensor) (c)<br />
Range(s) |[t4e-sensors:MeasurementPoint](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#MeasurementPoint) (c)<br />
[](Verarbeitungsmethode)
### Verarbeitungsmethode
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#hasProcessingMethod`
Domain(s) |[sosa:Observation](http://www.w3.org/ns/sosa/Observation) (c)<br />
Range(s) |[t4e-sensors:ProcessingMethod](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#ProcessingMethod) (c)<br />
[](Qualittsstatus)
### Qualitätsstatus
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#hasQualityStatus`
Domain(s) |[sosa:Observation](http://www.w3.org/ns/sosa/Observation) (c)<br />
Range(s) |[t4e-sensors:QualityStatus](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#QualityStatus) (c)<br />
[](Grengattung)
### Größengattung
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#hasQudtQuantityKind`
Domain(s) |[sosa:ObservableProperty](http://www.w3.org/ns/sosa/ObservableProperty) (c)<br />
Range(s) |[qudt:QuantityKind](http://qudt.org/schema/qudt/QuantityKind) (c)<br />
[](Wertsemantik)
### Wertsemantik
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#hasValueSemantics`
Domain(s) |[t4e-sensors:DataChannel](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#DataChannel) (c)<br />
Range(s) |[t4e-sensors:ValueSemantics](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#ValueSemantics) (c)<br />
[](Beobachtungskanal)
### Beobachtungskanal
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#observationChannel`
Domain(s) |[sosa:Observation](http://www.w3.org/ns/sosa/Observation) (c)<br />
Range(s) |[t4e-sensors:DataChannel](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#DataChannel) (c)<br />
[](Referenzeinheit)
### Referenzeinheit
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#recommendedUnit`
Domain(s) |[sosa:ObservableProperty](http://www.w3.org/ns/sosa/ObservableProperty) (c)<br />
Range(s) |[qudt:Unit](http://qudt.org/schema/qudt/Unit) (c)<br />

## Named Individuals
[Aggregiert](#Aggregiert),
[Berechnet](#Berechnet),
[Direkt gemessen](#Direktgemessen),
[Fehlend](#Fehlend),
[Gültig](#Gltig),
[Interpoliert](#Interpoliert),
[Intervallmittelwert](#Intervallmittelwert),
[Intervallsumme](#Intervallsumme),
[Kumulierter Zählerstand](#KumulierterZhlerstand),
[Momentane Rate](#MomentaneRate),
[Momentaner Zustandswert](#MomentanerZustandswert),
[Ungeprüft](#Ungeprft),
[Ungültig](#Ungltig),
[Weitergetragen](#Weitergetragen),
[Zweifelhaft](#Zweifelhaft),
### Aggregiert <sup>c</sup>
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#Aggregation`
* **Contributor(s)**
  * [t4e-sensors:ProcessingMethod](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#ProcessingMethod)
### Berechnet <sup>c</sup>
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#Calculation`
* **Contributor(s)**
  * [t4e-sensors:ProcessingMethod](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#ProcessingMethod)
### Weitergetragen <sup>c</sup>
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#CarryForward`
* **Contributor(s)**
  * [t4e-sensors:ProcessingMethod](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#ProcessingMethod)
### Kumulierter Zählerstand <sup>c</sup>
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#CumulativeCounter`
* **Contributor(s)**
  * [t4e-sensors:ValueSemantics](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#ValueSemantics)
### Direkt gemessen <sup>c</sup>
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#DirectMeasurement`
* **Contributor(s)**
  * [t4e-sensors:ProcessingMethod](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#ProcessingMethod)
### Momentane Rate <sup>c</sup>
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#InstantaneousRate`
* **Contributor(s)**
  * [t4e-sensors:ValueSemantics](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#ValueSemantics)
### Momentaner Zustandswert <sup>c</sup>
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#InstantaneousValue`
* **Contributor(s)**
  * [t4e-sensors:ValueSemantics](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#ValueSemantics)
### Interpoliert <sup>c</sup>
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#Interpolation`
* **Contributor(s)**
  * [t4e-sensors:ProcessingMethod](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#ProcessingMethod)
### Intervallmittelwert <sup>c</sup>
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#IntervalAverage`
* **Contributor(s)**
  * [t4e-sensors:ValueSemantics](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#ValueSemantics)
### Intervallsumme <sup>c</sup>
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#IntervalTotal`
* **Contributor(s)**
  * [t4e-sensors:ValueSemantics](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#ValueSemantics)
### Ungültig <sup>c</sup>
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#Invalid`
* **Contributor(s)**
  * [t4e-sensors:QualityStatus](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#QualityStatus)
### Fehlend <sup>c</sup>
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#Missing`
* **Contributor(s)**
  * [t4e-sensors:QualityStatus](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#QualityStatus)
### Zweifelhaft <sup>c</sup>
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#Suspect`
* **Contributor(s)**
  * [t4e-sensors:QualityStatus](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#QualityStatus)
### Ungeprüft <sup>c</sup>
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#Unchecked`
* **Contributor(s)**
  * [t4e-sensors:QualityStatus](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#QualityStatus)
### Gültig <sup>c</sup>
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#Valid`
* **Contributor(s)**
  * [t4e-sensors:QualityStatus](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#QualityStatus)
## Namespaces
* **dc**
  * `http://purl.org/dc/terms/`
* **owl**
  * `http://www.w3.org/2002/07/owl#`
* **prov**
  * `http://www.w3.org/ns/prov#`
* **qudt**
  * `http://qudt.org/schema/qudt/`
* **rdf**
  * `http://www.w3.org/1999/02/22-rdf-syntax-ns#`
* **rdfs**
  * `http://www.w3.org/2000/01/rdf-schema#`
* **sdo**
  * `https://schema.org/`
* **skos**
  * `http://www.w3.org/2004/02/skos/core#`
* **sosa**
  * `http://www.w3.org/ns/sosa/`
* **t4e-sensors**
  * `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-sensors#`
* **unit**
  * `http://qudt.org/vocab/unit/`
* **vann**
  * `http://purl.org/vocab/vann/`
* **xml**
  * `http://www.w3.org/XML/1998/namespace`
* **xsd**
  * `http://www.w3.org/2001/XMLSchema#`

## Legend
* Classes: c
* Object Properties: op
* Functional Properties: fp
* Data Properties: dp
* Annotation Properties: dp
* Properties: p
* Named Individuals: ni