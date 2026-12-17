# Hi, I'm Rodrigo 👋

Software engineer from São Paulo. I build open source software that lets you control your smart home **locally, without the vendor's cloud**.

Many devices only work through a closed app. I reverse-engineer how they communicate, write a typed and tested SDK for that protocol, and then build a Home Assistant integration on top of it, so anyone can install it through HACS.

[![Sponsor](https://img.shields.io/badge/Sponsor-%E2%9D%A4-db61a2?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/roquerodrigo) [![Website](https://img.shields.io/badge/rodrigoroque.dev-0969da?style=for-the-badge&logo=googlechrome&logoColor=white)](https://www.rodrigoroque.dev) [![LinkedIn](https://img.shields.io/badge/LinkedIn-0a66c2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/roque-rodrigo)

## 🏠 Home Assistant integrations

| Integration | What it does |
| --- | --- |
| [ha-ttlock-ble](https://github.com/roquerodrigo/ha-ttlock-ble) | TTLock smart locks over Bluetooth: local control, real-time events and battery |
| [ha-xiaomi-vacuum](https://github.com/roquerodrigo/ha-xiaomi-vacuum) | Xiaomi robot vacuums: rooms, zones, settings and the rendered map, over the local network |
| [ha-tplink-deco](https://github.com/roquerodrigo/ha-tplink-deco) | TP-Link Deco mesh Wi-Fi: connected clients, per-device speed and node health, with no cloud |
| [ha-neakasa-litterbox](https://github.com/roquerodrigo/ha-neakasa-litterbox) | Neakasa M1 self-cleaning litter box: sand level, alerts and each cat's visits, with real-time push |
| [ha-homekit-secure-video](https://github.com/roquerodrigo/ha-homekit-secure-video) | Your cameras in the Apple Home app, recording motion clips to iCloud with HomeKit Secure Video |
| [ha-tuya-ble](https://github.com/roquerodrigo/ha-tuya-ble) · [ha-tuya-ipc-p2p](https://github.com/roquerodrigo/ha-tuya-ipc-p2p) | Tuya Bluetooth devices, and native P2P camera video without the cloud RTSP link |
| [ha-samsung-frame](https://github.com/roquerodrigo/ha-samsung-frame) | Your own pictures and Art Mode on a Samsung The Frame TV |
| [ha-midea-dishwasher](https://github.com/roquerodrigo/ha-midea-dishwasher) | Midea dishwashers: cycle progress, rinse aid and salt warnings, programs |
| [ha-samsung-climate-ir](https://github.com/roquerodrigo/ha-samsung-climate-ir) | Samsung air conditioners through an infrared blaster, WindFree included |
| [ha-docker-monitor](https://github.com/roquerodrigo/ha-docker-monitor) | Docker containers: CPU, memory, health checks and uptime, from local or remote hosts |
| [ha-battery-card](https://github.com/roquerodrigo/ha-battery-card) · [ha-anthropic-theme](https://github.com/roquerodrigo/ha-anthropic-theme) | A dashboard card for every battery, weakest first, and light and dark themes |

🇧🇷 For Brazil: [ha-enel-sp](https://github.com/roquerodrigo/ha-enel-sp) (electricity bill), [ha-correios](https://github.com/roquerodrigo/ha-correios) (parcel tracking), [ha-metro-sp](https://github.com/roquerodrigo/ha-metro-sp) (metro and train status) and [ha-metragen](https://github.com/roquerodrigo/ha-metragen) (water and gas metering).

## 📦 SDKs behind them

Async, strictly typed libraries that anyone can reuse outside Home Assistant:

[`ttlock-ble`](https://github.com/roquerodrigo/ttlock-ble) · [`tplink-deco-api`](https://github.com/roquerodrigo/tplink-deco-api) · [`xiaomi-vacuum-sdk`](https://github.com/roquerodrigo/xiaomi-vacuum-sdk) · [`neakasa-litterbox-sdk`](https://github.com/roquerodrigo/neakasa-litterbox-sdk) · [`tuya-ble-sdk`](https://github.com/roquerodrigo/tuya-ble-sdk) · [`tuya-ipc-p2p-sdk`](https://github.com/roquerodrigo/tuya-ipc-p2p-sdk) · [`midea-dishwasher-api`](https://github.com/roquerodrigo/midea-dishwasher-api) · [`fitdays-api`](https://github.com/roquerodrigo/fitdays-api)

MCP servers for LLM clients: [`tplink-deco-mcp-server`](https://github.com/roquerodrigo/tplink-deco-mcp-server) · [`fitdays-mcp-server`](https://github.com/roquerodrigo/fitdays-mcp-server)

## 🛠️ Tooling for other developers

- [ha-integration-blueprint](https://github.com/roquerodrigo/ha-integration-blueprint): a template for HACS integrations, with config/reauth/options flows, diagnostics, repairs, strict typing and a coverage gate
- [workflows](https://github.com/roquerodrigo/workflows): reusable GitHub Actions for HA integrations, Python SDKs, npm packages and Lovelace cards
- [release-autopilot](https://github.com/roquerodrigo/release-autopilot): semantic releases with notes written for the people who use the project
- [home-assistant-autopilot](https://github.com/roquerodrigo/home-assistant-autopilot): validates integrations, cards, themes and templates for the Home Assistant Marketplace

## 🚇 Open data on São Paulo transit

[transporte-sp](https://github.com/roquerodrigo/transporte-sp) is an open, auditable database of São Paulo's metro, trains, BRT and planned expansions, with the source of every field documented. I also build tools and mods that bring real Origin-Destination survey data into Subway Builder.

## 💙 Support my work

- 🛒 **Buying hardware.** I can't support a device I don't own. Every new lock, camera or appliance has to be bought and taken apart first.
- 🔍 **Reverse engineering time.** Working out a closed protocol takes many hours of packet captures and trial and error before any code exists.
- 🛠️ **Maintenance.** Keeping up with Home Assistant releases, vendor firmware changes, bug reports and CI, so the integrations you already use keep working.

If my projects are useful to you, please consider [becoming a sponsor](https://github.com/sponsors/roquerodrigo). Every sponsor helps keep them free, local and maintained. Thank you!
