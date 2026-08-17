# ⚡ Bonus Lab – kubectl Aliases Setup

> Stop typing `kubectl` 200 times a day. This bonus lab walks you through setting up productivity aliases for `kubectl` that will make your K8s training (and real-world work) significantly faster.

---

## 🎯 What You'll Learn

* How to set persistent shell aliases in Linux
* The most useful `kubectl` shorthand commands
* How to switch namespaces quickly during lab exercises
* How to verify aliases are loaded correctly

---

## 🖥️ Prerequisites

* A running Linux/macOS machine with `kubectl` installed
* Access to a K8s cluster (minikube / kind / any cluster)
* `bash` or `zsh` shell

---


## 🛠️ Step 1 — Add All Aliases in One Command

Run this entire block in your terminal — it appends all aliases to your shell config and activates them immediately:

```bash
cat <<'EOF' >> ~/.bashrc

# ─── kubectl aliases ───────────────────────────────────────────
alias k='kubectl'
alias kgp='kubectl get pods'
alias kgpa='kubectl get pods -A'
alias kgpw='kubectl get pods -w'
alias kgs='kubectl get svc'
alias kgd='kubectl get deployment'
alias kgn='kubectl get nodes'
alias kgns='kubectl get namespaces'
alias kga='kubectl get all'
alias kgaa='kubectl get all -A'

alias kdp='kubectl describe pod'
alias kdd='kubectl describe deployment'
alias kds='kubectl describe svc'

alias kl='kubectl logs'
alias klf='kubectl logs -f'

alias kex='kubectl exec -it'
alias kaf='kubectl apply -f'
alias kdf='kubectl delete -f'
alias kdel='kubectl delete'

alias kns='kubectl config set-context --current --namespace'
alias kctx='kubectl config current-context'
alias kctxs='kubectl config get-contexts'

alias krr='kubectl rollout restart deployment'
alias krs='kubectl rollout status deployment'
alias krh='kubectl rollout history deployment'

alias kscale='kubectl scale deployment'
alias ktop='kubectl top pods'
alias ktopn='kubectl top nodes'
# ───────────────────────────────────────────────────────────────
EOF

# Apply immediately without restarting terminal
source ~/.bashrc
```

> **macOS users** — replace `~/.bashrc` with `~/.zshrc` if using zsh (default on macOS Monterey+)

---

## ✅ Step 2 — Verify Aliases Loaded

```bash
# Should print: kubectl get pods
type kgp

# Should print: kubectl apply -f
type kaf

# List all k aliases
alias | grep "='kubectl"
```

---

## 📋 Complete Alias Reference

### Get / List Commands

| Alias | Full Command | Description |
|---|---|---|
| `k` | `kubectl` | Base shorthand |
| `kgp` | `kubectl get pods` | List pods in current namespace |
| `kgpa` | `kubectl get pods -A` | List pods in ALL namespaces |
| `kgpw` | `kubectl get pods -w` | Watch pods live (real-time updates) |
| `kgs` | `kubectl get svc` | List services |
| `kgd` | `kubectl get deployment` | List deployments |
| `kgn` | `kubectl get nodes` | List cluster nodes |
| `kgns` | `kubectl get namespaces` | List all namespaces |
| `kga` | `kubectl get all` | Get all resources in namespace |
| `kgaa` | `kubectl get all -A` | Get all resources in all namespaces |

### Describe Commands

| Alias | Full Command | Description |
|---|---|---|
| `kdp` | `kubectl describe pod` | Describe a pod (events, status) |
| `kdd` | `kubectl describe deployment` | Describe a deployment |
| `kds` | `kubectl describe svc` | Describe a service |

### Logs & Exec

| Alias | Full Command | Description |
|---|---|---|
| `kl` | `kubectl logs` | View pod logs |
| `klf` | `kubectl logs -f` | Follow logs live |
| `kex` | `kubectl exec -it` | Interactive shell into a pod |

### Apply & Delete

| Alias | Full Command | Description |
|---|---|---|
| `kaf` | `kubectl apply -f` | Apply a manifest file |
| `kdf` | `kubectl delete -f` | Delete resources from a manifest |
| `kdel` | `kubectl delete` | Delete a resource by type/name |

### Context & Namespace

| Alias | Full Command | Description |
|---|---|---|
| `kns` | `kubectl config set-context --current --namespace` | Switch default namespace |
| `kctx` | `kubectl config current-context` | Show current context |
| `kctxs` | `kubectl config get-contexts` | List all contexts |

### Rollout & Scaling

| Alias | Full Command | Description |
|---|---|---|
| `krr` | `kubectl rollout restart deployment` | Rolling restart |
| `krs` | `kubectl rollout status deployment` | Watch rollout progress |
| `krh` | `kubectl rollout history deployment` | View rollout history |
| `kscale` | `kubectl scale deployment` | Scale replicas |
| `ktop` | `kubectl top pods` | Pod CPU/memory usage |
| `ktopn` | `kubectl top nodes` | Node CPU/memory usage |

---

## 🎓 Step 3 — Practice with the Current Namespace App

Once aliases are set, run these during your lab session:

```bash
# Set attendance as default namespace — do this once at the start of every lab
kns attendance

# Now ALL commands below default to the attendance namespace — no -n flag needed!

# Watch all pods come up
kgpw

# Verify pods are running
kgp

---

## 💡 Pro Tips

**Tip 1 — Always set namespace first**
```bash
kns attendance   # run once — saves typing -n attendance on every command
```

## 🔄 Reload Aliases After Shell Restart

Aliases are permanent once added to `~/.bashrc` — they load automatically on every new terminal session. If for any reason they are missing:

```bash
source ~/.bashrc
```
---

