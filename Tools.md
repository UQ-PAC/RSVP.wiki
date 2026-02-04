## Tools

[Quacky](https://github.com/vlab-cs-ucsb/quacky)

Quantification of permissions of policies. Translation of the policies to SMT (complying to SMTLIB2) and uses a model-conting solver ([ABC](https://github.com/vlab-cs-ucsb/ABC)). Targets AWS, GCP and Azure.

- ABC: Regular constraints result in precise solution; Otherwise, in overapproximation. See [vlab-cs-ucsb/ABC/issues/10](https://github.com/vlab-cs-ucsb/ABC/issues/10#issuecomment-2676227774).
- Quacky: Always uses `abc -bs <values>`, i.e. model count string length bound.
- [Eiers2022](https://dl.acm.org/doi/10.1145/3510003.3510233): Assumptions over valid characters and lengths for resources (object's [Key](https://docs.aws.amazon.com/AmazonS3/latest/API/API_Object.html) or user's [UserId](https://docs.aws.amazon.com/singlesignon/latest/IdentityStoreAPIReference/API_User.html)) do not match AWS S3 requirements.

[AWSIAM Access Analyser](https://aws.amazon.com/iam/access-analyzer)

In-house AWS analyser aiming to arrive at least-privilege IAM policies.

[Cloudsec](https://github.com/applyfmsec/cloudsec)

CloudSec (cloudsecpy on PyPI) is a library and toolkit for formally analyzing security policies in cloud and API systems using Python. 

[Grasp](https://github.com/wspr-ncsu/grasp) 

Graph-based verification of access control policies.

[Pacu](https://github.com/RhinoSecurityLabs/pacu)

Open-source AWS exploitation framework, designed for offensive security testing against cloud environments.

[xacBench](https://github.com/nassirim/xacBench)

Automatic synthesis of XACML policies.
