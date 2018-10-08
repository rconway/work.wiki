---
permalink: /EOEPCA/AAI
---
# Authentication and Authorization Infrastructure (AAI)

## Commercial Operator Identity Hub
Ref. ESA ITT AO9482.

## AARC Blueprint Architecture

Useful links:
* [AARC Blueprint Architecture](https://aarc-project.eu/architecture/)
* [AARC Guidelines](https://aarc-project.eu/guidelines)

## EduGain

Useful sites:
* [eduGAIN Technical Site](https://technical.edugain.org/)
* [eduGAIN Policy Framework](https://technical.edugain.org/documents)
* [Research and Education FEDerations group (REFEDS)](https://refeds.org/)

Useful links:
* [AARC Federations 101 (training)](https://aarc-project.eu/training/federations-101/)
* [How to benefit from interfederating through eduGAIN](https://www.youtube.com/watch?v=x1YhuFPxMz8)

### How to Join eduGAIN as Service Provider

If you're a service operator (provider of resources to the academic and research community) and are looking for a way to allow higher education users to authenticate to your service via federated access, [you find on this page](https://wiki.geant.org/display/eduGAIN/How+to+Join+eduGAIN+as+Service+Provider) the relevant steps that describe how a service can be integrated with eduGAIN as a SAML Service Provider.

Enabling a service for eduGAIN login is accomplished by joining an existing eduGAIN member federation and registering a Service Provider with this federation. The member federation then, following its own procedures, exposes the Service Provider to the rest of the eduGAIN participating federations and their entities.

The [Shibboleth Service Provider](https://www.shibboleth.net/products/service-provider/) existing implementation can be used as a starting point for the Service Provider. It is implemented and maintained by the Shibboleth Consortium. It’s the most common and popular SAML implementation in eduGAIN and it also includes most features relevant for eduGAIN. Therefore, this is generally the recommended SAML implementation to use. It works very well with Apache and IIS as web server. It requires root access because it requires the mod_shib web server module.

## Basic Federation Concept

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

![Auth Flow Example](EOEPCA/auth-flow-example.png)

See the [Medium Demo](https://www.switch.ch/aai/demo/medium/) and [Expert Demo](https://www.switch.ch/aai/demo/expert/) for more detailed versions of this flow.

The Medium Demo includes a usable example to follow in the browser, by attempting to access this [Shibboleth-protected demo resource](https://aai-demo.switch.ch/secure/).
