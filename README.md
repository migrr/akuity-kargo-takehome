# Akuity take-home: Kargo quickstart with a pull request gate for prod

Built from Akuity's [Kargo Quickstart template](https://github.com/akuity/kargo-quickstart-template) for the Sales Engineer take-home. I followed the [tutorial](https://docs.akuity.io/tutorials/kargo-quickstart/) on the Akuity Platform and made one change: production only moves through a merged pull request.

## Setup and design

```mermaid
flowchart TB
    A["🚀 New image tag<br/>ghcr.io/migrr/guestbook"]

    subgraph AK["☁️ Akuity Platform"]
        direction LR
        K["Kargo<br/>Warehouse → dev → staging → prod"]
        ACD["🐙 Argo CD control plane"]
    end

    subgraph GH["🗂️ GitHub repo"]
        direction LR
        M["main<br/>app source"]
        B["env/dev, env/staging<br/>one commit per promotion"]
        P["env/prod<br/>merged pull request only"]
    end

    subgraph CL["🖥️ k3d cluster in a Codespace"]
        direction LR
        AG["Akuity agent<br/>dials out only"]
        CTRL["Argo CD controller<br/>+ repo server"]
        NS["guestbook in dev,<br/>staging and prod"]
    end

    A -->|"checked every 5 min"| K
    M -->|"cloned and rendered"| K
    K -->|"plain YAML commit"| B
    K -->|"pull request"| P
    K -->|"argocd-update"| ACD
    AG -->|"outbound connection"| ACD
    B --> CTRL
    P --> CTRL
    CTRL --> NS
```

| Piece | Where it runs | Version |
|---|---|---|
| Kargo instance `takehome-kargo` | Akuity Platform | v1.12.8-ak.0 |
| Argo CD instance `my-argocd-instance` | Akuity Platform | v3.6.4-ak.113 |
| Argo CD application controller, repo server, Akuity agent | k3d cluster in a GitHub Codespace | installed by `scripts/setup-argocd-instance.sh` |
| Kargo agent `argocd-agent` | Akuity managed, linked to my Argo CD instance | v0.5.110 |

How a change moves:
1. I push a new version tag of the guestbook image, for example v0.0.2. Kargo picks it up and turns it into Freight, Kargo's name for a package ready to promote.
2. When I promote to a stage, Kargo writes the final Kubernetes YAML for that stage to its own branch: `env/dev`, `env/staging` or `env/prod`.
3. Kargo then asks Argo CD to deploy that exact commit. Argo CD has one app per stage, each watching its own branch. One ApplicationSet in `akuity/apps.yaml` creates all three apps.
4. dev takes new Freight directly, staging only from dev, prod only from staging.

State when I submitted: dev on v0.0.2, staging on v0.0.1, prod on v0.0.1 through pull request #1.

## The change: prod through a pull request

Why: in a bank, a production change needs a second person to approve it, and the approval has to be on record. Kargo promotions are already manual, but one person clicking Promote is still one person. A pull request puts the approval in Git, next to the exact YAML going to prod, in a review tool the bank already audits.

How: instead of writing straight to `env/prod`, Kargo now
1. pushes the change to a new branch,
2. opens a pull request into `env/prod`,
3. waits until someone merges the pull request, up to 48 hours, then gives up,
4. asks Argo CD to deploy the merged commit.

In `kargo/stages.yaml` these are the steps `git-push`, `git-open-pr`, `git-wait-for-pr` and `argocd-update` in the prod Stage. Before the first prod promotion I created an empty `env/prod` branch, because the pull request needs a branch to merge into.

## Key decisions and trade-offs

- **Argo CD before the Kargo agent.** The template's Stages already end with `argocd-update`, so Argo CD had to exist before the first promotion. This also meant one Kargo agent instead of the tutorial's two. Trade-off: a different order from the tutorial page.
- **Argo CD v3.6.4-ak.113 instead of v2.10.9.** The template pinned 2.10.9, older than the versions the platform offers today. I used the platform default. Trade-off: not the combination the tutorial was tested on. Agent health, promotions through all three stages and one rollback show it works.
- **Public image, no image credentials in Kargo.** The tutorial makes the image public anyway so k3d can pull it. Trade-off: a bank keeps images private, which needs image credentials in Kargo and a pull secret in the cluster.
- **Git credentials scoped to the `kargo-simple` project, not shared.** Other projects never see the token. Trade-off: one credential per project.
- **Argo CD admin password changed after setup.** The default password sits in `akuity/argocd-secret.yaml` in this public repo, and the instance has a public address. Trade-off: rerunning the setup script resets it.
- **Akuity API key with Owner rights for 7 days, deleted right after the setup script.** The script creates an instance and registers a cluster.

## Assumptions

- One person: I merge my own prod pull requests. In a real setup, branch protection on `env/prod` would require a reviewer other than the author.
- Lab, not production: k3d in a Codespace, a public image and a classic token, as the tutorial asks.
- The Akuity account uses the email I gave recruiting. GitHub is a separate account.

## What I ran into

- **Docs and template disagree.** The tutorial page shows Kargo 0.5 syntax (`promotionMechanisms`). The template ships the current promotion steps. I followed the template. `scripts/kargo-argocd-manifestupdate.sh` isn't needed, the Stages already include `argocd-update`.
- **Old Argo CD version in the template.** Found by reading `akuity/argocd.yaml` before running anything.
- **Setup script timeout.** The script waits 2.5 minutes for the instance to be healthy, mine took longer. A rerun worked and didn't create a duplicate, so the script is safe to run twice.
- **Leftover branches.** Each prod promotion leaves a `kargo/promotion/...` branch after the merge. I turned on GitHub's automatic branch deletion.
- **Cluster asleep.** I promoted to staging while my Codespace was stopped. Kargo still rendered and pushed to Git, since Kargo runs at Akuity, and the Argo CD sync timed out after 5 minutes, since the controller runs in my cluster. I rolled staging back by promoting the older Freight.
- **Smaller ones.** After a Codespace restart, the Codespace's own GitHub token replaced my `docker login` and image pushes failed with 403. The `kargo login` token expired after about two days.

## How I used AI

I used Claude as a study partner: to check config against docs.akuity.io and docs.kargo.io, to explain errors, and to explain parts of Kargo and Argo CD I hadn't used before. I ran every step, reviewed every change before applying it, and the pull request gate for prod came from how banks run change approvals.

## Bonus topics: how I'd approach them

- **Rendered manifests.** Already in the template: Kargo renders plain YAML into one branch per stage, and Argo CD deploys exactly what's in Git.
- **ApplicationSet.** `akuity/apps.yaml` creates one app per stage per cluster. A second cluster would add three apps by itself, but the app names would collide, so I'd add the cluster name to the name template.
- **Monorepo or portfolio.** One folder per app with a base and one overlay per stage, one Warehouse per app, and an ApplicationSet with a Git directory generator creating an app per folder.
- **Add-ons vs business apps.** Add-ons like ingress or monitoring belong to the platform team, run on every cluster and usually come as vendor Helm charts, so I'd roll them out cluster by cluster, a test cluster first. Business apps move by image version through dev, staging and prod, like this guestbook.
- **SSO with Dex.** Not built: it needs an OAuth app secret in a public lab, and a bank would connect its own identity provider instead of GitHub. The audit log made the case for it: every promotion here reads "admin", the shared account. With SSO, each one carries a named person.
- **Audit Logs.** Each promotion leaves four entries: created, Argo CD sync started, succeeded, Freight verified. The prod promotion took 2 minutes 40 seconds between created and succeeded, the time Kargo waited for my merge. Who merged lives in GitHub.
- **AI Agents.** I turned on Insights and the AI Agents extension. They also need Insights collection on a cluster in the connected Argo CD instance, a second switch on the Argo CD side. The Promotion Advisor then rated my staging promotion of v0.0.2 as low risk, with a summary of the changes. A bank would ask which model reads that data, and Akuity lets customers bring their own model provider.

## With more time

- Branch protection on `env/prod`: one approval from someone other than the author.
- A fine-grained token limited to this repo instead of a classic token.
- A private image with image credentials in Kargo and a pull secret in the cluster.
- Verification after each stage, so Freight only counts as verified after a real test.
- Link the prod approval to the bank's change ticket in ServiceNow. Kargo has steps that open the ticket and wait until the change board approves it.
- Argo CD managing the Kargo files themselves. `kargo/project.yaml` already carries a sync-wave annotation for this.
- A GitHub webhook receiver, so Kargo sees merges and new images without polling.

## Repo map

- `akuity/`: Argo CD instance, cluster, ApplicationSet and settings, applied with `akuity argocd apply`
- `kargo/`: Project, Warehouse, Stages
- `app/`: Kustomize base and one overlay per stage
- `scripts/`: setup script from the template