

   
# Mapping Documentation (r2rml-shortcuts.ttl)
   
   
**Version:**

* 1.0.0
   
**Authors**:


**Mapping file:**
r2rml-shortcuts.ttl

**Description**: 


**Date created**: 

**License**:
*  (v1.0.0)


------


## **Namespaces used in the document**

| Prefix       |               IRI.                   |
| :----------- | :----------------------------------  |
| rr     | http://www.w3.org/ns/r2rml# |
| ex     | https://example.org/ |



## Mappings
>[!NOTE]
>1. **Source**: This is where you define the source of your data, which can be a relational database, a CSV file, or any other structured data source. The logical source specifies the location and format of your source data.
>2. **Subject**: This part of the mapping defines how the data from the logical source will be used to create RDF subjects, typically using templates and column mappings.
>3. **Predicate Object**: These describe how the data from the logical source will be used to generate RDF triples, indicating relationships between subjects and objects.
>4. **JoinCondition**: is used to specify the conditions under which two data sources or tables should be joined when creating RDF triples through mappings.


## EquipmentMap
- **Source**

```bash
EQUI
``` 
- **Subject**
```bash
https://data.example.org/equipment/{EQUNR}
``` 
## OrderMap
- **Source**

```bash
AUFK
``` 
- **Subject**
```bash
https://data.example.org/order/{AUFNR}
``` 
- **Predicate Object**

| Predicate | Object |
|:----------|:-------|
| ex:orderNumber | {AUFNR} |
| ex:orderType | {AUART} |
| ex:status | ex:Open |
- **RDF triples**
```mermaid
%%{ init : { "theme" : "base", "flowchart" : { "curve" : "linear" }}}%%
flowchart LR
S["https://data.example.org/order/{AUFNR}"] -->|"ex:orderNumber"| object1("{AUFNR}")
S["https://data.example.org/order/{AUFNR}"] -->|"ex:orderType"| object2("{AUART}")
S["https://data.example.org/order/{AUFNR}"] -->|"ex:status"| object3("ex:Open")
    
``` 


- **Join Condition**:
    - Source triples map: **OrderMap**
    - Target triples map: **EquipmentMap**
    - Function: **equal(EQUNR, EQUNR)**

```mermaid
%%{ init : { "theme" : "base", "flowchart" : { "curve" : "linear" }}}%%

flowchart LR
S1["https://data.example.org/order/{AUFNR}"] -->|"ex:orderedFor"| object1("https://data.example.org/equipment/{EQUNR}")

``` 

 



----

**This documentation was generated using**  *[RMLdoc](https://oeg-upm.github.io/rmldoc/)*.
