# 🪟 MnemoPane Wiki

Welcome to **MnemoPane** — a quiet window into memory.

MnemoPane is a low-power, Wi-Fi enabled e-paper picture frame designed to feel less like a screen and more like a framed moment. Built on ESP32, it pairs locally, hosts its own admin interface, and refreshes gently — honoring the nature of e-paper and the rhythm of real life.

This Wiki serves as the living handbook for the project: design philosophy, hardware builds, firmware structure, and future evolution.

---

## 🌌 Vision

MnemoPane is not meant to stream endlessly or compete for attention.

It is inspired by Mnemosyne — keeper of memory — and exists as a still pane of light that gathers moments and holds them softly. Images linger. They change slowly. They breathe.

The goal is not speed.
The goal is presence.

---

## 🧭 Project Status

**Current Focus:** V1 – Feather ESP32-S3 Build

### V1 Delivers

* 7.3" 800×480 color e-paper display
* Static and slideshow modes
* Local Wi-Fi pairing (captive portal)
* Local Admin UI
* microSD image storage
* Deep sleep between refreshes
* OTA firmware updates

### Future Directions

* V2 – Expanded ESP32-S3 hardware
* V3 – Raspberry Pi experimental build
* Cloud album integration
* Enhanced enclosure iterations

---

## 🧠 Architecture Overview

MnemoPane consists of:

* **Display Layer** – Waveshare 7.3" color e-paper panel
* **Control Layer** – ESP32-S3
* **Storage Layer** – microSD
* **Power Layer** – 1S LiPo battery
* **Network Layer** – Wi-Fi (local-first)
* **Update Layer** – OTA firmware mechanism

The system is intentionally modular to allow hardware upgrades without rewriting the entire firmware stack.

---

## 🛠 Wiki Sections

### 📘 Project Documentation

* Project Overview
* User Experience Flow
* Firmware Architecture
* OTA Update Process
* Test Plan

### 🔌 Hardware Builds

* V1 – Feather ESP32-S3 Wiring
* Power Architecture
* Display Integration
* Enclosure Design

### 🖼 Image Processing

* Resize strategy
* Dithering approach
* Panel color constraints

### 🔄 Updates & Releases

* Version history
* Release notes
* Upgrade procedures

---

## 🧩 Design Principles

* Respect e-paper refresh limitations
* Sleep aggressively between updates
* Maintain offline operability
* Avoid unnecessary complexity
* Keep user interaction simple and predictable

MnemoPane is meant to feel like an object — not a gadget.

---

## 📍 Navigation Tip

If you're building:
Start with **Hardware → V1 Feather Build**

If you're developing firmware:
Start with **Firmware Architecture**

If you're exploring the idea:
Begin with the **Vision** and **Project Overview**

---

MnemoPane is still young.
Like memory itself, it will evolve — slowly, deliberately, and with care.
