The Mortgage API is currently available in version 2, in which various requirements of the current implementation projects have been considered.

Due to the fact that now productive implementations of the Mortgage API are in use and further features requests are available, a formal development and release process shall be established. The goals are:
* Ensure further development as generic as possible (without limiting specifics from individual parties).
* Ensure continuity and stability of major releases that have already been released.
* Ensuring efficient cooperation (synergy leveraging) of involved, interested parties.

## Approach
The following principles apply to the approach:
* Major releases every 6 - 12 months (or longer).
* After each major release, ideas, core requirements for new features can be submitted to the SFTI Confluence page. This gathering takes at least 2 months each time.
* Every two months the gathered ideas and core requirements are discussed in a workshop and if appropriate a decision is made on the direction of the new major release.
* The realisation of a new major release is controlled via GitHub (pull requests, reviews, releases).
* Interested SFTI members take on the elaboration of concrete changes and enhancements and submit them as pull requests via GitHub.
* Major releases will not only contain new features, but also e.g. changes to the data architecture which are not backward compatible (see [Common API Versioning](https://github.com/swissfintechinnovations/.github/wiki/API-Versioning), [Semantic Versioning 2.0.0](http://semver.org/)).
* Since two major releases can take 1-2 or more years, it will be useful for implementing FIs and TPPs to support both the current major release and the previous major release.

(A) <br/> Requirements Gathering (2m+) | (B) <br/> Scoping / Decision about new Release (workshop) | (C) <br/> Iterative Elaboration of concrete API definitions (4m+) | (D) <br/> Release new Major Version (Info by email)
:--: | :--: | :--: | :--:

## Review process within SFTI Mortgage API Alignment Group
* “No brainer” Minor changes (backwards compatible) →  SFTI only

* “unsure” Minor changes (backwards compatible) →  Another FI / TPP (e.g. MP) & SFTI

* Major changes or if SFTI thinks it makes sense  →  Another FI / TPP (e.g. MP) & SFTI. Mandatory: discussion in a mortgage meeting.

## Roadmap
https://github.com/swissfintechinnovations/ca-mortgage/wiki/Roadmap


