# Samplefield MMA: ISMS scope and asset inventory

**Self-directed sample project.** Samplefield MMA is a fictional company. This document applies ISO/IEC 27001:2022 and does not describe a real organization or audit.

## Organization profile

Samplefield MMA operates four gyms and a head office in one US state, with 1,800 members (400 under 18) and 60 staff and coaches.

Services include memberships, group classes, children’s classes and private lessons. Core systems are supplier-hosted cloud services, and an external IT contractor maintains devices and networks.

### Internal and external issues (clause 4.1)

- **Internal:** no dedicated security staff, high front desk turnover, and work use of coaches’ personal phones.
- **External:** reliance on a small number of cloud suppliers, and exposure to phishing and card fraud.
- **Climate:** severe weather could close a gym or interrupt power and internet. Climate change was assessed as relevant, as required by [Amendment 1:2024](https://www.iso.org/standard/88435.html).

### Interested parties and requirements (clause 4.2)

| Interested party | Requirement |
| --- | --- |
| Adult members | Confidentiality of payment, contact and injury information |
| Parents of child members | Access to children’s records and photos limited to authorized staff |
| Staff and coaches | Confidentiality of personnel records and clear rules for device use |
| Card payment provider | Compliance with contractual card security requirements |
| Insurer | Complete, reliable waivers and incident reports |
| State regulators | Compliance with privacy and breach notification laws (applicable laws to be confirmed) |
| Company owners | Continuity of operations and protection of reputation |

## ISMS scope (clause 4.3)

**Scope statement:** The information security management system covers the collection, use, storage and disposal of member, child member and staff information for memberships, classes and private lessons at Samplefield MMA’s head office and Gym 1, including the people, devices and supplier-run systems that support them. Gyms 2 to 4 will be added in later phases.

### Scope boundaries

| Item | In scope | Justification |
| --- | --- | --- |
| Head office and Gym 1 | Yes | Pilot location and the office that manages shared systems |
| Shared systems, including all member records in them | Yes | Head office manages one system for all four gyms, so its records cannot be separated by location |
| Enrollment, waivers, billing and class booking | Yes | Core processes handling sensitive member information |
| Children’s program records and photos | Yes | Highest potential harm from disclosure |
| Coaches’ personal phones used for work | Yes | Used to contact parents and view class lists |
| Staff, devices and networks at Gyms 2 to 4 | Not yet | Added in later phases. Until then, their access to shared systems is managed as an interface |
| Amateur fight nights | No | Run by a separate promoter on its own systems, with no member records shared |
| Coaches’ outside businesses | No | Outside company control, and use of company member data is prohibited |

### Interfaces and dependencies

Supplier operations are outside the boundary. Supplier selection, access control and security oversight are inside it.

| Supplier | Service | Retained responsibility |
| --- | --- | --- |
| Gym management software | Member records, bookings and waivers | User access, permissions and contract terms |
| Card payment provider | Card processing and storage | Front desk terminals and refund permissions |
| Cloud email and file storage | Email and shared folders | Accounts, sharing settings and multi-factor authentication |
| Payroll provider | Staff payments | Access to view or change pay details |
| IT contractor | Device and network maintenance | Administrator access and approval of work |

## Asset inventory

The inventory identifies 16 assets, 12 of them rated 3 (high). It supports Annex A control 5.9, inventory of information and other associated assets.

### Rating method

Each asset is rated 1 (low), 2 (medium) or 3 (high) for the impact of a loss of confidentiality (C), integrity (I) and availability (A). The overall rating is the highest of the three.

### Asset register

| ID | Asset | Type | Owner | Location | C | I | A | Overall | Rationale |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| A01 | Child member records | Information | Children’s program manager | Gym software | 3 | 3 | 2 | 3 | Includes guardian and pickup authorization details |
| A02 | Injury and medical notes | Information | Head coach | Gym software | 3 | 3 | 2 | 3 | Sensitive, and errors could lead to injury |
| A03 | Adult member records | Information | Operations manager | Gym software | 3 | 2 | 2 | 3 | Personal details of 1,400 adult members |
| A04 | Signed waivers | Information | Operations manager | Gym software | 2 | 3 | 2 | 3 | Must be complete and unaltered to support insurance claims |
| A05 | Staff and payroll records | Information | Office manager | Payroll system | 3 | 3 | 3 | 3 | Bank and tax details |
| A06 | Photos and videos of members | Information | Marketing lead | Shared folders | 3 | 1 | 1 | 3 | Many images show children |
| A07 | Class schedule | Information | Operations manager | Gym software and website | 1 | 2 | 1 | 2 | Public, but errors disrupt classes |
| A08 | Gym management software | Cloud service | Operations manager | Supplier’s cloud | 3 | 3 | 3 | 3 | Holds most member information and runs check-in |
| A09 | Card payment system | Cloud service | Office manager | Supplier’s cloud and Gym 1 front desk | 3 | 3 | 2 | 3 | Fraud exposure and dependency for monthly revenue |
| A10 | Email and shared folders | Cloud service | Office manager | Supplier’s cloud | 3 | 2 | 2 | 3 | One compromised account could expose many files |
| A11 | Front desk computers | Device | Gym 1 manager | Gym 1 | 2 | 2 | 2 | 2 | Shared by several staff in a public area |
| A12 | Office laptops | Device | Office manager | Head office and homes | 3 | 2 | 2 | 3 | Portable, and used for payroll |
| A13 | Coaches’ personal phones | Device | Head coach | With Gym 1 coaches | 2 | 1 | 1 | 2 | Class lists and messages with parents |
| A14 | Gym Wi-Fi and routers | Network | Operations manager | Gym 1 and head office | 2 | 2 | 2 | 2 | Guest and staff traffic must be separated |
| A15 | Admin logins and passwords | Information | Operations manager | Password manager | 3 | 3 | 3 | 3 | Grants access to all other systems |
| A16 | Children’s class sign-in sheet (paper) | Information | Head coach | Gym 1 front desk | 3 | 3 | 3 | 3 | Lists children, parent contacts and authorized pickups |

Asset owners approve access and keep entries current. The register is reviewed annually and after any change to systems, suppliers or locations.

## Decision log

All three scope and rating decisions are final.

| Decision | Working position | Supporting argument | Opposing argument | Final decision and rationale |
| --- | --- | --- | --- | --- |
| Initial scope: all four gyms, or one gym and head office | One gym and head office | A pilot is faster, less costly and builds a repeatable method | Three gyms that use the shared systems are not yet fully covered | Final: one gym first. The method is established at Gym 1, then applied to the other three |
| Coaches’ personal phones | In scope when used for work | Phones hold parent messages and class lists | The company must govern devices it does not own | Final: in scope for work use. Client information on personal phones must be governed and kept in documented, company-approved systems |
| Availability rating for injury and medical notes | 2 (medium) | Coaches can ask members before training | A child or concussed member may not answer reliably | Final: 2 (medium). Coaches do not rely on a child’s own account of an injury and confirm with a parent instead |

### Agreed safety rule: injury information

This rule applies when injury notes are unavailable or a member’s condition is in doubt. It is the treatment for risk R03 in the risk treatment plan.

- A child does not spar unless a parent confirms they are fit to do so.
- An adult does not spar if there is any doubt about an injury.
- A doctor’s restriction stands until a doctor clears it. A parent, member or coach cannot override it.

[Back to overview](README.md)
