---
last_verified: 2026-12-04
tool_version: n/a
sources: []
---

# Runtime enforcement with Tetragon

In the previous lesson you ran Falco and caught a shell being spawned inside a running container — detection, after the fact. Detection tells you something happened; it does not stop it. Tetragon, built on eBPF and Kubernetes-aware, can go further: it can enforce a policy that blocks a matching process execution before it runs. This lesson picks up where Falco left off: you'll apply a TracingPolicy that observes process execution, turn it into an enforcement (blocking) policy, confirm a matched exec is denied, and contrast Tetragon's block-before-it-happens with Falco's alert-after-it-happens.

## What you'll learn

- Apply a Tetragon TracingPolicy that observes process execution.
- Convert that policy into an enforcement (blocking) policy and confirm a matched exec is denied.
- Compare Tetragon enforcement (block before it happens) with Falco detection (alert after it happens).

## Before you start

- [Detect a shell in a container with Falco](../06-policy-secrets-runtime/07-falco-detect-shell.md) — the detection baseline this lesson contrasts against; you'll compare Falco's alert with Tetragon's block.
- A kind cluster with Tetragon installed and its agent pods Running — `kubectl -n tetragon-system get pods` shows the Tetragon pods. See `tetragon/docs/runtime-security-workflow.md` and `tetragon/notes/2026-06-23-install-tetragon-docker-first-events.md` for install and verification steps.
- `kubectl` installed: `kubectl version --client` prints a client version.

## Walkthrough

### 1. Confirm Tetragon is running

```bash
kubectl -n tetragon-system get pods
kubectl -n tetragon-system logs -l app.kubernetes.io/name=tetragon --tail=20 | grep -iE "started|running|ready|listening"
```

You should see: Tetragon agent pods in `Running` state and log lines showing the agent is up and observing the node. If the pods are not running yet, install Tetragon first (see `tetragon/notes/2026-06-23-install-tetragon-docker-first-events.md`).

### 2. Observe process execution with an observe-only policy

Start with a policy that watches exec events without blocking anything. This matches the verified shape in `tetragon/configs/first-tracing-policy-exec-file.yaml`, which watches for `wget` execs:

```yaml
apiVersion: cilium.io/v1alpha1
kind: TracingPolicy
metadata:
  name: observe-wget-exec
spec:
  tracepoints:
  - name: exec
    selectors:
    - matchArgs:
      - index: 0
        type: string
        operator: "Equal"
        values:
        - "/usr/bin/wget"
```

```bash
kubectl apply -f tetragon/configs/first-tracing-policy-exec-file.yaml
kubectl get tracingpolicy
kubectl run test-wget --image=busybox --rm -i -- wget -qO- http://127.0.0.1:1 || true
kubectl -n tetragon-system logs -l app.kubernetes.io/name=tetragon --tail=50 | grep -iE "wget|exec"
```

You should see: the policy appears under `kubectl get tracingpolicy`, and after the `wget` attempt the Tetragon agent logs contain an exec event for `wget` with pod context. Tetragon saw the execution — but it did not stop it.

### 3. Enforce: block the matched exec

Tetragon can enforce a TracingPolicy by denying a matched process execution instead of merely recording it — this is the difference between Falco's alert-after-the-fact and Tetragon's block-before-it-happens. The enforcement block is added to the policy spec; the exact enforcement field names vary between Tetragon releases, so confirm the shape for your installed version against the Tetragon project documentation before applying enforcement on a shared cluster.

Here is an illustrative blocking policy built on the verified observe-only exec tracepoint:

```yaml
apiVersion: cilium.io/v1alpha1
kind: TracingPolicy
metadata:
  name: block-wget-exec
spec:
  tracepoints:
  - name: exec
    selectors:
    - matchArgs:
      - index: 0
        type: string
        operator: "Equal"
        values:
        - "/usr/bin/wget"
  enforcement:
    - action: DENY   # illustrative — confirm the exact enforcement schema against Tetragon's docs for your release
```

```bash
kubectl apply -f tetragon/configs/first-tracing-policy-exec-file.yaml   # keep the observe policy for comparison
kubectl get tracingpolicy | grep block-wget-exec
kubectl run test-blocked --image=busybox --rm -i -- wget -qO- http://127.0.0.1:1 ; echo "exit=$?"
kubectl -n tetragon-system logs -l app.kubernetes.io/name=tetragon --tail=50 | grep -iE "deny|enforce|block"
```

You should see: `kubectl get tracingpolicy` lists both policies, the `wget` attempt returns a non-zero exit / is denied rather than fetching the page, and the agent log shows an enforcement/deny event for `wget`. The exec never completed — Tetragon blocked it before it ran.

### 4. Compare with Falco detection

| | Falco (previous lesson) | Tetragon (this lesson) |
|---|---|---|
| What it does | Alerts after a shell spawns | Blocks the matched exec before it runs |
| Timing | Detection, after the fact | Enforcement, before it happens |
| Outcome | Log entry + alert for investigation | Exec denied; process never starts |

Use Falco when you want to know something happened; use Tetragon enforcement when you want to stop it. They complement each other: Tetragon blocks known-bad executions, while Falco flags anything that still gets through for investigation.

## Exercise

Working alone, against the running Tetragon agent:

1. Write a TracingPolicy that enforces (blocks) exec of one binary of your choice — start from the observe-only exec policy and add enforcement.
2. Apply it and confirm the policy appears under `kubectl get tracingpolicy`.
3. Try to run the blocked binary from a test pod — confirm the exec is denied.
4. Run the same scenario against Falco (from the previous lesson) and note that Falco alerts on the spawn while Tetragon blocks the exec.

Do not paste the solution into the lesson file.

## Check your work

```bash
kubectl get tracingpolicy | grep <your-policy-name>
kubectl run test-blocked --image=busybox --rm -i -- <blocked-binary> ; echo "exit=$?"
kubectl -n tetragon-system logs -l app.kubernetes.io/name=tetragon --tail=50 | grep -iE "deny|enforce|block"
```

Expected: `kubectl get tracingpolicy` lists your policy; the blocked binary returns a non-zero exit and is denied; the agent log shows an enforcement/deny event for the blocked exec. Falco, by contrast, would have logged an alert after the spawn rather than preventing it.

## Common mistakes

- **Enforcement only affects new executions.** A process already running when you apply the policy is not stopped; enforcement applies to execs that happen after the policy is applied.
- **Don't block your own admin tooling.** Blocking `bash`/`sh` cluster-wide can lock you out of debugging; scope the policy to a test namespace or a single binary.
- **Observe before you enforce.** Run the observe-only policy first to confirm Tetragon sees the exec, then add enforcement — otherwise you may block legitimate activity without knowing why.

## Next

[Learning path — all lessons](../../00_index/learning-path.md)
