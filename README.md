# Hi, I'm GatewayJ 👋

I work on storage systems and AI agent infrastructure, primarily in **Rust** and **Go**.

My open-source work spans S3 compatibility, streaming queries, storage reliability, Kubernetes operators, and agent runtimes.

## Open-source contributions

- **[RustFS](https://github.com/rustfs/rustfs)**  
  S3-compatible object storage. Contributions include streaming S3 Select queries, Iceberg table catalog operations, and IAM/OIDC integration.  
  [Example: bounded streaming for JSON queries](https://github.com/rustfs/rustfs/pull/6980)

- **[RustFS Operator](https://github.com/rustfs/operator)**  
  Kubernetes operations for RustFS. Contributions include bucket-policy reconciliation and handling Service IP-family changes.  
  [Example: policy and network reconciliation](https://github.com/rustfs/operator/pull/235)

- **[S3chaos](https://github.com/rustfs/s3chaos)**  
  Fault injection and recovery verification for S3-compatible storage. Contributions include availability checks, write verification, and fault-test workflows.  
  [Example: verifying availability during storage faults](https://github.com/rustfs/s3chaos/pull/86)

- **[DJ Console](https://github.com/GatewayJ/dj-console)**  
  A web console for JuiceFS volumes backed by PostgreSQL and S3-compatible object storage such as RustFS. I added token-based mounts to the `djfs` client so laptops and remote servers can access the same files through a local directory.  
  [Example: mounting a shared volume with a token](https://github.com/GatewayJ/dj-console/#使用卷-token-挂载)

- **[Lark Bridge Agent SDK](https://github.com/GatewayJ/lark-bridge-agent-sdk)**  
  A Go SDK that connects Feishu and Lark bots to local coding agents such as Codex CLI and Claude Code.  
  [Example: connecting a Feishu bot to Codex](https://github.com/GatewayJ/lark-bridge-agent-sdk/blob/main/examples/codex-feishu/main.go)

- **[ColdStore](https://github.com/Demoio/coldstore)**  
  S3-compatible cold archival storage backed by tape. Contributions include archive and restore workflows, metadata consistency, and cache capacity handling.  
  [Example: hardening cold archive consistency](https://github.com/Demoio/coldstore/pull/8)

- **[Xuanniao](https://github.com/GatewayJ/Xuanniao)**  
  A local-first Markdown workspace for branching document discussions with Codex. Includes reference snapshots, reviewed document changes, and task execution.

## Technologies

Rust · Go · TypeScript · S3 · Kubernetes
