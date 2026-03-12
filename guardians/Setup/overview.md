---
sidebar_position: 0
---

# Setup Overview

Setting up a Fedimint federation is a coordinated process between all guardians. Before diving into a platform-specific guide, here's what the process looks like at a high level.

## Before You Start

Make sure you have:

- **Agreed on guardians.** Decide who will be part of the federation and how many guardians you'll have (minimum 4 recommended).
- **A Bitcoin node.** Each guardian needs access to a Bitcoin full node. Fedimint can be run using APIs like mempool.space, but that isn't recommended.
- **A server.** Each guardian runs a Fedimint node — this can be a Raspberry Pi, a home server, a cloud VPS, or a dedicated node platform like Start9 or Umbrel.
- **A way to coordinate.** You'll need to exchange configuration data with your fellow guardians during setup (e.g. via a group chat).

## The Setup Process

1. **Install Fedimint** on your chosen platform.
2. **Start the Guardian UI** — this is a web interface that guides you through the setup ceremony.
3. **Create or join a federation setup**
    * **Lead Guardian:** Sets their own name, the federation name and other federation settings. *Only one guardian can be lead!*
    * **Other Guardians:** Only has to set their own name
4. **Exchange setup codes** — each guardian shares their setup code and adds the setup codes of the others.
5. **Start DKG** — once allguardians are ready they start the distributed key generation. This may take a few minutes.
6. **Federation is live** — once DKG finishes the federation starts running. It will wait for the first session (about 3 minutes) to finish before showing the invite code in the admin UI. After that it is ready for the first deposit and to connect a [Lightning Gateway](https://github.com/fedimint/fedimint/blob/master/docs/gateway.md) to it.

The entire ceremony typically takes 10–15 minutes once everyone is ready.

## Choose Your Platform

Pick the guide that matches your setup, different guardians can use different setup methods **as long a they use the same Fedimint version** during setup:

- **[Start9](/guardians/setup/start9)** — Run Fedimint as a service on your Start9 personal server.
- **[Umbrel](/guardians/setup/umbrel)** — Install Fedimint from the Umbrel app store.
- **[Nodana](/guardians/setup/nodana)** — Managed hosting for Fedimint guardians.
- **[Docker](/guardians/setup/docker)** — Run Fedimint directly with Docker on any Linux server.

## After Setup

Once your federation is running:

- **Share the invite code** with your community so they can join from their wallet app.
- **Monitor your node** — keep it online and connected. The Guardian UI shows federation status.
- **Set up a Lightning Gateway** — this lets your federation members send and receive Lightning payments. Anyone can run a gateway, not just guardians.
