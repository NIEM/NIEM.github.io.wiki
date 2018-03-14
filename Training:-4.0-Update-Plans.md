# 4.0 Training Update

* [Status](#status-and-links)
* [Background](#background)
* [Major sections](#major-sections)
* [Training Tracks](#training-tracks)

## Status and links

- [Resources section](https://cdmgtri.github.io/NIEM.github.io/training/resources/) in progress
- See the [cdmgtri repo](https://cdmgtri.github.io/NIEM.github.io/training) for the pages under development
- [Model section on the main site](https://niem.github.io/model/) on the main site.
- [Training issue board](https://github.com/NIEM/NIEM.github.io/projects/1)

## Background

- A lot of information scattered across various places
  - niem.gov, niem.github.io, 3.0 training, other slide decks, etc.
  - [Domain Modeling Guide](https://reference.niem.gov/niem/guidance/dmg/technical/domain-modeling-guide.html) has info useful for IEPD developers as well
  - reuse existing content where possible
- Training site has to support multiple releases
  - Older materials are still (mostly) valid for their releases
  - 3.0 examples and features are not current, but are still needed
  - 5.0 examples and new features will be added in the future...
- Target audiences
  - Domain modelers
  - IEPD developers
  - IEPD implementers
  - Note: Information for a general audience (what is NIEM?) is covered at https://www.niem.gov
- Multiple paths through training content
  - no one right way to present the information to users
    - business users vs subject matter experts vs technical users
    - XML vs JSON developers
  - define information
    - at a conceptual level
    - with technical details
  - create tracks to help users navigate through relevant content
- Training should be easy to update
  - support issues and pull requests from community
  - sources should be updatable where possible (screenshot images are not)
  - link to content rather than repeat information
  - maintain website development info on https://niem.github.io wiki
    - how-to's and tips on Jekyll, GitHub, GitHub pages, graphviz, etc.
- Other relevant efforts going on at the same time
  - NIEM JSON
  - NIEM model website
  - IEPD refresh (simpler exchange specification)

## Major sections

* [The Model](#the-model)
* [Specs](#specs)
* [Tools](#tools)
* [Exchange Artifacts](#exchange-artifacts)
* [Exchange Development](#exchange-development)
* [Domain Development](#domain-development)
* [General Resources](#general-resources)
* [Misc](#misc)

### The Model

- Concepts
  - Properties
  - Types
  - Facets
  - Namespaces
  - Code sets
  - Augmentations
  - Associations
  - Roles
  - Metadata
- Releases
  - Current release
  - Schedule
  - Development phases and process
  - Release cycle (three-year cycle with annual releases)
  - Domain Updates and Core Supplements
  - Deployment - release.niem.gov and GitHub
  - Persistence
  - Release history
  - Release artifacts
- What is in NIEM
  - Curated list of key Core content
  - Option for domains to provide their own information
  - Lists highlights about code tables and external standards 

### Specs

- Sections
  - NDR
  - MPD
  - Conformance
  - Code Lists
  - High-Level Version Architecture
  - CTAS
  - SIX
  - UML Profile
- Comments: capture...
  - an overview of the specs
  - what they are are for
  - who / what they are relevant to
  - where to find them
  - any tool or validation support

### Tools

- Sections
  - SSGT
  - Movement
  - ConTesA
  - Migration Tool
- Instructions: Keep these brief
- Place to describe...
  - what the tools do
  - who / what they are for
  - outputs
  - where to find them
  - any key points for use

### Exchange Artifacts

- Reference schemas
- Subset schemas (plus wantlist)
- Extension schemas
- Exchange schemas
- Constraint schemas
- IEPD catalog
- Change log
- Readme
- XML catalogs
- Sample instances
- Business rules
- Conformance report
- Documentation

### Exchange Development

- Scenario planning
- Analyze requirements
- Map and model
- Build and validate
- Assemble and document
- Publish and implement
- Comments
  - Make sure to tie in tool support, relevant specs, etc

### Domain Development

- Scenario Planning
- Analyze Requirements
- Map and Model
- Build and Validate
- Submission
- Harmonization

### General Resources

- Glossary of common terms
  - NIEM, IEPD, Facet, SSGT, ...
- Links to helpful XML, JSON resources, etc.
- FAQ
  - Answer most common initial questions / concerns at a high level
  - NIEM is too big
  - Can I extend
  - How to reuse
  - How to search
  - What is meant by conformance
  - Do I have to update my database
  - etc

### Misc

- Conformance
- Justice Clearinghouse IEPD registry (https://it.ojp.gov/niss)

## Training Tracks

* [Landing Page](#landing-page)
* [Domain Modeler](#domain-modeler)
* [IEPD Developer](#iepd-developer)
* [IEPD Implementer](#iepd-implementer)

### Landing Page

- [About NIEM](https://www.niem.gov) for general information
- Why NIEM? for a technical audience
- Sections headers
- Track headers (relevant content identified for particular kinds of users)
  - Domain modelers
  - IEPD developers
  - IEPD implementers

### Domain Modeler

- The Model section
- Relevant tools
- NBAC info
- Domain-specific info

### IEPD Developer

- The Model section
- IEPD section
- IEPD template
- Tool section
  - SSGT / Movement
  - ConTesA
  - IEPD repo

### IEPD Implementer

- Size of NIEM XML documents
- EXI
- Enterprise Integration Patterns
- NIEM Java Objects
- etc.
