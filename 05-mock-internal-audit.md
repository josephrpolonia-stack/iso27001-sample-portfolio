# Mock internal audit report

**Self-directed sample project for a fictional company.** All evidence, sample sizes and findings below are simulated. The scenario takes place 90 days after approval of the risk treatment plan.

## Conclusion

The audit found three minor nonconformities, no major nonconformities and one opportunity for improvement. Core controls are working, but account removal, handling of the children’s sign-in sheet and supplier reviews need correction.

## Audit details

| Item | Detail |
| --- | --- |
| Objective | Confirm that selected controls are in place and working as planned (clause 9.2) |
| Scope | Head office and Gym 1 |
| Criteria | ISO/IEC 27001:2022, the Statement of Applicability and the two company policies |
| Methods | Interviews, observation and record sampling |
| Not covered | Leadership, resources and management review (clauses 5, 7 and 9.3) |
| Limitation | The sample ISMS and this audit have the same author. A real internal audit requires an auditor who is objective and impartial |

## Controls tested

| Control | Test | Simulated evidence | Result |
| --- | --- | --- | --- |
| 5.18 Access rights | Compare 10 recent leavers with active accounts | Two accounts still active | Nonconformity |
| 7.7 Clear desk and clear screen | Observe the front desk during three children’s classes | Sheet left unattended once | Nonconformity |
| 5.22 Supplier service monitoring | Review the records of five suppliers | No review on file for the payroll provider | Nonconformity |
| 5.30 ICT readiness | Review the check-in outage test | One test completed, outside peak hours | Improvement |
| 8.5 Secure authentication | Check 12 user accounts | All 12 use multi-factor authentication | Conforms |
| 8.24 Use of cryptography | Check five office laptops | All five are encrypted | Conforms |
| 5.34 Privacy | Match 10 posted photos of children to consent records | All 10 have consent | Conforms |

## Findings

### NC-01: Accounts of former staff remained active (minor)

- **Requirement:** Control 5.18, and access control policy requirement 7.
- **Evidence:** Two of 10 former employees still had active gym software accounts, 12 and 20 days after leaving.
- **Risk:** R04, unauthorized viewing of member records.

**Reason for minor:** The process exists and worked for eight of 10 leavers.

### NC-02: Children’s sign-in sheet left unattended (minor)

- **Requirement:** Control 7.7, and the treatment plan for R01.
- **Evidence:** In one of three classes observed, the sheet was on the front desk with no staff present.
- **Risk:** R01, exposure of children’s and parents’ details.

**Reason for minor:** The rule exists and was followed in two of three classes.

### NC-03: No security review of the payroll provider (minor)

- **Requirement:** Control 5.22.
- **Evidence:** Four of five suppliers had a completed review. The payroll provider had none.
- **Risk:** Supplier weaknesses affecting staff and payroll records (A05). This risk is not in the register and should be added.

**Reason for minor:** The process exists and was completed for four of five suppliers.

### OFI-01: Test the paper check-in process at a busy time

The only test took place on a quiet morning. An evening test would show whether the process works under normal pressure.

## Corrective action plan (clause 10.2)

| Finding | Immediate correction | Root cause | Corrective action | Owner | Due |
| --- | --- | --- | --- | --- | --- |
| NC-01 | Disable both accounts and check their activity | Managers were not told to report departures | Add account removal to the leaver checklist, signed by the manager | Operations manager | 14 days |
| NC-02 | Return the sheet to the coach | No one was assigned to cover the sheet when the coach stepped away | Name a backup person for each class and check weekly for one month | Head coach | 7 days |
| NC-03 | Complete the payroll provider review | No supplier review schedule | Create an annual schedule covering all suppliers, and add the risk to the register | Office manager | 30 days |

Each action is closed only after a follow-up check confirms that it worked.

[Back to overview](README.md)
