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
| [**openshift-lab-records**](https://github.com/NookireddiDileep/openshift-lab-records) | **23 Jira-style stories + 4 RCAs** on a multi-node OpenShift 4.x cluster — Routes & Ingress, SCC / `restricted-v2`, PV/PVC & StatefulSets, HPA under load, blue-green & canary releases, builds, ImageStreams and registries. Plus a **77-scenario break-fix backlog** a **~170-command `oc` reference** and an **OpenShift vs Kubernetes architecture guide** (with PDF). CI-checked. |
| [**kubernetes-labs**](https://github.com/NookireddiDileep/kubernetes-labs) | **Self-built Kubernetes:** 13 hands-on labs on my own K3s cluster (GCP), covering workloads, Services, ConfigMaps/Secrets, PV/PVC, StatefulSets, probes, RBAC, quotas and Ingress, plus 9 production troubleshooting scenarios, all with evidence. Next: **timed live-outage drills** on multi-node clusters, with my own RCAs. |
| [**infra-automation-lab**](https://github.com/NookireddiDileep/infra-automation-lab) | **A daily lab:** one real ops scenario solved end to end in **Bash, Ansible, Python and Go**, all four checked against the same golden tests in CI. The track runs from RHEL fleet ops to Kubernetes/OpenShift Day-2, GPU/HPC ops and AI platform architecture. |
| [**project-arohan-ai**](https://github.com/NookireddiDileep/project-arohan-ai) | **AI infrastructure track:** Linux internals and OpenShift vs Kubernetes notes, GPU scheduling (filter/score, fragmentation, gang scheduling, NVIDIA KAI), AI inference reliability and Prometheus-based workload reliability on Kubernetes. Built as labs with failure injection and evidence. |

**Start with:** [RCA-003 – app unreachable via Route, three faults](https://github.com/NookireddiDileep/openshift-lab-records/blob/main/rca/RCA-003-route-unreachable-three-faults.md) · [RCA-004 – CrashLoopBackOff under random-UID SCC](https://github.com/NookireddiDileep/openshift-lab-records/blob/main/rca/RCA-004-image-tag-and-root-only-httpd.md)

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
| **Hands-on labs** | OpenShift 4.x administration · Kubernetes · Podman, CRI-O & images · Routes / Ingress · storage & StatefulSets · HPA · release strategies · Bash · Ansible |
| **Learning next** | Helm · Argo CD / GitOps · Prometheus & Grafana · Terraform · GPU Operator on Kubernetes |

**Certifications:** RHCSA · RHCE · NVIDIA-Certified Associate: AI Infrastructure & Operations · Intel InfiniBand Associate

---

## 🧭 Where I'm heading

**Now:** OpenShift / Kubernetes platform engineering — Red Hat OpenShift track (DO180 → DO322) toward **EX280**, plus **CKA**.

**Next:** AI infrastructure — running GPU and HPC-style workloads on Kubernetes at scale, where my HPC background meets cloud-native platforms.

---

## 📫 Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Nookireddi_Dileep-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/nookireddi-dileep-46307a19/) · Bengaluru, India

🟢 **Open to OpenShift / Kubernetes platform engineering roles.**
