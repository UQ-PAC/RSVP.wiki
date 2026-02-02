## Sketch Case Study

I have collected here all the relevant requirements for our solution, based on the proposed case studies.
A single, all-compassing solution may not be possible, but it would be nice to cover most of the requirements.

- Identity management.
    - Identities are defined centrally.
    - Federation: local indentities should be mapped to global identities.
        - What are the consequences if not done properly?
    - Both individuals and devices should be identifiable.
- Role management.
    - Roles are defined centrally.
    - Federation: local roles should be mapped to global identities.
        - What are the consequences if not done properly?
- Policy management.
    - Policies are defined centrally.

- Authorization management.

- Federation: both of centrals and of locals?

### Sketch Definitions

- Central.

- Local.

- Remote.

- Federation.

***

## For Reference

From notes:
- Federated identity management.
    - Local roles should be mapped to global roles.
    - Distributed policy agents.
    - Distributed policy stores?
    - Distributed policy enforcers?
    - Authorisation consistency!
- Both individuals and devices should be identifiable.
    - Identities should be centrally verified.
    - Access decisions should be local to avoid latency.
    - Redundancy could be necessary for consistency.
    - Contradiction by design?
- Explainable Denial of Access (DoA).
    - What is reported to the user should not have the same level of details as what is reported to administrators.
    - Explanations should not expose sensitive information, including on why an access decision was made (access risk assessment).
    - DoA should be both human- and machine-readable.
    - Authorization should depend on identity, role, and contextual information.
    - Systems must be auditable. Access decisions must be explainable and compliant with regulations.
- Some data will not be properly labelled, e.g. for sensitivity, possibly breaking Attribute-Based (ABAC) and Role-Based (RBAC) Access Control.
    - How to deal with unlabelled data and access levels in emergencies?

To consider:
- Collaborative data processing.
- New data input and labelling from all sorts of actors (distinct access levels).
- Data annotation and update from all sorts of actors (distinct access levels).
