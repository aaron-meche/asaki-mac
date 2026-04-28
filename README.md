# Asaki Mac

> An AI-powered background daemon for macOS that intercepts a global keyboard shortcut, extracts a question from the clipboard using multiple concurrent AI models, resolves the best answer via a consensus model, and delivers the result as a native macOS notification.

---

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [How It Works](#how-it-works)
- [Project Structure](#project-structure)
- [Tech Stack](#tech-stack)
- [Setup & Installation](#setup--installation)
- [Configuration](#configuration)
- [AI Pipeline](#ai-pipeline)
- [Notification System](#notification-system)
- [Development Guide](#development-guide)
- [Error Handling](#error-handling)

---

## Overview

Asaki Mac is a persistent macOS background process (npm-based daemon) that listens for a user-defined global keyboard shortcut. When triggered, it:

1. Reads the current system clipboard contents
2. Use AI model to parse clipboard content into a JSON Object... { question: string, options?: string[]}
3. Fans out the question to multiple AI models concurrently to generate candidate answers
4. Runs a final **consensus model** pass to evaluate all responses and determine the single best answer
5. Delivers the result to the user via a native macOS system notification

The daemon runs silently in the background and requires no visible UI — the entire interaction is keyboard-driven and notification-delivered.

---

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    macOS Global Shortcut                │
│              (e.g. Cmd+Shift+A via iohook)              │
└────────────────────────┬────────────────────────────────┘
                         │ trigger
                         ▼
┌─────────────────────────────────────────────────────────┐
│                  Clipboard Reader                       │
│           (reads active system clipboard)               │
└────────────────────────┬────────────────────────────────┘
                         │ raw text
                         ▼
┌─────────────────────────────────────────────────────────┐
│              Extraction Layer (rueter-ai)               │
│  Parallel calls to N models → structured question obj   │
│  { question: string, choices?: string[] }               |
└────────────────────────┬────────────────────────────────┘
                         │ structured question
                         ▼
┌─────────────────────────────────────────────────────────┐
│              Answer Layer (rueter-ai)                    │
│     Fan-out: N models answer the structured question     │
│         All responses collected concurrently             │
└────────────────────────┬────────────────────────────────┘
                         │ array of candidate answers
                         ▼
┌─────────────────────────────────────────────────────────┐
│              Consensus Layer (rueter-ai)                 │
│   Single model evaluates all candidates → best answer    │
└────────────────────────┬────────────────────────────────┘
                         │ final answer string
                         ▼
┌─────────────────────────────────────────────────────────┐
│             macOS Notification Delivery                  │
│     (node-notifier or native osascript bridge)           │
└─────────────────────────────────────────────────────────┘
```

---

## How It Works

### Step 1 — Global Shortcut Listener

The daemon registers a **global keyboard shortcut** (configurable, e.g. `Cmd+Shift+A`) using `iohook` or a similar low-level input library. This shortcut fires even when other apps are in focus.

### Step 2 — Clipboard Read

On shortcut trigger, the daemon reads the current clipboard text using the `clipboardy` package (cross-platform, macOS-native under the hood).

### Step 3 — Extraction Phase

The raw clipboard text is sent concurrently to multiple AI models via `rueter-ai`. Each model is prompted to extract and return a structured JSON object:

```ts
interface ExtractedQuestion {
  question: string;          // The core question text
  choices?: string[];        // Answer options, if MCQ (e.g. ["Paris", "Rome"]) ... discard a, b, c options, utilizing only the position in array (index value) ... e.g. index 0 = A, 1 = B, etc.
  subject?: string;          // Optional: detected subject domain
}
```

The extraction results are cross-validated — if models agree on structure, that structure is used. If they diverge, a lightweight reconciliation step picks the most common interpretation.

### Step 4 — Answer Phase

The structured question is fanned out to multiple AI models **simultaneously** via `rueter-ai`. Each model independently produces an answer. All answers are collected into an array.

```ts
interface ModelAnswer {
  model: string;     // e.g. "gpt-4o", "claude-3-5-sonnet", "gemini-1.5-pro"
  answer: string;    // The model's answer
  confidence?: number;
}
```

### Step 5 — Consensus Phase

All candidate `ModelAnswer` objects are passed to a designated **consensus model** (configurable). This model is prompted to:

- Evaluate each candidate answer
- Identify agreement patterns
- Return the single most likely correct answer with a brief rationale

### Step 6 — Notification

The final answer string is delivered as a native macOS notification using `node-notifier`. The notification includes:
- **Title:** `Asaki`
- **Subtitle:** Truncated question text
- **Body:** The consensus answer
- **Sound:** Default macOS notification sound

---

## Project Structure

```
asaki-mac/
├── src/
│   ├── index.ts              # Entry point — starts daemon, registers shortcut
│   ├── shortcut/
│   │   └── listener.ts       # Global keyboard shortcut registration & handling
│   ├── clipboard/
│   │   └── reader.ts         # Clipboard read utility
│   ├── ai/
│   │   ├── client.ts         # rueter-ai client setup and model config
│   │   ├── extract.ts        # Extraction phase — clipboard → structured question
│   │   ├── answer.ts         # Answer phase — fan-out to multiple models
│   │   └── consensus.ts      # Consensus phase — pick best answer
│   ├── notification/
│   │   └── notifier.ts       # macOS notification delivery
│   └── config/
│       └── index.ts          # Loads and validates config (models, shortcut, etc.)
├── config.json               # User configuration file (gitignored if contains keys)
├── package.json
├── tsconfig.json
└── README.md
```

---

## Tech Stack

| Concern | Package |
|---|---|
| AI model calls (all phases) | `rueter-ai` |
| Global keyboard shortcut | `iohook` or `@nut-tree/nut-js` |
| Clipboard access | `clipboardy` |
| macOS notifications | `node-notifier` |
| Runtime | Node.js (ESM, TypeScript) |
| Background daemon | `pm2` or native launchd plist |

---

## Setup & Installation

### Prerequisites

- macOS 12+
- Node.js 18+
- npm 9+

### Install

```bash
npm install -g asaki-mac
# or run locally:
npm install
npm run build
npm start
```

### Run as background daemon (recommended)

```bash
# Using pm2
npm install -g pm2
pm2 start dist/index.js --name asaki
pm2 save
pm2 startup  # auto-start on login
```

### macOS Permissions

Asaki Mac requires:
- **Accessibility access** — to register the global keyboard shortcut (System Settings → Privacy & Security → Accessibility)
- **Notifications access** — to deliver results (System Settings → Notifications → Asaki)

---

## Configuration

The daemon reads from `config.json` (or `~/.asaki/config.json` for global install):

```json
{
  "shortcut": "Cmd+Shift+A",
  "models": {
    "extraction": ["claude-3-5-haiku", "gpt-4o-mini"],
    "answer": ["claude-3-5-sonnet", "gpt-4o", "gemini-1.5-pro"],
    "consensus": "claude-3-5-sonnet"
  },
  "notification": {
    "title": "Asaki",
    "sound": true,
    "timeout": 10
  },
  "debug": false
}
```

### Configuration Fields

| Field | Type | Description |
|---|---|---|
| `shortcut` | `string` | Global keyboard shortcut to listen for |
| `models.extraction` | `string[]` | Models used in parallel during the extraction phase |
| `models.answer` | `string[]` | Models used in parallel during the answer phase |
| `models.consensus` | `string` | Single model used to determine the final answer |
| `notification.title` | `string` | Notification app title |
| `notification.sound` | `boolean` | Play sound with notification |
| `notification.timeout` | `number` | Seconds before notification auto-dismisses |
| `debug` | `boolean` | Log all AI prompts and responses to stdout |

---

## AI Pipeline

All AI calls are made through `rueter-ai`. The pipeline is structured as three sequential phases, with parallelism within each phase.

### Extraction Prompt (per model)

```
You are a question extraction assistant.

Given the following clipboard text, extract any question present.
Return ONLY a JSON object with this shape:
{
  "question": "<the question text>",
  "choices": ["<choice A>", "<choice B>", ...],  // omit if not MCQ
  "type": "mcq" | "open",
  "subject": "<optional domain>"
}

Clipboard text:
"""
{clipboardText}
"""
```

### Answer Prompt (per model)

```
You are an expert assistant. Answer the following question as accurately as possible.
{if MCQ}: Return ONLY the letter and text of the correct choice.
{if open}: Return a concise, direct answer.

Question: {question}
{if choices}: Choices: {choices}
```

### Consensus Prompt

```
You are a consensus evaluator. Multiple AI models have independently answered the same question.
Your job is to evaluate their answers and return the single most likely correct answer.

Question: {question}
{if MCQ}: Choices: {choices}

Model answers:
{modelAnswers.map(a => `- ${a.model}: ${a.answer}`).join('\n')}

Return ONLY the final answer string — no explanation.
```

---

## Notification System

Notifications are delivered using `node-notifier` with a native macOS `NSUserNotification`. The message is formatted as:

```
Title:    Asaki
Subtitle: {truncated question, max 80 chars}
Body:     {consensus answer}
```

If the answer is an MCQ choice, the full choice text is shown (e.g. `B. The mitochondria`).

---

## Development Guide

### Local Development

```bash
npm install
npm run dev        # ts-node watch mode
```

### Build

```bash
npm run build      # compiles TypeScript to dist/
```

### Lint & Type Check

```bash
npm run lint
npm run typecheck
```

### Debug Mode

Set `"debug": true` in `config.json` to log all prompts, raw model responses, and timing to stdout. Useful for tuning extraction and consensus prompts.

---

## Error Handling

| Scenario | Behavior |
|---|---|
| Clipboard is empty | Silent no-op — no notification sent |
| No question detected by extraction models | Notification: `"No question found in clipboard"` |
| One or more answer models fail | Remaining responses still passed to consensus |
| All answer models fail | Notification: `"Could not reach AI models"` |
| Consensus model fails | Majority-vote fallback across answer model responses |
| Shortcut registration fails | Logs error and exits with code 1 |
| Missing/invalid config | Uses default config values with a startup warning |