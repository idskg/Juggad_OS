# JugaadOS

JugaadOS is a project to turn a spare Android phone into a second screen for a Linux workstation. It is designed to show CPU and memory usage, public GitHub repository stats, and recent commits on a dashboard you can read at a glance.

JugaadOS is in early development. The dashboard configuration contract is [in review](https://github.com/idskg/Juggad_OS/pull/1), and there is no installable release yet.

- [How it works](#how-it-works)
- [Getting started](#getting-started)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)

## How it works

The planned system has three parts.

| Component | Planned stack | Role |
| --- | --- | --- |
| Linux companion | Node.js and TypeScript | Collects metrics, stores the approved configuration, and sends dashboard updates over the local network. |
| Desktop setup and preview | React | Lets you choose and order widgets, preview the layout, and approve pairing. |
| Android display | Kotlin and Jetpack Compose | Pairs with the companion and renders a read-only dashboard with data freshness indicators. |

The configuration describes what appears on screen, including widget order, theme, and preferred column count. The companion sends readings separately so the Android display and desktop preview can use the same configuration with sample or live data. CPU and RAM readings are local. Public GitHub data requires internet access.

## Getting started

You need Git to inspect the project and contribute. Clone your fork if you plan to push changes. To inspect the upstream repository, run:

```sh
git clone https://github.com/idskg/Juggad_OS.git
cd Juggad_OS
```

For the dashboard contract, see [PR #1](https://github.com/idskg/Juggad_OS/pull/1). Its files include the v1 JSON Schema, an example with all four supported widgets, and an invalid example that requests five columns.

## Roadmap

- Agree on the dashboard, source data, and sync contracts and their example fixtures.
- Render CPU and RAM from fixtures in the Android display and desktop preview.
- Validate QR pairing and live updates on a Linux host and a physical Android phone.
- Add public GitHub stats and recent commits, optional prompt-based configuration, and manual templates.
- Test reconnect behavior, accessibility, and low-end device performance before publishing a pilot release.

## Contributing

1. Fork the repository and create a branch from the latest upstream `main`.
2. Keep each change focused. Include relevant fixture updates when changing a shared contract.
3. Open a draft pull request against upstream `main`. Describe what changed and how you verified it.

Report bugs and propose changes through [GitHub Issues](https://github.com/idskg/Juggad_OS/issues).

## License

JugaadOS is licensed under the [MIT License](LICENSE).
