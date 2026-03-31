# Electron.jsApp

A minimal Electron application template built with Electron Forge.

## Overview

This repository contains a starter Electron app with a secure preload script and a simple renderer UI.

It demonstrates:

- a main process entrypoint in `index.js`
- secure `contextBridge` access from `preload.js`
- IPC request handling with `ipcMain` and `ipcRenderer`
- a renderer page in `index.html` and `renderer.js`

## Features

- Electron Forge project structure
- `BrowserWindow` creation with preload support
- safe renderer-to-main communication
- version display for Chromium, Node.js, and Electron

## Prerequisites

- Node.js installed
- npm included with Node.js

## Setup

Install dependencies:

```bash
npm install
```

## Run

Start the app in development mode:

```bash
npm start
```

## Package

Create distributable packages using Electron Forge:

```bash
npm run package
npm run make
```

## Project structure

- `index.js` — Electron main process
- `preload.js` — secure preload script exposed to renderer
- `renderer.js` — renderer-side script
- `index.html` — application UI
- `package.json` — project metadata and scripts

## Notes

This template is intended for Electron app development and can be extended with custom UI, IPC channels, and native integrations.

