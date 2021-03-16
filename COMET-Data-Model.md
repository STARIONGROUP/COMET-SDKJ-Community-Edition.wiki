> COMET is the new name for what was previously called the CDP4. We are transitioning the applications and software libraries. The code and documentation will still refer to CDP4 in a number of places while we are updating.

## Introduction

The COMET Data Model is a UML model that contains the concepts and their relationships that are used to perform Concurrent Design. The COMET Data Model is derived from [[ECSS-E-TM-10-25A-Annex-A]]. Due to the fact that the COMET Data Model is a pure extension of [[ECSS-E-TM-10-25A-Annex-A]] the implementations of it are 100% interoperable with other [[ECSS-E-TM-10-25A-Annex-A]] implementations. The [COMET-SDK](https://github.com/RHEAGROUP/COMET-SDK-Community-Edition), the [COMET Desktop Application](https://github.com/RHEAGROUP/COMET-IME-Community-Edition) and the [COMET Web Services](https://github.com/RHEAGROUP/COMET-WebServices-Community-Edition) are all implementations of the COMET Data Model.

## Containment

Containment, or composite aggregation, is an important aspect of the [[COMET Data Model]]. All concrete classes, and most abstract classes, are accessible via the so-called containment hierarchy. This mechanism is supported in the COMET-SDK, but also provides the mechanism to access data via the REST API that is described in [[Annex C]]. The [[COMET Data Model]] is partitioned along 2 containment hierarchies starting at [SiteDirectory](https://github.com/RHEAGROUP/COMET-SDKJ-Community-Edition/blob/development/cdp4common/src/main/java/cdp4common/sitedirectorydata/SiteDirectory.java) and [EngineeringModel](https://github.com/RHEAGROUP/COMET-SDKJ-Community-Edition/blob/development/cdp4common/src/main/java/cdp4common/engineeringmodeldata/EngineeringModel.java). Both the `SiteDirectory` class and the `EngineeringModel` class derive from the abstract super class [[TopContainer|https://github.com/RHEAGROUP/COMET-SDKJ-Community-Edition/blob/development/cdp4common/src/main/java/cdp4common/commondata/TopContainer.java]].

> `SiteDirectory`: The Site-Directory is a singleton that represents an instance of one Concurrent Design repository, e.g. the [COMET Web Services](https://github.com/RHEAGROUP/COMET-WebServices-Community-Edition). It contains all the information regarding the different Engineering Models, Reference Data and users that exist in that repository.

> EngineeringModel: An Engineering Model represents a Concurrent Design activity or project that is performed on a Concurrent Design repository. It contains concepts to capture the problem specification, e.g. the requirements, and the solution, e.g. a parametric architecture. 

The [[DTO]] and [[POJO]] classes expose methods to interact with this containment hierarchy or `route`. The route of an object starts at a `TopContainer`, either `SiteDirectory` or `EngineeringModel`, and follows the properties that express an `aggregate composition` relationship. An example:

> An `Email Address` is contained by a `Person`. A `Person` is in turn contained by the `SiteDirectory`. The route is expressed as follows: `SiteDirectory\{iid}\person\{iid}\email\{iid}`

Note that this route contains the `{iid}` symbol. This is the unique identifier of the object. Also not that only `SiteDirectory` is Capitalized, all the other parts of the route are in lower-case only.

## ECSS-E-TM-10-25A-Annex-A Extensions

The following paragraphs provide a high-level overview of the concepts that are added to the COMET Data Model as extensions of [[ECSS-E-TM-10-25A-Annex-A]]. These extensions are based on concepts used in the CDP3, the [RHEA Group](https://www.rheagroup.com) Concurrent Design Platform that the COMET is an evolution of. The COMET extensions, both classes and extra properties on existing classes, have been modelled in the UML master model and have been decorated with a `CDPVersion` stereotype. Plain or vanilla [[ECSS-E-TM-10-25A-Annex-A]] has an implicit version of `1.0.0`. The version scheme follows [Semantic Versioning](https://semver.org/). 

The following table specifies the released versions of [[ECSS-E-TM-10-25A-Annex-A]] and how these map to COMET version numbers. The COMET extensions will increase the **MINOR** and **PATCH** version numbers. The [[ECSS-E-TM-10-25A-Annex-A]] version updates will increase the **MAJOR** version

| [[ECSS-E-TM-10-25A-Annex-A]] | COMET meta-model Version | Comment |
| ---------------------------- | ----------------------- | ------- | 
| 2.4.1 | 1.0.0 | plain [[ECSS-E-TM-10-25A-Annex-A]]
| 2.4.1 | 1.1.0 | [[ECSS-E-TM-10-25A-Annex-A]] wtih COMET exentensions
| 2.4.1 | 1.2.0 | [[ECSS-E-TM-10-25A-Annex-A]] wtih COMET exentensions

### Person and Domain-Of-Expertise permission handling

> description coming soon

### Ad-Hoc reporting

> description coming soon

### Diagrams

> description coming soon

### Stakeholder Value Mapping

> description coming soon