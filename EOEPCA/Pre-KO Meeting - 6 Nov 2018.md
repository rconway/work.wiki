# Pre Kick-off Meeting

Richard's notes from meeting...

Date: 6 Nov 2018  
Location: ESRIN  
Attendees:

* Richard Conway
* Simon Farman
* Helena Aragon
* Phil Kershaw
* Cristiano Lopes

Slides: TBD link

ESA has existing people to get involved technically after the KO, e.g. with experience from TEPs, OGC-testbeds etc.

## Aspirations

Encourage projects, such as DIAS, to evolve towards the Common Architecture.

Network of EO Resources will effectively mandate the use of the Common Architecture. This should motivate participants to conform to the EOEPCA architecture and interfaces.

## OGC

### Pilots

In addition to testbeds, (or instead of), could do pilots with a similar duration to testbeds. Pilots are used to consolidate testbed outcomes and could be used as a proving ground for the architecture. For example, pilots to:

* Implement Web UIs in front of the EOEPCA services (exposed through web apis)
* Implement client libraries for R, python, javascript (these are useful from Python Notebook)

Typical pilot outcomes include profiles (for OGC services) and best practises (e.g. publsihed as whiyte paper).

### Testbed thread for 2019 (Testbed-15) ~ **Catalogue for Processing Applications/Tools**

OGC should be able to work-up the description, based upon a basic description from our side (e.g. like the one-pager that was already circulated).

Technical suggestion is to use the Open Search API, perhaps acting as a front to an Elastic Search Index. As an aside, it was also suggested that the Kubernetes Service API is nice and it could inspire some relevant ideas for EOEPCA processing interfaces.

**Need to use BPP/EMITS for the ESA thread.** See ITT packs for previous ESA testbed procurements as a starting point.

## ESA BPP

Typical procurement schedule as follows:

* Intended ITT (short announcement) must be posted on EMITS 2 weeks before the ITT is published
* T0 - 2w = Post Intended ITT announcement
* T0 - day-or-so = Pre-TEB ~ to agree the ITT documents are in good shape to be published
* T0 = Publish ITT
* T0 + 6w = ITT due date (subject to extensions, but for OGC the timeline is fixed so not really possible)
* Evaluation steps:
  * Period of review, e.g. one week
  * Tender Evaluation Board (TEB)
  * Report
  * Approval of report
  * Preferred bidder - enter negotiations

Typical ITT pack would include:

* Letter of Invitation
* Statement of Work
* Technical Description
* Draft Contract

## Reference Implementation

What's important is the **Core Architecture**, i.e. the core APIs.

For example, **the web interface (UI) is not so important** - it's only an example and would not be expected to be used by production systems, who would create their own custom UI to their own styling. **Suggested to use OGC Pilots to allow third-parties to develop UI against the EOEPCA public interfaces.**

Our (EOEPCA) users are the **developers** of new Exploitation Systems.

Layered Architecture?...

* Data Layer = Open Search + Object Store
* IaaS Layer = OpenStack (not sure if this is relevant for EOEPCA)
* See ESA's blueprint for this Layered Architecture (ref. TBD)

### Release Plan

Typical approach: Alpha -> Beta -> Release-Candidate -> Release

General idea is to release the **Minimum Viable Product**, to obtain **feedback** from users, and then **iterate and grow** from here.

## Related Projects

_Some of these are probably already listed in the SoW, but they were specifically mentioned during meeting._

* EO Big Data Shift - EU (Horizon 2020) ~ API-based
* BETTER ~ pipelines to deliver analysis-ready data
* EOPEN ~ part of ESA GSTP (General Support Technology Programme)
* Open Science Cloud (EOSC) ~ generally interesting, including integration from an Identity Management point-of-view
* PV-MEP (Proba-V Mission Exploitation Platform) ~ interesting input
* NextGEOSS - might be interesting

**Main Input is the Use Cases [EP-UC]**, from which the needed functions of the EOEPCA should be derived.  
*Need to make sure these are correct/current.*

## Approach to Documentation

In particular for technical docuemntation, the possibility to use markdown or asciidoc format, hosted on Github, which can be transformed to e.g. PDF.

Ideally want an approach in which comments on the documentation can be made online, e.g. like Atlassian Confluence supports. Not sure if Github wiki has this facility. Alternatively comments could be made through issues.

Approach needs further investigation.

[Pangeo](https://pangeo.io/) - Phil K suggested that this has an interesting approach to documentation, using [Sphinx](http://www.sphinx-doc.org/en/master/).

## Typical End-User Tools

### Python Notebook

Can be hosted in the Exploitation Platform (Saas)

### ESA Snap

* Typically relies on local `file:` URIs
* Can be enhanced (by ESA?) to integrate with APIs
* Possibility to run the 'snap engine' in the Exploitation Platform as a service (to run closer to the data)

### Processing Pipelines

Terminology: 'pipeline' rather than 'workflow', as there is no need for branching etc. ~ hence pipeline as a [DAG](zzz)

### Data Access

Possible good approach: Object Storage with GeoTIFFs.  
Object Sorage is better for small objects. Poor performance for large objects. What is small/large in this context?

[GDAL](https://www.gdal.org/) (Geospatial Data Abstraction Library) might be of interest.
