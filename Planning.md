**Draft**  

## Goals
The Mortgage API is currently available in a version for which various requirements of the current implementation projects have been considered.
Due to the fact that now productive implementations of the Mortgage API are in use and further features requests are available, a formal development and release process has been established. The goals are:
* Ensure further development as generic as possible (without limiting specifics from individual parties).
* Ensure continuity and stability of major releases that have already been released.
* Ensuring efficient cooperation (synergy leveraging) of involved, interested parties.

## Versioning Planning
Versions will be planned one year ahead. Every end of year, November, a Version Roadmap will be defined as in [the example](https://github.com/swissfintechinnovations/.github/wiki/Release-Roadmap-Example). This planning includes:
- Major versions with release date
- Minor versions with release date
- optional: planning of features of specific releases

All parties are bound to the defined Major release dates. Minor release dates can be omitted or postponed if there are justified reasons. Bugfix release are made ad-hoc whenever they are needed.


## Approach
The following principles apply to the Versioning Planning:
* Major releases every 6 - 12 months (or longer).
* After each major release, ideas, core requirements for new features can be submitted to the SFTI Confluence page. This gathering takes at least 2 months each time.
* Every two months the gathered ideas and core requirements are discussed in a workshop and if appropriate a decision is made on the direction of the new major release.
* The realization of a new major release is controlled via GitHub (pull requests, reviews, releases).
* Interested SFTI members take on the elaboration of concrete changes and enhancements and submit them as pull requests via GitHub.
* Major releases will not only contain new features, but also e.g. changes to the data architecture which are not backward compatible (see [Common API Versioning](https://github.com/swissfintechinnovations/.github/wiki/API-Versioning), [Semantic Versioning 2.0.0](http://semver.org/)).
* Since two major releases can take 1-2 or more years, it will be useful for implementing FIs and TPPs to support both the current major release and the previous major release.

(A) <br/> Requirements Gathering (2m+) | (B) <br/> Scoping / Decision about new Release (workshop) | (C) <br/> Iterative Elaboration of concrete API definitions (4m+) | (D) <br/> Release new Major Version (Info by email)
:--: | :--: | :--: | :--:

## Version Release
When a scheduled release date is reached the following steps are performed to ensure a reviewed and high quality release:

![release-timeline](https://github.com/swissfintechinnovations/ca-payment/assets/116151702/956de282-960f-4a55-aaae-8646c89714f2)

- **3-4 weeks before** planned release: Prefinal version for review to all community members
- **2 weeks before** planned release: There will be at least 1 week time to collect feedback from all members. Deadline: 2 Weeks before release.
- Before release: Input of the feedback received
- **3 days before** release, optional: Create release draft and get 'go' from all members
- On the **day of release**: Release will be published

## Review process within SFTI Mortgage API Alignment Group

* “No brainer” Minor changes (backwards compatible) →  SFTI only

* “unsure” Minor changes (backwards compatible) →  Another FI / TPP (e.g. MP) & SFTI

* Major changes or if SFTI thinks it makes sense  →  Another FI / TPP (e.g. MP) & SFTI. Mandatory: discussion in a mortgage meeting.

## Deprecated Versions
SFTI encourages all parties to implement and deploy new versions of the common Mortgage API. SFTI also recommends which API versions will be deprecated. Normally, this means that the last two major versions should be supported, and in the case of a new major release, the corresponding major version is marked as deprecated.
Deprecated versions should not be supported anymore and one should consider to upgrade to a later version, in best case the [latest version](https://github.com/swissfintechinnovations/ca-mortgage/releases/latest). 

An announcement will be made on github discussion before a version is tagged as deprecated. After that, members will have 2 weeks to submit objections. If any concerns are valid, the deadline will be postponed, otherwise the version will be tagged as deprecated as announced. 