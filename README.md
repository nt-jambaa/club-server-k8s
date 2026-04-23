# club-server-k8s

A shared playground for our team to learn Kubernetes together. Run experiments,
write down what you learned, and push it here so others can follow along.

## Why this repo exists

We decided in our Kubernetes kickoff meeting that the best way to get
comfortable with K8s is to just try things — individually or in small groups —
and share the results in one place. This repo is that place.

## When Kubernetes actually helps

K8s is not always the right tool. It starts paying off when you hit one of
these:

- **Traffic**: 1M+ monthly users, or sudden 10x spikes (sales, holidays, etc.).
- **High availability**: the app cannot afford even a minute of downtime. K8s
  automatically reschedules workloads when a node dies.
- **Microservices**: you have 20–30 small services and managing them by hand is
  no longer realistic.

See [`docs/concepts.md`](docs/concepts.md) for a short overview of the core
Kubernetes building blocks (Cluster, Control Plane, Nodes, Pods).

## Repo structure

```
.
├── README.md               # you are here
├── docs/                   # shared notes and core concepts
│   └── concepts.md
└── experiments/            # one folder per experiment
    ├── _template/          # copy this to start a new experiment
    └── <your-experiment>/
```

- **`docs/`** — shared knowledge. Anything that is not tied to a single
  experiment goes here: concept explainers, comparisons, cheat sheets, meeting
  notes worth keeping.
- **`experiments/`** — one folder per experiment. Experiments can be run solo
  or by two or three people together. Each folder is self-contained and has
  its own README.

## Adding a new experiment

1. Copy `experiments/_template/` to `experiments/<your-experiment-name>/`.
2. Fill in the README inside it (what you tried, how to run it, results,
   what you learned).
3. Commit and push. No formal review required for now — this is a free
   playground.

## Rules

- **Language**: all documents in this repo are written in English.
- **Solo or group**: experiments can be done individually or together. Put
  group experiments under a topic name rather than a person's name.
- **Self-contained**: every experiment folder must have its own README
  explaining what it is and how to reproduce it.
- **Concepts go in `docs/`**: if you are writing something general about K8s
  (not tied to one experiment), add it under `docs/` instead.
- **Free to push**: this is a learning space, not production. Push directly,
  iterate freely. Do not edit someone else's experiment folder without
  talking to them first.

## Useful links

- [Kubernetes official docs](https://kubernetes.io/docs/)
- [kubectl quick reference](https://kubernetes.io/docs/reference/kubectl/quick-reference/)
- [killercoda K8s playground](https://killercoda.com/playgrounds) — try K8s in
  the browser with no local setup.
- [kind (Kubernetes in Docker)](https://kind.sigs.k8s.io/) — run a local
  cluster on your machine.
