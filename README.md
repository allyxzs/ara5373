# 🧩 ARA 5373 · Guide · Memory & Learning

[![CI](https://github.com/allyxzs/ara5373/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5373/actions/workflows/ci.yml)
[![Pages](https://github.com/allyxzs/ara5373/actions/workflows/pages.yml/badge.svg)](https://allyxzs.github.io/ara5373/)
![Crystal](https://img.shields.io/badge/Crystal-core-000000?logo=crystal)
![License](https://img.shields.io/badge/license-MIT-green)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [Live page](https://allyxzs.github.io/ara5373/)

## About
A local-first, trilingual mind agent for **Memory & Learning** in the **Guide** role. Record moments and build the retrospective.

- 🧩 Memory & Learning goals
- 🧩 Memory & Learning kit
- 🧩 Memory & Learning calendar
- 🧩 Memory & Learning favorites

## Screenshot
![ARA 5373 screenshot](docs/screenshot.png)

## Demo
![ARA 5373 demo](docs/demo.gif)

## How to use
Open the live page, pick English, Português or Español (your choice is saved), and use the tools on the page. Your entries are saved automatically in this browser.

## Privacy & limits
Everything runs locally: data stays in your browser (localStorage), with no accounts and no tracking. Educational well-being content only: it does not diagnose and does not replace therapy or professional care. If you are in crisis, seek professional or emergency help.

## Development
Crystal is the primary language: the tested core lives in `src/ara5373.cr` with specs in `spec/ara5373_spec.cr`; `index.html` is the local-first web interface mirroring that logic.

```sh
crystal spec
node tests/run.mjs
```
