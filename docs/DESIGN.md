# Design: Forge Commander AI Enhancement

**Date**: 2026-04-29  
**Status**: In Design  
**Phase**: Phase 1 (Integration)

---

## Goal

Improve Forge's AI opponent decision-making in Commander format by augmenting the existing rule-based AI with a local Large Language Model that can reason about card synergies, strategic positioning, and human-like gameplay.

---

## Architecture

### Current State

Forge's AI system (`forge-ai` module):
- `PlayerControllerAi` — Entry point for AI decisions
- `AiController` — Core decision-making engine (2378 lines of heuristics)
- `ComputerUtil*` — Card evaluation, combat analysis, mana calculation
- Three key decision methods:
  - `chooseSpellAbilityToPlay()` — Which spell to cast?
  - `declareBlockersFor()` — How to block?
  - `declareAttackers()` — Which creatures attack?

### Integration Approach: Augmentation

**Don't replace the AI, wrap it.**

```
Game Event (time to make a decision)
    ↓
[NEW] LlmAiWrapper
    ├─→ AiController (existing) → generates candidate moves
    ├─→ GameStateFormatter (new) → converts to LLM input
    ├─→ LlmClient (new) → calls local LLM server
    └─→ Uses LLM ranking to reorder candidates
    ↓
Return decision → Game continues
```

**Why augmentation?**
- ✅ Low risk — existing AI still works if LLM fails
- ✅ Minimal changes — only 3 integration points
- ✅ Easy to test — can compare LLM vs. non-LLM decisions
- ✅ Fallback built-in — if LLM crashes, use original decision

---

## Components

### 1. LlmAiWrapper (Java)

**Purpose**: Intercepts AI decisions and refines them with LLM input.

**File**: `src/java/forge/ai/LlmAiWrapper.java`

**Interface**:
```java
public class LlmAiWrapper {
    private AiController aiController;
    private LlmClient llmClient;
    private GameStateFormatter formatter;
    private boolean enabled;

    public SpellAbility chooseSpellWithLlmRefinement(
        Player player,
        List<SpellAbility> candidates
    ) {
        // 1. Call existing AI
        SpellAbility aiChoice = aiController.pickBest(candidates);
        
        // 2. If LLM enabled, ask for ranking
        if (enabled && llmClient.isAvailable()) {
            GameState state = formatter.format(game);
            LlmRanking ranking = llmClient.rankMoves(state, candidates);
            // Use LLM ranking to reorder or validate
            return ranking.pickBest();
        }
        
        // 3. Fallback to AI choice
        return aiChoice;
    }
}
```

**Responsibility**:
- Hook into the three key decision methods
- Orchestrate LLM calls
- Handle LLM failures gracefully
- Collect metrics/logging

### 2. GameStateFormatter (Java)

**Purpose**: Converts Forge game state to JSON for LLM input.

**File**: `src/java/forge/ai/GameStateFormatter.java`

**Input**: `Game` object (Forge's game state)

**Output**: JSON structure for LLM:
```json
{
  "turn": 5,
  "player": {
    "hand": ["Lightning Bolt", "Counterspell", ...],
    "battlefield": ["Mountain", "Snapcaster Mage", ...],
    "life": 20,
    "mana": { "red": 2, "blue": 1, "colorless": 0 }
  },
  "opponents": [
    {
      "name": "Opponent 1",
      "life": 18,
      "commander": "Muldrotha, the Grave Tide",
      "visible_cards": [...],
      "threat_level": "high"
    }
  ],
  "stack": [],
  "phase": "main1",
  "candidates": [
    {
      "id": 1,
      "card": "Lightning Bolt",
      "target": "Opponent 1",
      "reason": "Remove threat"
    },
    {
      "id": 2,
      "card": "Snapcaster Mage",
      "reason": "Flash threat"
    }
  ]
}
```

**Responsibility**:
- Extract relevant game state
- Format for LLM consumption
- Include candidate moves with context
- Keep size reasonable for inference (~2KB per decision)

### 3. LlmClient (Java)

**Purpose**: HTTP client for local LLM server.

**File**: `src/java/forge/ai/LlmClient.java`

**Interface**:
```java
public class LlmClient {
    public LlmRanking rankMoves(GameState state, List<SpellAbility> candidates) {
        // POST to local LLM server
        // Returns ranked list of candidates
    }
    
    public boolean isAvailable() {
        // Health check to local LLM
    }
}
```

**Configuration**:
- Server URL: `llm.server.url` (env var or config file)
- Timeout: `llm.server.timeout` (default 5s)
- Model name: `llm.model.name` (for logging)

**Error Handling**:
- If LLM unavailable → use existing AI choice
- If LLM slow → timeout and fall back
- If LLM returns invalid JSON → log and fall back

---

## Configuration

**File**: `src/config/llm.properties` (NOT committed to git)

```properties
# Local LLM server
llm.server.url=http://localhost:8000
llm.server.timeout=5000

# Model
llm.model.name=mistral-7b
llm.model.temperature=0.7
llm.model.max_tokens=200

# Feature flags
llm.enabled=true
llm.use_for_combat=false
llm.use_for_blocking=false
```

**Environment variable overrides**:
```bash
export LLM_SERVER_URL=http://192.168.1.100:8000
export LLM_ENABLED=true
```

---

## Integration Points (Detailed)

### Point 1: Spell Casting

**Current**: `AiController.chooseSpellAbilityToPlay()` → `chooseSpellAbilityToPlayFromList()`

**Change**:
```java
// In PlayerControllerAi or AiController
public List<SpellAbility> chooseSpellAbilityToPlay() {
    List<SpellAbility> candidates = /* existing logic */;
    
    if (llmWrapper.isEnabled()) {
        SpellAbility refined = llmWrapper.refineSpellChoice(candidates);
        return singleSpellAbilityList(refined);
    }
    
    return singleSpellAbilityList(candidates.get(0));
}
```

**Why this point?**
- Highest impact — casting decisions dominate Magic gameplay
- Clearest candidates — existing AI already generates them
- Easiest to validate — can observe play quality directly

### Point 2: Blocking (Phase 2)

**Current**: `AiController.declareBlockersFor()` → `AiBlockController`

**Requires**: Similar wrapping, but more complex (multiple blockers, assignments)

### Point 3: Attacking (Phase 2)

**Current**: `AiController.declareAttackers()` → `AiAttackController`

**Requires**: Similar wrapping, but complex (costs, special abilities)

---

## Data Flow: Example Decision

```
Game state: Main phase, AI has hand + board
    ↓
LlmAiWrapper.chooseSpellWithLlmRefinement() called
    ↓
AiController generates: [Lightning Bolt, Counterspell, Snapcaster]
    ↓
GameStateFormatter.format(game) → JSON
    ↓
LlmClient.rankMoves(state, candidates)
    ↓
POST to http://localhost:8000/rank
    {
      "game_state": { ... },
      "candidates": [
        {"id": 1, "card": "Lightning Bolt", ...},
        ...
      ]
    }
    ↓
LLM response: {"ranking": [1, 3, 2], "reasoning": "..."}
    ↓
Return candidates[1] (Lightning Bolt)
```

---

## Fallback & Error Handling

| Scenario | Action |
|----------|--------|
| LLM server offline | Use existing AI choice |
| LLM timeout (>5s) | Timeout, use AI choice, log |
| LLM returns invalid JSON | Log error, use AI choice |
| LLM disabled in config | Skip LLM, use AI choice |
| Network error | Retry once, then fall back |

---

## Testing Strategy

### Unit Tests

- `GameStateFormatterTest`: Verify JSON output structure
- `LlmClientTest`: Mock HTTP server, test request/response
- `LlmAiWrapperTest`: Test wrapping logic with mock LLM

### Integration Tests

- Load a saved game state, run through AI + LLM
- Verify decision is reasonable
- Measure latency

### End-to-End

- Play full Commander games with LLM enabled
- Observe decision quality
- Measure gameplay experience

---

## Success Criteria (Phase 1)

✅ **Minimal viable integration**:
- LlmAiWrapper works without crashing
- Fallback to existing AI when LLM unavailable
- One decision point (spell casting) integrated

✅ **Placeholder LLM works**:
- Simple LLM (Mistral 7B, no fine-tuning) can rank spell candidates
- Inference takes <500ms per decision
- Handles malformed requests gracefully

✅ **No regression**:
- Existing Forge AI still works when LLM disabled
- No changes to non-AI systems
- Forge compiles and runs normally

---

## Known Limitations

1. **Placeholder LLM**: Mistral 7B knows basic Magic but hasn't been trained on Commander games
   → Decisions may not be optimal (Phase 2 training will fix this)

2. **Latency**: +200-500ms per decision
   → Acceptable for single-player, noticeable but not game-breaking

3. **Limited context**: Only visible game state
   → LLM can't see hidden cards or library
   → Same limitation as existing AI

4. **No learning**: LLM frozen at inference time
   → Can't adapt during a game
   → Would require fine-tuning between games

---

## Future Work (Phase 2 & 3)

**Phase 2: Validation**
- Play games with real opponent feedback
- Measure: Does it play better?
- Measure: Decision speed acceptable?

**Phase 3: Commander LLM**
- Train on EDHREC + cEDH data
- Focus on synergy recognition
- Optimize for Commander-specific strategies

**Later**:
- Extend to combat decisions
- Add metrics/visualization UI
- Integrate with deck building

---

## References

- Forge AI module: `/tmp/forge/forge-ai/src/main/java/forge/ai/`
- Key files:
  - `PlayerControllerAi.java` (72 KB)
  - `AiController.java` (108 KB)
  - `AiBlockController.java` (71 KB)
  - `AiAttackController.java` (87 KB)
- Integration points identified in investigation

---

**Next Step**: Move to implementation planning (Phase 1 detailed task breakdown).
