<h1 align="center">edu-network</h1>

<p align="center">
  <b>«Мережева лабораторія»: a computer network trainer for grades 5–11 that runs in the browser.</b><br>
  Build a network from computers, switches and routers, set IP addresses, the mask and the gateway, and test the connection with ping. A fork of <a href="https://github.com/michael-borck/netsim">NetSim</a> (MIT).
</p>

<p align="center">
  <a href="https://github.com/zavada123/edu-network/actions/workflows/deploy.yml"><img alt="Build and deploy" src="https://github.com/zavada123/edu-network/actions/workflows/deploy.yml/badge.svg?branch=main"></a>
  <a href="https://zavada123.github.io/edu-network/"><img alt="Live demo" src="https://img.shields.io/badge/demo-live-2ea44f?logo=githubpages&logoColor=white"></a>
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-blue.svg"></a>
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-strict-3178c6?logo=typescript&logoColor=white">
  <img alt="React 19" src="https://img.shields.io/badge/React-19-61dafb?logo=react&logoColor=black">
</p>

<p align="center">
  <a href="https://zavada123.github.io/edu-network/"><b>Live demo</b></a> ·
  <a href="https://eduprostir.com/network"><b>On EduProstir</b></a> ·
  <a href="#installation">Installation</a> ·
  <a href="#usage">Usage</a> ·
  <a href="#api">API</a> ·
  <a href="README.upstream.md">NetSim README</a>
</p>

<p align="center">
  <a href="https://zavada123.github.io/edu-network/"><img src="docs/screenshot.png" alt="edu-network: the task «Роутер і шлюз» with a checklist, a network of a computer, a switch and a router, and the device form with IP address, mask and gateway" width="800"></a>
</p>

## Why

A school rarely has spare switches and routers, and a real network is hard to break and fix in a 45-minute lesson. Professional simulators need an install and a command line that a student in grade 5 does not know yet. `edu-network` runs in a browser tab without a server: the student drags devices onto a canvas, connects them with cables, fills in a form and sees the packets go along the cables.

The student-facing interface is in Ukrainian. It was built for [EduProstir](https://eduprostir.com) (the trainer «Мережева лабораторія» on `/network`).

## Features

- **Kids mode** (`mode="kids"`, the default, grades 5–9): no terminal. A device is set up in a form (IP address, mask, gateway), and the button «Перевірити зв'язок» sends a ping and explains in simple words why there is no reply.
- **Full mode** (`mode="full"`, grades 10–11): all NetSim tools, terminals with Linux commands (`ip addr`, `ip route`, `ping`, `traceroute`) and the original labs (in English). In the demo: `?mode=full`.
- **Packets on the canvas:** ARP and ICMP packets move along the cables.
- **Tasks with hints:** each goal can have a hint that the student opens with «💡 підказка» while the goal is not met.
- **Server-side grading:** the check uses the goals from the exercise library, never from the student's answer.

### Built-in exercises

| Grade | Exercise | Teaches |
|---|---|---|
| 5 | Перша мережа | connect cables, give addresses, test the connection |
| 5 | Знайди помилку | find why a computer does not reply, find two devices with the same address |
| 5 | Роутер і шлюз | two different networks and a gateway |

## Installation

```bash
npm install github:zavada123/edu-network#<commit>
```

Pin a commit, so that an update never changes the exercises you have already given out. The built package is committed in `lib/`. Peer dependencies: `react` and `react-dom` 19 or newer.

## Usage

```tsx
import { EduNetwork } from "edu-network/react"
import "edu-network/style.css"

<EduNetwork mode="kids" />
```

One exercise on a lesson page:

```tsx
import { scenarios } from "edu-network/core"

<EduNetwork scenario={s} initialNetwork={saved} selfCheck={false} onChange={save} />
```

In this mode the trainer stores nothing in the browser. The CSS variable `--enet-height` sets the height. A page can have only one trainer.

## API

`edu-network/core` has no React, so a server can use it.

- `scenarios`: the exercise library (id, grade, title, task lines, topic passports, the start network with goals and the reference network).
- `parseNetwork(json)`: reads the network from the student's answer within `LIMITS` (40 devices, 80 cables) and keeps only devices, addresses, routes and cables.
- `grade(scenario, json)`: builds the network again and checks the goals of the exercise from the library, not from the answer.
- `describeNetwork(json)`: lines for the teacher (addresses, gateways, cables).
- `Network`, `KIDS_LABS`, `LABS`, `runChecks`, `serializeNetwork`, `restoreNetwork`, `explainFailure`: the engine, the labs and the check.

### Write a task

A task is a JSON schema with a `lab` field (see `src/labs/kids.ts` and [docs/LAB_AUTHORING.md](docs/LAB_AUTHORING.md)). Any goal can have a `hint`. Check types for kids: `linked` (devices are connected with a cable) and `unique-ips` (all addresses are different). Each task has a test in `src/labs/kids.test.ts`: it fails at the start and passes after the correct solution.

## Development

```bash
npm ci
npm run dev        # the demo page
npm test           # tests of the engine and the labs
npm run build:lib  # the package in lib/
```

The documentation of NetSim itself (user guide, labs, design, architecture decisions) is in [README.upstream.md](README.upstream.md) and [docs/](docs/).

## License

[MIT](LICENSE), © 2026 Michael Borck (NetSim) and the contributors of this fork.
