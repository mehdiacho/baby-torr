<div align="center">

# Baby Torr

**Direct browser-to-browser P2P file transfer powered by WebRTC — no file size limits, progress tracking, resume support, and instant link / QR code sharing.**

<p>
  <a href="#features"><strong>Features</strong></a>
  ·
  <a href="#architecture">Architecture</a>
  ·
  <a href="#getting-started">Getting Started</a>
  ·
  <a href="https://github.com/mehdiacho/baby-torr/issues">Report Bug</a>
</p>

[![WebRTC](https://img.shields.io/badge/Transport-WebRTC%20P2P-333333?style=flat-square&logo=webrtc&logoColor=white)](#architecture)
[![Node](https://img.shields.io/badge/Node-%3E%3D16-339933?style=flat-square&logo=nodedotjs&logoColor=white)](#getting-started)

</div>

---

## Features

- **Direct Browser-to-Browser Transfer:** Files stream peer-to-peer over WebRTC DataChannels without passing through a storage server.
- **No Artificial File Size Limits:** Stream large files directly with live transfer progress and resume capability.
- **Zero-Friction Sharing:** Share active transfer rooms via direct URL or generated QR code.

---

## Architecture

```mermaid
flowchart LR
    Sender["Sender Browser<br/>(React + Vite :3000)"] <-->|SDP / ICE Signaling| Signal["Express Signaling Server<br/>(server/ :3001)"]
    Receiver["Receiver Browser<br/>(React + Vite :3000)"] <-->|SDP / ICE Signaling| Signal
    Sender <==>|Direct WebRTC DataChannel<br/>P2P File Stream| Receiver
```

---

## Tech Stack

<p align="center">
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/WebRTC-333333?style=for-the-badge&logo=webrtc&logoColor=white" alt="WebRTC" />
  <img src="https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white" alt="Express" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js" />
</p>

---

## Getting Started

### Prerequisites

- **Node.js 16+** and **npm**
- A modern browser with WebRTC support

### Run Locally

```bash
git clone https://github.com/mehdiacho/baby-torr.git
cd baby-torr
npm install
npm start
```

- **Frontend:** http://localhost:3000
- **Signaling Server:** http://localhost:3001

---

## Contributing

Issues and pull requests are welcome.

## License

All Rights Reserved.
