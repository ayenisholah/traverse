# 0025: Run services from the project's own ECR repositories, pinned by digest

**Status:** Accepted

## Context

FR-DP-5 asks for task definitions that reference digests in ECR, and for a failed scan to stop the release. M7 puts the router, the sandbox router, four subgraphs, the workspace migration and the web app on Fargate. The router is a public image on GitHub's registry, pinned by digest in `router/test/support/stack.ts`. The other images don't exist yet. M9's pipeline builds, scans and deploys them. M7 is built locally and deploys nothing (owner, 2026-11-21).

## Decision

- Each service image gets its own ECR repository, defined in CDK (GR-6), with tags that can't be moved, scans on push and a lifecycle rule.
- A task definition names its image as `<repository>@sha256:<digest>`. The digest is a deploy-time parameter, never a tag. A guardrail test fails any container image that isn't a digest from one of these repositories.
- The router image is copied into its repository at the digest the tests pin, so production runs what was tested, and a change to GitHub's registry can't change or stop a deployment.
- Rejected: CDK's Docker image assets. CDK builds and pushes them while it deploys, so the digest exists only once the deploy has started, and there's no point at which a failed scan could stop the release. Rejected too: running the router straight from GitHub's registry, because FR-DP-5 asks for ECR, and that would put the deployment at the mercy of another registry's availability.

## Consequences

- Deploying needs the images pushed and scanned first, and their digests passed in. M7's runbook does that by hand, and M9's pipeline does it automatically.
- Updating the router means changing the pinned digest in the tests, then copying the image across.
- Repository settings such as scan type and lifecycle limits are checked against the pinned CDK version (`verify-fact`) when the stacks are written.
