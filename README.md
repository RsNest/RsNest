<img src="./assets/nest.svg" width="100%" alt="RsNest — DevOps, SRE and security" />

I run **Kubernetes platforms** and build tools for the parts of infrastructure I spend the most time debugging. My background in **telecom and VoIP** still shapes how I investigate incidents. I follow a request across the network, compare logs with metrics, and look for the first place the two disagree.

[Telegram ↗](https://t.me/nadzerateli)　 ·　 [All repositories ↗](https://github.com/RsNest?tab=repositories)

## Selected projects

**[Nestor Security Scanner](https://github.com/RsNest/NestorSecurityScan)**　 `Python` `Syft` `Grype`  
Scans container images on push to Harbor, generates an SBOM and checks vulnerabilities against release policies.

**[auditdsec](https://github.com/RsNest/auditdsec)**　 `Go` `auditd` `nftables`  
Turns Linux audit events into incidents you can review in a dashboard or follow through Telegram alerts.

**[TransitForge](https://github.com/RsNest/TransitForge)**　 `Go` `WireGuard` `HAProxy`  
Keeps routes, tunnels and firewall rules in sync across edge nodes. Each agent checks its configuration every ten seconds.

**[Test Infra Stand](https://github.com/RsNest/test-infra-stand)**　 `k3d` `Gitea` `Argo CD`  
Runs a complete GitOps pipeline locally. Push a commit, watch Argo CD deploy it, then inspect the rollout in Grafana.

## Open source

I added [support for copying clients between inbounds](https://github.com/MHSanaei/3x-ui/commit/6bcaf61c44f7d51664dc12a942877b7d7c8d5464) in [3x-ui v2.9.3](https://github.com/MHSanaei/3x-ui/releases/tag/v2.9.3).

<details>
<summary><strong>Tools I work with</strong></summary>

- **Deployment** · Kubernetes, Docker, Helm, Terraform, Ansible, Argo CD, GitLab CI/CD
- **Observability** · Prometheus, Grafana, Alertmanager
- **Security** · Vault, OpenBao, Keycloak, Harbor, Syft, Grype
- **Networking** · Nginx, HAProxy, WireGuard, DNS, gRPC, SIP
- **Data** · PostgreSQL, Patroni, Redis, RabbitMQ, MinIO

</details>

<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/RsNest/RsNest/output/github-contribution-grid-snake-dark.svg" />
<source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/RsNest/RsNest/output/github-contribution-grid-snake.svg" />
<img src="https://raw.githubusercontent.com/RsNest/RsNest/output/github-contribution-grid-snake.svg" width="100%" alt="Animated snake following RsNest's contribution grid" />
</picture>
