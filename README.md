# OpsDeck

<p align="center">
  <strong>Evidence-first operations for InterSystems IRIS.</strong><br>
  Observe live state · Rehearse changes · Forecast impact · Execute with authority · Verify what actually happened
</p>

<p align="center">
  <a href="https://kennethjsmithdev.github.io/OpsDeck/"><strong>🚀 LIVE SAFE DEMO</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/KennethJSmithDev/OpsDeck/releases/tag/v1.0.0"><strong>📦 GITHUB RELEASE</strong></a>
  &nbsp;·&nbsp;
  <a href="docs/NATIVE_INSTALL.md"><strong>🛠️ INSTALL</strong></a>
  &nbsp;·&nbsp;
  <a href="docs/DOCKER_QUICKSTART.md"><strong>🐳 DOCKER QUICK START</strong></a>
  &nbsp;·&nbsp;
  <a href="docs/EVALUATOR_GUIDE.md"><strong>🧭 EVALUATOR GUIDE</strong></a>
</p>
<p align="center">
  <img src="assets/OpsDeckLogo.png" alt="OpsDeck — Operations Console for InterSystems IRIS" width="720">
</p>


OpsDeck is an open-source operations environment for InterSystems IRIS. It helps administrators understand live state, review a proposed change, and verify the result. IRIS remains authoritative for its state and permissions.

## Why OpsDeck?

Operations deserve more than a success message. OpsDeck brings the steps around a change into one workspace: observe, rehearse, forecast the impact, review the plan, confirm, and check the result against IRIS. Observe Only lets an operator explore and rehearse without dispatching changes.

## Explore the product

- **See your environment:** inspect applications, access, tasks, logs, packages, and other available IRIS views.
- **Review before acting:** rehearse an operation and understand its expected impact before confirming a plan.
- **See what happened:** follow read-back, receipts, and session evidence to distinguish an observation from a verified operation.
- **Learn in context:** turn on guidance for workspace orientation, field Help, and explanations as you work.
- **Work your way:** use a responsive interface on desktop or mobile, with a compact operator view and customizable presentation.

Capability and authority depend on the version, operation, and environment. See the [Product Guide](docs/PRODUCT_GUIDE.md) for the workflow, supported capabilities, and boundaries.

## Try OpsDeck

Open the **[Safe Demo](https://kennethjsmithdev.github.io/OpsDeck/)** without an IRIS instance or credentials. Turn **Learning ON**, explore **Applications**, then review a rehearsal and its evidence. Switch Demo Access personas to see how authority changes the experience.

The demo uses sample data and does not connect to a live IRIS instance. Follow the [Evaluator Guide](docs/EVALUATOR_GUIDE.md) for a guided tour.

## Get OpsDeck

The latest published GitHub release is **[v1.0.0](https://github.com/KennethJSmithDev/OpsDeck/releases/tag/v1.0.0)**. Follow [Native Installation](docs/NATIVE_INSTALL.md) or the [Docker Quick Start](docs/DOCKER_QUICKSTART.md) to get started.

The current `main` source is **v1.1.0 — Guided Contextual Learning**. Native package lifecycle checks passed at their recorded scope; full authenticated browser qualification of the installed v1.1.0 package remains unverified. See [Product Status](docs/PRODUCT_STATUS.md) for release, package, and demo details.

## Built with the IRIS community

OpsDeck implements [DPI-I-261: IRIS and ZPM (Open Exchange) integration](https://ideas.intersystems.com/ideas/DPI-I-261), bringing package discovery and reviewed operations into the Packages workspace. The Ideas Portal identifies OpsDeck as a community implementation, and Kenneth Smith (`@Doc`) is recognized in the [Ideas Portal Hall of Fame](https://community.intersystems.com/post/intersystems-ideas-news-34). See [Community Ideas Status](docs/COMMUNITY_IDEAS_STATUS.md) for the scope.

OpsDeck was built for the **InterSystems Programming Contest: Build Your Own Management Portal (2026)**.

## Documentation

- **[Product Guide](docs/PRODUCT_GUIDE.md):** capabilities, operation workflow, security, and known boundaries.
- **[Product Status](docs/PRODUCT_STATUS.md):** source, releases, package observations, and qualification.
- **[Evaluator Guide](docs/EVALUATOR_GUIDE.md):** explore the demo and the qualified release.
- **Installation:** [Native Installation](docs/NATIVE_INSTALL.md) · [Docker Quick Start](docs/DOCKER_QUICKSTART.md).
- **[Capability Inventory](docs/CAPABILITY_INVENTORY.md):** operation counts and evidence scope.
- **[Roadmap](docs/ROADMAP.md):** historical planning and links to current status.
- **[Community Ideas Status](docs/COMMUNITY_IDEAS_STATUS.md):** community contributions and provenance.
- **[Security Policy](SECURITY.md)** · **[MIT License](LICENSE)**

## Support and contributions

Use [GitHub Issues](https://github.com/KennethJSmithDev/OpsDeck/issues) for bugs, questions, and ideas. Do not include passwords, tokens, private keys, or other secrets in reports.

## Development transparency

This project is developed through human-directed, AI-assisted collaboration. AI assistants, including ChatGPT and OpenAI Codex, contribute to research, design, code, tests, documentation, and reviews. Some project materials are AI-generated or substantially AI-assisted; they are not represented as exclusively human-authored.

Kenneth J. Smith directs the project, decides what is accepted and published, and takes responsibility for its releases. Functionality and verification claims are limited to the evidence documented for the relevant version. This disclosure does not replace individual contributor credits, dependency licenses, or third-party attribution.
