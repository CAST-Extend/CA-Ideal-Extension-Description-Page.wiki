Welcome to the CA-Ideal-Extension-Description-Page wiki!

>Target audience: This document is to be used in the use of Extension made available by the Community of CAST Users 'CA Ideal Extension' by IT professionals experienced in operating CAST AIP platform for Application analysis.

***

>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.

## Instructions for AIP Console before 1.17
 Onboarding apps using UA nor UI profiles is not supported. The reason is identical: the common mechanism of all our analyzers including UA/UI based relies on Analysis Units (AU). As of now Console doesn't allow the creation of such AUs manually. It relies exclusively on Discoverers that create the AU automatically. Discoverers for UA/UI don't exist yet. 

For AIP Console >= 1.17, the above is no more true. The limitation has been waived.     
See [Console 1.17 RN - Support for custom/User Community extensions using "Universal Analyzer" technology](https://doc.castsoftware.com/display/AIPCONSOLE/1.17#id-1.17-Supportforcustom/UserCommunityextensionsusing%22UniversalAnalyzer%22technology)

# 1. Description
The Extension should be used in the following situations:
When you Ideal / Datacom application is very old, i.e. the program source files don't use the `-> PROGRAM` tag, but directly `<<MAIN>> PROCEDURE`.    
OTOH, you should use the alternate extension, [CA Ideal and CA Datacom](https://extend.castsoftware.com/#/extension?id=com.castsoftware.uc.ca.ideal.and.datacom&version=latest), for source code compliant with newer syntax, illustrated at [CA Ideal Program sample source file](https://github.com/CAST-Extend/com.castsoftware.uc.ca.ideal.and.datacom/wiki#ca-ideal-program-sample-source-file).   


## 1.1 Version
The table below indicates the current version of the Extension and history of versions.

* Version: 1.0.0
* Date: 15 Sep 2016 
* Key notes: Base version

## 1.2 Use Cases
The Extension is covering the following use cases: please indicate here the Use cases of the Extension.
In particular, in case of UA / UI, extension of technology coverage, please fill in the table below:

* Technology: CA Ideal (ADR Ideal)
* Techno type: language
* KD: Yes
* FP count: Yes
* Sizing: No
* Quality: No

# 2. Compatibility

## 2.1 CAST AIP Compatibility
The following table gives the list of CAST AIP configurations where the Extension has been implemented:

| CAST AIP Release   | Has previously worked |  In version of Extension |
| ------------- | ----------------- |  -------------------------------- |
| 8.0   | Yes   | Current version (V1.0.0)   |
| 8.1   | Yes   | Current version (V1.0.0)   |
| 8.2   | Yes   | Current version (V1.0.0)   |
| 8.3   | Yes   | Current version (V1.0.0)   |
| Quality Rules   | No   |  |

## 2.2 Other Technology Compatibility
No additional information is available.

## 2.3 Recent Implementation

* Date: September 2018
* Cast version: 8.3.x
* Extension version: v1.0.0

# 3. Prerequisites & Installation

## 3.1 Prerequisites
The following table gives the complete list of technical prerequisites to be met before installing the extension:
* An installation of any compatible release of CAST AIP (see table above)

## 3.2. Installation Instructions
See AIP documentation.   

# 4. How to use
## 4.1 Features and Environment
* Package and deliver your application (that includes source code which for CA Ideal) in the exact same way as you always have
* Once the extension is installed, no further configuration changes are required before you can package your source code
* Analyze your delivered application CA Ideal source code in the CAST Management Studio by creating a user-defined UA job by Selecting CA Ideal from the technology list 
 
## 4.2 Analysis Strategy
To analyze CA Ideal files Create a user defined UA job by Selecting Ideal from the technology list. 

## 4.3 Extension of Technology Coverage, with UA/UI
In case of UA/UI, the Extension is extending technology coverage for CAST operations. The specifics below indicate how to operate such Extension.

### Packaging and delivering source code of specific technology
The following points indicate how to extract source code, give instructions for source code delivery, all elements that are to be given to a technology Subject Matter Expert who has access and authorizations to source code repositories:

|Source Code Type   | Required Extension |  Mandatory/Optional | Comments   |
| ----------------- | ----------------- |  ------------------ | -------------   |
| CA Ideal programs | *.PGM             | M                   | 1 source file per program |
| CA Ideal resources| *.RES             | M                   | 1 source file per program |

### Pre-processors for UAs/UIs
No preprocessing required

### Analyzing source code of specific technology
No Additional information is available

## 4.4 Documentation History
* CA Ideal : this is the most common client language associated with DBMS CA Datacom : http://www.ca.com/us/products/detail/ca-ideal.aspx
* SGBD Datacom : now called CA Datacom DB : https://www.broadcom.com/products/mainframe/databases-database-mgmt/datacom
* Full history : http://en.wikipedia.org/wiki/DATACOM/DB

# 5. What results can be expected
Once the Extension has been used in the CAST AIP analysis/snapshot process, this sections describes the typical outputs, results that can be expected, depending on the extension type. It present, the typical outputs, objects and links in case of extension of technology coverage that can be displayed in CAST Enlighten.

## 5.1 Outputs
Once the analysis/snapshot generation has completed with the preprocessed code. The following objects, links will be available in CAST Enlighten/TCC.

## 5.2 Objects
The following objects will be displayed in CAST Enlighten.

* WORKING DATA
* PARAMETER DATA
* PROCEDURE DATA
* IDEAL PROCEDURE
* IDEAL PROGRAM DECLARATION
* DATA VIEW DECLARATION
* IDEAL DATA VIEW
* DATA VIEW COLUMN

## 5.3 Links
Information is currently unavailable

## 5.4 Quality Rules
No Quality Model

# 6. Known Limitations
Nothing specific 

## 6.1 Limitations
This profile can be used only for FP analysis

## 6.2 Possible Evolutions
No planned activities

# 7. Components Present in the Package
The following list indicates all the elements/components of the technical package.
* IdealMetaModel.xml : This file contains information that the Universal Analyzer uses when analyzing the source code of your language - this includes:
  * Object definition (what objects will be identified, will they be stored in the CAST Analysis Service, can they be displayed in CAST Enlighten…)
  * Link definition (what links will be identified, will they be stored in the CAST Analysis Service, can they be displayed in CAST Enlighten…)
* IdealLanguagePattern.xml : This file contains the information about how to actually analyze the language. To define how to analyze a language, you need to define the following elements in the file:
  * Where the language starts/stops in a file; useful when several languages are mixed together in a file
  * How comments are defined
  * How strings are defined
  * All the reserved keywords
  * All the types of objects and the patterns used to find these objects in the source code
  * Embedded SQL (if it exists) start and end tags

# 8. Version of Documentation Used
Version 2.1 of "Extension - Template description page" is used for this document.
