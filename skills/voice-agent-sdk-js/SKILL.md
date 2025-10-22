---
name: voice-agent-sdk-js
description: Guide for building real-time voice agents using OpenAI's Voice Agent SDK for JavaScript. This skill should be used when users ask about building voice agents, voice assistants, speech-to-speech models, OpenAI Realtime API, or WebRTC/WebSocket voice connections with the @openai/agents SDK.
---

# Voice Agent SDK for JavaScript

## Overview

This skill provides comprehensive guidance for building real-time voice agents using OpenAI's Voice Agent SDK for JavaScript. The SDK enables speech-to-speech conversations powered by OpenAI's Realtime API, supporting both browser (WebRTC) and server-side (WebSocket) implementations.

**Key capabilities:**
- Real-time audio streaming with WebRTC or WebSocket
- Multi-agent orchestration through handoffs
- Function tool calling during voice conversations
- Custom guardrails for monitoring model output
- Interruption handling and conversation management
- Works in both browser and Node.js environments

## Reference Documentation

This skill includes comprehensive reference materials organized by topic. Use the table of contents below to navigate to the appropriate documentation based on the user's needs.

### Table of Contents

1. **`references/overview.md`** (34 lines)
   - High-level introduction to Voice Agents
   - Key features and capabilities overview
   - Architecture explanation (speech-to-speech models)
   - **When to read:** Getting started or understanding what Voice Agents can do

2. **`references/quickstart.md`** (312 lines)
   - Complete step-by-step tutorial for creating your first voice agent
   - Installation instructions (@openai/agents package)
   - Generating ephemeral client tokens
   - Basic agent and session setup
   - Browser implementation example
   - **When to read:** Building your first voice agent from scratch

3. **`references/building-voice-agents.md`** (587 lines)
   - Comprehensive guide covering all advanced features:
     - Audio handling and session configuration
     - Multi-agent handoffs
     - Tool definition and execution
     - Accessing conversation history
     - Tool approval workflows
     - Guardrails for monitoring output
     - Turn detection / voice activity detection
     - Interruption handling
     - Text input alongside voice
     - Conversation history management
     - Delegation through tools (backend agents)
   - **When to read:** Implementing specific features or troubleshooting

4. **`references/transport-mechanisms.md`** (167 lines)
   - WebRTC connection setup (browser with automatic audio)
   - WebSocket connection setup (server-side, manual audio handling)
   - Cloudflare Workers / workerd runtime considerations
   - Building custom transport mechanisms
   - Direct access to Realtime API transport layer
   - **When to read:** Choosing transport layer or handling connection issues

## Workflow Guidance

### For First-Time Users

Start with `references/quickstart.md` for a complete walkthrough. This covers:
1. Project setup (Next.js or Vite)
2. Installing the SDK
3. Generating client tokens
4. Creating and connecting your first agent

### For Specific Features

Use grep to search `references/building-voice-agents.md` for the feature you need. Common sections:
- **Tools**: Search for "Tools" or "tool execution"
- **Handoffs**: Search for "Handoffs" or "multi-agent"
- **Guardrails**: Search for "Guardrails" or "monitoring"
- **Interruptions**: Search for "Interruptions" or "interrupt()"
- **History**: Search for "Conversation history management"

### For Connection/Transport Issues

Refer to `references/transport-mechanisms.md`:
- Browser apps → WebRTC (automatic audio handling)
- Server apps → WebSocket (manual audio handling)
- Cloudflare Workers → Special transport layer required
- Custom needs → Build your own transport mechanism

### For Architecture Decisions

Read `references/overview.md` to understand:
- Speech-to-speech vs traditional pipeline
- When to use Voice Agents vs regular Agents
- Core capabilities and limitations

## Common Use Cases

| User Request | Reference File | Specific Section |
|--------------|----------------|------------------|
| "Create my first voice agent" | `quickstart.md` | Complete walkthrough |
| "Add tools to voice agent" | `building-voice-agents.md` | Tools section |
| "Handle interruptions" | `building-voice-agents.md` | Interruptions section |
| "Configure WebRTC/WebSocket" | `transport-mechanisms.md` | Default transport layers |
| "Multi-agent handoffs" | `building-voice-agents.md` | Handoffs section |
| "Add guardrails" | `building-voice-agents.md` | Guardrails section |
| "Access conversation history" | `building-voice-agents.md` | Conversation history management |
| "Tool approval workflow" | `building-voice-agents.md` | Approval before tool execution |
| "Voice activity detection" | `building-voice-agents.md` | Turn detection section |
| "Delegate to backend agent" | `building-voice-agents.md` | Delegation through tools |
| "Cloudflare Workers setup" | `transport-mechanisms.md` | Cloudflare Workers note |

## Technical Notes

- **Language:** All code examples are in TypeScript/JavaScript
- **Package:** Requires `@openai/agents` (or `@openai/agents-realtime` for browser-only)
- **Environment:** Works in browser (WebRTC) and Node.js (WebSocket)
- **Model:** Uses `gpt-realtime` model via OpenAI Realtime API
- **Authentication:** Browser requires ephemeral tokens, server uses API keys
- **Audio Format:** PCM16 audio (configurable)

## Search Strategy

When looking for specific information:

1. **Known topic:** Use grep to search the appropriate reference file
   - Example: `grep -i "guardrails" references/building-voice-agents.md`

2. **Unknown topic:** Search `building-voice-agents.md` first (most comprehensive)
   - It covers: tools, handoffs, guardrails, interruptions, history, etc.

3. **Connection issues:** Check `transport-mechanisms.md`
   - WebRTC vs WebSocket decision
   - Platform-specific considerations

4. **Getting started:** Read `quickstart.md` sequentially
   - Follow the numbered steps (0-7)

## Progressive Disclosure

This skill uses progressive disclosure to manage context efficiently:
- **Metadata** (this description): Always in context
- **SKILL.md** (this file): Loaded when skill triggers
- **Reference files**: Read on-demand using Read tool when specific information is needed

Always read the complete reference file when needed - do not use offset/limit parameters as the files are well-organized and searchable.
