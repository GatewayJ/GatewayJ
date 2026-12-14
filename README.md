# Hi, I'm GatewayJ 👋

I work on storage systems and AI agent infrastructure, primarily in **Rust** and **Go**.

My open-source work spans S3 compatibility, streaming queries, storage reliability, Kubernetes operators, and agent runtimes.

## [DJ Console](https://github.com/GatewayJ/dj-console)

I built DJ Console and extended the JuiceFS client (`djfs`) so people can share a filesystem across laptops and remote servers. An administrator issues a token for the volume in the web console. With that token, users can mount the volume as a local directory and use their usual tools to read and edit shared files.

The metadata service stores file names, directories, and permissions in PostgreSQL and keeps database credentials on the server. Clients use temporary credentials scoped to the volume to read and write file contents directly in RustFS or another S3-compatible object store.

## Open-source contributions

- **[RustFS](https://github.com/rustfs/rustfs)**  
  S3-compatible object storage. Contributions include streaming S3 Select queries, Iceberg table catalog operations, and IAM/OIDC integration.  
  [Example: bounded streaming for JSON queries](https://github.com/rustfs/rustfs/pull/6980)

- **[S3chaos](https://github.com/rustfs/s3chaos)**  
  Fault injection and recovery verification for S3-compatible storage. Contributions include availability checks, write verification, and fault-test workflows.  
  [Example: verifying availability during storage faults](https://github.com/rustfs/s3chaos/pull/86)

- **[RustFS Operator](https://github.com/rustfs/operator)**  
  Kubernetes operations for RustFS. Contributions include bucket-policy reconciliation and handling Service IP-family changes.  
  [Example: policy and network reconciliation](https://github.com/rustfs/operator/pull/235)

- **[ColdStore](https://github.com/Demoio/coldstore)**  
  S3-compatible cold archival storage backed by tape. Contributions include archive and restore workflows, metadata consistency, and cache capacity handling.  
  [Example: hardening cold archive consistency](https://github.com/Demoio/coldstore/pull/8)

- **[Xuanniao](https://github.com/GatewayJ/Xuanniao)**  
  A local-first Markdown workspace for branching document discussions with Codex. Includes reference snapshots, reviewed document changes, and task execution.

## Technologies

Rust · Go · TypeScript · S3 · Kubernetes
