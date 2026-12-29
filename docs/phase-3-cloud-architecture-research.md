# Phase 3 — Cloud Architecture Research

**Project:** FSDMS Cloud Computing Experiment  
**Research date:** 2026-12-29  
**Status:** Research complete; no cloud VM provisioned

## 1. Research question

Can the experiment combine a Windows desktop, approximately 16 GB of system RAM, an NVIDIA GPU, remote desktop access, and free access without a credit/debit card, using the services in the tutorial?

## 2. What FSDMS has verified

### Google Colab notebook: `FInix.ipynb`

Observed in the user's live Colab session:

- OS: Linux x86_64
- CPU: Intel Xeon reported at 2.00 GHz; 2 logical CPUs exposed
- RAM: 12.67 GB total; 11.07 GB available at inspection time
- Runtime disk: 112.64 GB total; 112.54 GB free at inspection time
- GPU: NVIDIA Tesla T4
- GPU memory: 15,360 MiB reported by `nvidia-smi`; 14.56 GiB reported by PyTorch
- PyTorch CUDA test: passed; CUDA available and a 2048 × 2048 matrix multiplication completed

These values describe this particular runtime allocation; Colab hardware and quotas can vary.

### GitHub Actions Windows runner

Observed from the completed Windows Hardware Report run:

- OS: Windows Server 2025 Datacenter, 64-bit
- CPU: Intel Xeon Platinum 8573C
- CPU allocation: 2 physical cores / 4 logical processors
- Maximum reported clock: 2.30 GHz
- RAM: 15.99 GB
- C: drive: 149.89 GB total; 24.75 GB free at inspection time
- Graphics adapter: Microsoft Hyper-V Video
- No NVIDIA GPU was reported

The Actions runner was a job runner, not a persistent Windows desktop VM. GitHub documents hosted runners as virtual machines for workflow jobs.

## 3. Policy and technical boundaries

### Google Colab free managed runtime

Google's Colab FAQ says free managed runtimes without a positive compute-unit balance may not be used for remote control such as SSH shells or remote desktops. Such activity may be terminated without warning. Colab is intended for interactive notebook compute.

Official source: https://research.google.com/colaboratory/faq.html

### GitHub Actions

GitHub's additional product terms explicitly say Actions must not be used as a remote desktop or to provision remote desktop services. GitHub-hosted runners are designed to run software-project workflows, not to act as persistent desktop computers.

Official sources:
- https://docs.github.com/en/site-policy/github-terms/github-terms-for-additional-products-and-features
- https://docs.github.com/en/actions/concepts/runners/github-hosted-runners

**Conclusion:** Do not attempt to combine a free Colab managed runtime and a GitHub-hosted Actions runner into an RDP service. The tutorial's proposed use conflicts with the published rules of both services.

## 4. Legitimate cloud GPU desktop architecture

A supported cloud workstation normally needs:

1. A provider-managed Windows VM or virtual workstation SKU.
2. A GPU configuration that explicitly supports the intended graphics or compute workload.
3. Supported GPU drivers (for example, compute/CUDA drivers for AI workloads or workstation/GRID drivers for accelerated desktop graphics).
4. An approved remote-access method supplied or permitted by the provider.
5. Billing controls, usage limits, and a clear shutdown process.

A cloud GPU VM can be technically suitable without being free.

### Verified examples of paid infrastructure

- Google Cloud lists NVIDIA T4 GPU attachment pricing at USD $0.35 per GPU-hour on its current accelerator pricing page. This is the GPU charge; VM compute, disks, networking, and other components may add costs.  
  Source: https://cloud.google.com/products/compute/pricing/accelerator-optimized

- Microsoft documents Azure NCasT4_v3 VMs with NVIDIA Tesla T4 GPUs. Its NC4as T4 v3 configuration lists 4 vCPUs and 28 GiB RAM. The cited Azure pricing page lists a Linux NC4as T4 v3 rate of USD $383.98/month for the displayed pricing context; location, OS licensing, storage, networking, and actual usage affect the final cost.  
  Sources:
  - https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/gpu-accelerated/nc-family
  - https://azure.microsoft.com/en-us/pricing/details/machine-learning/

These are examples of real GPU-capable infrastructure, not recommendations to purchase or sign up.

## 5. Free-trial and payment-method reality

- Google Cloud's $300 / 90-day Free Trial requires a valid payment method for verification. It is not a no-card route. Source: https://docs.cloud.google.com/free/docs/free-cloud-features
- Microsoft's Azure free-account signup asks for a phone number and a non-prepaid credit or debit card. Source: https://learn.microsoft.com/en-us/learn/modules/create-an-azure-account/
- AWS says a payment method is not required for most new customers, but it may request one for identity verification. This does not establish that a GPU Windows VM is included free. Source: https://aws.amazon.com/free/free-tier-faqs/

No reviewed official source establishes a persistent Windows + GPU + remote desktop VM that is both free and available with no payment method.

## 6. Architecture choices for FSDMS

| Goal | Appropriate environment | What it does not provide |
|---|---|---|
| Free GPU programming / ML experiments | Google Colab notebook | A remote Windows desktop |
| Windows build and hardware diagnostics | GitHub Actions Windows runner | Persistent RDP or NVIDIA GPU |
| Supported Windows + GPU workstation | Provider-supported paid or institution-funded GPU VM | Guaranteed free/no-card access |

The three environments should remain separate unless a provider explicitly supports the proposed integration.

## 7. Safety and cost controls

- Do not put passwords, API keys, or reusable authentication keys in a public repository or notebook.
- Do not use free-tier notebooks or CI runners as a remote desktop when their terms disallow it.
- Do not activate a billing account, enter payment details, or accept a paid cloud contract as part of this student experiment. Any future paid or institution-funded option must be reviewed and managed by a parent/guardian or the relevant school/organization.
- Before any authorized VM test, establish the maximum budget, region, machine size, shutdown policy, disk-retention policy, and data-handling rules.

## 8. Phase 3 finding

**Finding:** The tutorial demonstrated a creative combination of separate services, but the free-tier remote-desktop use described in the transcript is not a compliant or dependable architecture under the current published rules of Colab and GitHub Actions.

**Current FSDMS result:** Colab T4 compute verified; Windows Actions runner verified; a combined free Windows GPU desktop has not been established.

**Recommended next phase:** Document and test the two supported compute workflows independently, then evaluate any institution-approved or adult-managed GPU workstation only if a legitimate budget and authorization become available.
