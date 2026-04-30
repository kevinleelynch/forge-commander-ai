# Forge Commander AI

AI enhancement layer for Forge Magic: The Gathering — using local LLMs to improve Commander format opponent decision-making.

## Overview

This project augments [Forge](https://github.com/Card-Forge/forge)'s existing rule-based AI with a local Large Language Model (LLM) that reasons about card synergies, strategic positioning, and human-like play in Commander format.

Instead of replacing Forge's AI, this approach **wraps and refines** the existing decision-making system:
1. Forge's `AiController` generates candidate moves (spells, blocks, attacks)
2. Local LLM evaluates candidates and provides refined rankings
3. Game uses the LLM-enhanced decision

**Format**: Commander (EDH)  
**License**: GPL-3.0 (inherited from Forge)

---

## Project Structure

```
forge-commander-ai/
├── docs/
│   ├── DESIGN.md                 # Architecture and design decisions
│   ├── INTEGRATION.md            # How to integrate with Forge
│   └── LLM_SETUP.md              # Local LLM installation and config
├── src/
│   ├── java/
│   │   └── forge/ai/
│   │       ├── LlmAiWrapper.java         # Main integration layer
│   │       ├── GameStateFormatter.java   # Convert game state to LLM input
│   │       └── LlmClient.java            # HTTP client to local LLM
│   └── config/
│       └── llm.properties         # LLM server config (not committed)
├── scripts/
│   └── setup-llm.sh              # Local LLM setup helpers
├── .gitignore                    # Excludes API keys, configs, builds
├── LICENSE                       # GPL-3.0
└── README.md                     # This file
```

---

## Getting Started

### Prerequisites

- Forge source code (or compiled Forge installed)
- Java 17+
- Local LLM running (Ollama, vLLM, or similar)
- ~8GB RAM for local LLM inference

### Phase 1: Forge Integration

1. **Clone this repo** into your Forge source directory or alongside it
2. **Compile the Java adapter** — integrates with Forge's `AiController`
3. **Start a local LLM server** (default: `http://localhost:8000`)
4. **Test with Forge** — load a Commander game and observe enhanced AI decisions

See [INTEGRATION.md](docs/INTEGRATION.md) for detailed setup steps.

### Phase 2: Local Magic LLM (Optional)

Once integration works, train a Magic-specialized model using:
- [EDHREC](https://edhrec.com/) — Commander deck frequency data
- [cEDH Decklist Database](https://cedh-decklist-database.com/) — Competitive decklists
- [Scryfall](https://scryfall.com/) — Card rules and metadata

See [LLM_SETUP.md](docs/LLM_SETUP.md) for training guidance.

---

## Architecture

The integration points are minimal and well-defined:

```
Game Engine
    ↓
PlayerControllerAi.chooseSpellAbilityToPlay()
    ↓
LlmAiWrapper [NEW]
    ├─→ AiController (existing AI) → generates candidates
    ├─→ GameStateFormatter [NEW] → formats for LLM
    ├─→ LlmClient [NEW] → calls local LLM server
    └─→ Uses LLM ranking to reorder candidates
    ↓
Return decision → Game continues
```

**Key design choices:**
- ✅ Augmentation, not replacement — keeps existing AI as fallback
- ✅ Low coupling — clean interface between Forge and LLM
- ✅ Configurable — can disable/enable per game
- ✅ Extensible — easy to add combat decisions later

---

## Configuration

Create `src/config/llm.properties` (not committed to git):

```properties
# Local LLM server endpoint
llm.server.url=http://localhost:8000
llm.server.timeout=5000

# Model parameters
llm.model.name=mistral-7b
llm.model.temperature=0.7
llm.model.max_tokens=200

# Feature flags
llm.enabled=true
llm.use_for_combat=false
llm.use_for_blocking=false
```

Environment variables can override these.

---

## Development

### Building

```bash
# Compile Java adapter
cd src/java && javac -d ../../build forge/ai/*.java

# Or use Maven/Gradle (TBD)
```

### Testing

```bash
# Unit tests for GameStateFormatter, LlmClient
# Integration tests with mock LLM server
# End-to-end tests in Forge Commander game
```

### Contributing

1. Fork this repo
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Make changes and test locally
4. Submit a PR with:
   - Description of changes
   - Testing done
   - Any new dependencies

See [CONTRIBUTING.md](CONTRIBUTING.md) for more details.

---

## Roadmap

- [ ] **Phase 1 (Weeks 1-3)**: Java integration + placeholder LLM
- [ ] **Phase 2 (Weeks 4-5)**: Validate gameplay improvement
- [ ] **Phase 3 (Weeks 6+)**: Commander-specific LLM training
- [ ] Extend to combat decisions (blocking/attacking)
- [ ] Web UI for LLM management / metrics

---

## Performance Notes

- **Inference latency**: Each AI decision adds ~200-500ms (local LLM)
  - Fallback to rule-based AI if LLM unavailable
- **Memory**: Local LLM (7B model) requires ~8GB RAM
- **Compatibility**: Works with Forge 2.0.13+ (tested on version in use)

---

## Troubleshooting

**LLM server not reachable?**
- Check server is running: `curl http://localhost:8000/health`
- Verify `llm.properties` has correct URL
- Fallback will use existing Forge AI

**Slow decisions?**
- LLM might be bottleneck — reduce token budget or use smaller model
- Profile with timing logs in `LlmClient.java`

**AI playing worse?**
- LLM needs training on Commander games — Phase 2 work
- Placeholder LLM may not understand Magic well yet

---

## Related Projects

- **[Forge](https://github.com/Card-Forge/forge)** — The underlying Magic engine
- **[EDHREC](https://edhrec.com/)** — Commander deck statistics (training data)
- **[Scryfall](https://scryfall.com/)** — Card database and API
- **[Ollama](https://ollama.ai/)** — Local LLM runtime

---

## License

This project is licensed under **GPL-3.0** (inherited from Forge).

See [LICENSE](LICENSE) for the full license text.

**Note:** This is a community project and is not affiliated with Wizards of the Coast or Hasbro.

---

## Community

Questions? Ideas? Found a bug?

- Open an issue on GitHub
- Join the [Forge Discord](https://discord.gg/HcPJNyD66a) and ask in #development
- Submit a PR with improvements

---

Built with ❤️ for the Commander community.