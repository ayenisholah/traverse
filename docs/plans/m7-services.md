# M7: Services on staging

**Needs:** M6's stacks, [account setup](account-setup.md), a Cosmo Cloud organisation, and owner approval of the first deployment.

## Status

Planned. To be built locally, as M4 to M6 were (owner, 2026-11-21). The images are built and run in Docker, and the stacks are proven by synthesis, cdk-nag and assertions. Nothing is deployed, pushed or published to Cosmo Cloud. Images come from the project's own ECR repositories, pinned by digest (ADR 0025).

## Work

1. `feat/graph-service-construct` (FR-DP-5): a reusable Fargate service. Each service has its own task and execution roles with least privilege, a security group that admits nothing by default, Service Connect, CPU autoscaling, a read-only root filesystem, a non-root user, encrypted log groups and the deployment circuit breaker. It adds an ECR repository per service, and a guardrail test that fails any container image that isn't a digest from one of them.
2. `feat/router-service` (FR-GW-1, FR-GW-3, FR-GW-5, FR-GW-7, FR-GW-8): the router at its pinned digest, mirrored into ECR, as the HTTPS listener's target for the router's host name.
   - A CDK test passes the task definition's environment through `findUnsafeRouterEnvironment`, and `CONFIG_PATH` names `router/config.yaml` alone (ADR 0017).
   - Shutdown timing follows the [specification](../../SPEC.md): drain and grace periods, a 90-second deregistration delay and a 120-second `stopTimeout`.
   - Health comes from the target group on `/health/ready`, because the image has no shell (C-39). The load balancer idle timeout stays below the router's 60 seconds (C-38).
   - Rate limits are kept in Valkey over TLS, and the configuration falls back to the versioned bucket through the task role.
3. The sandbox router is a service of its own, in the same branch or in `feat/sandbox-router-service`. It runs `router/sandbox.yaml`, and a CDK test passes its environment through `findUnsafeSandboxEnvironment`. Its security group admits only the web service, and it has no load balancer target. It gets the Redis rate limit ADR 0011 asks for. GR-11's "no public route" is proven again there, on the synthesized network.
4. `feat/subgraph-services` (FR-GW-1, NFR-7): an image for each of the four subgraphs (packages, repositories, advisories and workspace), on `node:24`, running as a non-root user, run locally against `test:router`.
   - They read the database login and the Valkey AUTH token from Secrets Manager, and both secrets rotate. That removes the two `AwsSolutions-SMG4` entries in `infra/src/nag-suppressions.ts`.
   - The workspace subgraph's image carries AWS's RDS CA bundle, named by `NODE_EXTRA_CA_CERTS`, and connects with `sslmode=verify-full` (A-22).
5. `feat/migration-task` (FR-SG-8): a one-off task from the workspace image that runs its migrations, with a role that reads only its own secret. A test runs the previous release's workspace tests against the migrated schema.
6. `feat/web-service` (FR-WB-14): the server build on Fargate, using the same construct, as the listener's target for the app's host name. `next start` runs with a keep-alive timeout above the load balancer's 55 seconds.
   - The user pool's client ID and login domain are plain settings, and the client secret and session key come from Secrets Manager.
   - It reaches both routers through Service Connect, so its calls stay private and avoid the WAF's per-address limit.
   - Its API has no rate limit of its own (see the [threat model](../THREAT_MODEL.md)), so it gets one before it takes public traffic.

Run the `guardrail-reviewer` agent on branches 2 to 6.

## Exit

- An authenticated query over HTTPS on staging succeeds and appears in Studio.

Locally, before the account exists:

- Every image builds, runs as a non-root user, and passes `test:router`.
- `cdk synth` of both environments is clean and offline, cdk-nag has no unreviewed acknowledgements, and the guardrail tests reject an image named by tag.

## Deploying staging

Needs M6 deployed, and the owner's approval:

1. Deploy the image repositories. Copy the router image across at its pinned digest, then build and push the other images, and wait for their scans.
2. `cdk diff`, then deploy the service stacks with each image's digest.
3. Run the migration task, then publish the four subgraphs to Cosmo Cloud with `wgc`.
4. Send an authenticated persisted operation to the router's host name, and find it in Studio.

## On the first deployment

Check what synthesis and local runs can't:

- the router reads its fallback configuration from S3 with the task role's credentials (U-1);
- persisted operations from S3 and Redis rate limiting work on a self-hosted router on the free plan (U-13);
- a rolling deployment of the router and the web app drops no requests (FR-GW-8, FR-WB-14).
