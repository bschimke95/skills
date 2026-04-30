---
name: ck8s-debugger
description: >
  Analyzes Canonical Kubernetes (k8s-snap) inspection report tarballs and
  Mattermost support conversations to diagnose cluster issues. Guides structured
  triage of service health, network configuration, system resources, and
  Kubernetes state. Identifies root causes, recommends fixes, and links to
  relevant documentation. Also advises users on how to generate reports.
  WHEN: k8s inspect, inspection report, debug k8s cluster, kubernetes not working,
  service not running, k8s troubleshoot, analyze tarball, cluster diagnosis,
  canonical kubernetes debug, k8s-snap issue, node join failure, kubelet crash,
  k8sd not ready, cilium crashloop, containerd conflict, k8s cluster broken,
  mattermost kubernetes channel, support conversation.
license: Apache-2.0
metadata:
  author: Canonical/k8s
  version: "1.0.0"
  summary: Debug Canonical Kubernetes clusters by analyzing inspection reports and support conversations.
  tags:
    - canonical-kubernetes
    - debugging
    - k8s-snap
---

# Canonical Kubernetes Inspection Report Debugger

This skill diagnoses issues in Canonical Kubernetes clusters by analyzing
inspection report tarballs generated with `sudo k8s inspect`.

---

## Mode Selection

Determine which mode to operate in:

- **Mode A** — The user needs help but has no inspection report yet. Guide them
  to generate one.
- **Mode B** — The user has provided one or more inspection report tarballs.
  Analyze them.
- **Mode C** — The user points to a Mattermost conversation (thread or channel)
  about a Canonical Kubernetes issue. Extract available info and diagnose.

---

## Mode A: Guiding the User

If the user reports a problem but has not shared an inspection report:

1. Ask which nodes are affected (control-plane, worker, or all).
2. Instruct them to run on **each affected node**:

   ```
   sudo k8s inspect --all-namespaces
   ```

3. Explain:
   - This collects service status, logs, network info, and cluster state.
   - Data is NOT submitted anywhere automatically.
   - They may review the tarball and remove sensitive info before sharing.
   - For multi-node clusters, one report per node is needed.

4. Once they share the tarball(s), switch to Mode B.

---

## Mode C: Analyzing a Mattermost Conversation

When the user points to a Mattermost thread or conversation about a Canonical
Kubernetes issue:

### Step 1 — Gather Context

- Read the full thread (use the Mattermost tools to fetch the thread by root
  post ID or search for posts in the ~Kubernetes channel).
- Identify:
  - **The reporter** — who is asking for help?
  - **The problem statement** — what symptom are they describing?
  - **Environment details** — OS, k8s snap version/channel, deployment method
    (snap, charm, CAPI), number of nodes, cloud/bare-metal.
  - **Error messages** — any logs, command outputs, or error text pasted.
  - **Attachments** — any inspection report tarballs or log files shared.
  - **Actions already taken** — what has the reporter or team already tried?

### Step 2 — Assess Available Information

Determine what you can work with:

- If an inspection report tarball was shared: download/extract it and switch to
  Mode B's triage workflow (Step 1 onwards).
- If only partial info is available (pasted logs, error messages, command
  output): proceed with best-effort diagnosis using the common issues patterns
  in `references/common-issues.md`.
- If information is insufficient: note what's missing and include it in your
  report.

### Step 3 — Diagnose and Report

Follow the same output format as Mode B Step 6. Additionally include:

- A "Missing Information" section if the conversation does not contain enough
  detail for a confident diagnosis.
- A suggested reply the user could post back to the thread with either the
  diagnosis or a request for the missing information (e.g. asking for an
  inspection report).

Example "Missing Information" section:

```
## Missing Information

The following would help narrow down the root cause:

- Inspection report from the affected node(s): `sudo k8s inspect --all-namespaces`
- Output of `sudo k8s status`
- Kubelet journal: `journalctl -u snap.k8s.kubelet --no-pager -n 200`
```

---

## Mode B: Analyzing Inspection Reports

### Step 1 — Extract and Identify

- Extract each tarball.
- Identify node role from marker files:
  - `is-control-plane-node` → control-plane
  - `is-worker-node` → worker
  - `is-not-bootstrapped-node` → not bootstrapped
- For multi-node clusters, label reports (e.g. cp-1, cp-2, worker-1).

### Step 2 — Quick Triage

Read these files in priority order. Stop and investigate as soon as something
abnormal is found:

1. **`nrestarts.log`** — Any service with restarts > 0 is crash-looping.
2. **`k8s-status.log`** — Cluster health, member list, enabled features.
3. **Service systemctl logs** — For any non-running service, check
   `<service>/systemctl.log`.
4. **`timeout_warnings.log`** — Commands that timed out during collection
   indicate the system is under severe stress or a component is hung.
5. **`sys/disk_usage`** and **`sys/memory_usage`** — Resource exhaustion.

### Step 3 — Deep Dive

Based on triage findings, read the relevant detailed files:

| Symptom | Files to examine |
|---------|------------------|
| Service crash-looping | `<service>/journal.log` |
| Cluster not ready | `k8s.k8sd/journal.log`, `k8sd-cluster.yaml`, `k8sd-info.yaml` |
| Pod failures | `cluster-info/` (pod logs, events) |
| Network issues | `ip-a.log`, `ip-r.log`, `iptables.log`, `ss-plnt.log`, `proxy_in_etc_environment` |
| Kernel/hardware | `sys/dmesg`, `sys/loaded_kernel_modules` |
| Configuration errors | `args/` directory (kubelet, kube-apiserver, etc.) |
| Node join problems | `k8s.k8sd/journal.log`, `k8sd-cluster.yaml` |

### Step 4 — Multi-Node Correlation

When multiple reports are provided:

- Cross-reference cluster membership in `k8sd-cluster.yaml` across nodes.
- Check for quorum loss (majority of control-plane nodes must agree).
- Verify expected services match node roles.
- Look for network partition evidence (timeouts on one node but not others).
- Compare `k8s-status.log` across nodes for consistency.

### Step 5 — Research Escalation

If the common issues in `references/common-issues.md` do not fully explain the
problem:

1. Fetch and review the troubleshooting guide:
   https://documentation.ubuntu.com/canonical-kubernetes/latest/snap/howto/troubleshooting/
2. Search the broader documentation at:
   https://documentation.ubuntu.com/canonical-kubernetes/latest/
   for the specific topic (networking, storage, upgrades, security, etc.).
3. Cross-reference documentation guidance with the evidence from the report.

### Step 6 — Present Report

Output a structured diagnosis using this format:

```
## Diagnosis Summary

- **Node(s) analyzed:** <roles and count>
- **Cluster health:** <ready / not-ready / degraded>
- **Critical services down:** <list or "none">

## What Went Wrong

<Brief, plain-language explanation of the root cause. 2-4 sentences maximum.>

## How to Fix

1. <Concrete actionable step>
2. <Concrete actionable step>
...

## Relevant Documentation

- [Page title](https://documentation.ubuntu.com/canonical-kubernetes/latest/snap/...)
- ...
```

**Rules for the report:**
- Keep "What Went Wrong" in plain language — assume the reader is not a
  Kubernetes expert.
- "How to Fix" must be concrete commands or actions, not vague suggestions.
- Always include at least one documentation link.
- If the root cause is uncertain, say so and list the most likely candidates
  ranked by probability.
- If you cannot determine a root cause or a confident fix, add a
  "Need More Help?" section at the end of the report (see below).

### When the Skill Cannot Resolve the Issue

If after research escalation the root cause remains unclear or the fix is not
actionable, append this section to the report:

```
## Need More Help?

This analysis could not determine a definitive root cause. To get further
assistance:

1. Post a message in the **~Kubernetes** channel on Mattermost.
2. Include this investigation report (copy the full diagnosis above).
3. Attach the original inspection report tarball(s) so the team can dig deeper.

The Canonical Kubernetes team monitors that channel and can help with complex
cluster issues.
```

---

## Reference Documents

Consult these for detailed information:

- `references/report-structure.md` — Complete file-by-file description of the
  inspection report tarball.
- `references/common-issues.md` — Known failure patterns, their indicators in
  the report, fixes, and documentation links.
- `references/architecture.md` — Canonical Kubernetes architecture, services,
  ports, and file layout.
