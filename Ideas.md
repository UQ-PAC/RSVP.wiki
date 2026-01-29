## Ideas for Policy Design Tools in the RSVP project

### Pre-analysis Assumptions

+ **Closed-world analysis**,  an analysis where the entity set is known and finite.
  This should make analysis more practical and scalable. A drawback of the approach is that the analysis
  result becomes invalid with the introduction of new principals or resources.
+ **Established security boundaries*: for a system under analysis the set of security-related invariants 
  (that should hold during execution regardless of configurations) are known and available.
+ **Available monitoring results**: RSVP does not tackle the question of monitoring "normal" behaviour 
  of a system under analysis. Instead, it is assumed that system (or application events) tagged positive
  or negative are available at input. 
+ **Policy set available**: for a given application or system it is assumed that the initial set of policies.
  This is a soft assumption, however, in teh absence of policies it can be assumed that the system either
  forbids any behaviours or allows everything.


### Development Tools 
+ Development language: Java 21+
+ SMT Solvers: Z3, CVC5
+ SAT Solver: Sat4J
+ Datalog: Souffle
+ Target Policy Language: Cedar

### Ideas for Cloud Security Tooling

#### Policy Set Consistency Checks

Given a set of security policies _P_ we can identify and flag conflicts and redundancies within _P_.
The notion of a _consistent_ policy set is yet to be formally developed, but it can be based on criteria
of redundant functionality, for instance, a policy subsuming other policy can be removed. Notably, policies
covering same functionality (either positive or negative) can be a part of the design (e.g., redundancy by 
design). Since this counts towards intent and cannot be identified automatically, the tool should allow
for annotations (perhaps even formal) to indicate such decisions and exclude that from the analysis.

#### Security Boundaries Compliance

Given a set of security invariants (bounds) _A_ (potentially expressed as a set of policies) 
a tool can identify whether the existing set of policy is compliant with _A_. As above, it is assumed
the set of security bounds exist and denotes organisational guidelines for writing secure applications 
(or similar). One way to accomplish this is use a SMT encoding 
(e.g., [Zelkova](https://ieeexplore.ieee.org/document/8602994)) and then use an off-the-shelf SMT solver
to arrive at a verdict. While widely used at Amazon (based on publications), it is still unclear whether
this approach can scale for the large policy sets or complicated conditions. Further, it may not be 
cross-platform, e.g., whether other cloud providers provide similar functionality it is unclear.

#### Computing/Visualising Policy Dependencies

A security policy set in a cloud environment typically include inter-policy dependencies. For instance, 
a _permit_ policy can be augmented by one _forbid_ one. Furthermore, policies describing orthogonal sets
of permissions, can have resource-based dependencies (detailed example [here](https://www.amazon.science/publications/modeling-the-aws-authorization-engine)).
Altering a security policy, thus, can have unintended consequences. A tool can, for instance list/visalise such dependencies.

#### Qualification Of Policy Requests

Techniques, such as counting SMT solvers can be used to [quantify requests allowed or forbidden by the policy](https://dl.acm.org/doi/10.1145/3510003.3510233).
This information can be very useful when evaluating effects of the policy. Counting the number of allowed requests
on their own might be sufficient, however, because in an open-world settings there will be a very high number 
of equivalent requests that can obscure the overall picture. To aid this situation we can work towards
a more precise approach in a closed-world setting. Rather than just computing the number of requests 
we can consider breaking down requests into the equivalence classes (similar to [this](https://ieeexplore.ieee.org/document/10918556)).
Another approach can consider reasoning about the allowed requests in terms of [relevant predicates](https://www.amazon.science/publications/stratified-abstraction-of-access-control-policies).
In either case such qualification can help with (1) understanding what policy permits (or forbids) and (2)
evaluate consequences of policy modification (e.g., policy diff if you will).

#### Tightening Security Bounds

It is fairly typical for cloud security policies to be overly permissive. One approach to tighten security bounds
is to take into account a set of positive and negative requests, and update policy such that it accepts all positive 
examples and rejects all negative. This work can be extended by synthesising security policy from scratch based on
the examples (if the set of initial policies is missing).
There has been some work in this area relating to:
+ [Reducing permissiveness of policies with minimal changes to their syntactic structures (problem of policy updates is shifted to predicate updates)](https://dl.acm.org/doi/10.1145/3689738) 
+ [Reducing permissiveness of policies based on quantification](https://dl.acm.org/doi/10.1145/3597926.3598078) 

#### Security Posture Analysis

In a typical scenario a cloud system enables security through several (often orthogonal) mechanism.
For examples AWS provides both Cedar and IAM that serve different purposes. One idea is to look at
the security posture of a system as a whole by translating different security specification in a unified
intermediate representation (we can use Cedar for that).
 