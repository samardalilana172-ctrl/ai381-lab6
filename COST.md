# COST.md · AI381 churn API and LLM

Approximate list prices in USD for West Europe, rounded for teaching. Re-check the Azure pricing calculator before you quote a number: prices and free grants change.

## Lab 3 and 4: Azure Container Apps (consumption plan, scale to zero)

| Item | Usage in a teaching week | Cost |
|---|---|---|
| churn-api, 0.5 vCPU / 1 GiB, about 5 active hours per week | about 9,000 vCPU-seconds and 18,000 GiB-seconds | inside the monthly free grant (180,000 vCPU-s, 360,000 GiB-s, 2M requests) |
| Log Analytics, 30-day retention | under 0.5 GB per month | about $1 |
| Storage account for Terraform state | a few KB | under $0.10 |
| **Total per month** | | **about $1** |

## Lab 5: the same deployment on AKS (estimate only: students do not create AKS)

| Item | Choice | Approximate monthly cost |
|---|---|---|
| Control plane | AKS Free tier (no uptime SLA) | $0 |
| Nodes | 2 × Standard_B2s (2 vCPU, 4 GiB), always on, 730 h | about $60–70 |
| Managed disks | 2 × 32 GB Standard SSD (OS) | about $5 |
| Load balancer + public IP | Standard | about $20 |
| Monitoring | Managed Prometheus + Grafana, small | about $10–20 |
| **Total per month** | | **about $95–115** |

## What this tells us

- A small, spiky API costs about 100 times less on Container Apps with scale to zero than on an always-on AKS cluster.
- AKS starts to pay off with many services, steady traffic, or needs that Container Apps cannot meet (custom operators, GPUs, service mesh).
- The biggest saving on AKS would be the cluster autoscaler plus spot nodes for non-critical work.

## Lab 6: the LLM (Qwen2.5:3B on Ollama)

The selected model is qwen2.5:3b, running on CPU.

### Laptop benchmark results (Part 1)

| Concurrency | TTFT median (s) | TTFT worst (s) | Tokens/s |
|---|---:|---:|---:|
| 1 | 0.22 | 0.28 | 4.7 |
| 4 | 37.34 | 37.67 | 5.4 |

Cost while running: Electricity only, approximately $0.

### Codespaces benchmark results (Part 2, Option B)

The Docker image was pulled from GHCR and run inside GitHub Codespaces with limits of 2 vCPU and 4 GiB RAM.

| Concurrency | TTFT median (s) | TTFT worst (s) | Tokens/s | Cost per 1M tokens |
|---|---:|---:|---:|---:|
| 1 | 0.21 | 0.22 | 4.9 | $12.36 |
| 4 | 15.87 | 37.68 | 5.4 | $11.10 |

Hourly cost assumption: $0.216/hour.

Cost per million tokens is calculated as:

`0.216 / (tokens per second × 3600) × 1,000,000`

### Comparison and reflection

- At concurrency 1, the Codespaces run achieved 4.9 tokens/s compared with 4.7 tokens/s on the laptop.
- At concurrency 4, both environments achieved 5.4 tokens/s.
- The Codespaces run showed a lower median TTFT at concurrency 4, but the worst TTFT remained high at 37.68 seconds.
- The benchmark assumes an hourly server cost of $0.216. Actual Codespaces billing may differ from this teaching estimate.
- A hosted API may be cheaper when usage is low or intermittent, because there is no need to keep a server running. Running your own server can become more economical with sustained high usage, depending on hardware and operating costs.

Note: The Codespaces benchmark uses resource limits to simulate the requested 2 vCPU / 4 GiB configuration. It is not an Azure Container Apps deployment or a benchmark performed on a physical laptop.