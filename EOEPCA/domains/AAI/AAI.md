# Authentication and Authorization Infrastructure (AAI)

## Commercial Operator Identity Hub
Ref. ESA ITT AO9482.

## AARC Blueprint Architecture

Useful links:
* [AARC Blueprint Architecture](https://aarc-project.eu/architecture/)
* [AARC Guidelines](https://aarc-project.eu/guidelines)

Iterations of the AARC Blueprint Architecture:
* [AARC-BPA-2016](https://aarc-project.eu/architecture/aarc-bpa-2016/)
* [AARC-BPA-2017](https://aarc-project.eu/architecture/)

The AARC website also provides [some useful training resources for basic learning](https://aarc-project.eu/training/):
* [Turning web-based services into Service Providers of Identity Federations](https://aarc-project.eu/training/turning-web-based-services-into-service-providers-of-identity-federations/)
* [Integrating your service with OpenID Connect](https://aarc-project.eu/training/integrating-your-service-with-openid-connect/)

**Advanced requirements** (from use cases):
* Community-based authorisation
* Support for credential delegation
* Support for attribute aggregation from multiple sources

**Token Translation Services** translate identity tokens between different technologies. Token translation can be implemented as a central service or offered at an SPs site.

**SP-IdP-Proxy (proxy)** is an emerging pattern within research and e-infrastructures. It is predominantly found in SAML installations. Towards the Identity Federations this proxy looks like any other SP, while towards the internal SPs it acts as an IdP. **_The TVUK Proposal includes this model (I think)._**<br>
Internal services need to trust only a single Identity Provider, the IdP subcomponent of the SP-IdP Proxy.<br>
The SP-IdP-Proxy can provide **attribute aggregation**, so that services will not have to implement complex technical solutions for supporting multiple Attribute Authorities.<br>
Thus, connected SPs receive consistent/harmonised user identifiers and accompanying attribute sets that can be interpreted in a uniform way for authorisation purposes

**Attribute Authority** - Provides additional project-related attributes (e.g. group membership, responsibilites) that are not provided by the user's home identity provider. Thus, the applications can fetch the identity from the user’s home organization database (IdP) and get the project related information from the common _Attribute Authority_.

## EduGain

Useful sites:
* [eduGAIN Technical Site](https://technical.edugain.org/)
* [eduGAIN Policy Framework](https://technical.edugain.org/documents)
* [Research and Education FEDerations group (REFEDS)](https://refeds.org/)

Useful links:
* [AARC Federations 101 (training)](https://aarc-project.eu/training/federations-101/)
* [How to benefit from interfederating through eduGAIN](https://www.youtube.com/watch?v=x1YhuFPxMz8)

### How to Join eduGAIN as Service Provider
As a simple intro this description of [how to offer a service in eduGAIN](https://wiki.geant.org/display/eduGAIN/How+to+offer+a+service+in+eduGAIN) is a good start.<br>
If you're a service operator (provider of resources to the academic and research community) and are looking for a way to allow higher education users to authenticate to your service via federated access, [you find on this page](https://wiki.geant.org/display/eduGAIN/How+to+Join+eduGAIN+as+Service+Provider) the relevant steps that describe how a service can be integrated with eduGAIN as a SAML Service Provider.

Enabling a service for eduGAIN login is accomplished by joining an existing eduGAIN member federation and registering a Service Provider with this federation. The member federation then, following its own procedures, exposes the Service Provider to the rest of the eduGAIN participating federations and their entities.

The [Shibboleth Service Provider](https://www.shibboleth.net/products/service-provider/) existing implementation can be used as a starting point for the Service Provider. It is implemented and maintained by the Shibboleth Consortium. It’s the most common and popular SAML implementation in eduGAIN and it also includes most features relevant for eduGAIN. Therefore, this is generally the recommended SAML implementation to use. It works very well with Apache and IIS as web server. It requires root access because it requires the mod_shib web server module.

## Basic Federation Concept
_This mostly came from the edutGAIN documentation._

An (identity) federation is a group of organisations that agree on a set of common standards, policies and practices to issue and accept identity assertions. Identity assertions are issued by an Identity Provider (IdP) that authenticates a user (e.g. by password). The Identity assertions then are consumed by Service Provider (SP), which uses the attributes of that assertion to perform access control and to provide the user attributes to the web applications it protects.

* **Institution Identity Provider**<br>
Gives access to all services available locally within the instituion.

* **Identity Federation**<br>
Builds trust between the identity-providing institutions and service providers. By participating in a federation, an institution expands the range of services it offers to its users.<br>
**Users** need only the one trusted identity from their institution to access participating services.<br>
**Particpating services** get a larger audience of users, plus the benefit that the Identity Providers are handling the users accounts.

* **Inter-Federation**<br>
Inter-link Identity Federations, e.g. national federation inter-link for global reach, (ref. EduGain).<br>
Services access an international audience - users that are trusted by their identity-providing institutions.<br>
Service Providers need sign-up with only the inter-federation, rather than all participants seperately.

**Attribute Authority** _(as an end-point service distict from Identity provision)_ is not really mentioned in the above - but it is defined in AARC. Often community services act as Attribute Authorities - providing a user's role within community collaborations/projects.

## A Typical Auth Flow (high-level)
Taken from this [Simple Demo](https://www.switch.ch/aai/demo/simple/).

Involving:
* User
* Resource (e.g. www.resource.ex)
* Discovery Service (e.g. www.wayf.ex)
* User's Home Organisation (e.g. www.uni-b.ex)

Steps:
1. User connects to Resource and is redirected to Discovery Service
1. Discovery Service (aka 'Where Are You From Service') allows user to select his Home Organisation from the list, and redirects back to the Resource
1. Resource sends an authentication request to the Home Organisation via user's browser
1. User completes login details, and is redirected back to the Resource
1. Resource decides whether to grant access to the authenticated user - based on the information provided by the Home Organisation in the auth flow

![Auth Flow Example](auth-flow-example.png)

See the [Medium Demo](https://www.switch.ch/aai/demo/medium/) and [Expert Demo](https://www.switch.ch/aai/demo/expert/) for more detailed versions of this flow.

The Medium Demo includes a usable example to follow in the browser, by attempting to access this [Shibboleth-protected demo resource](https://aai-demo.switch.ch/secure/).

## XACML (eXtensible Access Control Markup Language)

The standard defines a declarative fine-grained, attribute-based access control policy language, an architecture, and a processing model describing how to evaluate access requests according to the rules defined in policies - [ref. Wikipedia](https://en.wikipedia.org/wiki/XACML).

Basic terminology:
* PAP - Policy Administration Point - manages access authorization policies
* PDP - Policy Decision Point - evaluates access requests against authorization policies before issuing access decisions
* PEP - Policy Enforcement Point -  intercepts user's access request to a resource, makes a decision request to the PDP to obtain the access decision (i.e. access to the resource is approved or rejected), and acts on the received decision
* PIP - Policy Information Point - system entity that acts as a source of attribute values (i.e. a resource, subject, environment)
* PRP - Policy Retrieval Point - point where the XACML access authorization policies are stored, typically a database or the filesystem

One or more attributes are attached to:
* Subject - A subject element is the entity requesting access
* Resource - The resource element is a data, service or system component
* Action - An action element defines the type of access requested on the resource, e.g. read, delete, view, approve
* Environment - Attributes that deal with time, location or dynamic aspects of the access control scenario

See also:
* ALFA - Abbreviated Language for Authorization -  is a pseudocode language used in the formulation of access-control policies - [ref. Wikipedia](https://en.wikipedia.org/wiki/ALFA_(XACML)).
* IAM - Identity and Access Management - [ref. Wikipedia](https://en.wikipedia.org/wiki/Identity_management).

## Open Identity Exchange

Challenges - [Ref. Wikipedia](https://en.wikipedia.org/wiki/Open_Identity_Exchange):
* Relying Parties must be able to trust that the Identity Provider is providing accurate data
* Identity Providers must be able to trust that the Relying Party is legitimate (i.e. not a hacker, phisher, etc.)
* Direct relying parties to identity provider trust agreements are a common solution, but are impossible to manage at Internet scale

## Relevant RFCs

* [RFC 2904 - AAA Authorization Framework](https://tools.ietf.org/html/rfc2904)

## Possible Technology Stack

* OpenID Connect - providing authentication
* OAuth - secure delegated access - ownership consent and access delegation
* XACML - authorization policy standard - used to define the authorization policies

## To Be Explored

* API Gateway - (e.g. WSO2) handling of identity and authorisation
* Testbed-14 - specifically related to federated identity
* SAML
  * SAML Spec - http://saml.xml.org/saml-specifications
  * SAML Glossary - http://docs.oasis-open.org/security/saml/v2.0/saml-glossary-2.0-os.pdf
* OpenID Connect - https://openid.net/connect/
* OAuth 2.0 - https://tools.ietf.org/html/rfc6749
* Shibboleth (builds on SAML 2.0)
