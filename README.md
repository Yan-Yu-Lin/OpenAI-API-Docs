# OpenAI API Documentation Plugin

> Comprehensive documentation for OpenAI APIs, organized as searchable Claude Code skills with progressive disclosure

## Overview

This plugin provides well-organized, searchable documentation for OpenAI's APIs as Claude Code skills. Each skill focuses on a specific API or SDK, with reference materials that are automatically loaded when relevant to your questions.

### Why This Plugin?

- **Progressive Disclosure**: Documentation loads only when needed, saving context tokens
- **Auto-Discovery**: Claude automatically uses the right skill based on your questions
- **Comprehensive**: Full API documentation with code examples
- **Searchable**: Easy navigation with TOC and grep-friendly organization
- **Up-to-Date**: Reference files can be updated as APIs evolve

## Skills Included

### voice-agent-sdk-js

Build real-time voice agents using OpenAI's Voice Agent SDK for JavaScript.

**Automatically loads when you ask about:**
- Building voice agents or voice assistants
- Speech-to-speech models
- OpenAI Realtime API
- WebRTC or WebSocket voice connections
- @openai/agents SDK

**Coverage:**
- Quick start guide (step-by-step tutorial)
- Building voice agents (tools, handoffs, guardrails, interruptions)
- Transport mechanisms (WebRTC, WebSocket, custom transports)
- Architecture and key features

**Reference files:** 1,100+ lines of documentation with code examples

## Installation

### Option 1: Local Installation (For Testing)

1. Add the local marketplace:
   ```bash
   claude
   /plugin marketplace add ./OpenAI-API-Docs
   ```

2. Install the plugin:
   ```bash
   /plugin install openai-api-docs@openai-docs-local
   ```

### Option 2: From Git Repository (For Team Sharing)

1. Push this plugin to a Git repository

2. Add the repository as a marketplace:
   ```bash
   /plugin marketplace add your-org/openai-api-docs
   ```

3. Install the plugin:
   ```bash
   /plugin install openai-api-docs@your-org
   ```

## Usage

Once installed, the skills automatically activate based on your questions. You don't need to manually invoke them.

### Example Queries

**Voice Agent SDK:**
```
"How do I create a voice agent with OpenAI?"
→ Automatically loads voice-agent-sdk-js skill

"Add tool calling to my realtime voice agent"
→ References building-voice-agents.md (Tools section)

"Configure WebRTC for browser-based voice agent"
→ References transport-mechanisms.md (WebRTC section)
```

## Plugin Structure

```
OpenAI-API-Docs/
├── .claude-plugin/
│   ├── plugin.json          # Plugin metadata
│   └── marketplace.json     # Local marketplace config
├── skills/
│   └── voice-agent-sdk-js/
│       ├── SKILL.md         # Guidance + TOC (~150 lines)
│       └── references/
│           ├── overview.md              (34 lines)
│           ├── quickstart.md            (312 lines)
│           ├── building-voice-agents.md (587 lines)
│           └── transport-mechanisms.md  (167 lines)
└── README.md
```

## Adding New Skills

As OpenAI releases new APIs or SDKs, you can add more skills to this plugin:

1. **Create a new skill:**
   ```bash
   python scripts/init_skill.py new-skill-name --path OpenAI-API-Docs/skills/
   ```

2. **Add reference documentation:**
   - Scrape or collect API docs
   - Organize into `references/` directory
   - Use markdown format with code examples

3. **Write SKILL.md:**
   - Update metadata (name, description with trigger keywords)
   - Create TOC of reference files
   - Add workflow guidance and use case mapping

4. **Update this README:**
   - Add the new skill to "Skills Included" section

## Progressive Disclosure Design

This plugin follows Claude Code's progressive disclosure pattern:

| Level | Content | When Loaded | Size |
|-------|---------|-------------|------|
| 1 | Skill metadata (name + description) | Always in context | ~100 words |
| 2 | SKILL.md (guidance + TOC) | When skill triggers | ~150 lines |
| 3 | Reference files (full docs) | When specific info needed | 100-600 lines |

This ensures efficient context usage while providing comprehensive documentation.

## Future Skills (Planned)

This plugin is designed to grow with OpenAI's API offerings:

- `chat-completions-api` - Chat API documentation
- `assistants-api` - Assistants API with threads and runs
- `embeddings-api` - Text embeddings API
- `images-api` - DALL-E and image generation
- `audio-api` - Whisper and TTS APIs
- `fine-tuning-api` - Model fine-tuning guides

Each skill will follow the same pattern: clear TOC, workflow guidance, comprehensive references.

## Maintenance

### Updating Documentation

When OpenAI updates their APIs:

1. Update the reference markdown files in `skills/[skill-name]/references/`
2. Update `SKILL.md` if new sections are added
3. Bump version in `.claude-plugin/plugin.json`
4. Reinstall the plugin: `/plugin reinstall openai-api-docs`

### Validation

Validate your skill structure before distribution:

```bash
python scripts/quick_validate.py OpenAI-API-Docs/skills/voice-agent-sdk-js
```

## Requirements

- Claude Code (latest version)
- No external dependencies

## License

Documentation content is sourced from OpenAI's official documentation.
Plugin structure and organization: MIT License

## Contributing

To contribute new skills or update existing documentation:

1. Fork the repository
2. Create a new skill or update existing references
3. Test locally with the local marketplace
4. Submit a pull request

## Author

OpenAI API Docs Team
