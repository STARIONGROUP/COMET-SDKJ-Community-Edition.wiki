## What is the CDP4-SDKJ Community Edition

The CDP4 is the RHEA Group Concurrent Design Solution that allows a team of engineers to perform Concurrent Design. Concurrent Design is a methodology that is applied to the design of complex multidisciplinary systems. Concurrent Design is a design approach in which all design disciplines and stakeholders are brought together to create an integrated design in a collaborative way of working. The CDP4 is used to collaboratively create a design that is shared by means of a central repository that is the single-source-of-truth.

The Concurrent Design Platform Java Software Development Kit that is compliant with ECSS-E-TM-10-25 Annex A and Annex C. The CDP4-SDKJ-Community-Edition is a line by line port of the C# CDP4-SDK-Community-Editio. The CDP4-SDKJ tries to stay very close to the C# CDP4-SDK to make sure the API's are very similar, differences may occur due to languate specific features.

> The C# [CDP4-SDK](https://github.com/RHEAGROUP/CDP4-SDK-Community-Edition) is the primary implementation, therefore the Java implementation may be a bit behind on new features and bug fixes. Both libraries are actively maintained and the Java implementation will get sycned up within a few weeks.

The CDP4-SDKJ comprises 6 libraries:

  * CDP4Common
  * CDP4JsonSerializer
  * CDP4Dal
  * CDP4EmfConnector
  * CDP4EmfModel
  * CDP4JsonFileDal
  * CDP4ServicesDal
  * CDP4WspDal

### ECSS-E-TM-10-25A

The CDP4-SDKJ is an implementation of the [[CDP4 Data Model]] which extends the [[ECSS-E-TM-10-25A|http://ecss.nl/hbstms/ecss-e-tm-10-25a-engineering-design-model-data-exchange-cdf-20-october-2010/]], including [[Annex A|ECSS E TM 10 25A Annex A]] and [[Annex C]]. ECSS-E-TM-10-25A is a Technical Memorandum under the E-10 System engineering branch in the [[ECSS|http://ecss.nl/]] series of standards, handbooks and technical memoranda. ECSS-E-TM-10-25 facilitates and promotes common data definitions and exchange among organisations, which are interested to collaborate on concurrent design, sharing analysis and design outputs and related reviews. This comprises a system decomposition up to equipment level and related standard lists of parameters and disciplines. Further it provides the starting point of the space system life cycle defining the parameter sets required to cover all project phases, although the present Technical Memorandum only addresses Phases 0, A and B1.

### Ecore implementation of the ECSS-E-TM-10-25A


###  License

The libraries contained in the CDP4-SDKJ Community Edition are provided to the community under the GNU Lesser General Public License. Because we make the software available with the [[LGPL|https://github.com/RHEAGROUP/CDP4-SDKJ-Community-Edition/blob/master/COPYING.LESSER]], it can be used in both open source and proprietary software without being required to release the source code of your own components.

## Documentation

[[Documentation]]

## Community

  - [[CDP4 tag|https://stackoverflow.com/questions/tagged/cdp4]] on Stack Overflow for question / answers
  - [[CDP3 Youtube introduction | https://www.youtube.com/watch?v=cV8y-H23mUQ&t=31s]] for an introduction to CDP3
  - [[Concurrent Design at ESA | https://www.youtube.com/watch?v=RkKtHclOf68]] Massimo Bandecchi speaks about the work being done in ESA's Concurrent Design Facility (CDF).

## Contributing

* [[CLA]]
* [How to contribute](https://github.com/RHEAGROUP/CDP4-SDKJ-Community-Edition/blob/master/.github/CONTRIBUTING.md)

## Build and Coverage Status

Travis is used to build and test the CDP4-SDKJ

| Branch | Status | Coverage |
|--------|--------|----------|
| Master | [![Build Status](https://travis-ci.com/RHEAGROUP/CDP4-SDKJ-Community-Edition.svg?branch=master)](https://travis-ci.com/RHEAGROUP/CDP4-SDKJ-Community-Edition) | [![codecov](https://codecov.io/gh/RHEAGROUP/CDP4-SDKJ-Community-Edition/branch/master/graph/badge.svg)](https://codecov.io/gh/RHEAGROUP/CDP4-SDKJ-Community-Edition) |
| Development | [![Build Status](https://travis-ci.com/RHEAGROUP/CDP4-SDKJ-Community-Edition.svg?branch=development)](https://travis-ci.com/RHEAGROUP/CDP4-SDKJ-Community-Edition) | [![codecov](https://codecov.io/gh/RHEAGROUP/CDP4-SDKJ-Community-Edition/branch/development/graph/badge.svg)](https://codecov.io/gh/RHEAGROUP/CDP4-SDKJ-Community-Edition) |

## Other Links

* [CDP4-SDK Community Ediction](https://github.com/RHEAGROUP/CDP4-SDK-Community-Edition)
* [[RHEA Group|https://www.rheagroup.com/cdp]]
* [[ECSS-E-TM-10-25 on Wikipedia|https://en.wikipedia.org/wiki/ECSS-E-TM-10-25A]]
* [[ESA CDF|http://www.esa.int/Our_Activities/Space_Engineering_Technology/CDF]]