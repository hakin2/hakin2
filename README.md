# Selim Akin

At AWS, I help enterprise teams automate software delivery with CI/CD and infrastructure as code. I build tools that catch configuration errors before deployment.

I like turning a hard-to-diagnose failure into a repeatable test. That gives the next engineer a way to verify a fix and catch the same problem if it returns. I’m open to software and platform engineering roles. [Connect on LinkedIn](https://www.linkedin.com/in/selimakin191)

## AWS open-source contributions

- Traced a migration failure and gave maintainers a repeatable test case. Their fix shipped in a public release. [Issue and release confirmation](https://github.com/awslabs/landing-zone-accelerator-on-aws/issues/1125)
- Identified a documentation error in how deployments handle retries after a partial failure. The maintainers confirmed the discrepancy. [Issue and maintainer response](https://github.com/awslabs/landing-zone-accelerator-on-aws/issues/1189#issuecomment-5294405328)
- Identified configurations that passed validation but failed during deployment, then tested a rule to catch them earlier. [Investigation and proposed rule](https://github.com/aws-cloudformation/cfn-lint/issues/4653)

## Selected work

| Project | What you can see | Explore |
| --- | --- | --- |
| **[Guarded Storage CDK](https://github.com/hakin2/guarded-storage-cdk)** · TypeScript | A reusable AWS CDK construct creates versioned S3 buckets. The deployment tests show a compliant stack creating a bucket locally and CDK blocking an unversioned bucket before any resources are created. | [Accepted deployment](https://github.com/hakin2/guarded-storage-cdk/blob/cfe2a35d1bc8d5fdfff0140a1bacad87b8993f29/test/test_deployment.py#L49-L58) · [Rejected deployment](https://github.com/hakin2/guarded-storage-cdk/blob/cfe2a35d1bc8d5fdfff0140a1bacad87b8993f29/test/test_deployment.py#L74-L80) · [CI results](https://github.com/hakin2/guarded-storage-cdk/actions/runs/50920326641) |
| **Infra Optimizer** · Python | Turns AWS inventory and metrics into a ranked list of cost, security, and performance findings. The sample report includes the recommended action for each finding. | [Sample report](https://github.com/hakin2/infra-optimizer/blob/main/sample_report.json) · [Code](https://github.com/hakin2/infra-optimizer) |
| **Graph Decomposition Index** · Java | Benchmarked two ways to build a graph index. On DBLP’s 1.05 million edges, the k-core variant cut total build time from 11.33 s to 5.78 s and used a larger index. I also first-authored an [IEEE ICCCN 2024 paper on similarity-based graph compression](https://doi.org/10.1109/ICCCN61486.2024.10637636). | [Benchmark and trade-offs](https://github.com/hakin2/generic-decomposition-index/blob/main/REPORT.md) · [Code](https://github.com/hakin2/generic-decomposition-index) |
