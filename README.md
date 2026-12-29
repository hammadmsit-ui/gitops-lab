# GitOps lab with Argo CD

A personal lab where Git controls what runs in a Kubernetes cluster. Argo CD watches this repository and keeps the cluster matching it. It runs on a laptop with Minikube, so there is no cloud cost.

## How it works

```mermaid
flowchart LR
  Commit["Commit to Git"] --> Repo["This repo: k8s/"]
  Repo --> Argo["Argo CD"]
  Argo --> Cluster["Minikube cluster"]
  Cluster -. "manual changes undone" .-> Argo
```

Automatic sync, self-healing and pruning are turned on in `argocd/application.yaml`.

## What was tested

All four tests were run on December 29, 2026.

| Test | Action | Result |
|---|---|---|
| Self-healing | Scaled to 5 pods by hand, bypassing Git | Back to 2 pods within about 20 seconds |
| Change through Git | Committed a change from 2 to 3 pods | Third pod running within 30 seconds of the refresh |
| Bad release | Committed an image tag that does not exist | New pod failed to start; the 3 existing pods kept running |
| Rollback | Ran `git revert` and pushed | App healthy again on 3 pods |

Argo CD was asked to check Git immediately during the tests. Left alone, it checks every few minutes.

### Self-healing
![The terminal shows 2/5 pods, then 2/2 after Argo CD undoes the manual change](docs/02-self-healing.png)

### Bad release, with the app still running
![One new pod shows ImagePullBackOff while three existing pods are healthy](docs/03-bad-release.png)

### Rollback through Git
![Argo CD shows the revert commit as synced and healthy with three pods](docs/04-rollback.png)

## Run it yourself

You need Docker, Minikube and `kubectl`. To make your own changes, fork this repo and set `repoURL` in `argocd/application.yaml` to your fork.

```bash
minikube start -p gitops --driver=docker --cpus=2 --memory=3072
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl wait -n argocd --for=condition=Ready pod --all --timeout=600s
kubectl apply -f argocd/application.yaml
```

Open the dashboard at https://localhost:8085 while this is running:

```bash
kubectl port-forward svc/argocd-server -n argocd 8085:443
```

Stop the cluster with `minikube stop -p gitops`, or remove it with `minikube delete -p gitops`.

The `Makefile` comes from the original project and uses Kind instead of Minikube.

## Limits

This is a lab, not a production setup.

- One cluster and one environment, with a sample app
- No health probes, so Kubernetes only checks that the container is running
- Changes go straight to `main` without a pull request review
- The Argo CD install follows the `stable` branch instead of a fixed version (v3.6.7 was used here)
- No monitoring or alerting yet

## Credit

Based on [project-50 from DevCloudNinjas/DevOps-Projects](https://github.com/DevCloudNinjas/DevOps-Projects/tree/master/project-50-argocd-gitops-home-lab), used under the MIT License. The Minikube setup, tests and results are my own.
