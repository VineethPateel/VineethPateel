# Vineeth Pateel

Computer Science student at Georgia Tech (B.S., May 2028). I build AI/ML systems, backend services, and the occasional piece of embedded software.

[LinkedIn](https://www.linkedin.com/in/vineeth-pateel/) · [Email](mailto:vineethpateel@gmail.com)

## Featured projects

| Project | What it is | Stack |
|---|---|---|
| [**JustPlay**](https://github.com/VineethPateel/JustPlay) | Turns a phone recording of piano into sheet music. Onsets & Frames-style CNN-GRU transcriber (0.959 note F1 on 50 held-out MAESTRO test pieces), fine-tuned on simulated phone audio, with a beat tracker and notation engine that writes MusicXML | PyTorch, NumPy, mir_eval, music21 |
| [**TCG Market Agent**](https://github.com/VineethPateel/TCGplayer) | Multi-agent system that answers Magic and Pokémon card price questions from stored price data. A LangGraph supervisor routes through ingestion, analysis and verification agents, using a custom MCP server over Postgres price snapshots. On 34 evaluation cases the verification step cut ungrounded answers from 7 to 0, at the cost of more refusals | Python, LangGraph, MCP, Postgres, FastAPI, Docker, Pydantic |

## Research: Lightning at the Edge of Space

I'm an undergraduate researcher on Georgia Tech's Vertically Integrated Projects team (VIP-LES) that flies high-altitude balloons to study radiation from lightning, and I was Software Lead from Dec 2025 to May 2026. The team's code lives in shared repos; these are the parts I worked on:

- [**Ground station**](https://github.com/VIP-LES/leos-S26-ground-station/tree/leos-F26-ground-station) (Python, C, Raspberry Pi): the LoRa radio receive and acknowledgment code, balloon cutdown command tools, protobuf data decoding and logging, a front-panel status display, and a systemd service. About 27 of the branch's commits are mine, alongside one teammate with a similar number.
- [**module-radio**](https://github.com/VIP-LES/module-radio/tree/f26) (C): firmware for the radio module on the balloon, including radio protocol code, the CAN/Cyphal bridge, and rate testing. I co-developed it with a teammate.
- [**leos-sdk**](https://github.com/VIP-LES/leos-sdk): updates to the SX126x LoRa radio port for Linux and the Cyphal node.
- [**leos-S26-flight-computer**](https://github.com/VIP-LES/leos-S26-flight-computer): data logging and startup scripts.

## Skills

**Languages:** Python, Java, C, JavaScript, SQL, HTML/CSS
**AI/ML:** PyTorch, scikit-learn, pandas, LLMs, RAG, LangGraph, MCP
**Web & Tools:** React, Django, FastAPI, PostgreSQL, Docker, Git, Linux, Azure, Grafana
