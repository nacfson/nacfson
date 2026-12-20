<h1 align="center">nacfson</h1>

<p align="center">
  <b>Hyungju Yoo</b> · Backend Engineer<br>
  API &amp; game servers — plus the Kubernetes platform they run on.
</p>

<p align="center">
  <a href="https://github.com/nacfson"><img src="https://img.shields.io/badge/GitHub-nacfson-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub"></a>
  <a href="https://status.nacfson.cloud"><img src="https://img.shields.io/badge/Status-status.nacfson.cloud-2EA44F?style=flat-square&logo=statuspage&logoColor=white" alt="Live status"></a>
</p>

<p align="center">
  <b>🟢 Live:</b> <a href="https://status.nacfson.cloud">status.nacfson.cloud</a> — real-time platform status and 90-day uptime
</p>

---

## 🏗 Platform architecture

I design, build, and operate a multi-tenant Kubernetes platform on GKE that hosts every project below. It is provisioned with Terraform, reconciled from Git by FluxCD, and publishes a public status page.

```mermaid
flowchart TB
  User(["Browser"]) -->|HTTPS 443| LB["Static IP 8.230.0.199<br/>GKE L4 load balancer"]
  LB --> Traefik

  subgraph GKE["GKE Standard · nacfson-pipeline · asia-northeast3-a"]
    Traefik["Traefik v3 · TLS · IngressRoute"]
    Auth["Go auth gateway + Keycloak SSO"]
    Status["status-page · Go stdlib"]
    subgraph PROJECTS["proj-* namespaces"]
      PN["proj-pn · Project PN"]
      Health["proj-health"]
      Blog["proj-blog"]
    end
    Vault["OpenBao (Vault) · Cloud KMS auto-unseal"]
    Traefik -->|"ForwardAuth"| Auth
    Traefik --> PN
    Traefik --> Health
    Traefik --> Blog
    Traefik --> Status
    Status -.->|"polls Pod status"| PROJECTS
    PROJECTS -.->|"vault proxies · db / AI / notify"| Vault
  end

  subgraph OCI["Oracle Cloud · Kafka + observability"]
    Kafka["Kafka · 3-broker KRaft"]
    Loki["Loki + Grafana"]
  end

  PROJECTS -.->|"logs"| Kafka
  Kafka --> Loki

  TF["Terraform · bootstrap → project → gke"] -->|"provisions"| GKE
  Git["GitHub · nacfson_pipeline<br/>FluxCD layers + CI gates"] -->|"reconciles"| GKE
```

- **Infrastructure as code** — three Terraform roots (`bootstrap → project → gke`) provision the VPC, the zonal GKE Standard cluster (on-demand + spot node pools), a reserved static ingress IP, the single internet firewall opening (TCP 80/443), a Cloud KMS key, and a public Artifact Registry.
- **Edge** — `8.230.0.199:443` → GKE L4 pass-through load balancer → Traefik v3, with TLS from cert-manager + Let's Encrypt. Public routes are limited to `/` and `/api/status` on the status host.
- **Identity** — shared Google-backed SSO with Keycloak and a zero-dependency Go auth gateway (ForwardAuth, fails closed).
- **Tenancy** — one namespace per project, Kubernetes Restricted Pod Security, NetworkPolicy boundaries (cross-namespace ingress only from `platform/traefik`), and strict 1/n CPU and memory budgets enforced by a preflight gate.
- **Secrets** — OpenBao (Vault) with Cloud KMS auto-unseal. Apps never hold backend credentials; they call internal Vault proxies (db / AI / notify).
- **GitOps** — FluxCD reconciles the cluster from `nacfson_pipeline` in dependency-ordered layers. Every PR passes render validation, kubeconform, policy invariants, and an architecture-doc sync hook.
- **Data & observability** — PostgreSQL per tenant; a 3-broker Kafka cluster, Loki, and Grafana on Oracle Cloud (private over WireGuard); Fluent Bit → Kafka → error detector → ops relay → Discord alerts.
- **Public status page** — `status.nacfson.cloud`: Go 1.22 stdlib service polling project pods every 30 seconds, with a 90-day uptime history.

---

## 🚀 Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>📘 Project PN</h3>
      <a href="https://pn.nacfson.cloud"><strong>pn.nacfson.cloud</strong></a>
      · <a href="https://github.com/nacfson/Project_PN">Repo</a>
      <br><br>
      A vocabulary-learning platform that makes Anki-style study faster and more convenient —
      collect words, translate them, and review them in one place.
      <br><br>
      <img src="https://img.shields.io/badge/-.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white">
      <img src="https://img.shields.io/badge/-Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white">
      <img src="https://img.shields.io/badge/-Live-2EA44F?style=flat-square">
      <details>
        <summary><b>More details</b></summary>
        <br>
        <ul>
          <li>Word collection, translation, and spaced-repetition review</li>
          <li>Live on the GKE platform — Keycloak SSO, namespace isolation, Flux GitOps</li>
        </ul>
      </details>
    </td>
    <td width="50%" valign="top">
      <h3>✍️ nacfson Blog</h3>
      <a href="https://blog.nacfson.cloud"><strong>blog.nacfson.cloud</strong></a>
      · <a href="https://github.com/nacfson/nacfson_blog">Repo</a>
      <br><br>
      Technical blog about backend engineering, infrastructure, and lessons learned
      from running production systems.
      <br><br>
      <img src="https://img.shields.io/badge/-Blog-FF5722?style=flat-square">
      <img src="https://img.shields.io/badge/-Live-2EA44F?style=flat-square">
      <details>
        <summary><b>More details</b></summary>
        <br>
        <ul>
          <li>Posts on game server backends, observability, and GitOps</li>
          <li>Served from the same GKE platform (Traefik + GitOps)</li>
        </ul>
      </details>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>💪 nacfson Health</h3>
      <a href="https://health.nacfson.cloud"><strong>health.nacfson.cloud</strong></a>
      · <a href="https://github.com/nacfson/nacfson_health">Repo</a>
      <br><br>
      A personal health and fitness tracker for training logs, body stats, and nutrition.
      <br><br>
      <img src="https://img.shields.io/badge/-Health-E91E63?style=flat-square">
      <img src="https://img.shields.io/badge/-In%20Progress-F9A825?style=flat-square">
      <details>
        <summary><b>More details</b></summary>
        <br>
        <ul>
          <li>Workout logging and progress charts</li>
          <li>Daily nutrition targets</li>
        </ul>
      </details>
    </td>
    <td width="50%" valign="top">
      <h3>⚙️ nacfson Pipeline</h3>
      <a href="https://github.com/nacfson/nacfson_pipeline"><strong>Repo</strong></a>
      <br><br>
      The multi-tenant Kubernetes platform behind every site above: Terraform-provisioned
      GKE Standard, FluxCD GitOps, OpenBao secrets, Keycloak SSO, NetworkPolicy isolation,
      and a public status page.
      <br><br>
      <img src="https://img.shields.io/badge/-GKE-4285F4?style=flat-square&logo=googlecloud&logoColor=white">
      <img src="https://img.shields.io/badge/-Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white">
      <img src="https://img.shields.io/badge/-FluxCD-5468FF?style=flat-square&logo=flux&logoColor=white">
      <img src="https://img.shields.io/badge/-Go-00ADD8?style=flat-square&logo=go&logoColor=white">
      <details>
        <summary><b>More details</b></summary>
        <br>
        <ul>
          <li>Terraform → GKE Standard: VPC, on-demand + spot pools, reserved ingress IP, Cloud KMS, Artifact Registry</li>
          <li>FluxCD GitOps layers, preflight gates and render invariants on every PR</li>
          <li>OpenBao + Cloud KMS auto-unseal; Vault proxies for db / AI / notify credentials</li>
          <li>OCI Kafka + Loki/Grafana observability; public status page at <a href="https://status.nacfson.cloud">status.nacfson.cloud</a></li>
        </ul>
      </details>
    </td>
  </tr>
</table>

---

## 💼 Career

<table>
  <tr>
    <td width="120" align="center">
      <a href="https://www.haegin.kr/">
        <img src="https://mma.prnewswire.com/media/1932238/Haegin_Logo.jpg" width="100" alt="HAEGIN logo">
      </a>
    </td>
    <td>
      <h3>HAEGIN</h3>
      <strong>Back End Developer</strong><br>
      Mar 2026 – Present · Full-time<br>
      Seoul, South Korea
      <br><br>
      Backend Operations · Server Programming · Kubernetes · AWS · AX
    </td>
  </tr>
  <tr>
    <td width="120" align="center">
      <a href="https://www.mobirix.com/eng/main/main.html">
        <img src="https://images.igdb.com/igdb/image/upload/t_original/cldtt.jpg" width="100" alt="MOBIRIX logo">
      </a>
    </td>
    <td>
      <h3>MOBIRIX</h3>
      <strong>Game Programmer</strong><br>
      Jan 2025 – Mar 2026 · Full-time<br>
      Seoul, South Korea
      <br><br>
      C# · Unity · Firebase · AWS
    </td>
  </tr>
</table>

---

## 🛠 Tech Stack

### Backend & Infrastructure

<p>
  <img src="https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white">
  <img src="https://img.shields.io/badge/.NET%208-512BD4?style=for-the-badge&logo=dotnet&logoColor=white">
  <img src="https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white">
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white">
  <img src="https://img.shields.io/badge/GKE-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white">
  <img src="https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white">
  <img src="https://img.shields.io/badge/FluxCD-5468FF?style=for-the-badge&logo=flux&logoColor=white">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white">
  <img src="https://img.shields.io/badge/Keycloak-4D4D4D?style=for-the-badge">
  <img src="https://img.shields.io/badge/OpenBao-FFEC6E?style=for-the-badge">
  <img src="https://img.shields.io/badge/Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white">
  <img src="https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white">
  <img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white">
  <img src="https://img.shields.io/badge/Oracle%20Cloud-F80000?style=for-the-badge&logo=oracle&logoColor=white">
</p>

### Development

<p>
  <img src="https://img.shields.io/badge/Unity-000000?style=for-the-badge&logo=unity&logoColor=white">
  <img src="https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black">
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white">
  <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black">
  <img src="https://img.shields.io/badge/Tailscale-242424?style=for-the-badge&logo=tailscale&logoColor=white">
  <img src="https://img.shields.io/badge/Claude%20Code-D97757?style=for-the-badge&logo=anthropic&logoColor=white">
</p>

---

## 🎯 Current Focus

Backend engineering, infrastructure, and reliable production systems — currently running and hardening the GKE platform: observability (Kafka → Loki/Grafana), GitOps release gates, and the public status page at [status.nacfson.cloud](https://status.nacfson.cloud).
