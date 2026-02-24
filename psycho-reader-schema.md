# Psycho-Reader: Enriched Conversation Schema & Architecture

**Version:** 0.1 — Discovery Draft  
**Date:** 2026-02-24  
**Status:** Schema foundation for iteration  
**Author:** Dennis (vision, requirements) / Claude (research synthesis, schema design)

---

## 1. Product Summary

Psycho-Reader is a conversation intelligence platform that ingests recordings or transcripts and produces enriched, structured conversation data for analysis, experimentation, and optimization.

**Two tiers:**

- **Tier 1 — Individual Conversation Feedback:** Scorecard against sales/communication standards. Actionable for a single user on day one.
- **Tier 2 — Corpus-Level Pattern Analysis:** Aggregate intelligence across hundreds/thousands of conversations. Script effectiveness, customer archetype clustering, objection taxonomies, decision-point mapping.

**Customer zero:** Forward Flow (AI voice agent platform for real estate).

**Extension unit (parked):** Call timing optimization, answer rate analysis, lead prioritization by recency and categorical value. Plugs into the same enriched data layer.

---

## 2. Input Types & Processing Tiers

### 2.1 Recording Input (Full Markup)

Raw audio → full processing pipeline. Yields maximum feature extraction.

**Available from Deepgram (consume tier):**

| Feature | What It Provides | Schema Impact |
|---------|-----------------|---------------|
| Transcription (Nova-3/Flux) | Word-level text with timestamps | `words[]` array with `start`, `end`, `confidence` |
| Speaker Diarization | Who said what (speaker labels + confidence) | `speaker` and `speaker_confidence` per word |
| Utterances | Semantically coherent speech segments | `utterances[]` with segment boundaries |
| Sentiment Analysis | Per-word, per-sentence, per-utterance sentiment scoring | `sentiment` object at multiple granularities |
| Intent Recognition | Classified speaker intent with confidence | `intents[]` with labels and scores |
| Topic Detection | Key topics surfaced from conversation | `topics[]` with relevance scores |
| Summarization | Contextual summary of conversation | `summary` text |
| Smart Formatting | Punctuation, capitalization, paragraphing | Applied to transcript text |
| Filler Words | "uh", "um" detection | `filler_words[]` with positions |
| PII Redaction | Sensitive information removal | Redacted transcript variant |
| Custom Vocabulary | Domain-specific term boosting | Configuration per client |

**Available from Hume AI (consume tier — prosody/emotion):**

| Feature | What It Provides | Schema Impact |
|---------|-----------------|---------------|
| Speech Prosody Model | 25+ patterns of tune, rhythm, timbre | `prosody{}` per utterance |
| Emotion Detection | Granular emotion scores (not just pos/neg/neutral) | `emotions[]` with dimensional scores |
| Vocal Expression | Beyond words — how something was said | `vocal_expression{}` per segment |

**Derived by Psycho-Reader (our analysis layer):**

| Feature | What It Provides | Schema Impact |
|---------|-----------------|---------------|
| Response Latency | Time between end of one speaker and start of next | `response_time_ms` per turn transition |
| Interruptions | Overlapping speech detection | `interruptions[]` with timestamps and speakers |
| Talk Ratio | % of conversation time per speaker | `talk_ratio{}` per speaker |
| Speaking Rate (WPM) | Words per minute per speaker, per segment | `wpm` per utterance |
| Silence/Dead Air | Gaps exceeding threshold | `silences[]` with duration and position |
| Script Alignment | Matching against known script blocks | `script_alignment{}` — see Section 4 |
| Vocabulary Complexity | Lexical diversity, reading level per speaker | `vocabulary_metrics{}` per speaker |
| Question Detection | Interrogative identification and counting | `questions[]` with type classification |
| Objection Detection | Classified objection patterns | `objections[]` — see Section 5 |
| Conversation Phase | Opening/discovery/presentation/objection/close | `phase` per segment |
| Embedding Vector | Semantic representation for clustering | `embedding` per utterance or conversation |

### 2.2 Transcript Input (Reduced Fields)

Pre-transcribed text with optional markup. No audio features available.

**Minimum viable transcript:**
- Speaker-attributed text with turn boundaries
- Timestamps (if available)

**If rich markup provided:**
- Emotion annotations
- Confidence scores
- Timing data
- Role labels

**Not available without audio:**
- Prosody/paralinguistic features
- Vocal expression analysis
- Filler word acoustic detection (text-based inference only)
- True interruption detection (approximated from timestamps)

---

## 3. The Enriched Conversation Object (ECO)

This is the atom. Everything downstream reads from this format.

```
EnrichedConversation {
  // === IDENTITY ===
  id: string                          // unique conversation identifier
  client_id: string                   // client organization
  agent_id: string                    // individual agent (human or AI)
  source: "recording" | "transcript"  // input type determines available fields
  created_at: ISO8601
  processed_at: ISO8601
  schema_version: string              // "0.1.0" — for migration

  // === METADATA ===
  metadata: {
    duration_seconds: number
    channel_count: number
    sample_rate: number?              // recording only
    language: string
    model_versions: {                 // track which models produced what
      transcription: string
      sentiment: string
      emotion: string?
      prosody: string?
    }
    client_context: object            // extensible — client-provided data
                                      // e.g. lead source, property value,
                                      // campaign, prior interactions
  }

  // === PARTICIPANTS ===
  participants: [
    {
      id: string                      // "speaker_0", "speaker_1", or named
      role: "agent" | "customer" | "unknown"
      label: string?                  // human-readable name if known
      is_ai: boolean                  // was this participant an AI agent
      talk_time_seconds: number
      talk_ratio: number              // 0.0 - 1.0
      word_count: number
      avg_wpm: number
      question_count: number
      filler_word_count: number
      vocabulary_metrics: {
        unique_words: number
        lexical_diversity: number     // type-token ratio
        avg_word_length: number
      }
    }
  ]

  // === TRANSCRIPT (ordered by time) ===
  turns: [
    {
      id: string
      participant_id: string
      start: number                   // seconds from conversation start
      end: number
      duration_seconds: number
      text: string                    // full text of this turn
      
      // --- Word-level detail ---
      words: [
        {
          word: string
          start: number
          end: number
          confidence: number          // 0.0 - 1.0, transcription confidence
          speaker: string
          speaker_confidence: number?
          is_filler: boolean
          sentiment: {
            label: "positive" | "negative" | "neutral"
            score: number             // -1.0 to 1.0
            confidence: number
          }?
        }
      ]

      // --- Turn-level analysis ---
      sentiment: {
        label: string
        score: number
        confidence: number
      }
      intent: {
        label: string
        confidence: number
      }?
      emotions: [                     // from Hume or similar
        {
          name: string                // "frustration", "interest", "amusement"...
          score: number               // 0.0 - 1.0
        }
      ]?
      prosody: {                      // recording only
        pitch_mean: number?
        pitch_variance: number?
        tempo: number?                // syllables/second
        energy: number?               // volume/intensity
        patterns: string[]?           // from Hume: "rising_intonation", etc.
      }?
      
      // --- Conversation dynamics ---
      response_time_ms: number?       // time since previous speaker ended
      was_interruption: boolean
      interrupted_by: string?         // participant_id who interrupted
      wpm: number
      phase: string?                  // "opening" | "discovery" | "pitch" |
                                      // "objection" | "close" | "smalltalk"

      // --- Script alignment ---
      script_block_id: string?        // matched script block, if identified
      script_deviation: number?       // 0.0 (exact) to 1.0 (completely off)
      
      // --- Semantic ---
      embedding: number[]?            // vector for clustering/similarity
      topics: string[]?
    }
  ]

  // === CONVERSATION-LEVEL ANALYSIS ===
  analysis: {
    // --- Outcome ---
    outcome: {
      category: string               // see Section 5 outcome taxonomy
      confidence: number
      sub_category: string?
      notes: string?
    }

    // --- Script analysis ---
    script: {
      identified: boolean
      script_id: string?             // reference to known script
      adherence_score: number?       // 0.0 - 1.0
      blocks_matched: number?
      blocks_total: number?
      deviations: [
        {
          expected_block_id: string
          actual_text: string
          deviation_type: "skip" | "reorder" | "improvise" | "substitute"
        }
      ]?
    }

    // --- Quality scores ---
    quality: {
      overall: number                // 0.0 - 1.0 composite
      components: {
        talk_ratio_score: number     // penalize agent talking > 60%
        question_quality: number     // open vs closed, relevance
        active_listening: number     // response incorporates customer input
        objection_handling: number   // detected + resolved vs unresolved
        rapport_building: number     // smalltalk, name usage, empathy markers
        pace_management: number      // appropriate speed, pauses
        closing_effectiveness: number
        tone_management: number?     // recording only — prosody appropriate
      }
    }

    // --- Objections ---
    objections: [
      {
        id: string
        turn_id: string              // where objection surfaced
        category: string             // "price" | "timing" | "authority" |
                                     // "need" | "trust" | "competitor" |
                                     // "status_quo" | "process"
        text: string                 // customer's actual words
        resolved: boolean
        resolution_turn_id: string?  // where agent addressed it
        resolution_method: string?   // "reframe" | "evidence" | "concession" |
                                     // "redirect" | "empathy" | "ignore"
        resolution_effectiveness: number?  // 0.0 - 1.0
      }
    ]

    // --- Topics ---
    topics: [
      { name: string, relevance: number, first_mention_turn: string }
    ]

    // --- Emotional arc ---
    emotional_trajectory: {
      customer: [
        { timestamp: number, sentiment_score: number, dominant_emotion: string }
      ]
      agent: [
        { timestamp: number, sentiment_score: number, dominant_emotion: string }
      ]
    }

    // --- Summary ---
    summary: {
      text: string
      key_points: string[]
      action_items: string[]
      next_steps: string[]
    }

    // --- Embedding ---
    conversation_embedding: number[]?  // whole-conversation vector
  }

  // === EXPERIMENT TRACKING ===
  experiment: {
    experiment_id: string?           // null if no active experiment
    variant: string?                 // "control" | "variant_a" | etc.
    hypothesis_id: string?
  }?
}
```

---

## 4. Script Identification & Block Structure

Scripts are decomposed into atomic response blocks for alignment analysis.

```
Script {
  id: string
  client_id: string
  name: string
  version: string
  role: "agent"                      // scripts are agent-side
  created_at: ISO8601
  
  blocks: [
    {
      id: string
      sequence: number               // expected order
      type: "greeting" | "qualification" | "pitch" | "objection_response" |
            "close" | "followup" | "transition" | "freeform"
      required: boolean              // must this block appear for adherence
      text_template: string          // the scripted content
      text_embedding: number[]       // for fuzzy matching
      variants: string[]?            // acceptable alternative phrasings
      expected_customer_response: string?  // what typically follows
      notes: string?
      
      // for objection_response type
      addresses_objection_category: string?
      
      // branching
      next_blocks: string[]?         // possible next block IDs
      condition: string?             // when to use this block
    }
  ]
}
```

**Script identification method:**

1. If client has registered scripts, align conversation turns against block embeddings using cosine similarity.
2. If no registered script, cluster conversations by structural similarity to discover implicit scripts (general blocks).
3. Track script adherence and deviation patterns across corpus for effectiveness analysis.

---

## 5. Outcome Taxonomy

Outcomes are role-dependent. Base categories with extensibility.

### 5.1 Universal Outcomes (all roles)

| Category | Description |
|----------|-------------|
| `voicemail` | Reached voicemail, left message or not |
| `no_answer` | No pickup, no voicemail |
| `wrong_contact` | Reached wrong person |
| `do_not_contact` | Explicit DNC request |
| `customer_hung_up` | Customer terminated before outcome |
| `technical_failure` | Call dropped, audio issues |

### 5.2 Sales Outcomes

| Category | Description |
|----------|-------------|
| `appointment_set` | Meeting/showing scheduled |
| `live_transfer` | Transferred to human agent |
| `sale_closed` | Transaction completed on call |
| `soft_no` | Not now, but not never. Information discovered. |
| `hard_no` | Definitive rejection, often on specific objection |
| `followup_requested` | Customer asks to be called back |
| `already_transacted` | Customer already bought/sold/signed |
| `escalate_to_human` | Interested but AI/agent couldn't close |
| `information_only` | Customer gathering info, no commitment |

### 5.3 Customer Service Outcomes

| Category | Description |
|----------|-------------|
| `issue_resolved` | Problem solved on call |
| `issue_escalated` | Transferred to specialist/supervisor |
| `issue_documented` | Ticket created, resolution pending |
| `correct_routing` | Routed to appropriate department |
| `information_provided` | Question answered successfully |

### 5.4 Outcome Discovery

Outcomes are initially human-defined but the system discovers sub-categories experimentally:

- Cluster `hard_no` conversations by objection type to find `hard_no:price`, `hard_no:timing`, etc.
- Track outcome transitions: what percentage of `soft_no` convert to `appointment_set` on follow-up?
- Surface new outcome categories from corpus patterns the taxonomy doesn't cover.

---

## 6. Experiment Framework

### 6.1 Experiment Object

```
Experiment {
  id: string
  client_id: string
  name: string
  hypothesis: string                  // plain text: "Using empathy acknowledgment
                                      //  before price discussion reduces hard_no by 15%"
  status: "draft" | "active" | "paused" | "complete" | "abandoned"
  created_at: ISO8601
  started_at: ISO8601?
  ended_at: ISO8601?
  
  // --- Design ---
  variants: [
    {
      id: string
      name: string                    // "control" | "empathy_first" | etc.
      description: string
      script_id: string?              // which script variant to use
      changes: object                 // what's different from control
    }
  ]
  
  assignment_method: "random" | "round_robin" | "criteria"
  assignment_criteria: object?        // for criteria-based assignment
  
  // --- Success metrics ---
  primary_metric: {
    name: string                      // "appointment_set_rate"
    target_improvement: number?       // e.g. 0.15 for 15%
    measurement: string               // how to compute from ECO data
  }
  secondary_metrics: [
    { name: string, measurement: string }
  ]
  
  // --- Guardrails ---
  min_sample_size: number
  max_duration_days: number
  rollback_criteria: string?          // when to auto-stop
  
  // --- Results ---
  results: {
    sample_sizes: { [variant_id]: number }
    primary_metric_values: { [variant_id]: number }
    confidence_interval: number?
    p_value: number?
    winner: string?                   // variant_id or null if inconclusive
    notes: string?
  }?
}
```

### 6.2 Experiment Data Exchange

For integration with client systems (e.g., Forward Flow deploying script changes):

```
ExperimentDeployment {
  experiment_id: string
  client_id: string
  deployment_type: "script_change" | "timing_change" | "routing_change" | "prompt_change"
  
  // what the client system needs to implement
  instructions: {
    variant_assignments: object       // how to assign conversations to variants
    script_changes: object?           // modified script blocks per variant
    configuration_changes: object?    // system config changes per variant
  }
  
  // what the client system sends back
  result_schema: {
    required_fields: string[]         // minimum data per conversation
    enrichment_fields: string[]       // optional additional data
    reporting_interval: string        // how often to send results
  }
}
```

---

## 7. Embedding & Discovery Architecture

### 7.1 Embedding Strategy

Every utterance and conversation gets embedded for:

- **Customer archetype clustering:** Group customers by behavioral patterns across conversations
- **Script effectiveness comparison:** Similar customer → different script → different outcome
- **Objection neighborhood discovery:** Cluster objections by semantic similarity, not just keyword matching
- **Mood trajectory patterns:** Embed emotional arcs to find patterns that predict outcomes

### 7.2 The LLM-as-Infinite-Knowledge Thesis

*Dennis's core insight:*

> an llm is arguably infinite knowledge. any person in a transcript is a subset of that knowledge which can be identified by which areas of the llms weights are preferred to be activated. this way we can identify if we reproduce human behavior from the llm as verified against corpus discoveries of the human categories and when we do we can adversarially create experiments and scripts.

**Implementation path:**

1. **Discover customer archetypes** from corpus: cluster embedding neighborhoods to find behavioral categories (price-sensitive, authority-seeking, information-gatherer, impulse-buyer, etc.)
2. **Verify LLM reproduction:** Prompt an LLM to role-play each discovered archetype. Compare LLM-generated responses against real corpus examples. Measure fidelity by embedding similarity and behavioral pattern match.
3. **When reproduction is verified:** The LLM becomes a simulation environment. Run adversarial experiments — test new scripts against simulated customer archetypes without burning real leads.
4. **Feedback loop:** Real conversation outcomes update archetype definitions → LLM simulations get more accurate → experiments get more predictive → scripts improve → measure against real outcomes.

This is the self-improving loop. The system practices against itself once it has verified its model of customer behavior against real data.

### 7.3 Customer Psychology Features

Discoverable through embedding clustering and LLM analysis:

- **Decision patterns:** fast decider vs. deliberator vs. consensus-seeker
- **Information processing:** detail-oriented vs. big-picture vs. social-proof-driven
- **Emotional reactivity:** high vs. low response to pressure, urgency, empathy
- **Authority orientation:** needs permission vs. autonomous decision-maker
- **Objection style:** direct confrontation vs. passive avoidance vs. question-based
- **Vocabulary selection:** formal vs. casual, technical vs. simple, positive vs. negative framing
- **Response to script sections:** which blocks trigger engagement vs. disengagement

These are not predefined — they're discovered from data and validated against outcomes.

---

## 8. Quality Standards (Tier 1 Scorecard)

For individual conversation feedback. Based on established sales/communication research.

| Metric | Excellent | Good | Needs Work | Source |
|--------|-----------|------|------------|--------|
| Agent talk ratio | 40-50% | 50-60% | >60% or <30% | Gong research |
| Questions asked | 11-14 | 8-10 | <4 or >20 | Gong research |
| Longest monologue | <60 sec | 60-90 sec | >90 sec | Industry standard |
| Response time | 0.5-2 sec | 2-4 sec | >5 sec or <0.3 | Conversational norms |
| Open vs. closed questions | >50% open | 30-50% open | <30% open | Sales methodology |
| Customer name usage | 2-4 times | 1 or 5-6 | 0 or >6 | Rapport research |
| Objections addressed | 100% | 75%+ | <50% | — |
| Active listening indicators | 3+ per conversation | 1-2 | 0 | — |
| Filler word rate | <2% of words | 2-5% | >5% | Communication standards |

**These thresholds are initial defaults.** The system should learn optimal ranges from corpus data — what actually correlates with positive outcomes for each client, not what generic research suggests.

---

## 9. Service Interfaces

### 9.1 Ingestion API

```
POST /v1/conversations/ingest
  Content-Type: multipart/form-data | application/json
  
  // For recordings:
  - audio file (wav, mp3, ogg, etc.)
  - metadata JSON (client_id, agent_id, context)
  
  // For transcripts:
  - transcript JSON (our schema or supported formats)
  - metadata JSON
  
  Returns: { conversation_id, status: "processing" }
```

```
GET /v1/conversations/{id}
  Returns: EnrichedConversation (ECO)
```

```
GET /v1/conversations/{id}/scorecard
  Returns: Tier 1 individual feedback
```

### 9.2 Analysis API

```
POST /v1/analysis/corpus
  Body: { filters, metrics, group_by, time_range }
  Returns: Aggregate analysis across filtered conversations

POST /v1/analysis/compare
  Body: { cohort_a_filters, cohort_b_filters, metrics }
  Returns: Comparative analysis between cohorts

POST /v1/scripts/identify
  Body: { conversation_ids[] }
  Returns: Discovered script patterns

POST /v1/archetypes/discover
  Body: { conversation_ids[], cluster_params }
  Returns: Customer archetype clusters with descriptions
```

### 9.3 Experiment API

```
POST /v1/experiments
  Body: Experiment object
  Returns: Created experiment with deployment instructions

GET /v1/experiments/{id}/results
  Returns: Current experiment metrics and statistical analysis

POST /v1/experiments/{id}/deploy
  Returns: ExperimentDeployment for client system integration
```

---

## 10. Data Flow

```
                    ┌─────────────┐
                    │  Recording  │
                    │  or         │
                    │  Transcript │
                    └──────┬──────┘
                           │
                    ┌──────▼──────┐
                    │  Ingestion  │
                    │  API        │
                    └──────┬──────┘
                           │
              ┌────────────┼────────────┐
              │            │            │
       ┌──────▼─────┐ ┌───▼────┐ ┌────▼─────┐
       │ Deepgram   │ │ Hume   │ │ Client   │
       │ STT +      │ │ Prosody│ │ Context  │
       │ Intelligence│ │ Emotion│ │ (CRM etc)│
       └──────┬─────┘ └───┬────┘ └────┬─────┘
              │            │            │
              └────────────┼────────────┘
                           │
                    ┌──────▼──────┐
                    │  Psycho-    │
                    │  Reader     │
                    │  Analysis   │
                    │  Engine     │
                    └──────┬──────┘
                           │
                    ┌──────▼──────┐
                    │  Enriched   │
                    │  Conversation│
                    │  Object     │
                    │  (ECO)      │
                    └──────┬──────┘
                           │
         ┌─────────────────┼─────────────────┐
         │                 │                 │
  ┌──────▼──────┐  ┌──────▼──────┐  ┌──────▼──────┐
  │ Scorecard   │  │ Corpus      │  │ Experiment  │
  │ (Tier 1)    │  │ Analysis    │  │ Engine      │
  │             │  │ (Tier 2)    │  │             │
  └─────────────┘  └─────────────┘  └──────┬──────┘
                                           │
                                    ┌──────▼──────┐
                                    │ LLM         │
                                    │ Simulation  │
                                    │ (verified   │
                                    │  archetypes)│
                                    └─────────────┘
```

---

## 11. Resolved Decisions

1. **Storage layer:** D1 for structured ECO data + graph relationships. R2 for recordings + raw service responses. Vectorize for embeddings. All Cloudflare.

2. **Processing pipeline:** Synchronous for single conversation (fast Tier 1 scorecard). Async queue (CF Queues + Workers) for corpus/batch.

3. **Hume AI:** Deferred. Deepgram covers Tier 1 + basic Tier 2. Hume added later as premium tier or batch archetype training ($0.0639/min vs ~$0.012/min Deepgram full pipeline).

4. **Schema versioning:** ECO is additive-only. Old versions = incomplete data, not broken. Deprecated fields marked, left in storage. `schema_version` on every ECO. Raw Deepgram responses stored in R2 alongside ECO for reprocessing without re-running paid APIs.

5. **Multi-tenant data:** Stored separately per client. All sources assumed opted-in for cross-client model training. Scrub/anonymization pipeline deferred — build when first enterprise client requires it.

6. **Forward Flow integration:** FF is the experimental client for developing Psycho-Reader's ingestion interface, not a hardcoded integration. Individual webhook on call completion (Tier 1). Batch upload for historical data (Tier 2). 

   **FF Integration Exploration (R&D — informs general client ingestion contract):**
   - FF already captures live transcript + timing + diarization via Deepgram streaming during calls (paid for, exists)
   - Post-call: send recording to Deepgram pre-recorded with Audio Intelligence (sentiment, intent, topics, summarization) — token-priced, fractions of a cent per call
   - Merge live transcript skeleton + Audio Intelligence enrichment + FF metadata → ECO
   - Store: ECO in D1, embeddings in Vectorize, recording + raw service responses in R2
   - **Goal:** Iterate on this process until we arrive at a clean, generalizable ingestion contract that any client can implement — not an FF-specific pipeline

---

## 12. Vectorize Capability Gaps — Monitor Need

Track these as the system scales. Each has a defined trigger for when we need to upgrade.

| Gap | Current Workaround | Upgrade Trigger |
|-----|-------------------|-----------------|
| **No hybrid search (dense + sparse)** | D1 keyword filter → Vectorize semantic search (two-step) | Two-step latency becomes unacceptable, or query patterns routinely need both keyword-exact and semantic matching in a single call |
| **No built-in reranking** | Rerank in analysis layer after Vectorize returns raw similarity results | Reranking logic becomes complex enough to warrant a dedicated service, or volume makes in-Worker reranking too slow |
| **No graph traversal** | D1 SQL queries against relationship tables for chain-walking | D1 query complexity for multi-hop traversals becomes unmanageable (e.g., 4+ JOINs regularly), or graph size exceeds D1 performance envelope |
| **10 metadata filter properties per index** | Current needs: client_id, agent_id, outcome, date_range, script_id, experiment_id = 6. Four remaining. | Consume 8+ of 10 slots |
| **Max 1536 dimensions per vector** | Covers OpenAI ada-002, Cohere, most standard models | Adopt an embedding model requiring >1536 dimensions |

---

## 12. Next Steps

1. **Validate ECO schema** against actual Forward Flow call data. Load a real Deepgram response and map it to this structure.
2. **Build ingestion worker** on Cloudflare Workers — accept recording, call Deepgram, produce ECO, store.
3. **Build Tier 1 scorecard** — the simplest useful output from a single ECO.
4. **Define Forward Flow adapter** — the reference implementation that maps FF's call metadata into client_context.
5. **Prototype embedding pipeline** — generate embeddings, store, test clustering on 50-100 real conversations.
