## Policy Analysis (excluding ML-based techniques)

#### [Semantic-based Automated Reasoning for AWS Access Policies Using SMT](https://ieeexplore.ieee.org/document/8602994)*, FMCAD 2018

**Authors**: John Backes, Pauline Bolignano, Byron Cook, Catherine Dodge, Andrew Gacek and Kasper Luckow

_The paper describes Zelkova, an internal AWS tool that converts AWS IAM policies into
SMT and then uses a solver to validate input policies. Typically, this involves comparing
an actual SMT formula obtained from a policy in question with a reference formula generated
from some other policy that describes security boundaries._

_Encoding of the policies is fairly involved, and uses a combination of string, regular expression,
bit vector, and integer comparison theories. Because of the language design, however, it does not
need to encode relations. One of the biggest questions, however, is how to obtain security
boundaries._

***

#### [Quantifying Permissiveness of Access Control Policies](https://dl.acm.org/doi/10.1145/3510003.3510233)*, ICSE 2202

**Authors**: William Eiers, Ganesh Sankaran, Albert Li, Emily O'Mahony, Benjamin Prince, Tevfik Bultan

_This approach proposes quantitative analysis of AWS IAM/Azure policies allowing to count the 
number of requests a given policy permits. A policy is converted to an SMT encoding (resembling 
boolean formulae), that allows comparing policies (e.g., via implication). Further, a model 
counting SMT solver (ABC) is used to enumerate the number of requests a policy permits. 
This also allows to quantify the relative permissiveness between policies, 
e.g., if |P<sub>1</sub>| and |P<sub>2</sub>|, specifies the number of requests that 
policies P<sub>1</sub> and P<sub>2</sub> allow, then |P<sub>1</sub> ∧ ¬P<sub>2</sub>| is 
the number of requests allowed by P<sub>1</sub> but not P<sub>2</sub>._

_The implementation of this approach is available via the [Quacky](https://github.com/vlab-cs-ucsb/quacky) tool._

_[Talk Recording](https://drive.google.com/file/d/1BMeZLGwpLAZecY0LijpwV38OskGI7rwS/view)_

_[Tool Paper](https://dl.acm.org/doi/10.1145/3551349.3559530)_

***

#### [Automatically Reducing Privilege for Access Control Policies](https://dl.acm.org/doi/10.1145/3689738)*, OOPSLA 2024

**Authors**: Loris D'Antoni, Shuo Ding, Amit Goel, Mathangi Ramesh, Neha Rungta, Chungha Sung

_This paper focuses on refinement of AWS IAM security policies based on observed (and assumed valid) 
behaviours. That is, given a (potentially overly permissive) IAM policy P and a set of valid traces, 
this approach synthesises policy Q that better abides to the principle of least privilege, while 
still fitting all observed behaviours._

_In addition to policy synthesis this approach aims to preserve readability of the modified policies 
in that they should be syntactically similar to the input policy. To accommodate readability, this 
technique does not add new statements, and instead, phrases the problem as finding the least permissive 
predicates. While the problem of finding the least permissive predicate is phrased as a lattice problem, 
with partial order used to arrive at the desired predicate. The paper therefore mostly focuses on providing 
lattices for all supported predicates (fairly formally). Talk recording (below) gives a good overview of the 
approach while omitting many formal details._

_The tool is not openly available._

_[Video](https://www.youtube.com/watch?v=yAQsJAI3NNk)_

***

#### [Stratified abstraction of access control policies](https://www.amazon.science/publications/stratified-abstraction-of-access-control-policies)*, CAV 2020

**Authors**: John Backes et al. (Amazon)

_This paper presents an approach that allows to summarise a set of AWS IAM policies as concise predicates
that provide an insight as to what a given policy allows and under what conditions. In a way, this paper
provides a way to formally qualify a set of requests a policy can accept. In other words, these summaries
or findings describe the crux of the policy behaviour._

_The key idea behind this approach is that rather than enumerating all possible requests a policy accepts
(which is computationally unfeasible), one can extract a set of relevant predicates from a policy and 
reason about those predicates instead. For example, a policy that allows a user (**u**) access a particular subnet (**s**)
can be summarised as **u ∧ s** if a concrete user **u** is allowed to access a concrete subnet **s** or 
**s** if any user can access a concrete subnet **s** and so on._ 

_For the purposes of simplicity and explainability, the explanation can be made imprecise (e.g., by excluding negation)._

[Video](https://www.youtube.com/watch?v=TjSQ1P3tM2I&t=2590s)

***

#### [Projective Model Counting for IP Addresses in Access Control Policies](https://ieeexplore.ieee.org/document/10918556), FMCAD 2024

**Authors**: Loris D'Antoni et al.

This work builds on top of [Block Public Access (BPA)](https://dl.acm.org/doi/10.1145/3368089.3409728) that reasons
that grants access to small number of (domain-specific) trusted entities. When reasoning about IP
addresses, this becomes difficult as a company may have a large collection of IP addresses, which in turn
can make a trusted policy look like a public (untrusted) one. To solve this issue this paper develops
an efficient SMT encoding for IP addresses that computes
equivalence classes of IP addresses and the sizes of each class. This eliminates the
need for expensive model counting.

#### [Quantitative Policy Repair for Access Control on the Cloud](https://dl.acm.org/doi/10.1145/3597926.3598078), ISSTA 2023

**Authors**:  William Eiers, Ganesh Sankaran, Tevfik Bultan

_This approach builds on the idea that [policy permissiveness can be quantified](https://dl.acm.org/doi/10.1145/3510003.3510233). 
It is assumed that a given policy has **permissive bound** and **must-allow requests**. 
A permissive bound is the maximal number of distinct requests a policy can permit, whereas must-allow 
requests correspond to a set of requests that should be allowed no matter what. In effect these concepts 
specify the lower and upper bounds for a policy. A policy, that allows more requests than its associated permissive 
bound is deemed overly permissive and needs to be repaired. This process breaks the policy into corresponding 
components (focusing on components that permit most requests) and restrict those components, generating a 
policy with a lower bound. The repair is guided by must-allow requests and permissiveness bound. A repair 
is rejected if must-allow requests are not permitted or permissiveness bound is greater than expected. Repair itself 
can be done in different ways, but one that has been outlined is using must-allow requests as examples from  which 
a more restrictive regular expressions are generated._

***

#### [Ambit: Verification of Azure RBAC](https://dl.acm.org/doi/10.1145/3605763.3625242), CCSW 2023

**Authors**: Matija Kuprešanin, Pavle Subotić

_This paper focuses on automatic verification of RBAC policies (with a specific focus on Azure RBAC). 
Overall, provided that security boundaries of the system are provided at input this system aims to verify 
that a change to a security policy does not violate security boundaries of the system. This is done by 
encoding security boundaries and system changes (policies) as an SMT problem and then using an 
off-the-shelf SMT solver (Z3) to do the verification. The technique has been implemented in the tool 
called Ambit (although I have not found this implementation, perhaps it is not publicly available)._

 ***

#### [A Formal Approach for the Verification of AWS IAM Access Control Policies](https://link.springer.com/chapter/10.1007/978-3-319-67262-5_5), ESOCC 2017

**Authors**: Ehtesham Zahoor, Zubaria Asma and Olivier Perrin

_This paper proposes approach for automatic verification of AWS IAM policies using 
[event calculus](https://en.wikipedia.org/wiki/Event_calculus). This work focuses on ABAC and is an 
extension on previous work that was applied to XACML. Overall, the policies are modelled using event 
calculus and verified with respect to conflicts (such as policies permitting and accepting same events). 
The model also uses temporal constraints for modelling. While the approach focuses on event calculus, 
it is perhaps not directly applicable to our work, but may be interesting for future work_

***

#### [Formally Verified Cloud-Scale Authorization](https://ieeexplore.ieee.org/document/11029876), ICSE 2025

**Authors**: Aleks Chakarov et al.

_An experience paper that describes challenges and technical solutions in moving from a Java-based 
authorisation platform into an equivalent implementation using Dafny._
  + Re-implementing a Java-based authorisation language in Dafny that automates SMT solving
  + Developing a compiler from Dafny (verified) back to Java
  + Testing methodology of the above (using differential testing)

***

#### [Block public access: trust safety verification of access control policies](https://dl.acm.org/doi/10.1145/3368089.3409728), ESEC/FSE 2020

**Authors**: Malik Bouchet et al.

_The paper describes an approach to verify whether authorisation policies are sufficiently
restrictive and allow access to the trusted principals only, i.e., block malicious
requests. In a way, this approach is somewhat similar to prevention of injection-like vulnerabilities,
where the details of the policies are specific enough to prevent uncontrolled wildcard expansion
etc._

_The notion of trust safety is based on trusted key-value pairs used to write policies. This is such
that trusted keys/values is something that cannot be modified by the user and vice versa. Trusted
context is specific to an application or a use case, but only needs to be established once. For
instance, specific identifiers and principal names are trusted, whereas usernames containing wildcards
are not._ 

_Once the context of trusted keys/values is established, a policy can be encoded as an SMT formula.
If a model for a formula using untrusted keys/values can be found, a policy is considered untrusted.
Since SMT solving is expensive, the authors develop syntactic rewriting
that eliminates trusted components from formulae in a sound manner, leading to smaller and more
efficient policies._

***

#### [Automated verification of access control policies using a SAT solver](https://link.springer.com/article/10.1007/s10009-008-0087-9), Int J Softw Tools Technol Transfer, 2008

**Authors**: Graham Hughes, Tevfik Bultan

_Verification of properties, such as policy subsumption, employing the use of a SAT solver. 
Works with policies written in XACML (somewhat more complicated than Cedar). Includes 
discussion of how policies and policy combinations can be expressed as boolean logic formulae.
Due to SAT-based encoding (that does not include integer, string and other theories) this 
approach is aimed to be lightweight but imprecise._

***

#### [Detecting Anomalous Misconfigurations in AWS Identity and Access Management Policies](https://dl.acm.org/doi/10.1145/3560810.3564264), CCSW 2022

**Authors**: Thijs van Ede, Niek Khasuntev, Bas Steen and Andrea Continella

The approach that aims to detect policy mis-configurations by modelling policies as a graph, that connects
entities to policies, policies to actions, and actions to resources. The intuition is that an overly permissive
policy will have many direct connections to allowed actions and overly restrictive will have many connections
disallowed. This approach then uses Node2Vec to create embeddings to each node in the graph and 
use anomaly detection. 

***

#### [Modeling the AWS authorization engine](https://www.amazon.science/publications/modeling-the-aws-authorization-engine), FMCAD 2025

**Authors**: Lee A. Barnett, Loris D’Antoni, Amit Goel, Rami Gökhan Kici, Neha Rungta Mary Southern and Chungha Sung

_This work builds on top of [Zelkova](https://ieeexplore.ieee.org/document/8602994) that can encode AWS IAM policies
in SMT and perform verification using one of the available solvers. Zelkova on its own, however, targets individual
policies that can make it difficult to reason about policy sets that cross account boundaries. To this end an approach
and a DSL is proposed allowing to analyse interaction of multiple policies._

_In my understanding this approach is useful if one has a portfolio of solvers that use similar encoding, but this can 
as well be tackled by solver-specific means._

***

#### [GRASP: Hardening Serverless Applications through Graph Reachability Analysis of Security Policies](https://dl.acm.org/doi/10.1145/3589334.3645436), WWW 2024

**Authors**: ￼Isaac Polinsky, Pubali Datta, Adam Bates and William Enck

_This paper performs analysis of AWS IAM policies in the context of serverless applications. The key idea
behind this approach is to extract components from the policies (e.g., principals, resources) and construct
a graph connecting nodes encoding different entities. Graph queries can then be used to identify relationships 
between different components, e.g., can an attacker access a bucket and so on._

_The [Grasp](https://github.com/wspr-ncsu/grasp) system has been implemented in Prolog and available via GitHub._

[Short Video](https://www.youtube.com/watch?v=FKFLyympIwI)

***

#### [Cloud Resource Protection via Automated Security Property Reasoning](https://dl.acm.org/doi/10.1145/3691620.3695279), ASE 2024

**Authors**: Zhixing Xu, Shengjian Guo, Oksana Tkachuk, Saeed Nejati, Niloofar Razavi, George Argyros

A fairly high-level paper reasoning about a security practice when deploying and securing systems in the AWS Cloud
environment. The paper also talks about ontology-based modelling of resources/attributes and their analysis using Zelkova 
and Apache Jena (even though not much concrete details are provided).

***

#### [Reachability Analysis for AWS-based Networks](https://www.amazon.science/publications/reachability-analysis-for-aws-based-networks), CAV 2019

**Authors**: John Backes et al.

_This paper focuses on formal analysis of virtual cloud networks aiming to find mis-configurations 
and potential vulnerabilities. While this work mainly focuses on networking, the key component of the
analysis is reachability, e.g., a vital component might not be reachable (misconfiguration) or 
sensitive component can be reachable from a public network (vulnerability). This also considers 
various properties that might be interesting from the security perspective such as tags, 
specific ip-ranges, ports and so on. The paper does not provide the details of the complete translation,
but overall provides enough information so teh details can be worked out. 
Equivalent analyses have been developed using Datalog, MonoSAT and Vampire._

*** 

#### [Implement Security Analysis of Access Control Policy Based on Constraint by SMT](https://ieeexplore.ieee.org/document/9824517), ICET 2022

**Authors:**: Aodi Liu, Xuehui Du, Na Wang, Xiaochang Wang, Xiangyu Wu and Jiashun Zhou

_This paper tackles the question of verification of ABAC-based security policies using an SMT solver. 
I suppose, to some extent this paper is similar to Zelkova, but attempts to consider a more general case,
whereas Zelkova mostly focuses on SMT encoding and checking of AWS IAM policy language. In addition, this
paper discusses security constraints (basically security boundaries) that can be checked. The authors consider 
that some of these constraints could be user-defined whereas others may not. For instance, a "completeness" 
constraint can check whether an access control policy exists for all resource permissions and ensures that 
the access control policy should accept or deny each access request. Another interesting aspect is policy 
consistency constraints, where a policy set should always give consistent results for the same inputs,
as there could potentially be inconsistencies caused by attributes inheritance._

*** 

#### [LEOPARD: Accelerating Cloud-based Access Control Policy Verification Using Logical Encoding Optimization](https://ieeexplore.ieee.org/document/11215174), IWQoS 2025

**Authors:**: Xing Fang, Feiyan Ding†, Mingyuan Song, Yuntao Zhao, Lizhao You, Qiao Xiang, Linghe Kong, Jiwu Shu, Xue Liu

_This paper proposes an optimisation technique that improves performance of SMT-based encoding and verification of 
access control (ACL) policies (e.g., Zelkova). A typical encoding of an ACL policy is given by the formula _A ∧ ¬F ∧ D_,
where _A_ is encoding for the allow policies, _F_ is the encoding of the forbid statements and _D_ is the default constraint
(e.g., length limits). The authors identified that in many cases such formulae contain redundancies leading to performance
degradation. To improve this, they developed two techniques to prune redundant constraints accelerating the solving process._
+ _**Structure-based pruning**_: analyse dependencies between variables and eliminate formulae that do not involve variables relevant for the verified property
+ _**Semantics-based pruning**_: leveraging semantics of access-control policies to eliminate properties that cannot satisfy the formula

***

#### [Verification of Cloud Security Policies](https://ieeexplore.ieee.org/document/9481870), HPSR 2021

**Authors**: Loı̈c Miller, Pascal Mérindol, Antoine Gallais and Cristel Pelsser

This is a short paper describing verification of policies (actual policy is verified against 
a specification policy) using graph-representation. Each access control policy (Rego is used 
at the implementation level) is translated as a conditional meta-graph, where nodes represent
sets of principals or actions, and edges are annotated with conditions that need to evaluate to
true to be able to follow a transition. One (actual) policy is verified against a reference 
(specification) policy as long as the metagraphs generated from both policy sets match.
This comparison is enabled by tagging edges, e.g., an edge is tagged in one metagraph as long as 
there is a match in another. Non-tagged (post comparison) represent erroneous or non-compliant 
actions.

***

#### [CloudSec: An Extensible Automated Reasoning Framework for Cloud Security Policies](https://link.springer.com/chapter/10.1007/978-3-031-56950-0_23), ACR 2024

_This tool paper describes [Cloudsec](https://github.com/applyfmsec/cloudsec), a Python-based API
for formally analysing security policies in cloud and API systems. Uses SMT-based encoding and
for the moment supports Z3 and CVC3 as back-ends. This system bares many similarities with Zelkova,
with an attempt to make it more general and open-source. The key goal of the approach is to make
this kind of analysis to users not familiar with SMT._

***

#### [Automated Analysis and Debugging of Network Connectivity Policies (SecGURU)](https://www.microsoft.com/en-us/research/publication/automated-analysis-and-debugging-of-network-connectivity-policies/), Microsoft 2014

**Authors**: Karthick Jayaraman, Nikolaj Bjørner, Geoff Outhred and Charlie Kaufman

_This paper describes SecGuru, a tool for automatic verification of Azure networking policies using SMT bitvector theory (Z3).
At heart, this approach is similar to Zelkova in that it takes a particular policy language (Edge ACL), converts it
encodes it in SMT, and then uses an off-the-shelf SMT solver to arrive at a verdict. Similar to Zelkova, the verification
of concrete policies is done with respect to a reference policy (called contract) that specifies system invariants that should also hold.
In general, SecGuru is somewhat simpler than Zelkova, because Edge ACL mostly reasons about networking concepts (IP ranges, ports etc.)
and uses only bit-vector theory that is convenient to reason about IP addresses.
SecGuru is closed source and not publicly available._

***

#### [Verification and change-impact analysis of access-control policies](https://ieeexplore.ieee.org/document/1553562), ICSE 2005

**Authors**: K. Fisler; S. Krishnamurthi; L.A. Meyerovich; M.C. Tschantz

_Fairly dated work describing a system called Margrave designed for verification of role-based access-control written
in the XACML policy language. Margrave encodes the underlying policies (as well as the requirements the policies)
need to be checked against using multi-terminal binary decision diagrams (MTBDD), a form of BDD that
map bit vectors over a set of variables to a finite set of results. This approach focuses on two main outcomes:
(1) checking whether a policy satisfies a given property and (2) change-impact analysis. The former, has the ability
to produce counter-examples (as requests) that led to the discovered violation. The latter has the ability
to compare two security policies and summarise differences between the two (e.g., additional permissions granted)._

***

#### [Model Checking Access Control Policies: A Case Study using Google Cloud IAM](https://arxiv.org/abs/2303.16688), xArchiv 2023

**Authors** : Antonios Gouglidis, Anna Kagia, Vincent C. Hu

This paper presents a case study using Google IAM that formally define RBAC access-control model,
encodes several use-cases via the NuSMV symbolic model checker and uses it to verity high-level
requirements.

***

#### [Detecting multistep IAM attacks in AWS environments via model checking](https://www.usenix.org/conference/usenixsecurity23/presentation/shevrin), SEC 2023

**Authors**: Ilia Shevrin, Oded Margalit

The paper considers a number of discovered 
[attack vectors](https://github.com/RhinoSecurityLabs/AWS-IAM-Privilege-Escalation) in AWS IAM 
system discovered by Rhino Security Labs. Rather than perform static analysis (e.g., 
[Pacu](https://github.com/RhinoSecurityLabs/pacu)) the paper proposes a model-checking approach
and constructs a transition system (finite-state boolean model) with actions (potentially 
exploitable by the attackers) are assigned semantics from an adversarial point of view.
A model-checker looks for traces in the transition system, and if one that matches the property
(i.e., an attack) can be found the vulnerability is reported and the offending trace is produced.
This approach has been implemented using the Z3. 

***

#### [Discovery of policy anomalies in distributed firewalls](https://ieeexplore.ieee.org/document/1354680), IEEE INFOCOM 2004

**Authors**: E.S. Al-Shaer; H.H. Hamed

This work focuses on network security and proposes a way to discover anomalies (inconsistencies) in
security policies w.r.t. firewalls and packet filtering. This approach uses state diagrams to model
networking policies and describes algorithms to detect such anomalies. Most interesting part of this
work in my opinion, is not the approach itself, but a formal classification of policy anomalies 
within a single policy and across multiple policies. This classification can be highly relevant
for the purpose of validating consistency of policies.

###### Intra-Firewall Anomaly Classification
1. **Shadowing**. A rule is shadowed when a previous rule matches all the packets that match this rule, such that the-shadowed rule will never be activated. 
2. **Correlation**. Two rules are correlated if they have different filtering actions, and the first rule matches some packets that match the second rule and the second rule matches some packets that match the first rule. F
3. **Generalisation**. A rule is a generalisation of a preceding rule if they have different actions, and if the first rule can match all the packets that match the second rule.
4. **Redundancy**. A redundant rule performs the same action on the same packets as another rule such that if the redundant rule is removed, the security policy will not be affected.
5. **Irrelevance**. A filtering rule in a firewall is irrelevant if this rule cannot match any traffic that might flow through this firewall.

###### Inter-Firewall Anomaly Classification
1. **Shadowing**. A shadowing anomaly occurs if an upstream firewall blocks the network traffic accepted by a downstream firewall.
2. **Spuriousness**. A spuriousness anomaly occurs if an upstream firewall permits the network traffic denied by a downstream firewall.
3. **Redundancy**. A redundancy anomaly occurs if a downstream firewall denies the network traffic already blocked by an upstream firewall.
4. **Correlation**. A correlation anomaly occurs as a result of having two correlated rules in the upstream and downstream firewalls.

***

#### [Analysing XACML Policies Using Answer Set Programming](https://dl.acm.org/doi/10.1007/s10207-018-0421-5), International Journal of Information Security 2019

**Authors**: Mohsen Rezvani, David Rajaratnam, Aleksandar Ignjatovic, Maurice Pagnucco & Sanjay Jha 

This work focuses on various aspects of XACML policy analysis using answer-set programming as the underlying engine.
The paper describes relevant answer-set encoding and querying for ASP (implemented in [Clingo](https://potassco.org/clingo)).
An important aspect of this work is that it also focuses on the analysis of the policies themselves, such
as redundancy, completeness, change-impact analysis, subsumption and others.

### To Review

#### [A Formal Approach for the Identification of Authorization Policy Conflicts within Multi-Cloud Environments](https://dl.acm.org/doi/10.1007/s10723-022-09606-1)

#### [Attribute-Based Policy Evaluation Using Constraints Specification Language and Conflict Detections](https://onlinelibrary.wiley.com/doi/10.1155/2022/5408470), Mobile Information Systems 2022

#### [A Knowledge Graph-Based Consistency Detection Method for Network Security Policies](https://doi.org/10.3390/app14188415), Appl. Sci. 2024

#### [A General Approach to Network Configuration Analysis](https://dl.acm.org/doi/10.5555/2789770.2789803), NSDI 2015 

#### [IAM Role Diet: A Scalable Approach to Detecting RBAC Data Inefficiencies](https://ieeexplore.ieee.org/document/11068381)

#### [Identity and Access Management Metrics: A Systematic Review](https://dl.acm.org/doi/epdf/10.1145/3788858)

#### [Current Research and Open Problems in Attribute-Based Access Control](https://dl.acm.org/doi/10.1145/3007204)

### (Potentially) beyond the scope of the initial prototype

#### [AcVerifier: Cross-Domain Access Control Verification via Hybrid Static and Dynamic Analysis](https://ieeexplore.ieee.org/document/10885133/), ISPA 2024
#### [Toward Agentic IAM: A Probabilistic Authorization Framework for Least Privilege AI Workflows](https://dl.acm.org/doi/10.1145/3773276.3776564), BDCAT 2025
