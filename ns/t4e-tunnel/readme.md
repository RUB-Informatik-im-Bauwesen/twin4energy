Markdown documentation created by [pyLODE](http://github.com/rdflib/pyLODE) 2.4

# TWIN4Energy Tunnel Ontology

## Metadata
* **IRI**
  * `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#tunnel`
* **Creators(s)**
  * [Markus König](https://orcid.org/0000-0002-2729-7743)
    [[ORCID]](https://orcid.org/0000-0002-2729-7743)
    (<koenig@inf.bi.rub.de></a>)
* **Contributor(s)**
  * Götz Vollmann
  * Zuzan Azad
    (<zuzan.azad@rub.de></a>)
  * [Abdulaziz Baghdadi](https://orcid.org/0009-0004-9993-8265)
    [[ORCID]](https://orcid.org/0009-0004-9993-8265)
    (<abdulaziz.baghdadi@rub.de></a>)
  * [Philipp Hagedorn](https://orcid.org/0000-0002-6249-243X)
    [[ORCID]](https://orcid.org/0000-0002-6249-243X)
    (<philipp.hagedorn-n6v@rub.de></a>)
* **Created**
  * 2026-12-04
* **Version Information**
  * 1.0.0
* **Version IRI**
  * [https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel)
* **Imports**
  * [http://qudt.org/2.1/schema/qudt](http://qudt.org/2.1/schema/qudt)
* **License**
  * [https://creativecommons.org/licenses/by/4.0/](https://creativecommons.org/licenses/by/4.0/)
* **Source**
  * [https://github.com/RUB-Informatik-im-Bauwesen/twin4energy](https://github.com/RUB-Informatik-im-Bauwesen/twin4energy)
* **Ontology RDF**
  * RDF ([tunnel.ttl](turtle))
### Description
<p>Die Ontologie beschreibt Straßentunnel, ihre bauliche Gliederung und ihre betriebstechnischen Anlagen als Grundlage für das Energiemanagement.</p>

## Table of Contents
1. [Classes](#classes)
1. [Object Properties](#objectproperties)
1. [Datatype Properties](#datatypeproperties)
1. [Namespaces](#namespaces)
1. [Legend](#legend)


## Overview

**Figure 1:** Ontology overview
## Classes
[EnergyMeter](#EnergyMeter),
[Fahrbahn](#Fahrbahn),
[Komponentengruppe](#Komponentengruppe),
[Komponententyp](#ComponentType),
[Luminaire](#Luminaire),
[Portal](#Portal),
[PvPlant](#PvPlant),
[Räumliche Zone](#RumlicheZone),
[Räumlicher Bereich](#RumlicherBereich),
[TechnicalComponent](#TechnicalComponent),
[Technisches System](#TechnischesSystem),
[Tunnel](#Tunnel),
[TunnelObject](#TunnelObject),
[Tunnelröhre](#Tunnelrhre),
[Ventilator](#Ventilator),
### Komponententyp
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#ComponentType`
In domain of |[t4e-tunnel:outletVelocity](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#outletVelocity) (op)<br />[t4e-tunnel:volumeFlowRate](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#volumeFlowRate) (op)<br />[t4e-tunnel:performanceRatio](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#performanceRatio) (dp)<br />[t4e-tunnel:impellerDiameter](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#impellerDiameter) (op)<br />[t4e-tunnel:motorEfficiency](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#motorEfficiency) (op)<br />[t4e-tunnel:rotationalSpeed](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#rotationalSpeed) (op)<br />[t4e-tunnel:motorPower](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#motorPower) (op)<br />
In range of |[t4e-tunnel:hasFanType](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#hasFanType) (op)<br />[t4e-tunnel:hasComponentType](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#hasComponentType) (op)<br />
### EnergyMeter
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#EnergyMeter`
Super-classes |[t4e-tunnel:TechnicalComponent](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#TechnicalComponent) (c)<br />
### Komponentengruppe
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#EquipmentGroup`
Super-classes |[t4e-tunnel:TunnelObject](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#TunnelObject) (c)<br />
In domain of |[t4e-tunnel:fanCount](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#fanCount) (dp)<br />[t4e-tunnel:hasMember](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#hasMember) (op)<br />
### Ventilator
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#Fan`
Super-classes |[t4e-tunnel:TechnicalComponent](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#TechnicalComponent) (c)<br />
In domain of |[t4e-tunnel:hasFanType](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#hasFanType) (op)<br />
### Luminaire
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#Luminaire`
Super-classes |[t4e-tunnel:TechnicalComponent](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#TechnicalComponent) (c)<br />
### Portal
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#Portal`
Super-classes |[t4e-tunnel:TunnelObject](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#TunnelObject) (c)<br />
In domain of |[t4e-tunnel:annualSunshineDuration](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#annualSunshineDuration) (op)<br />[t4e-tunnel:kilometerReference](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#kilometerReference) (dp)<br />
### PvPlant
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#PvPlant`
Super-classes |[t4e-tunnel:TechnicalSystem](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#TechnicalSystem) (c)<br />
In domain of |[t4e-tunnel:azimuth](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#azimuth) (op)<br />[t4e-tunnel:peakPower](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#peakPower) (op)<br />[t4e-tunnel:tiltAngle](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#tiltAngle) (op)<br />
### Fahrbahn
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#Roadway`
Super-classes |[t4e-tunnel:TunnelObject](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#TunnelObject) (c)<br />
In domain of |[t4e-tunnel:pavementMaterial](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#pavementMaterial) (op)<br />[t4e-tunnel:luminanceCoefficientValue](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#luminanceCoefficientValue) (op)<br />[t4e-tunnel:luminanceCoefficient](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#luminanceCoefficient) (dp)<br />
### Räumlicher Bereich
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#SpatialElement`
Super-classes |[t4e-tunnel:TunnelObject](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#TunnelObject) (c)<br />
Sub-classes |[t4e-tunnel:Zone](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#Zone) (c)<br />[t4e-tunnel:Tube](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#Tube) (c)<br />
In range of |[t4e-tunnel:serves](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#serves) (op)<br />
### TechnicalComponent
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#TechnicalComponent`
Super-classes |[t4e-tunnel:TunnelObject](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#TunnelObject) (c)<br />
Sub-classes |[t4e-tunnel:Fan](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#Fan) (c)<br />[t4e-tunnel:Luminaire](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#Luminaire) (c)<br />[t4e-tunnel:EnergyMeter](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#EnergyMeter) (c)<br />
In domain of |[t4e-tunnel:hasComponentType](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#hasComponentType) (op)<br />
In range of |[t4e-tunnel:hasMember](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#hasMember) (op)<br />
### Technisches System
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#TechnicalSystem`
Super-classes |[t4e-tunnel:TunnelObject](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#TunnelObject) (c)<br />
Sub-classes |[t4e-tunnel:PvPlant](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#PvPlant) (c)<br />
In domain of |[t4e-tunnel:ventilationMode](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#ventilationMode) (op)<br />[t4e-tunnel:serves](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#serves) (op)<br />
In range of |[t4e-tunnel:belongsToSystem](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#belongsToSystem) (op)<br />
### Tunnelröhre
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#Tube`
Super-classes |[t4e-tunnel:SpatialElement](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#SpatialElement) (c)<br />
In domain of |[t4e-tunnel:direction](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#direction) (dp)<br />[t4e-tunnel:speedLimit](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#speedLimit) (op)<br />[t4e-tunnel:laneCount](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#laneCount) (dp)<br />
In range of |[t4e-tunnel:stationingReference](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#stationingReference) (op)<br />
### Tunnel
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#Tunnel`
Super-classes |[t4e-tunnel:TunnelObject](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#TunnelObject) (c)<br />
In domain of |[t4e-tunnel:hazardClass](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#hazardClass) (dp)<br />[t4e-tunnel:roadType](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#roadType) (dp)<br />[t4e-tunnel:trafficType](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#trafficType) (dp)<br />
### TunnelObject
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#TunnelObject`
Sub-classes |[t4e-tunnel:TechnicalSystem](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#TechnicalSystem) (c)<br />[t4e-tunnel:Tunnel](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#Tunnel) (c)<br />[t4e-tunnel:SpatialElement](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#SpatialElement) (c)<br />[t4e-tunnel:EquipmentGroup](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#EquipmentGroup) (c)<br />[t4e-tunnel:Roadway](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#Roadway) (c)<br />[t4e-tunnel:Portal](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#Portal) (c)<br />[t4e-tunnel:TechnicalComponent](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#TechnicalComponent) (c)<br />
In domain of |[t4e-tunnel:code](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#code) (dp)<br />[t4e-tunnel:locatedIn](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#locatedIn) (op)<br />[t4e-tunnel:hasPart](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#hasPart) (op)<br />[t4e-tunnel:length](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#length) (op)<br />[t4e-tunnel:partOf](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#partOf) (op)<br />[t4e-tunnel:stationingReference](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#stationingReference) (op)<br />[t4e-tunnel:longitudinalPosition](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#longitudinalPosition) (op)<br />
In range of |[t4e-tunnel:hasPart](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#hasPart) (op)<br />[t4e-tunnel:locatedIn](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#locatedIn) (op)<br />[t4e-tunnel:partOf](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#partOf) (op)<br />
### Räumliche Zone
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#Zone`
Super-classes |[t4e-tunnel:SpatialElement](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#SpatialElement) (c)<br />
In domain of |[t4e-tunnel:zoneType](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#zoneType) (op)<br />

## Object Properties
[Jährliche Sonnenscheindauer](#JhrlicheSonnenscheindauer),
[Azimut](#Azimut),
[gehört zu System](#gehrtzuSystem),
[verbunden mit](#verbundenmit),
[steuert](#steuert),
[Zone-Endposition](#Zone-Endposition),
[fachliche Kategorie](#fachlicheKategorie),
[Komponententyp](#Komponententyp),
[Ventilatortyp](#Ventilatortyp),
[hat Mitglied](#hatMitglied),
[hat Bestandteil](#hatBestandteil),
[Laufraddurchmesser](#Laufraddurchmesser),
[Länge](#Lnge),
[befindet sich in](#befindetsichin),
[Längsposition](#Lngsposition),
[Leuchtdichtekoeffizient q0 mit Einheit](#Leuchtdichtekoeffizientq0mitEinheit),
[Motorwirkungsgrad](#Motorwirkungsgrad),
[Motorleistung](#Motorleistung),
[Ausblasgeschwindigkeit](#Ausblasgeschwindigkeit),
[Teil von](#Teilvon),
[Belagsmaterial](#Belagsmaterial),
[PV-Spitzenleistung](#PV-Spitzenleistung),
[Nennleistung](#Nennleistung),
[Drehzahl](#Drehzahl),
[versorgt räumlich](#versorgtrumlich),
[Höchstgeschwindigkeit](#Hchstgeschwindigkeit),
[Anfangsposition](#Anfangsposition),
[Bezugsröhre der Stationierung](#BezugsrhrederStationierung),
[versorgt mit Energie](#versorgtmitEnergie),
[Neigung](#Neigung),
[Lüftungsprinzip](#Lftungsprinzip),
[Volumenstrom](#Volumenstrom),
[Zonentyp](#Zonentyp),
[](JhrlicheSonnenscheindauer)
### Jährliche Sonnenscheindauer
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#annualSunshineDuration`
Description | Bezugsjahr und Herkunft am Ergebniswert dokumentieren.
Domain(s) |[t4e-tunnel:Portal](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#Portal) (c)<br />
Range(s) |[qudt:QuantityValue](http://qudt.org/schema/qudt/QuantityValue) (c)<br />
[](Azimut)
### Azimut
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#azimuth`
Domain(s) |[t4e-tunnel:PvPlant](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#PvPlant) (c)<br />
Range(s) |[qudt:QuantityValue](http://qudt.org/schema/qudt/QuantityValue) (c)<br />
[](gehrtzuSystem)
### gehört zu System
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#belongsToSystem`
Domain(s) |([t4e-tunnel:TechnicalSystem](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#TechnicalSystem) (c) or [t4e-tunnel:TechnicalComponent](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#TechnicalComponent) (c) or [t4e-tunnel:EquipmentGroup](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#EquipmentGroup) (c))<br />
Range(s) |[t4e-tunnel:TechnicalSystem](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#TechnicalSystem) (c)<br />
[](verbundenmit)
### verbunden mit
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#connectedTo`
Domain(s) |([t4e-tunnel:TechnicalSystem](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#TechnicalSystem) (c) or [t4e-tunnel:TechnicalComponent](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#TechnicalComponent) (c) or [t4e-tunnel:EquipmentGroup](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#EquipmentGroup) (c))<br />
Range(s) |[t4e-tunnel:TechnicalSystem](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#TechnicalSystem) (c)<br />[t4e-tunnel:TechnicalComponent](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#TechnicalComponent) (c)<br />[t4e-tunnel:EquipmentGroup](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#EquipmentGroup) (c)<br />
[](steuert)
### steuert
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#controls`
Domain(s) |([t4e-tunnel:TechnicalSystem](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#TechnicalSystem) (c) or [t4e-tunnel:TechnicalComponent](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#TechnicalComponent) (c) or [t4e-tunnel:EquipmentGroup](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#EquipmentGroup) (c))<br />
Range(s) |[t4e-tunnel:TechnicalSystem](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#TechnicalSystem) (c)<br />[t4e-tunnel:TechnicalComponent](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#TechnicalComponent) (c)<br />[t4e-tunnel:EquipmentGroup](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#EquipmentGroup) (c)<br />
[](Zone-Endposition)
### Zone-Endposition
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#endPosition`
Domain(s) |([t4e-tunnel:Zone](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#Zone) (c) or [t4e-tunnel:Roadway](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#Roadway) (c))<br />
Range(s) |[qudt:QuantityValue](http://qudt.org/schema/qudt/QuantityValue) (c)<br />
[](fachlicheKategorie)
### fachliche Kategorie
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#hasCategory`
Domain(s) |([t4e-tunnel:TunnelObject](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#TunnelObject) (c) or [t4e-tunnel:ComponentType](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#ComponentType) (c))<br />
Range(s) |[skos:Concept](http://www.w3.org/2004/02/skos/core#Concept) (c)<br />
[](Komponententyp)
### Komponententyp
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#hasComponentType`
Domain(s) |[t4e-tunnel:TechnicalComponent](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#TechnicalComponent) (c)<br />
Range(s) |[t4e-tunnel:ComponentType](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#ComponentType) (c)<br />
[](Ventilatortyp)
### Ventilatortyp
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#hasFanType`
Super-properties |[t4e-tunnel:hasComponentType](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#hasComponentType) (op)<br />
Domain(s) |[t4e-tunnel:Fan](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#Fan) (c)<br />
Range(s) |[t4e-tunnel:ComponentType](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#ComponentType) (c)<br />
[](hatMitglied)
### hat Mitglied
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#hasMember`
Domain(s) |[t4e-tunnel:EquipmentGroup](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#EquipmentGroup) (c)<br />
Range(s) |[t4e-tunnel:TechnicalComponent](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#TechnicalComponent) (c)<br />
[](hatBestandteil)
### hat Bestandteil
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#hasPart`
Domain(s) |[t4e-tunnel:TunnelObject](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#TunnelObject) (c)<br />
Range(s) |[t4e-tunnel:TunnelObject](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#TunnelObject) (c)<br />
[](Laufraddurchmesser)
### Laufraddurchmesser
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#impellerDiameter`
Domain(s) |[t4e-tunnel:ComponentType](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#ComponentType) (c)<br />
Range(s) |[qudt:QuantityValue](http://qudt.org/schema/qudt/QuantityValue) (c)<br />
[](Lnge)
### Länge
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#length`
Domain(s) |[t4e-tunnel:TunnelObject](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#TunnelObject) (c)<br />
Range(s) |[qudt:QuantityValue](http://qudt.org/schema/qudt/QuantityValue) (c)<br />
[](befindetsichin)
### befindet sich in
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#locatedIn`
Domain(s) |[t4e-tunnel:TunnelObject](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#TunnelObject) (c)<br />
Range(s) |[t4e-tunnel:TunnelObject](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#TunnelObject) (c)<br />
[](Lngsposition)
### Längsposition
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#longitudinalPosition`
Domain(s) |[t4e-tunnel:TunnelObject](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#TunnelObject) (c)<br />
Range(s) |[qudt:QuantityValue](http://qudt.org/schema/qudt/QuantityValue) (c)<br />
[](Leuchtdichtekoeffizientq0mitEinheit)
### Leuchtdichtekoeffizient q0 mit Einheit
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#luminanceCoefficientValue`
Domain(s) |[t4e-tunnel:Roadway](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#Roadway) (c)<br />
Range(s) |[qudt:QuantityValue](http://qudt.org/schema/qudt/QuantityValue) (c)<br />
[](Motorwirkungsgrad)
### Motorwirkungsgrad
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#motorEfficiency`
Domain(s) |[t4e-tunnel:ComponentType](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#ComponentType) (c)<br />
Range(s) |[qudt:QuantityValue](http://qudt.org/schema/qudt/QuantityValue) (c)<br />
[](Motorleistung)
### Motorleistung
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#motorPower`
Domain(s) |[t4e-tunnel:ComponentType](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#ComponentType) (c)<br />
Range(s) |[qudt:QuantityValue](http://qudt.org/schema/qudt/QuantityValue) (c)<br />
[](Ausblasgeschwindigkeit)
### Ausblasgeschwindigkeit
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#outletVelocity`
Domain(s) |[t4e-tunnel:ComponentType](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#ComponentType) (c)<br />
Range(s) |[qudt:QuantityValue](http://qudt.org/schema/qudt/QuantityValue) (c)<br />
[](Teilvon)
### Teil von
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#partOf`
Domain(s) |[t4e-tunnel:TunnelObject](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#TunnelObject) (c)<br />
Range(s) |[t4e-tunnel:TunnelObject](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#TunnelObject) (c)<br />
[](Belagsmaterial)
### Belagsmaterial
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#pavementMaterial`
Domain(s) |[t4e-tunnel:Roadway](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#Roadway) (c)<br />
Range(s) |[skos:Concept](http://www.w3.org/2004/02/skos/core#Concept) (c)<br />
[](PV-Spitzenleistung)
### PV-Spitzenleistung
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#peakPower`
Domain(s) |[t4e-tunnel:PvPlant](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#PvPlant) (c)<br />
Range(s) |[qudt:QuantityValue](http://qudt.org/schema/qudt/QuantityValue) (c)<br />
[](Nennleistung)
### Nennleistung
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#ratedPower`
Domain(s) |([t4e-tunnel:TechnicalSystem](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#TechnicalSystem) (c) or [t4e-tunnel:TechnicalComponent](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#TechnicalComponent) (c) or [t4e-tunnel:EquipmentGroup](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#EquipmentGroup) (c))<br />
Range(s) |[qudt:QuantityValue](http://qudt.org/schema/qudt/QuantityValue) (c)<br />
[](Drehzahl)
### Drehzahl
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#rotationalSpeed`
Domain(s) |[t4e-tunnel:ComponentType](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#ComponentType) (c)<br />
Range(s) |[qudt:QuantityValue](http://qudt.org/schema/qudt/QuantityValue) (c)<br />
[](versorgtrumlich)
### versorgt räumlich
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#serves`
Domain(s) |[t4e-tunnel:TechnicalSystem](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#TechnicalSystem) (c)<br />
Range(s) |[t4e-tunnel:SpatialElement](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#SpatialElement) (c)<br />
[](Hchstgeschwindigkeit)
### Höchstgeschwindigkeit
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#speedLimit`
Domain(s) |[t4e-tunnel:Tube](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#Tube) (c)<br />
Range(s) |[qudt:QuantityValue](http://qudt.org/schema/qudt/QuantityValue) (c)<br />
[](Anfangsposition)
### Anfangsposition
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#startPosition`
Domain(s) |([t4e-tunnel:Zone](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#Zone) (c) or [t4e-tunnel:Roadway](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#Roadway) (c))<br />
Range(s) |[qudt:QuantityValue](http://qudt.org/schema/qudt/QuantityValue) (c)<br />
[](BezugsrhrederStationierung)
### Bezugsröhre der Stationierung
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#stationingReference`
Domain(s) |[t4e-tunnel:TunnelObject](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#TunnelObject) (c)<br />
Range(s) |[t4e-tunnel:Tube](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#Tube) (c)<br />
[](versorgtmitEnergie)
### versorgt mit Energie
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#suppliesEnergyTo`
Domain(s) |([t4e-tunnel:TechnicalSystem](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#TechnicalSystem) (c) or [t4e-tunnel:TechnicalComponent](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#TechnicalComponent) (c) or [t4e-tunnel:EquipmentGroup](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#EquipmentGroup) (c))<br />
Range(s) |[t4e-tunnel:TechnicalSystem](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#TechnicalSystem) (c)<br />[t4e-tunnel:TechnicalComponent](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#TechnicalComponent) (c)<br />[t4e-tunnel:EquipmentGroup](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#EquipmentGroup) (c)<br />
[](Neigung)
### Neigung
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#tiltAngle`
Domain(s) |[t4e-tunnel:PvPlant](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#PvPlant) (c)<br />
Range(s) |[qudt:QuantityValue](http://qudt.org/schema/qudt/QuantityValue) (c)<br />
[](Lftungsprinzip)
### Lüftungsprinzip
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#ventilationMode`
Domain(s) |[t4e-tunnel:TechnicalSystem](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#TechnicalSystem) (c)<br />
Range(s) |[skos:Concept](http://www.w3.org/2004/02/skos/core#Concept) (c)<br />
[](Volumenstrom)
### Volumenstrom
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#volumeFlowRate`
Domain(s) |[t4e-tunnel:ComponentType](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#ComponentType) (c)<br />
Range(s) |[qudt:QuantityValue](http://qudt.org/schema/qudt/QuantityValue) (c)<br />
[](Zonentyp)
### Zonentyp
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#zoneType`
Domain(s) |[t4e-tunnel:Zone](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#Zone) (c)<br />
Range(s) |[skos:Concept](http://www.w3.org/2004/02/skos/core#Concept) (c)<br />

## Datatype Properties
[Kurzkennung](#Kurzkennung),
[Fahrtrichtung](#Fahrtrichtung),
[Ventilatoranzahl](#Ventilatoranzahl),
[Gefährdungsklasse](#Gefhrdungsklasse),
[Kilometerreferenz](#Kilometerreferenz),
[Spurzahl](#Spurzahl),
[Leuchtdichtekoeffizient q0](#Leuchtdichtekoeffizientq0),
[Performance Ratio](#PerformanceRatio),
[Straßentyp](#Straentyp),
[Verkehrsart](#Verkehrsart),
[](Kurzkennung)
### Kurzkennung
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#code`
Domain(s) |[t4e-tunnel:TunnelObject](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#TunnelObject) (c)<br />
Range(s) |[xsd:string](http://www.w3.org/2001/XMLSchema#string) (c)<br />
[](Fahrtrichtung)
### Fahrtrichtung
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#direction`
Domain(s) |[t4e-tunnel:Tube](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#Tube) (c)<br />
Range(s) |[xsd:string](http://www.w3.org/2001/XMLSchema#string) (c)<br />
[](Ventilatoranzahl)
### Ventilatoranzahl
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#fanCount`
Domain(s) |[t4e-tunnel:EquipmentGroup](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#EquipmentGroup) (c)<br />
Range(s) |[xsd:integer](http://www.w3.org/2001/XMLSchema#integer) (c)<br />
[](Gefhrdungsklasse)
### Gefährdungsklasse
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#hazardClass`
Domain(s) |[t4e-tunnel:Tunnel](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#Tunnel) (c)<br />
Range(s) |[xsd:string](http://www.w3.org/2001/XMLSchema#string) (c)<br />
[](Kilometerreferenz)
### Kilometerreferenz
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#kilometerReference`
Domain(s) |[t4e-tunnel:Portal](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#Portal) (c)<br />
Range(s) |[xsd:string](http://www.w3.org/2001/XMLSchema#string) (c)<br />
[](Spurzahl)
### Spurzahl
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#laneCount`
Domain(s) |[t4e-tunnel:Tube](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#Tube) (c)<br />
Range(s) |[xsd:integer](http://www.w3.org/2001/XMLSchema#integer) (c)<br />
[](Leuchtdichtekoeffizientq0)
### Leuchtdichtekoeffizient q0
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#luminanceCoefficient`
Description | Bestandswert; Einheit vor Migration verifizieren. Für neue Daten luminanceCoefficientValue verwenden.
Domain(s) |[t4e-tunnel:Roadway](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#Roadway) (c)<br />
Range(s) |[xsd:decimal](http://www.w3.org/2001/XMLSchema#decimal) (c)<br />
[](PerformanceRatio)
### Performance Ratio
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#performanceRatio`
Domain(s) |[t4e-tunnel:ComponentType](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#ComponentType) (c)<br />
Range(s) |[xsd:decimal](http://www.w3.org/2001/XMLSchema#decimal) (c)<br />
[](Straentyp)
### Straßentyp
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#roadType`
Domain(s) |[t4e-tunnel:Tunnel](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#Tunnel) (c)<br />
Range(s) |[xsd:string](http://www.w3.org/2001/XMLSchema#string) (c)<br />
[](Verkehrsart)
### Verkehrsart
Property | Value
--- | ---
IRI | `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#trafficType`
Domain(s) |[t4e-tunnel:Tunnel](https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#Tunnel) (c)<br />
Range(s) |[xsd:string](http://www.w3.org/2001/XMLSchema#string) (c)<br />

## Named Individuals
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
* **t4e-tunnel**
  * `https://rub-informatik-im-bauwesen.github.io/twin4energy/ns/t4e-tunnel#`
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