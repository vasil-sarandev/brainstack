# DevOps

#devops

Build → ship → run. Deployment pipelines, release strategies, and case studies.

Concept notes here; tool reference under [Technologies](../../technologies/technologies.md) (Docker, AWS, GitHub Actions, Kubernetes).

---
## Resources

- **Deep Dives**
	- [Deployment & Release Engineering](deployment-and-release-engineering/deployment-and-release-engineering.md) — CI/CD, rollout strategies, feature flags, rollbacks, Autoscaling
	- [Deployment targets](deployment-targets/deployment-targets.md) — where workloads run (overview)
		- [EC2](deployment-targets/deep-dives/deploy-ec2.md) · [ECS](deployment-targets/deep-dives/deploy-ecs.md) · [EKS](deployment-targets/deep-dives/deploy-eks.md) · [S3 static SPA](deployment-targets/deep-dives/deploy-s3-static-spa.md)
	- [Deployment architectures](deployment-architectures/deployment-architectures.md) — how an app splits into deployable units (overview)
		- [Monolith](deployment-architectures/deep-dives/monolith.md) · [Modular Monolith](deployment-architectures/deep-dives/modular-monolith.md) · [Microservices](deployment-architectures/deep-dives/microservices.md)

- **Case Studies**
	- [deploy-to-ecs-node-modulith](case-studies/deploy-to-ecs-node-modulith.md) — one image, API + Kafka consumers, GitHub Actions → ECR → ECS
	- [deploy-to-ec2-docker-showtimex](case-studies/deploy-to-ec2-docker-showtimex.md) - one image, API + database, Github Actions -> ECR -> EC2


---
