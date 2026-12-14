# Namaste, I'm Nookireddi Dileep 👋

### Senior Linux & HPC Infrastructure Engineer → OpenShift & Kubernetes Platform Engineering

I've spent 13+ years keeping enterprise infrastructure running: RHEL fleets on a VMware-based private cloud, DR fire drills, CVE remediation,
and HPC — including helping build a **16 TFLOPS cluster and its data center from scratch**.
I'm taking that production discipline to **OpenShift and Kubernetes**, and every lab I do is written up like a real ticket: problem, root cause, fix, prevention.

![RHCSA](https://img.shields.io/badge/Red_Hat-RHCSA-EE0000?logo=redhat&logoColor=white)
![RHCE](https://img.shields.io/badge/Red_Hat-RHCE-EE0000?logo=redhat&logoColor=white)
![NVIDIA](https://img.shields.io/badge/NVIDIA-AI_Infrastructure_%26_Operations_Associate-76B900?logo=nvidia&logoColor=white)
![OpenShift](https://img.shields.io/badge/OpenShift-4.x_labs-EE0000?logo=redhatopenshift&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-CKA_track-326CE5?logo=kubernetes&logoColor=white)

---

## The roadmap behind every repo

<img src="assets/linux-internals-to-ai-infra.png" alt="Platform engineer's skill stack: 1 Linux kernel, 2 Containers, 3 Kubernetes, 4 OpenShift, 5 Platform engineering, 6 AI infrastructure, built bottom-up" width="560">

Every repo below covers part of this stack: **kubernetes-labs** → layers 1–3 · **openshift-lab-records** → layers 4–5 · **project-arohan-ai** → layer 6 · **infra-automation-lab** → automation across all six.

---

## 🔧 Featured work

| Repo | What you'll find |
|---|---|
| [**openshift-lab-records**](https://github.com/NookireddiDileep/openshift-lab-records) | **OpenShift 4.x, written up like real tickets:** 23 Jira-style stories, 4 RCAs, 14 hands-on break-fix drills and 13 runbooks on a multi-node cluster: Routes & Ingress, SCC / `restricted-v2`, PV/PVC & StatefulSets, HPA under load, blue-green & canary, builds and registries. Plus a **77-scenario break-fix bank**, an OpenShift architecture guide, a 176-term quick reference, an `oc` command bank and an L2/L3 operations playbook. **Now adding:** DO280 cluster-admin stories, EX280 deep dives, GitOps with Argo CD and an architect track. CI-checked. |
| [**kubernetes-labs**](https://github.com/NookireddiDileep/kubernetes-labs) | **Kubernetes from the kernel up.** 🆕 **[Container internals](https://github.com/NookireddiDileep/kubernetes-labs/tree/main/06-container-internals):** a 4-picture beginner path, then 7 labs where I build a container by hand (namespaces, cgroups v2 and the OOM killer, overlayfs, veth/bridge/NAT), find every piece inside a real one, break its security (capabilities, `--privileged`, user namespaces) and test ports, logs, volumes and signals, each with real output and an RCA. Plus **13 labs and 9 troubleshooting scenarios** on my own K3s cluster. Next: live-outage drills, Helm, cluster internals. |
| [**infra-automation-lab**](https://github.com/NookireddiDileep/infra-automation-lab) | **11 daily ops labs so far** (patch-window drift, disk-full triage, pod triage, Pending-pod classifier, TLS expiry audit, node-pressure eviction, PVC Pending, upgrade gates, time-sync drift…), each solved in **Bash, Ansible, Python and Go** against the same golden tests in CI. |
| [**project-arohan-ai**](https://github.com/NookireddiDileep/project-arohan-ai) | **AI infrastructure track.** Lab 01 ✅: Prometheus-based workload reliability on Kubernetes (SLI, alert, failure injection, recovery). Runbooks written for LLM inference reliability, GPU scheduling, GPU cluster operations, eBPF and an LLM gateway on OpenShift, plus deep notes on Linux internals, Kubernetes scheduling to GPU gangs, and AI inference. |

**Start with:** [Container internals Lab 02 – where exit code 137 really comes from](https://github.com/NookireddiDileep/kubernetes-labs/blob/main/06-container-internals/labs/lab-02-cgroups-oom-killer/README.md) · [RCA-003 – app unreachable via Route, three faults](https://github.com/NookireddiDileep/openshift-lab-records/blob/main/rca/RCA-003-route-unreachable-three-faults.md) · [RCA-004 – CrashLoopBackOff under random-UID SCC](https://github.com/NookireddiDileep/openshift-lab-records/blob/main/rca/RCA-004-image-tag-and-root-only-httpd.md)

---

## 🩺 How I troubleshoot

1. **Scope the blast radius** — what's broken, for whom, since when.
2. **Walk the path layer by layer** — Route → Service → Endpoints → Pod → container → node — and prove each hop instead of guessing.
3. **Fix the cause, not the symptom** — then verify with the same check that showed the failure.
4. **Write it down** — root cause, fix and prevention, so the next person (or me) is faster.

---

## 🧰 Skills

| | |
|---|---|
| **Production (13+ yrs)** | RHEL lifecycle · patching & CVE/RHSA remediation · DR/ER fire drills · lift-and-shift · VMware (vCenter / guest) · Veeam · ITIL change & incident · CrowdStrike, Rapid7, Dynatrace agents · HPC: InfiniBand, FC/RAID storage, rack & DC build |
| **Hands-on labs** | OpenShift 4.x administration · Kubernetes · **container internals** (namespaces, cgroups v2, overlayfs, veth/bridge/NAT, runc/containerd/CRI-O, capabilities/seccomp/AppArmor) · Podman & images · Routes / Ingress · storage & StatefulSets · HPA · release strategies · Prometheus alerting basics · Bash · Ansible |
| **Learning next** | Helm · Argo CD / GitOps · Grafana · Terraform · GPU Operator on Kubernetes |

**Certifications:** RHCSA · RHCE · NVIDIA-Certified Associate: AI Infrastructure & Operations · Intel InfiniBand Associate

---

## 🧭 Where I'm heading

**Now:** OpenShift / Kubernetes platform engineering — Red Hat OpenShift track (DO180 → DO322) toward **EX280**, plus **CKA**.

**Next:** AI infrastructure — running GPU and HPC-style workloads on Kubernetes at scale, where my HPC background meets cloud-native platforms.

---

## 📫 Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Nookireddi_Dileep-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/nookireddi-dileep-46307a19/) · Bengaluru, India

🟢 **Open to OpenShift / Kubernetes platform engineering roles.**
