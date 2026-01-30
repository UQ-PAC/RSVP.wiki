## Ideas for Policy Design Tools in the RSVP project

### Pre-analysis Assumptions

+ **Closed-world analysis**,  an analysis where the entity set is known and finite.
  This should make analysis more practical and scalable. A drawback of the approach is that the analysis
  result becomes invalid with the introduction of new principals or resources.
+ **Established security boundaries**: for a system under analysis the set of security-related invariants 
  (that should hold during execution regardless of configurations) are known and available.
+ **Available monitoring results**: RSVP does not tackle the question of monitoring. 
  Instead, it is assumed that system events (tagged positive or negative) are available as input. 
+ **Policy set available**: it is assumed that the initial set of policies is available for analysis.
  This is a soft assumption, however, in the absence of policies it can be assumed that the system either
  forbids any behaviours or allows everything. Policies can be synthesised from observed behaviours.


### Development Tools 
+ Development language: Java 21+
+ SMT Solvers: Z3, CVC5
+ SAT Solver: Sat4J
+ Datalog: Souffle
+ Target Policy Language: Cedar

### Ideas for Cloud Security Tooling

#### 1. Policy Set Consistency Checks

Given a set of security policies _P_ we can identify and flag conflicts and redundancies within _P_.
For instance, a policy subsuming other policy can be removed. Notably, policy redundancy can be intentional.
Since such intent cannot be identified automatically, the tool should allow
for annotations (perhaps even formal) to indicate such decisions and exclude exceptions from future analysis.

Further to this point, we can establish general "well-formedness" criteria for a set of policies 
(especially for ABAC model). For instance, one of such criteria can be that all resources should 
be covered by policies. Yet another question is policy consistency in that, two logically equivalent
queries should produce equivalent result. E.g., if a request is allowed, then the negation of the request
should be denied (or something along these lines). I have not come across a convincing example of
this kind of inconsistency (and I do not know whether that could apply to Cedar policies), but 
I have come across this point in the literature, where such inconsistencies may arise due to 
inheritance relationships between attributes. May need to have a closer look at 
[this](https://ieeexplore.ieee.org/document/9824517) paper.

#### 2. Security Boundaries Compliance

Given a set of security invariants (bounds) _A_ 
a tool can identify whether the existing policy set _P_ is compliant with _A_. It is assumed
the set of security bounds exist and denotes organisational guidelines for writing secure applications. 
One way to accomplish such compliance checks is via SMT encoding 
(e.g., [Zelkova](https://ieeexplore.ieee.org/document/8602994)) and an off-the-shelf SMT solver.
While widely used at Amazon (based on publications), it is still unclear whether
this approach can scale for the large policy sets or complicated conditions. Further, it may not be 
cross-platform, e.g., whether other cloud providers have similar functionality it is unclear.
Another approach to this problem is reachability-style analysis, where the system is represented 
as an annotated graph or as a collection of relations that can be queried. The latter approach
is especially useful when reasoning about networking properties (e.g., is database reachable, 
can an attacker connect to a private subnet) but it can be extended to reason about more complex 
properties that go beyond reachability queries. Some of these ideas has been explored 
[here](https://www.amazon.science/publications/reachability-analysis-for-aws-based-networks) and 
[here](https://dl.acm.org/doi/10.1145/3589334.3645436).

#### 3. Computing & Visualising Policy Dependencies

A security policy set in a cloud environment typically includes inter-policy dependencies. For instance, permissiveness of an allow
_permit_ policy can be reduce using a _forbid_ policy. Furthermore, policies describing orthogonal sets
of permissions, can have resource-based dependencies (detailed example [here](https://www.amazon.science/publications/modeling-the-aws-authorization-engine)).
Altering a security policy, thus, can have unintended consequences. A tool can, for instance list/visalise such dependencies.

#### 4. Qualification Of Policy Requests

Counting SMT solvers can be used to [quantify requests allowed or forbidden by a policy](https://dl.acm.org/doi/10.1145/3510003.3510233).
Request count is useful in measuring effects of the policy, but it might be misleading because in an open-world settings there will be many 
equivalent requests that can obscure the overall picture. 
Rather than computing the number of requests we can consider breaking down requests into the equivalence classes (similar to [this](https://ieeexplore.ieee.org/document/10918556))
or consider reasoning about the allowed requests in terms of [relevant predicates](https://www.amazon.science/publications/stratified-abstraction-of-access-control-policies).
In either case such qualification can help with (1) understanding policy effects and (2)
evaluating consequences of policy modification.

#### 5. Tightening Security Bounds

It is fairly typical for cloud security policies to be overly permissive. One approach to tighten security bounds
is to take into account a set of positive and negative requests, and update policy such that it accepts all positive 
examples and rejects all negative. This work can be extended by synthesising security policy from scratch based on
the examples (if the set of initial policies is missing).
There has been some work in this area relating to:
+ [Reducing permissiveness of policies with minimal changes to their syntactic structures (problem of policy updates is shifted to predicate updates)](https://dl.acm.org/doi/10.1145/3689738) 
+ [Reducing permissiveness of policies based on quantification](https://dl.acm.org/doi/10.1145/3597926.3598078) 

#### 6. Security Posture Analysis

In a typical scenario a cloud system enables security through several (often orthogonal) mechanisms.
For example, AWS provides both Cedar and IAM that serve different purposes. One idea is to look at
the security posture of a system as a whole by translating different security specification in a unified
intermediate representation (we can use Cedar for that).
 
#### 7. Policy Query Language

While this functionality may be replicated by Cloud providers (in one form or another), 
from the point of view of policy understanding, it might be useful to issue specific queries 
to understand principal permissions in a given context. E.g., who has access to a particular file, 
what actions can be performed on a particular resource and so forth. On a similar note, we can 
reason about the level of protection of similar components, e.g., which policies restrict access
to a given resource, are all resources protected etc.