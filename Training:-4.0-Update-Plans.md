# 4.0 Training Update

* [Status](#status)
* [Background](#background)
* [Development overview](#development-overview)
* [Example Property plan](#example-property-plan)
* [Major training sections](#major-training-sections)
* [Training Tracks](#training-tracks)

## Status

- Resources section in progress
- See the [cdmgtri repo](https://cdmgtri.github.io/NIEM.github.io/) for the pages under development
  - [Model section](https://cdmgtri.github.io/NIEM.github.io/model/)
  - [Start of the training section](https://cdmgtri.github.io/NIEM.github.io/training/)
- See the [model section](https://niem.github.io/model/) on the main site.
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
  - Notes
    - Information for a general audience (what is NIEM?) is covered at https://www.niem.gov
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

## Development overview

- Iterative development (sprints)
  - Sections and pages will continue to be refined or refactored as needed
- Per task...
  - Review existing materials for relevant content
  - Outline and review plan
  - Draft section
  - Refactor or remove existing pages as needed
  - Post rendered pages to [cdmgtri repo](https://cdmgtri.github.io/NIEM.github.io/)
    - Reviewers can look preview content without having to clone the repo or run the jekyll build
  - Note dependencies to fill in later
  - Review and iterate as needed
- Deploy approved queued updates to main site periodically

## Example Property plan

- Basic Overview
  - What they are, semantics
  - How properties are different than types
- Basic examples
  - XML
  - XSD
  - JSON
  - JSON Schema
- Additional information with examples
  - elements vs attributes
  - abstracts
  - substitution groups
- Modeling guidelines
  - element has a complex type
  - properties are global
  - table linking...
    - standard representation terms
    - definintion opening phrases
    - typical types
  - etc.
- Blank template snippets
  - XSD
  - JSON Schema
- Archives
  - 3.0 examples

## Major training sections

* [Landing Page](#landing-page)
* [The Model](#the-model)
* [Specs](#specs)
* [Tools](#tools)
* [IEPDs](#iepds)
* [References](#references)

### Landing Page

- [About NIEM](https://www.niem.gov) for general information
- Why NIEM? for a technical audience
- Sections headers
- Track headers (relevant content identified for particular kinds of users)
  - Domain modelers
  - IEPD developers
  - IEPD implementers


### The Model

- Overview page
  - Kinds of models (release, subset, EIEM, exchange)
- Basics
  - Properties
  - Types
  - Facets
  - Namespaces
- NIEM techniques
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

- Capture...
  - an overview of the specs
  - what they are are for
  - who / what they are relevant to
  - where to find them
  - any tool or validation support
- NDR
- IEPD
- Conformance
- Code Lists
- High-Level Version Architecture
- etc

### Tools

- Keep these brief
- Place to describe...
  - what the tools do
  - who / what they are for
  - outputs
  - where to find them
  - any key points for use
- Items
  - SSGT
  - Movement
  - ConTesA
  - IEPD repo
  - NIEM-Releases GitHub repo

### IEPDs

- Gather requirements
- Map, model, etc
- IEPD artifacts
- How to check conformance
- Tool support, process, lifecycle, etc
- Tips and tricks for implementation

### References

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

## Training Tracks

### General Information

- Getting started info
- What's in NIEM
- Model overview
- IEPD overview
- Tools overview
- Specs overview

### Domain Modeling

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
