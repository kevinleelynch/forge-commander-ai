# Contributing to Forge Commander AI

Thank you for your interest in contributing! This project is community-driven and welcomes all kinds of contributions.

## Code of Conduct

Be respectful and constructive. We're all here to improve Magic AI together.

## How to Contribute

### Reporting Bugs

1. **Check existing issues** first — someone may have already reported it
2. **Open a new issue** with:
   - Clear title describing the problem
   - Steps to reproduce
   - Expected vs. actual behavior
   - Forge version and OS
   - Any relevant logs

### Suggesting Features

1. **Describe the feature** — what problem does it solve?
2. **Explain the approach** — how should it work?
3. **Discuss tradeoffs** — what's the cost/benefit?

### Submitting Code

1. **Fork the repo** and create a feature branch
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make changes** following the code style:
   - Java: Standard naming conventions (camelCase for methods/variables, PascalCase for classes)
   - Comments: Only for "why", not "what" — code should be self-documenting
   - No commented-out code — just delete it
   - No API keys or secrets in code

3. **Never commit secrets**:
   - Configuration files (llm.properties) are in .gitignore for a reason
   - Use environment variables or external config files
   - If you accidentally commit a key, contact maintainer immediately

4. **Test locally**:
   - Compile without errors: `javac -d build src/java/forge/ai/*.java`
   - Test with Forge before submitting
   - Add unit tests if applicable

5. **Create a pull request**:
   - Descriptive title
   - Explain what changed and why
   - Link to related issues
   - Mention testing done

6. **Respond to feedback**:
   - We may ask for changes or clarification
   - That's normal and part of the process

## Development Guidelines

### Architecture

- **Keep modules small** — each class should have one clear purpose
- **Minimize coupling** — don't hardcode Forge internals
- **Design for testing** — mock LLM responses, game state, etc.
- **Document interfaces** — explain what a class does and how to use it

### Java Code Style

```java
// Good: clear, minimal
public String formatGameState(Game game) {
    return new GameStateFormatter(game).toJson();
}

// Bad: too much, unclear
public String formatGameState(Game game) throws Exception {
    // TODO: handle errors better
    JSONObject obj = new JSONObject();
    // lots of unclear logic...
    return obj.toString();
}
```

### Naming

- `LlmClient` — HTTP client for LLM server
- `GameStateFormatter` — converts game state to LLM input
- `llmEnabled` — boolean config flag
- `formatAsJson()` — method that formats something as JSON

### No Secrets in Code

❌ **Bad:**
```java
String apiKey = "sk-abc123def456...";
String serverUrl = "http://llm.mycompany.com:8000";
```

✅ **Good:**
```java
String apiKey = System.getenv("LLM_API_KEY");
String serverUrl = config.getProperty("llm.server.url", "http://localhost:8000");
```

## Project Phases

1. **Phase 1** (Weeks 1-3): Java integration + placeholder LLM
2. **Phase 2** (Weeks 4-5): Validate gameplay improvements
3. **Phase 3** (Weeks 6+): Commander-specific LLM training

Focus on Phase 1 initially — we need to validate the approach works before investing in LLM training.

## Questions?

- **Issues & discussions**: Use GitHub issues for bugs/features
- **Design decisions**: Tag issues with `discussion` for design questions
- **Discord**: Join [Forge Discord](https://discord.gg/HcPJNyD66a) #development channel

---

Thanks for contributing! 🎉
