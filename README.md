# GCP & AWS Landing Zone Examples

Practical landing zone examples for regulated and growing organizations, on
Google Cloud and on AWS — built and validated with
[Merlin Studio](https://app.merlin-studio.cloud). GCP examples are
[Cloud Foundation Fabric FAST](https://github.com/GoogleCloudPlatform/cloud-foundation-fabric/tree/master/fast)
configuration (currently **v60.0.0**); AWS examples are
[Landing Zone Accelerator](https://github.com/awslabs/landing-zone-accelerator-on-aws)
configuration, most with an OpenTofu, CDK or tfvars twin.

> 🆓 **Merlin is now open — no signup, no email.** Guest mode lets you
> start designing your own landing zone instantly.
> **[Open Merlin →](https://app.merlin-studio.cloud)**

✉️ **Questions about these examples, or need one shaped for your organization?** Write to [intentarcha@gmail.com](mailto:intentarcha@gmail.com?subject=gcp-aws-landing-zone-examples) — questions, corrections and requests are all welcome.

🏢 **Want Merlin Studio inside your own Google Cloud?** It can be installed in your organization's own GCP environment. Write to [intentarcha@gmail.com](mailto:intentarcha@gmail.com?subject=Merlin%20Studio%20in%20our%20own%20Google%20Cloud) to arrange it.

## GCP examples

### FAST landing zones (Fabric v60)

| Scenario | Compliance | Profile | Regions |
|----------|------------|---------|---------|
| [US Federal Agency](https://github.com/Merlin-Studio/GCP-US-Federal-Agency-Example) | FedRAMP, NIST 800-53, SOC 2, SOX | Advanced | us-central1 · us-east1 |
| [EU Bank](https://github.com/Merlin-Studio/GCP-PCI-EUCS-Bank-Example) | PCI DSS, ISO 27001, EUCS, GDPR, CIS | Advanced | europe-west9 · europe-west4 |
| [Financial Services (US)](https://github.com/Merlin-Studio/GCP-Financial-Services-Example) | SOC 2, PCI DSS, NIST 800-53, SOX | Standard | us-central1 · us-east4 |
| [EU Enterprise](https://github.com/Merlin-Studio/GCP-EU-Enterprise-Example) | ISO 27001, GDPR, NIS2 | Standard | europe-west1 · europe-west4 |
| [Healthcare](https://github.com/Merlin-Studio/GCP-Healthcare-Example) | HIPAA, SOC 2, CIS | Standard | us-east1 · us-west1 |

Each of these repositories holds the complete Merlin output: FAST YAML datasets for
0-org-setup, 1-vpcsc, 2-networking, 2-security and 2-project-factory, a
2-security-edge Terraform stage (Cloud Armor), a security
scorecard that passes only what the bundle builds, validation warnings, an
architecture diagram and a deployment guide. All five were regenerated on
2026-12-01, and every stage plans against Fabric v60.0.0.

### Landing zone and the workloads on it

| Example | What it shows |
|---------|---------------|
| [Vertex AI RAG, GKE and Cloud SQL on one estate](https://github.com/Merlin-Studio/GCP-Terraform-Vertex-AI-RAG-GKE-Examples) | One fictional company end to end: the FAST landing zone (ISO 27001, GDPR, CIS, NIS2), two departments, and the workloads that run on it: Vertex AI RAG, services on a shared GKE cluster, Cloud Run with private Cloud SQL, MySQL to Cloud SQL migration |

### Smaller foundations (tfvars)

| Scenario | Compliance | Profile |
|----------|------------|---------|
| [Startup](https://github.com/Merlin-Studio/GCP-Startup-Example) | CIS GCP Benchmarks | Simple |
| [SOC 2 SaaS](https://github.com/Merlin-Studio/GCP-SOC2-SaaS-Example) | SOC 2, CIS | Standard |

## AWS examples

| Scenario | Compliance | Profile | Formats |
|----------|------------|---------|---------|
| [EU Bank](https://github.com/Merlin-Studio/AWS-PCI-EUCS-Bank-Example) | PCI DSS, ISO 27001, EUCS, GDPR, CIS | Advanced | LZA · OpenTofu |
| [SOC 2 + PCI SaaS](https://github.com/Merlin-Studio/AWS-SOC2-PCI-SaaS-Example) | SOC 2, PCI DSS, ISO 27001, CIS | Standard | LZA · OpenTofu |
| [US Federal Agency](https://github.com/Merlin-Studio/AWS-US-Federal-Agency-Example) | FedRAMP Moderate / High, NIST 800-53 | Advanced | LZA |
| [EU Enterprise](https://github.com/Merlin-Studio/AWS-EU-Enterprise-Example) | GDPR, EUCS, NIS2 | Advanced | LZA · CDK |
| [Financial Services](https://github.com/Merlin-Studio/AWS-Financial-Services-Example) | PCI DSS, SOX, CIS | Standard | OpenTofu · tfvars |
| [Healthcare](https://github.com/Merlin-Studio/AWS-Healthcare-Example) | HIPAA, SOC 2, CIS | Standard | LZA · OpenTofu |
| [Startup](https://github.com/Merlin-Studio/AWS-Startup-Example) | CIS | Simple | LZA · tfvars |

The EU Bank and SOC 2 + PCI SaaS examples are regenerated for Landing Zone
Accelerator 1.17.1 and pass its own configuration validator; the others are
next.

---

## What are FAST and LZA?

[Cloud Foundation Fabric FAST](https://github.com/GoogleCloudPlatform/cloud-foundation-fabric/tree/master/fast)
is Google's reference framework for GCP landing zones;
[Landing Zone Accelerator](https://github.com/awslabs/landing-zone-accelerator-on-aws)
is AWS's. Both are driven by configuration files, and these examples provide
ready-to-use configuration for regulated and complex scenarios.

Merlin Studio implements the Compiled AI paradigm: LLMs at build time, deterministic code at runtime. This makes generated artifacts auditable and reproducible — properties that direct LLM generation can't provide.

Article: [Compile-Time AI for GCP Landing Zones](https://medium.com/google-cloud/compile-time-ai-for-gcp-landing-zones-2555560fbd2f).

---

## Try it on your own scenario

These examples were generated by Merlin from real-world requirements.
You can do the same — describe your own context (industry, compliance,
scale) and Merlin will produce a deployment-ready FAST or LZA configuration.

**[Open Merlin Studio →](https://app.merlin-studio.cloud)** — free, no
signup, no email. Guest mode gives you the full Discovery → Configuration
→ Generation flow.

Merlin now also builds what runs on the landing zone: 25 workload archetypes, four of them shown end to end in [a complete example](https://github.com/Merlin-Studio/GCP-Terraform-Vertex-AI-RAG-GKE-Examples).

---

✉️ Questions or feedback: [intentarcha@gmail.com](mailto:intentarcha@gmail.com?subject=gcp-aws-landing-zone-examples)

🏢 Merlin Studio can be installed in your own Google Cloud environment — [intentarcha@gmail.com](mailto:intentarcha@gmail.com?subject=Merlin%20Studio%20in%20our%20own%20Google%20Cloud).

⭐ If this saved you time, a star helps others find it.
