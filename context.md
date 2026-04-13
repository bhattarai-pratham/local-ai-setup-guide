# Local AI Setup Guide

### Ollama + Google Gemma 4 + Obsidian MCP

**Author:** Pratham Bhattarai
**Last updated:** April 2026  
**Stack:** Ollama · Google Gemma 4 · Obsidian · obsidian-mcp

---

## Overview

This guide walks you through building a fully private, local AI stack from scratch. By the end you will have:

- **Ollama** running Google Gemma 4 locally on your machine
- **Obsidian** set up as your personal knowledge base
- **Obsidian MCP** connecting Gemma 4 directly to your notes

All data stays on your machine. No API keys. No subscriptions. No cloud.

---

## Prerequisites

Before you start, check that your system meets the minimum requirements.

### Hardware

| Gemma 4 Model                   | RAM Required | VRAM (GPU) | Disk Space |
| ------------------------------- | ------------ | ---------- | ---------- |
| `gemma4:e2b` (2B)               | 8 GB         | 4 GB       | 7.2 GB     |
| `gemma4:e4b` (4B) — recommended | 12 GB        | 6 GB       | 9.6 GB     |
| `gemma4:26b` (MoE)              | 16 GB        | 8 GB       | 18 GB      |
| `gemma4:31b` (Dense)            | 32 GB        | 20 GB      | 24 GB      |

> **Not sure which to pick?** Start with `gemma4:e4b`. It runs on most modern laptops and delivers excellent results for everyday tasks.

### Software

- **Operating system:** Windows 10+, macOS 14 (Sonoma)+, or Linux (Ubuntu 20.04+)
- **Node.js:** v18 or higher — required for Obsidian MCP
- **Internet connection:** needed only for the initial downloads

#### Check Node.js version

```bash
node --version
# Should print v18.x.x or higher
```

If Node.js is not installed, download it from [nodejs.org](https://nodejs.org) and install the LTS version.

---

## Part 1 — Install Ollama

Ollama is the runtime that downloads and runs AI models locally. It also exposes a local REST API so any tool that works with OpenAI can use your local model instead.

### Step 1.1 — Download and install

**Windows**

1. Go to [ollama.com/download](https://ollama.com/download)
2. Click **Download for Windows**
3. Run the `.exe` installer
4. Follow the on-screen prompts — installation is automatic

Alternatively, use Windows Package Manager (winget):

```powershell
winget install Ollama.Ollama
```

**macOS**

1. Go to [ollama.com/download](https://ollama.com/download)
2. Click **Download for Mac**
3. Open the `.dmg` file
4. Drag **Ollama** into your Applications folder
5. Open Ollama from Applications — it will appear in your menu bar

Alternatively, use Homebrew:

```bash
brew install ollama
```

**Linux**

Run the official one-line install script:

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

This installs the Ollama binary and automatically creates a `systemd` service so Ollama starts on boot.

To check the service is running:

```bash
sudo systemctl status ollama
```

### Step 1.2 — Verify the installation

Open a terminal (or PowerShell on Windows) and run:

```bash
ollama --version
```

You should see output like:

```
ollama version 0.6.x
```

If you get a "command not found" error, restart your terminal. On Windows, you may need to restart your computer for the PATH to update.

### Step 1.3 — Start the Ollama server (Linux only)

On macOS and Windows, the Ollama app starts the server automatically when you open it. On Linux, start it manually if needed:

```bash
ollama serve
```

Or enable it as a background service:

```bash
sudo systemctl start ollama
sudo systemctl enable ollama   # auto-start on boot
```

---

## Part 2 — Install Google Gemma 4

Gemma 4 is Google DeepMind's latest open model family. It is licensed under Apache 2.0, meaning free for personal and commercial use, with no restrictions.

### Step 2.1 — Pull and run Gemma 4

Run the following command. This downloads the default model (E4B, 9.6 GB) and immediately opens a chat session:

```bash
ollama run gemma4
```

To choose a specific size:

```bash
# Smallest — good for basic laptops (7.2 GB download)
ollama run gemma4:e2b

# Recommended for most users (9.6 GB download)
ollama run gemma4:e4b

# High quality — Mixture of Experts, needs 8 GB VRAM (18 GB download)
ollama run gemma4:26b

# Best quality — Dense 31B, needs 20 GB VRAM (24 GB download)
ollama run gemma4:31b
```

The first run will take a few minutes while the model downloads. Progress is displayed in the terminal.

### Step 2.2 — Test the chat session

Once the download is complete, Ollama drops you straight into a chat prompt:

```
>>> Send a message (/? for help)
```

Type a question and press **Enter**. For example:

```
>>> What is the capital of Australia?
```

You are now running Gemma 4 locally. To exit the chat session, type:

```
>>> /bye
```

### Step 2.3 — Verify the API is running

Ollama automatically starts a local REST API at `http://localhost:11434`. Test it with this command in a new terminal:

```bash
curl http://localhost:11434/api/generate \
  -d '{"model": "gemma4", "prompt": "Hello!", "stream": false}'
```

You should receive a JSON response with Gemma 4's reply. This API is compatible with the OpenAI format, so any tool built for ChatGPT can be pointed here instead.

### Step 2.4 — Useful Ollama commands

| Command                | What it does                           |
| ---------------------- | -------------------------------------- |
| `ollama list`          | List all downloaded models             |
| `ollama pull gemma4`   | Download the latest version of a model |
| `ollama rm gemma4:e2b` | Remove a model to free disk space      |
| `ollama ps`            | Show currently running models          |
| `ollama show gemma4`   | Show model details and configuration   |

---

## Part 3 — Set Up Obsidian

Obsidian is a local-first note-taking app that stores all your notes as plain Markdown files on your machine. It is your personal knowledge base.

### Step 3.1 — Download and install Obsidian

1. Go to [obsidian.md](https://obsidian.md)
2. Click **Download** and choose your operating system
3. Install the application:
   - **Windows:** run the `.exe` installer
   - **macOS:** open the `.dmg` and drag Obsidian to Applications
   - **Linux:** run the `.AppImage` or install via Snap/Flatpak

### Step 3.2 — Create a vault

A vault is the folder where all your notes live. When you first open Obsidian:

1. Click **Create new vault**
2. Give it a name — for example `My Knowledge Base`
3. Choose a folder on your computer where you want notes stored
4. Click **Create**

> **Remember this folder path.** You will need it in Part 4 when connecting the MCP server.

### Step 3.3 — Install the Local REST API plugin

The Obsidian MCP server communicates with Obsidian through the **Local REST API** community plugin. This must be installed and running before MCP will work.

1. In Obsidian, open **Settings** (gear icon, bottom left)
2. Click **Community plugins** in the left sidebar
3. Turn off **Restricted mode** if prompted, then click **Browse**
4. Search for `Local REST API`
5. Click **Install**, then click **Enable**
6. Go back to Settings and click **Local REST API** in the left sidebar
7. Copy the **API Key** shown — you will need this in Part 4

> The plugin creates a local HTTPS server inside Obsidian, usually on port `27124`. Obsidian must be open and running for the MCP connection to work.

---

## Part 4 — Connect Obsidian MCP to Gemma 4

The Obsidian MCP server is the bridge between Gemma 4 and your vault. Once connected, Gemma 4 can search, read, and write notes directly.

### Step 4.1 — Install the MCP server

Open a terminal and run:

```bash
npx obsidian-mcp /path/to/your/vault
```

Replace `/path/to/your/vault` with the actual path to your Obsidian vault folder. Examples:

```bash
# macOS / Linux
npx obsidian-mcp /Users/pratham/Documents/MyKnowledgeBase

# Windows (use forward slashes or double backslashes)
npx obsidian-mcp C:/Users/Pratham/Documents/MyKnowledgeBase
```

> `npx` downloads and runs the package automatically — no separate install step required. Node.js v18+ must be installed.

The first time you run this, npx will ask you to confirm the installation of the `obsidian-mcp` package. Type `y` and press Enter.

### Step 4.2 — Configure the MCP client

To let Gemma 4 use the Obsidian MCP server, you need an MCP-aware client. The simplest option is **mcphost**, a lightweight command-line bridge.

**Install mcphost:**

```bash
# macOS / Linux
curl -fsSL https://raw.githubusercontent.com/mark3labs/mcphost/main/install.sh | bash

# Windows — download the binary from:
# https://github.com/mark3labs/mcphost/releases
```

**Create a config file** — save this as `mcp-config.json` in your home directory:

```json
{
  "mcpServers": {
    "obsidian": {
      "command": "npx",
      "args": ["-y", "obsidian-mcp", "/path/to/your/vault"],
      "env": {
        "OBSIDIAN_API_KEY": "your-api-key-from-step-3.3"
      }
    }
  }
}
```

Replace `/path/to/your/vault` with your vault path and `your-api-key-from-step-3.3` with the API key you copied from the Local REST API plugin settings.

**Start mcphost with Gemma 4:**

```bash
mcphost -m ollama:gemma4 --config ~/mcp-config.json
```

This launches an interactive chat session where Gemma 4 has access to all the tools exposed by the Obsidian MCP server.

### Step 4.3 — What Gemma 4 can now do with your vault

Once connected, you can ask Gemma 4 things like:

```
Search my notes for anything about machine learning
```

```
Read the file Research/AI Ethics.md and summarize it
```

```
What did I write about project deadlines last month?
```

```
Create a new note called "AI Summary" with a summary of what I know about local AI
```

Gemma 4 will call the appropriate Obsidian MCP tools automatically and respond using the content of your notes.

---

## Part 5 — Troubleshooting

### Ollama not responding

Check that the server is running:

```bash
curl http://localhost:11434
```

If you get no response, start Ollama manually:

```bash
ollama serve
```

### Port 11434 already in use

```bash
# Find what's using the port (macOS / Linux)
lsof -i :11434

# Kill the process and restart Ollama
sudo pkill ollama
ollama serve
```

### Model download is slow or interrupted

```bash
# Remove the partial download and retry
ollama rm gemma4
ollama pull gemma4
```

### Obsidian MCP can't connect to vault

- Make sure **Obsidian is open** when you run the MCP server
- Make sure the **Local REST API plugin is enabled** in Obsidian settings
- Double-check the API key matches what is shown in the plugin settings
- Confirm the vault path in your `mcp-config.json` is correct and uses the right slash style for your OS

### npx command not found

Node.js is either not installed or not on your PATH. Download it from [nodejs.org](https://nodejs.org) and reinstall, then restart your terminal.

### Gemma 4 gives poor or slow responses

- Try a smaller model (`gemma4:e2b`) if your hardware is limited
- Lower the temperature for more focused answers by setting it in a Modelfile — see the Ollama documentation at [ollama.com](https://ollama.com)
- Make sure your GPU is being used: run `ollama ps` while a model is loaded and check the Processor column

---

## Quick Reference

### Start the full stack

```bash
# 1. Start Ollama (macOS/Windows: just open the app)
ollama serve

# 2. Open Obsidian (must stay open)

# 3. Start the MCP session with Gemma 4
mcphost -m ollama:gemma4 --config ~/mcp-config.json
```

### Useful links

| Resource               | URL                                             |
| ---------------------- | ----------------------------------------------- |
| Ollama download        | https://ollama.com/download                     |
| Gemma 4 on Ollama      | https://ollama.com/library/gemma4               |
| Obsidian download      | https://obsidian.md                             |
| obsidian-mcp on GitHub | https://github.com/StevenStavrakis/obsidian-mcp |
| mcphost on GitHub      | https://github.com/mark3labs/mcphost            |
| Node.js download       | https://nodejs.org                              |

---

_Guide prepared for PMP MAPP Assessment — Pratham Bhattarai, Student ID 321280_
