# Week 8 Lab: Security Hardening and Shifting Left

## What you'll be able to do after this lab

- Explain hardening and shift left, and say where in your delivery loop each one applies
- Find what your VM exposes: open ports, who can read your secrets, and what runs as root
- Harden the web app and the database through the pipeline: a non-root user, no privilege escalation, resource limits, and a NetworkPolicy
- Add a security scan to the deploy gate that runs on pull requests, and make GitHub refuse to merge when it fails
- Make the deploy script wait for a person before it deletes anything
- Watch each of those layers stop a bad change

Week 7 ended with a loop that carries a change from a merged pull request to your cluster without anyone typing a command. That loop is only as safe as what goes into it and what it is allowed to do. Weeks 4, 5 and 7 each ended with a list of things left open. This week closes three of them: the web container runs as root with no limits and no network rules, a red check does not stop a merge, and nothing asks a person before a deploy deletes something.

Your repository stays public, and this week's gate, script and cron job keep running. You will change all three.

---

## Quick Reference: Terms You'll See in This Lab

| Term | What it means |
| --- | --- |
| **Hardening** | Reducing what an attacker could do on a system, by removing what it does not need and locking down what remains. |
| **Shift left** | Moving a check earlier in the path from idea to running system, so a problem is found while it is cheap to fix. |
| **Attack surface** | Everything an attacker could try to reach or use: open ports, readable files, running services, accounts. |
| **Least privilege** | Giving a process, user or pod only the access it needs for its job, and nothing else. |
| **Security context** | Kubernetes settings on a pod or container that control which user it runs as and what it is allowed to do. |
| **Resource limit** | A cap on the CPU and memory a container may use, so one runaway pod cannot starve the VM. |
| **NetworkPolicy** | A Kubernetes rule about which pods may open connections to which other pods. Without one, every pod can reach every other pod. |
| **Policy as code** | Security rules written as a file a tool checks automatically, so the rule is reviewed and versioned like any other change. |
| **Ruleset** | GitHub settings for a branch, such as requiring a pull request and passing checks before anything merges. |

---

## Before You Begin

> **How to run the command blocks in this lab.** Paste each block into the terminal in VS Code, not into an editor tab or the New File box. Each line should run on its own and print its own output. Two things go wrong often:
>
> - A command prints a screen of help text, or an error that names the next command, such as `git branch --show-current git log`. Your lines were joined into one. Run them again one at a time.
> - A command keeps running until you press `Ctrl+C`, such as `tail -f` or anything with `--watch`. Stop it with `Ctrl+C` before you run the next block.

Pick up where Week 7 left off. SSH or reconnect through VS Code, then confirm the stack and the delivery loop are running:

```
kubectl get pods
kubectl get pods --namespace monitoring
tail -n 3 ~/deploy.log
```

`web` and `db` should be `Running`, and so should the three Prometheus pods. The last lines of the log should say `up to date`. If you see `BLOCKED`, `SKIPPED` or `FAILED` lines, fix those using Week 7 first.

Start from a clean repository:

```
cd ~/inet4031-<your-username>
git checkout master
git pull origin master
git status
```

`git status` should end with `nothing to commit, working tree clean`.

Create a new Google Doc for Week 8, same as previous weeks.

> **Discussion Q1:** List three different ways someone other than you could end up running code or commands on your VM or your cluster right now. For each, say which part of the setup you built would have to fail first.

---

## Part 1: Two Ideas, One Loop

**Hardening** limits the damage when something goes wrong. A container that runs as an ordinary user, cannot gain extra power, and can only talk to the one thing it needs gives an attacker much less to work with, even if the app has a flaw.

**Shifting left** makes it less likely that something goes wrong. Picture your loop as a line running left to right: a pull request, a merge, the gate, the deploy, the running cluster. The further right a problem is found, the more it costs to fix. A bad setting caught in a pull request never reaches the cluster at all.

Here is your loop with one control for each stage, and the Part where you build it:

| Stage | What can go wrong | Control this week |
| --- | --- | --- |
| Pull request | An insecure setting is proposed | Security scan in the gate (Part 4) |
| Merge | A red check is ignored | Ruleset that requires the checks (Part 6) |
| Deploy | A valid but destructive change is applied unattended | Approval step for deletions (Part 5) |
| Cluster and VM | A compromised pod or a curious user can do too much | Non-root, limits, NetworkPolicy (Part 3), private files (Part 2) |

No single row is enough. A scan only finds what its rules look for, and a ruleset can be deleted by whoever owns the repository. The point of having all of them is that a bad change has to get past each one.

> **Discussion Q2:** Pick one control from the table. Say what it prevents, what it costs you (time, convenience, or something else), and what it still leaves open.

---

## Part 2: Look Before You Lock

You cannot reduce what you have not looked at. Start with three read-only commands. From your repo root:

```
cd ~/inet4031-<your-username>
sudo ss -tlnp | grep -v -E '127\.0\.0\.|\[::1\]'
stat -c '%a %U %n' ~ ~/.kube/config ~/deploy.log ~/.deployed-commit week-5/terraform.tfvars week-5/terraform.tfstate week-5/terraform.tfstate.backup
kubectl exec deploy/web -- id
```

How to read them:

- **`ss`** lists every TCP port something is listening on, except ports that only accept connections from the VM itself. Expect `sshd` on port 22 and k3s on a few ports such as 6443 and 10250. The last column shows which program owns each one.
- **`stat`** prints the permission number, the owner and the file. `600` means only the owner can read it. `644` means every user on the VM can read it. Your `terraform.tfstate` holds your database password in plain text, as Week 5 Part 8 showed, and it is probably `644`. So is `deploy.log`.
- **`kubectl exec ... id`** runs `id` inside the running web container. You will probably see `uid=0(root)`.

OpenTofu creates its state file with your default permissions, and the default lets every user on the VM read it. Tighten what you found, then look again:

```
chmod 600 week-5/terraform.tfstate* ~/deploy.log ~/.deployed-commit
chmod g-w,o-rwx ~
stat -c '%a %U %n' ~ week-5/terraform.tfstate week-5/terraform.tfstate.backup ~/deploy.log
```

The state files and the log should now say `600`, and your home folder `750` or `700`. The `*` in `terraform.tfstate*` matches the backup file too. Part 5 makes the deploy script create its own files privately from now on, so this is a one-time cleanup of what already exists.

**Take a screenshot of the output of all of these commands, and add it to your Google Doc.**

> **Discussion Q3:** Week 3 Discussion Q4 asked how a company decides which ports to keep open. Using the `ss` list and the two VirtualBox forwarding rules you set up (SSH and the app), which of these ports can something outside your laptop reach? Then explain why "it cannot be reached from outside" does not settle whether a service is safe.

---

## Part 3: Harden the Workload

Weeks 4 and 5 said the web container runs as root, neither Deployment has limits, and nothing controls which pod can talk to which. You will fix all three in OpenTofu, so the changes go through the same pull request, gate and deploy as everything else. Here is what changes:

| Where | Change | What it limits |
| --- | --- | --- |
| `web` | Runs as user 10001, never root | A flaw in the app does not give root inside the container |
| `web` | No privilege escalation, all capabilities dropped | The process cannot gain power it was not given |
| `web` and `db` | CPU and memory requests and limits | One runaway pod cannot starve the VM |
| New: NetworkPolicy | Only `web` pods may connect to `db` pods | A compromised pod cannot reach your database |

### Step 1: See the "before" state

Any pod can reach the database right now. Prove it with a throwaway pod that has nothing to do with your app. The pod only sleeps, so you can run the test inside it once it is ready:

```
kubectl run probe --restart=Never --image=postgres:16 -- sleep 600
kubectl wait --for=condition=Ready pod/probe --timeout=90s
kubectl exec probe -- pg_isready -h db -p 5432 -t 5
kubectl delete pod probe --now
```

You should see `db:5432 - accepting connections`. Copy that line into your Google Doc, because you will run a similar test again in Part 6 and compare.

### Step 2: Rewrite `web.tf`

You are about to replace `web.tf`, so write down how many replicas you have first, and put them back afterward. From your repo root:

```
cd ~/inet4031-<your-username>
git checkout -b harden-workload
cd week-5
REPLICAS=$(grep -oE 'replicas = [0-9]+' web.tf | grep -oE '[0-9]+')
echo "web replicas: $REPLICAS"
```

That should print a number. Now write the new file, run from inside `week-5/`:

```
cat > web.tf << 'EOF'
resource "kubernetes_deployment_v1" "web" {
  metadata {
    name   = "web"
    labels = { app = "web" }
  }

  spec {
    replicas = 1

    selector {
      match_labels = { app = "web" }
    }

    template {
      metadata {
        labels = { app = "web" }
      }

      spec {
        security_context {
          run_as_non_root = true
          run_as_user     = "10001"
          run_as_group    = "10001"
        }

        container {
          name              = "web"
          image             = "docker.io/library/week-4-web:latest"
          image_pull_policy = "IfNotPresent"

          port {
            container_port = 5000
          }

          security_context {
            allow_privilege_escalation = false

            capabilities {
              drop = ["ALL"]
            }
          }

          resources {
            requests = {
              cpu    = "50m"
              memory = "64Mi"
            }
            limits = {
              cpu    = "500m"
              memory = "256Mi"
            }
          }

          env_from {
            config_map_ref {
              name = kubernetes_config_map_v1.app_config.metadata[0].name
            }
          }

          env {
            name = "POSTGRES_PASSWORD"

            value_from {
              secret_key_ref {
                name = kubernetes_secret_v1.app_secrets.metadata[0].name
                key  = "POSTGRES_PASSWORD"
              }
            }
          }

          env {
            name = "FLASK_SECRET_KEY"

            value_from {
              secret_key_ref {
                name = kubernetes_secret_v1.app_secrets.metadata[0].name
                key  = "FLASK_SECRET_KEY"
              }
            }
          }

          readiness_probe {
            exec {
              command = ["python", "-c", "import urllib.request; urllib.request.urlopen('http://localhost:5000')"]
            }

            initial_delay_seconds = 5
            period_seconds        = 10
            timeout_seconds       = 5
          }
        }
      }
    }
  }

  # web does not reference anything from the db Deployment, so state the order explicitly.
  depends_on = [kubernetes_deployment_v1.db]
}

resource "kubernetes_service_v1" "web" {
  metadata {
    name = "web"
  }

  spec {
    selector = { app = "web" }

    port {
      port        = 8080
      target_port = 5000
    }
  }
}
EOF
```

```
sed -i "s/replicas = 1/replicas = $REPLICAS/" web.tf
grep -n replicas web.tf
```

The `grep` should show your own number.

### Step 3: Add limits to `db.tf`

Open `week-5/db.tf` in VS Code (`code db.tf` from the VS Code terminal, or File, Open File). Find the line `readiness_probe {`, which appears once, inside the `db` container. Paste this block on the lines just above it, leaving one blank line between the block and `readiness_probe {`:

```
resources {
  requests = {
    cpu    = "100m"
    memory = "128Mi"
  }
  limits = {
    cpu    = "500m"
    memory = "512Mi"
  }
}
```

Save, then let OpenTofu fix the indentation for you, and check that the block is there once:

```
tofu fmt
grep -c 'limits = {' db.tf
```

`tofu fmt` prints the name of any file it changed. The `grep` should print `1`.

### Step 4: Add the NetworkPolicy

```
cat > network.tf << 'EOF'
# Only the web pods may open connections to the database pods.
resource "kubernetes_network_policy_v1" "db_from_web_only" {
  metadata {
    name = "db-from-web-only"
  }

  spec {
    pod_selector {
      match_labels = { app = "db" }
    }

    policy_types = ["Ingress"]

    ingress {
      from {
        pod_selector {
          match_labels = { app = "web" }
        }
      }

      ports {
        port     = "5432"
        protocol = "TCP"
      }
    }
  }
}
EOF
```

Check that the file landed in the right place. You should still be inside `week-5/`:

```
ls network.tf
grep -c 'db_from_web_only' network.tf
```

It should print `network.tf` and then `1`. If the first line says `No such file or directory`, or the count is `0`, the command was pasted somewhere other than the terminal, or only part of it arrived. Look in VS Code's file list for a stray file with `cat` in its name, delete it, and paste the block into the terminal again.

### Step 5: Read the plan

```
tofu validate
tofu plan
cd ..
```

Read the plan before anything else. You should see the `db` and `web` Deployments changing in place (`~`), a new NetworkPolicy being added (`+`), and no destruction. The summary should read `Plan: 1 to add, 2 to change, 0 to destroy.`

Do not run `tofu apply`. The pipeline applies this in Part 6, after the new checks exist. Leave the files uncommitted for now.

> **Discussion Q4:** Name one attack the `web` changes make harder and one they leave open. Then explain why the NetworkPolicy still matters even if `web` is never compromised, and what the `probe-web` pod showed about how the policy decides who is allowed in.

---

## Part 4: Move the Checks Left

Right now the gate runs after the merge, so a bad change is already on `master` when the gate notices. Running the same checks on the pull request means a bad change never gets there. You will also add a security scan.

Replace your gate with the version below. It differs from Week 7's in two ways. It runs on `pull_request` as well as `push`, and it has a third job, `security`, that scans your OpenTofu files against a short list of rules. From your repo root:

```
cd ~/inet4031-<your-username>
cat > .github/workflows/deploy-gate.yml << 'EOF'
name: Deploy gate

on:
  push:
    branches:
      - master
  pull_request:

permissions:
  contents: read

jobs:
  tofu:
    name: tofu fmt and validate
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: week-5
    steps:
      - name: Check out the repository
        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false

      - name: Install OpenTofu
        uses: opentofu/setup-opentofu@a1320f892987e89d278cc92dc5adc984fb93aca4 # v2.0.2
        with:
          tofu_version: 1.12.5
          tofu_wrapper: false

      - name: Check formatting
        run: tofu fmt -check -diff

      - name: Initialize
        run: tofu init -input=false

      - name: Validate
        run: tofu validate

  helm:
    name: render the Prometheus chart
    runs-on: ubuntu-latest
    steps:
      - name: Check out the repository
        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false

      - name: Add the chart repository
        run: |
          helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
          helm repo update prometheus-community

      - name: Render the chart with your values
        run: |
          helm template prometheus prometheus-community/prometheus \
            --version 29.35.0 \
            --namespace monitoring \
            --values week-6/prometheus-values.yaml > /dev/null

  security:
    name: security scan
    runs-on: ubuntu-latest
    env:
      # The rules this project enforces: CPU and memory requests and limits are set,
      # nothing runs privileged, and nothing can escalate its privileges.
      POLICY: CKV_K8S_10,CKV_K8S_11,CKV_K8S_12,CKV_K8S_13,CKV_K8S_16,CKV_K8S_20
    steps:
      - name: Check out the repository
        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false

      - name: Install Checkov
        run: |
          python3 -m venv "$RUNNER_TEMP/scan"
          "$RUNNER_TEMP/scan/bin/pip" install --quiet checkov==3.3.26

      - name: Scan the OpenTofu files
        run: |
          "$RUNNER_TEMP/scan/bin/checkov" \
            --directory week-5 \
            --framework terraform \
            --check "$POLICY" \
            --compact --quiet --skip-download
EOF
```

What changed and why:

- **`pull_request:` with no `paths` filter.** Every pull request now runs all three jobs. The ruleset in Part 6 needs every job to report on every pull request, and a job that a `paths` filter skips never reports, which would block the merge forever. This is also why last week's `opentofu-checks.yml`, which has a filter, cannot be a required check.
- **A pull request from a stranger's fork** triggers it too. Those runs happen on GitHub's machines with a read-only token and no secrets, which is why this is safe on a public repository, for the same reason as in Week 7.
- **The `security` job** installs Checkov, a free, open source scanner, into a throwaway virtual environment, and checks `week-5/` against the rules in `POLICY`. A tool finds the problem so a person does not have to.
- **Why Checkov is installed at one exact version and not through a ready-made GitHub Action.** In March 2026 attackers rewrote the version tags of a popular scanner's Action, so pipelines that referenced those tags ran code that stole their credentials. That is the risk Week 6 avoided by pinning actions to commit hashes. PyPI does not let anyone replace a published file under the same version number, so `checkov==3.3.26` always means the same code.

The six rules in `POLICY`:

| Rule | What it requires |
| --- | --- |
| `CKV_K8S_10` to `CKV_K8S_13` | CPU and memory requests and limits are set |
| `CKV_K8S_16` | No privileged containers |
| `CKV_K8S_20` | No privilege escalation |

Checkov has hundreds more rules. These six are the ones this lab fixes, and a short list that passes is more useful than a long one that everyone learns to ignore. This scanner has no rule that checks for a non-root user on OpenTofu files, so Part 6 proves that change by looking inside the running container instead.

---

## Part 5: Make the Deploy Ask First

Week 7 ended with a weakness: nothing asks a person before `tofu apply -auto-approve` runs, so a valid change that deletes the wrong thing goes straight through. The gate cannot see this, because a change that renames your database volume is perfectly valid. The fix goes where the deploy can see what a change will do to your cluster, which is the plan.

Open `week-7/deploy.sh` in VS Code (`code week-7/deploy.sh` from the VS Code terminal, or File, Open File). Find the line that reads `log "deploying ${NEW:0:7}"`. Select from that line to the very end of the file (click at the start of the line, then press `Ctrl+Shift+End`), delete it, and paste this in its place:

```
log "deploying ${NEW:0:7}"

# Files created from here on, including the saved plan, are private to you.
umask 077
PLAN="$HOME/.deploy.tfplan"
trap 'rm -f "$PLAN"' EXIT

log "step 1 of 3: tofu plan in week-5"
(cd week-5 && tofu init -input=false -no-color && tofu plan -input=false -no-color -lock-timeout=60s -out="$PLAN")

# Look before you leap: stop if the plan would delete or replace anything.
destroys="$(cd week-5 && tofu show -no-color "$PLAN" | grep -cE 'will be destroyed|must be replaced' || true)"
if [ "$destroys" != "0" ]; then
  log "BLOCKED: this plan would delete or replace $destroys resource(s), so a person has to approve it."
  log "Read it with 'cd week-5 && tofu plan'. If it is intended, run 'tofu apply' there, and the next run carries on."
  exit 1
fi

log "step 2 of 3: tofu apply the saved plan"
(cd week-5 && tofu apply -input=false -no-color -lock-timeout=60s "$PLAN")

log "step 3 of 3: helm upgrade for prometheus"
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts --force-update
helm repo update prometheus-community
helm upgrade --install prometheus prometheus-community/prometheus \
  --version 29.35.0 \
  --namespace monitoring \
  --create-namespace \
  --values week-6/prometheus-values.yaml \
  --wait \
  --rollback-on-failure \
  --timeout 5m

echo "$NEW" > "$STATE"
log "deployed ${NEW:0:7}"
```

Save, then check the syntax:

```
bash -n week-7/deploy.sh
```

What changed:

- **Step 1 saves a plan** to a file instead of applying straight away. The `trap` line deletes that file when the script ends, however it ends, because a plan file holds your secret values. `umask 077` makes it, and every other file the script creates from here on, private to you.
- **The `grep` line counts deletions.** In the plan's text, every resource that will be deleted says `will be destroyed`, and every resource that has to be rebuilt says `must be replaced`.
- **If the count is above zero,** the script prints `BLOCKED` and stops. The cluster is untouched. A person reads the plan, and if the change is intended, runs `tofu apply` by hand in `week-5/`. After that the plan has nothing left to change, so the next run carries on and finishes the deploy.
- **Step 2 applies the saved plan,** not a fresh one, so what runs is exactly what was checked.

Updates and additions pass without a person. Only deletions and replacements wait.

> **Discussion Q5:** Name two changes to this project that the new step would always block, and two harmful changes that would pass through it without a pause. What would you add to catch one of the second two?

---

## Part 6: Ship It

Everything from Parts 3, 4 and 5 goes through one pull request: the hardened workload, the extended gate and the new deploy script. The scan will check your hardened files on the pull request itself, before anything is merged.

### Step 1: Commit and open the pull request

You are still on the `harden-workload` branch. From your repo root:

```
cd ~/inet4031-<your-username>
git add week-5/web.tf week-5/db.tf week-5/network.tf .github/workflows/deploy-gate.yml week-7/deploy.sh
git status
```

`git status` should list exactly five files under `Changes to be committed`. If `terraform.tfvars` or any `.tfstate` file appears, stop. Then:

```
git commit -m "feat: harden the workload and move security checks left"
git push origin harden-workload
gh pr create --fill
gh pr checks --watch
```

Watch the checks run: last week's check, and the three jobs of the gate. The `security scan` job needs a minute to install the scanner. They should all pass.

**Take a screenshot of the passing checks, and add it to your Google Doc.**

> **⚠️ If `security scan` fails,** run `gh run view --log-failed` and read the line that starts with `Check:`. It names the rule and the file. The usual cause is a mistake while pasting in Part 3, so compare your file with the wiki and fix it on the branch.

### Step 2: Merge and watch the deploy

Name the pull request in the merge command, so that it works from whichever branch you are on. Then confirm it merged:

```
gh pr merge harden-workload --merge --delete-branch
git checkout master
gh pr list --state merged --limit 1 --json headRefName,state --jq '.[0] | "\(.headRefName) \(.state)"'
```

The last command should print `harden-workload MERGED`. If it prints something else, or the merge command printed an error, stop here. Run `gh pr checks harden-workload`, look for a check that is still running or failing, and merge again.

> **⚠️ If the log only says `up to date` after three or four minutes,** the hardening change has not reached `master`. Run `gh pr list --state open`. If `harden-workload` is listed, run the merge command above again. If the log says `SKIPPED` instead, run `git status` and `git branch --show-current`. Modified files, or any branch other than `master`, stop the deploy before it reaches the plan.

Now watch the deploy:

```
tail -f ~/deploy.log
```

You should see, in this order: `new commit`, a few `WAITING` lines while the gate runs, `the gate passed`, `deploying`, `step 1 of 3: tofu plan in week-5` with a `Plan:` line, `step 2 of 3`, `step 3 of 3`, and `deployed`. The `db` pod restarts, because its Deployment uses `Recreate`, so give it about a minute. The data lives on the volume and is not affected. Press `Ctrl+C` when it says `deployed`.

The merge command updated your local `master` right away, so this deploy already used the new script. The line `step 1 of 3: tofu plan` is how you can tell, because only the new script prints it.

### Step 3: Prove it changed

First, confirm the deploy finished:

```
tail -n 2 ~/deploy.log
kubectl get networkpolicy
```

The log should end with `deployed` and a commit ID, and `db-from-web-only` should be listed. If the policy is missing, the deploy has not run yet. Go back to Step 2 and check the log.

Then look at the web app:

```
kubectl get pods
kubectl exec deploy/web -- id
kubectl exec deploy/web -- python -c "import urllib.request; print(urllib.request.urlopen('http://localhost:5000').status)"
```

You should see `web` and `db` all `Running` and `1/1`, then `uid=10001 gid=10001 groups=10001` where Part 2 showed root, then `200`, which means the web app still loads its page.

Now the network test. It starts two pods that only sleep, waits for them, and runs the same database check from inside each one. `probe` is an ordinary pod. `probe-web` carries the `app=web` label that the policy allows:

```
kubectl run probe --restart=Never --image=postgres:16 -- sleep 600
kubectl run probe-web --restart=Never --labels=app=web --image=postgres:16 -- sleep 600
kubectl wait --for=condition=Ready pod/probe pod/probe-web --timeout=90s
sleep 20
kubectl exec probe -- pg_isready -h db -p 5432 -t 5
kubectl exec probe-web -- pg_isready -h db -p 5432 -t 5
kubectl delete pod probe probe-web --now
```

`probe` should print `db:5432 - no response`, followed by `command terminated with exit code 2`. `probe-web` should print `db:5432 - accepting connections`. Compare `probe` with the line you saved in Part 3. The `sleep 20` gives the policy time to reach the new pods, and without it a pod can be blocked for a few seconds by mistake. The two results show how the policy decides who gets in: it checks labels, not identity, so any pod wearing the `app=web` label is let through.

**Take a screenshot of the output of all of these commands, and add it to your Google Doc.**

> **⚠️ If `web` is in `CrashLoopBackOff`,** run `kubectl logs deploy/web` and tell your TA/professor. The old pods keep serving while the new one fails, and the fix is a pull request that reverts the merge.

### Step 4: Turn on the rules

The gate now checks every pull request. A ruleset makes GitHub refuse to merge when it does not pass. Write it as a file, so you can read it and recreate it, then send it to GitHub:

```
mkdir -p week-8
cat > week-8/ruleset.json << 'EOF'
{
  "name": "protect-master",
  "target": "branch",
  "enforcement": "active",
  "bypass_actors": [],
  "conditions": {
    "ref_name": {
      "include": [
        "~DEFAULT_BRANCH"
      ],
      "exclude": []
    }
  },
  "rules": [
    {
      "type": "pull_request",
      "parameters": {
        "required_approving_review_count": 0,
        "dismiss_stale_reviews_on_push": false,
        "require_code_owner_review": false,
        "require_last_push_approval": false,
        "required_review_thread_resolution": false
      }
    },
    {
      "type": "required_status_checks",
      "parameters": {
        "strict_required_status_checks_policy": false,
        "required_status_checks": [
          {
            "context": "tofu fmt and validate"
          },
          {
            "context": "render the Prometheus chart"
          },
          {
            "context": "security scan"
          }
        ]
      }
    }
  ]
}
EOF
gh api --method POST repos/{owner}/{repo}/rulesets --input week-8/ruleset.json --jq '"\(.name) \(.enforcement)"'
gh api repos/{owner}/{repo}/rulesets --jq '.[] | "\(.id) \(.name) \(.enforcement)"'
```

The first `gh` command should print `protect-master active`. The second lists your rulesets with their ID numbers. The three `context` names are the job names from your gate. `gh pr checks` prints them as `Deploy gate/<job name>`, and the ruleset uses only the part after the slash. The ruleset has two rules:

- **`pull_request`** requires every change to arrive through a pull request, so nobody can push straight to `master`, and that includes you.
- **`required_status_checks`** requires the three jobs to pass before the merge button works.

`bypass_actors` is empty, so nobody is exempt, including the repository owner.

> **⚠️ If you get locked out,** for example because a check name is wrong and nothing can merge, delete the ruleset using the ID from the second command:
>
> ```
> gh api --method DELETE repos/{owner}/{repo}/rulesets/<id>
> ```

> **Discussion Q6:** Last week's check from Week 6 is not on the required list, and the gate's three jobs are. Why does that matter? Think about what happens to a required check that does not run.

---

## Part 7: Prove It, Two Attacks

Break two layers on purpose. Attack 1 is supposed to be refused by GitHub, and Attack 2 is supposed to be stopped by your deploy script. Run each block on its own, and check what it printed before you run the next one. Nothing here should reach your cluster.

### Before you start

Part 6 should have left you on `master` with the deploy finished. Check these five things:

```
cd ~/inet4031-<your-username>
git checkout master
git status
grep -c 'destroys=' week-7/deploy.sh
gh api repos/{owner}/{repo}/rulesets --jq '.[] | "\(.name) \(.enforcement)"'
kubectl get pvc
gh pr list --state open
```

You should see no modified files (an untracked `week-8/` folder is fine, because `ruleset.json` is not committed yet), then `1`, then `protect-master active`, then `db-data` `Bound`, then no open pull requests. Note the `AGE` of `db-data`, because you will compare it at the end of Attack 2.

Three of those checks protect you:

- If the ruleset is missing, Attack 1's bad change could actually merge.
- If the `grep` prints `0`, your deploy script is still the Week 7 version, which applies everything it is given, and Attack 2 would delete your database volume.
- If a pull request from Part 6 is still open, it never merged, and nothing after it will behave the way this wiki says.

Two more things stop the deploy before it reaches the plan. If `git status` lists modified files, the log will say `SKIPPED: tracked files have uncommitted changes` and never `BLOCKED`. Run `git diff` to see what changed, and `git restore <file>` to discard it. Close any editor tab that shows an unsaved file. Do not go on until everything looks right. If the `grep` printed `0`, redo Part 5 and ship the change in a pull request first.

### Attack 1: The pull request

Loosen one setting on the web container, the sort of change someone makes to get past an error:

```
git checkout -b attack-one
sed -i 's/allow_privilege_escalation = false/allow_privilege_escalation = true/' week-5/web.tf
git diff
```

`git diff` should show exactly one changed line. Commit it and open a pull request:

```
git add week-5/web.tf
git commit -m "test: allow privilege escalation"
git push origin attack-one
gh pr create --fill
```

Wait for the checks:

```
gh pr checks attack-one --watch
```

When they finish, `security scan` should have failed, and the other checks should have passed. Now try to merge anyway:

```
gh pr merge attack-one --merge
```

`gh` should refuse, because the ruleset requires the checks to pass. If it offers `--admin`, you can try that too, and with no bypass list it should fail as well. Last week you could merge a red pull request, and this time you cannot. To see why the scan failed, run `gh run view --log-failed` and find `CKV_K8S_20`.

> **⚠️ If the merge goes through,** the ruleset is not doing its job, and the loosened setting is now on `master`. Tell your TA/professor. The fix is to revert the merge and to compare the ruleset's check names with the output of `gh pr checks`.

**Take a screenshot of the failed check and the refused merge, and add it to your Google Doc.**

Close it without merging:

```
gh pr close attack-one --delete-branch
git checkout master
git branch -D attack-one
```

`git branch -D` may say the branch is already gone, which is fine.

### Attack 2: The deploy

Now a change that the scan and the gate both approve, because nothing in it is wrong. It renames the volume claim that holds your database. A name cannot be changed in place, so OpenTofu would have to delete the claim and create a new, empty one.

**Step 1: Make the change.**

```
git checkout -b rename-volume
sed -i '/persistent_volume_claim_v1" "db_data"/,/^}/ s/name = "db-data"/name = "db-data-v2"/' week-5/db.tf
git diff
```

`git diff` should show exactly one changed line, the claim's `name`.

**Step 2: Open the pull request and wait for the checks.**

```
git add week-5/db.tf
git commit -m "test: rename the database volume claim"
git push origin rename-volume
gh pr create --fill
gh pr checks rename-volume --watch
```

Every check should pass, because the change is valid. That is the point of this attack: only your deploy script can see that this change is dangerous.

Stop here for a moment. The pull request is still open, and nothing has reached your deploy. Step 3 is the step that sends it, so do not skip ahead.

**Step 3: Merge it, and confirm that it merged.**

```
gh pr merge rename-volume --merge --delete-branch
git checkout master
gh pr list --state merged --limit 1 --json headRefName,state --jq '.[0] | "\(.headRefName) \(.state)"'
```

The last command should print `rename-volume MERGED`. If it does not, the merge did not happen and nothing will reach your deploy. Run `gh pr checks rename-volume`, then merge again.

**Step 4: Watch the deploy refuse.**

```
tail -f ~/deploy.log
```

You should see, in order: `new commit`; a few `WAITING` lines while the gate runs, which takes about a minute because of the scan; `the gate passed`; `deploying`; `step 1 of 3: tofu plan in week-5` with a `Plan:` line; and then `BLOCKED: this plan would delete or replace 1 resource(s)`. There is no `step 2 of 3` line after it. The log prints the whole plan before it says `BLOCKED`, so expect a screen of text, and the `BLOCKED` line comes last. The same `BLOCKED` line will repeat every two minutes until Part 8 undoes the change. Press `Ctrl+C`.

> **⚠️ If the log only says `up to date` after three or four minutes,** the rename has not reached `master`, so there is nothing for the deploy to block. Run `gh pr list --state open`. If `rename-volume` is listed, the merge from Step 3 did not happen, so run it again. If the log says `SKIPPED` instead, run `git status` and `git branch --show-current`. Modified files, or any branch other than `master`, stop the deploy before it reaches the plan.

> **⚠️ If you see `step 2 of 3` instead of `BLOCKED`,** press `Ctrl+C` and tell your TA/professor straight away. It means the deploy applied the rename.

**Step 5: Read what the plan says.**

```
cd week-5
tofu plan -no-color | grep -E 'must be replaced|Plan:'
cd ..
kubectl get pvc
```

You should see `kubernetes_persistent_volume_claim_v1.db_data must be replaced` and a summary that says `1 to destroy`. `kubectl get pvc` should show `db-data` still `Bound`, with the same age it had before the attack. Your database volume is untouched, because the deploy stopped before it applied anything. It is now waiting for a person.

> **⚠️ Do not run `tofu apply` here.** It would delete the database volume and everything stored in it. The blocked deploy is waiting for a person, and the right decision in this case is to undo the change.

**Take a screenshot of the `BLOCKED` line in the log, the plan lines, and `kubectl get pvc`, and add it to your Google Doc.**

> **Discussion Q7:** For each attack, say which layer stopped it and why the layers before it could not. Then say what a third attack would look like that none of these layers stops.

### Security checkpoint

**Covered:**

- Your secret files and home folder are owner-only, and the deploy script now creates its files that way
- `web` runs as an ordinary user, with no privilege escalation and no capabilities, and both Deployments have CPU and memory limits
- Only `web` pods can connect to the database
- Every pull request runs the OpenTofu checks, the chart render and the security scan, and GitHub refuses to merge unless all three pass, with no bypass for anyone
- A plan that deletes or replaces anything waits for a person, and what gets applied is the exact plan that was checked

**Not covered, worth knowing about:** SSH still accepts passwords and there is no host firewall. Kubernetes Secrets are only base64 encoded, and the state file still holds your secrets in plain text, now protected only by file permissions. The cron job still runs as your own user with your `gh` login. `web` can still write to its own filesystem, and `db` still runs as root inside its container with its default capabilities. The Postgres image is still a floating tag, and the web image is a local `latest` tag. The scan checks only `week-5/` against six rules, and nothing scans your container images for known vulnerabilities. Nothing stops a secret from being committed on your own machine, other than GitHub's push protection on the way up. The ruleset can be deleted by anyone with admin rights on the repository, which is you, or whoever holds your GitHub login. Prometheus still has no login. Nothing backs up your database, so deleting the volume or losing the VM loses every ticket.

---

## Part 8: Roll Back and Document

The deploy is blocked until a newer commit arrives that undoes the rename. One revert does it, and you will add the README and the ruleset file to the same pull request. While you work through this part and the next, `~/deploy.log` keeps printing `BLOCKED` every two minutes. That is expected: the deploy is waiting for the rollback to merge, and the lines stop once it does. From your repo root:

```
cd ~/inet4031-<your-username>
git checkout master
git pull origin master
git status
git log --oneline --merges -2
```

The top merge should be `rename-volume`, and the one under it `harden-workload`. If they are not, stop and work out why before you revert anything. Then:

```
git checkout -b roll-back-and-document
git revert -m 1 --no-edit $(git log --merges -1 --format=%H)
git log --oneline -2
```

`git log` should show a commit that begins `Revert "Merge pull request`.

> **⚠️ If `~/deploy.log` later says `SKIPPED: this folder has commits that are not on origin/master`,** a commit landed on your local `master` instead of on a branch, and the ruleset kept it from reaching GitHub. Run `git log --oneline origin/master..master` to see it, then ask your TA/professor before going further. The fix is to save that commit on a backup branch with `git branch backup-local-master master`, and then run `git reset --hard origin/master`, which puts `master` back in line with GitHub.

Now create `week-8/README.md`:

```
git branch --show-current
touch week-8/README.md
```

The first command should print `roll-back-and-document`. Open `week-8/README.md` in VS Code, paste in the following, and save:

````
# Week 8, Security Hardening and Shifting Left

## What this does
- Hardens the workload with OpenTofu: `web` runs as user 10001 with no privilege escalation and no capabilities; both Deployments have CPU and memory limits; a NetworkPolicy lets only `web` pods reach `db`.
- Moves checks left. The deploy gate runs a security scan on every pull request, and a GitHub ruleset (`week-8/ruleset.json`) refuses to merge unless the gate passes.
- Makes the deploy ask first. `week-7/deploy.sh` saves the plan and stops if it would delete or replace anything. I read the plan and run `tofu apply` by hand to approve it.
- Keeps secret files (state, logs) private to my user.

## What lives where
| Where | What | Survives deleting the VM? |
| --- | --- | --- |
| GitHub | The ruleset, the gate | Yes |
| This repository | The OpenTofu files, the deploy script, `ruleset.json` | Yes |
| The VM | File permissions, cron | No |

## Rebuild the VM side
After cloning the repository on a new VM and finishing the Week 7 rebuild steps:
```
chmod 600 week-5/terraform.tfstate* ~/deploy.log ~/.deployed-commit
```
If the ruleset is missing on GitHub, recreate it:
```
gh api --method POST repos/{owner}/{repo}/rulesets --input week-8/ruleset.json
```

## Check on it
```
kubectl exec deploy/web -- id
kubectl get networkpolicy
gh api repos/{owner}/{repo}/rulesets --jq '.[] | "\(.name) \(.enforcement)"'
grep BLOCKED ~/deploy.log | tail -n 3
```

## Known limitations
SSH still accepts passwords, there is no host firewall, and the state file holds secrets in plain text. The cron job runs as my own user. `web` can write to its filesystem, and `db` runs as root inside its container. The scan covers six rules in `week-5/` only, and the ruleset can be deleted by anyone with admin rights on the repository.
````

> **Discussion Q8:** If you could keep only one of the layers from this lab, which would you keep, and what risk are you accepting by dropping the rest?

---

## Part 9: Branch, Commit, and Open a Pull Request

Same workflow as the last weeks. The revert is already committed on this branch, and `week-8/ruleset.json` has been sitting untracked since Part 6. Run the blocks one at a time. From your repo root:

```
cd ~/inet4031-<your-username>
git add week-8/README.md week-8/ruleset.json
git status
```

`git status` should list exactly two files under `Changes to be committed`. Then:

```
git commit -m "docs: add week 8 README and the ruleset file"
git push origin roll-back-and-document
gh pr create --fill
gh pr checks --watch
```

All three jobs of the gate should pass, because the revert put your database volume claim back. Review the diff yourself, then merge, confirm it merged, and watch the log until it says `deployed`:

```
gh pr merge roll-back-and-document --merge --delete-branch
git checkout master
gh pr list --state merged --limit 1 --json headRefName,state --jq '.[0] | "\(.headRefName) \(.state)"'
tail -f ~/deploy.log
```

The third command should print `roll-back-and-document MERGED`. The plan this time should say `No changes`, because your cluster never moved.

If the log shows one `SKIPPED: this folder is on '<branch>'` line right after the merge, cron ran a few seconds before you switched back to `master`. The next run, two minutes later, carries on.

When the log says `deployed`, press `Ctrl+C` and check:

```
kubectl get pvc
kubectl get pods
ls week-5/db.tf week-8/
```

`db-data` should be `Bound` with the same age as before the lab, which shows the database volume was never replaced.

**Take a screenshot of the output of all three commands, and add it to your Google Doc.**

**Take a screenshot of your merged pull request on GitHub, and add it to your Google Doc.**

### Undoing the guardrails (later, not now)

To remove the ruleset, use the ID from Part 6: `gh api --method DELETE repos/{owner}/{repo}/rulesets/<id>`.

---

## Deliverables

Screenshots showing:

1. The inventory and the fixed permissions from Part 2
2. The passing checks on the `harden-workload` pull request
3. `kubectl get pods`, `id` inside the web container, the `200`, the NetworkPolicy, and the results of the two test pods (`probe` blocked, `probe-web` allowed), after the deploy
4. The failed `security scan` and the refused merge
5. The `BLOCKED` line, the plan lines, and `kubectl get pvc` from Attack 2
6. `kubectl get pvc`, `kubectl get pods` and the file list after the rollback
7. Your merged pull request for the rollback and the README

Files that should exist in your repo:

- `week-5/web.tf`, `week-5/db.tf` and `week-5/network.tf` (hardened)
- `.github/workflows/deploy-gate.yml` (with the `security` job)
- `week-7/deploy.sh` (with the approval step)
- `week-8/README.md`
- `week-8/ruleset.json`

Things that should **not** appear anywhere in your repo's latest `master`:

- `week-5/terraform.tfvars`, any `.tfstate` file, or `week-5/.terraform/`
- A `week-5/db.tf` that mentions `db-data-v2`
- A `week-5/web.tf` with `allow_privilege_escalation = true`

Leave the cron job, the gate, the ruleset and your stack running when you finish.

Plus answers to all eight discussion questions above, submitted in your Google Doc via Canvas.

---

## Preparing for Next Week

Your loop now has several layers. An insecure setting is stopped at the pull request, a red check is stopped at the merge, a destructive plan is stopped at the deploy, and a compromised pod has little to work with once it is running. All of that protects the cluster. None of it protects the data inside it. Attack 2 showed the gap: your database lives on one volume on one VM, and if that volume were deleted, nothing could bring it back. The checkpoint above lists what else is still open.

Next week turns to data observability and backup. So far, observability has meant watching the cluster, with Prometheus counting pods, memory and CPU. Data observability asks about the data itself: is the database up, how big is it, is it growing the way you expect, and would you notice if it stopped? Backup asks the next question, which is whether you could get the data back after losing it, and whether the copy lives somewhere that survives the VM. Your VM will not run forever, and a copy that sits on the same disk as the original is not a backup.

Anything you build from here goes through the same path, so next week's pull requests meet the ruleset, the scan and the approval step on the way in. Expect the approval step to come up, because anything that deletes or replaces a resource, such as rebuilding a volume to test a restore, waits for you. Keep this week's workload changes, gate and ruleset in place, along with Week 7's script, cron job and stack, and leave a few tickets in your database so there is something to protect.
