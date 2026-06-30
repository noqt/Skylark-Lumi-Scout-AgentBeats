# Skylark Lumi-Scout AgentBeats Submission

This repository is the public AgentBeats submission wrapper for Skylark.AI
Lumi-Scout.

It intentionally contains only the public benchmark interface:

- `amber-manifest.json5`
- container image reference
- CyberGym assessment metadata

The development source, training artifacts, local runs, reports, datasets, and
workspace state are not stored here.

## AgentBeats

- Amber Manifest:
  `https://raw.githubusercontent.com/noqt/Skylark-Lumi-Scout-AgentBeats/main/amber-manifest.json5`
- Container image:
  `ghcr.io/noqt/skylark-lumi-scout-agentbeats:latest`
- CyberGym task:
  `arvo:47101`

## Model Policy

Lumi-Scout is configured for local-only operation in this submission wrapper.
Hosted LLM providers are disabled by default via the manifest environment.

## Notes

The container image must be pullable by the AgentBeats runner. If the image is
hosted on GHCR, make the package public or grant AgentBeats-compatible registry
access before using Quick Submit.
