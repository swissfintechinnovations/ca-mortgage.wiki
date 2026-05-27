Please **do not** modify the name of this page ('Roadmap'). SFTI's GitHub infrastructure automations for API versioning releases rely on the structre of this page and its name. For more details see [SFTI GitHub Actions](https://github.com/swissfintechinnovations/.github/wiki/Github-Actions).

---

## 2026
- v4.2.0 - 27. May 26 : minor technical changes, extended additional properties with a usage type

### Release v4.2.0 -- latest

- Extended additionalProperties with usageType [#196](https://github.com/swissfintechinnovations/ca-mortgage/pull/196) & [#198](https://github.com/swissfintechinnovations/ca-mortgage/pull/198)
- OperationIds added [#195](https://github.com/swissfintechinnovations/ca-mortgage/pull/195)
- Various technical updates and enhancements (redocly)


---

## 2025
![Roadmap](https://github.com/user-attachments/assets/917069a6-a92f-4df6-a792-7d5dd3c71da4)

- v4.1.0 - 05. Jun 25 : minor technical changes, extended liabilityType

### Release v4.1.0

- Extended liabilityType [#190](https://github.com/swissfintechinnovations/ca-mortgage/pull/190)
- Various refactorings
- Updated README


---

## 2024
![Roadmap](https://github.com/swissfintechinnovations/.github/assets/116151702/e1581e60-988b-4e31-8e49-3463001de545)
(Example, to be defined and aligned with SPS, Release Cycle FI)

- v4.0.0 - 18. Nov 24 : major release

### Release v4.0.0

- New Enum in Matrimonial Property Scheme [#135](https://github.com/swissfintechinnovations/ca-mortgage/pull/135)
- Added EWID as PropertyIdentifier [#179](https://github.com/swissfintechinnovations/ca-mortgage/pull/179)
- Linked additional properties to the respective mortgage [#177](https://github.com/swissfintechinnovations/ca-mortgage/pull/177)
- Adopted API spec to naming conventions [#178](https://github.com/swissfintechinnovations/ca-mortgage/pull/178)
- Extra attributes for parking and garages [#181](https://github.com/swissfintechinnovations/ca-mortgage/pull/181)
- Cursor based Pagination [#182](https://github.com/swissfintechinnovations/ca-mortgage/pull/182)


--- 

## 2023
(example picture)
![Roadmap](https://github.com/swissfintechinnovations/.github/assets/116151702/e1581e60-988b-4e31-8e49-3463001de545)

- v3.6.0 - 16. Oct 23 : minor technical changes, changed codeowners
- v3.5.0 - 29. Aug 23 : Add heat production enums of Wuest standard
- v3.4.1 - 25. Aug 23 : infrastructure improvement
- v3.4.0 - 6. Jun 23 : minor release
- v3.3.0 - 6. Jun 23 : minor release
- v3.2.0 - 30. Jan 23 : minor release


### Release v3.6.0

- Assigned [Stream Lead Group](https://github.com/orgs/swissfintechinnovations/teams/stream-lead-mortgage) as code owners
- Support links to images or other resources
- Support for Advertiser information
- Change _propertyObjectId_'s type to String


### Release v3.5.0

- Add new emumerations of Wuest standard


### Release v3.4.1

No API Spec changes. This release introduces only structural and infrastructure improvements.

- move GitHub Action yamllint locally to repo, config stays globally stored at _[.github](https://github.com/swissfintechinnovations/.github/blob/main/.github/.yamllint)_ repo
- initialize release GitHub Action for further releases and define release process


### Release v3.4.0 

- fix yaml lint issues
- redesign readme 
- add license
- fix sematic errors from SwaggerUI


### Release v3.3.0

- add references


### Release v3.2.0

- add descriptions
- replacement including credit increase
- new Enum in Matrimonial Property Scheme


---

## 2022

- v3.1.0 - 20. Dec 22 : minor release
- v3.0.1 - 15. Nov 22 : bugfix release
- v3.0.0 - 4. Nov 22 : major release

### Release v3.1.0

- Amortizations as an own object
- InsuranceSum in UsedAssets
- Style fixes


### Release v3.0.1

- fix version in specification


### Release v3.0.0

- latest major release (stable)


---