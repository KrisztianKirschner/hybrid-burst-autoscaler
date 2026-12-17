# Hybrid Burst Autoscaler

**Own the base, rent only the spike.** An experimental project: a cluster that runs on our own hardware and rents AWS servers only when the work outgrows it. We built it on **Docker Swarm** and on **Kubernetes**, and measured both under the same load.

It was a semester project for Cloud Computing Services at Óbuda University. The main aim was to learn scaling technologies and automation by using them.

> **Status: finished (December 2026).** The infrastructure has been torn down. The code, the measurements and the decisions behind them stay here as a record. This repo isn't meant to be deployed by others.

## The questions

1. How much does bursting help a cluster that is full, and what does one peak cost?
2. With the same scaling rule, how do a self-written Swarm autoscaler and Kubernetes' KEDA differ?
3. How much custom work does each of them need?

## How it works

```mermaid
flowchart LR
    k6["k6<br/>load generator"] --> api
    subgraph onprem["Own hardware (Proxmox)"]
        api["API"] --> queue[("Redis queue")]
        queue --> workers["3 nodes<br/>up to 6 workers"]
        scaler["Autoscaler<br/>Swarm: own controller<br/>Kubernetes: KEDA"] -. "longer queue,<br/>more workers" .-> workers
        burst["Burst controller"]
    end
    subgraph aws["Rented (AWS)"]
        nodes["0 to 2 nodes<br/>up to 4 workers"]
    end
    queue -- "Tailscale" --> nodes
    burst -. "workers that don't fit,<br/>more nodes" .-> nodes
```

Each job converts one large image, which keeps one CPU busy for a few seconds. The autoscaler decides how many workers run. When they no longer fit on our own hardware, the burst controller starts AWS nodes that join the same cluster, and removes them afterwards.

## The results

16 measured runs of 1,585 jobs each, with no failed job. The load peaks 60 % above what our own hardware can handle. Medians of three runs per setup:

| | Swarm | Kubernetes |
|---|---|---|
| Throughput, own hardware only | 2.34 jobs/s | 2.28 jobs/s |
| Throughput with AWS burst | 3.78 jobs/s (**+62 %**) | 3.72 jobs/s (**+63 %**) |
| Longest queue, without → with burst | 459 → 127 jobs | 497 → 171 jobs |
| AWS cost per peak | about $0.06 | about $0.05 |

![Grafana: the queue grows, replicas go from 6 to 10, two AWS nodes join, and the queue drains](docs/images/k8s-burst-run-3.png)

*One Kubernetes run in Grafana: the queue grows, two AWS nodes (`burst-…`) join, their throughput adds to our own, and the queue stops growing and drains.*

<details>
<summary>The same run: job time, queue wait and CPU</summary>

![Grafana: job duration on-prem and on AWS, queue wait, CPU busy and CPU steal per node](docs/images/k8s-burst-run-3-details.png)

*Our three worker nodes run at 100 % CPU for the whole overload, while the control node stays low. Jobs on AWS take slightly longer than on our own hardware. CPU steal stays near zero, so the host wasn't overloaded.*

</details>

**1. Bursting works on both, for about 5 cents per peak.** More than half of that is paid after the work is done, while the scale-down rules wait. The policy sets the bill, not the orchestrator.

**2. Half of the difference was plumbing.** Without bursting, Kubernetes' queue peaked 8 % higher. About half of that came from how old the queue signal was: Swarm's was 4 to 8 seconds late, so it started one worker too many, which happened to be needed when the load rose. Reacting faster wasn't better here. The other half came from jobs running about 2.5 % slower on the Kubernetes nodes, and we didn't find out why.

**3. Swarm needed our own code.** 120 lines of Python, against 34 lines of YAML for KEDA. Swarm also left waiting tasks stuck when a new node joined, so we had to work around that. Kubernetes retried them by itself.

This was one home server, one load profile and three runs per setup: a measurement of this system, not a general benchmark.

## Built with

| | |
|---|---|
| Orchestration | Docker Swarm, Kubernetes (k3s), KEDA |
| Infrastructure | Terraform, Ansible, Proxmox, AWS (EC2 Auto Scaling, S3, IAM), Tailscale |
| Automation | GitHub Actions, with a self-hosted runner on a Raspberry Pi |
| Application | C# / .NET 10, Redis, RustFS; autoscaler and burst controller in Python |
| Measurement | k6, Prometheus, Grafana |

## Where it could go next

**Scaling**

- **Predictive bursting:** start the nodes about 80 seconds before the queue needs them. Here, they started only once workers were already waiting.
- **A better signal:** scale on how long jobs wait, which is what users notice, instead of on queue length.
- **Faster capacity:** pre-built machine images or a warm pool, so a node doesn't install its software at boot.

**Automation and security**

- **OIDC instead of stored cloud keys,** so a pipeline gets short-lived AWS credentials.
- **Separate dev, test and prod environments,** with an approval step before prod. Here, every merge went straight to the only environment there was.
- **Pipeline and supply chain security from the start:** signed images, SBOMs and stricter isolation for the self-hosted runner. So far, actions are pinned to commits and images are scanned.

## Read more

- [Report](docs/report/): the project in six short chapters, with the [full results](docs/report/05-results-analysis.md)
- [Load tests](docs/loadtest.md): every run, including the ones that went wrong
- [Decision records](docs/adrs/): what we chose, what we rejected, and what turned out to be a mistake
- [All docs](docs/): how each part works

## Credits

Built by [@KrisztianKirschner](https://github.com/KrisztianKirschner) and [@HDani13](https://github.com/HDani13). The test images are from [ESA/Webb](https://esawebb.org/) (CC BY 4.0). The exact files we measured with, and the credit for each, are in [loadtest/source-set](loadtest/source-set/).

Licensed under the [MIT License](LICENSE).
