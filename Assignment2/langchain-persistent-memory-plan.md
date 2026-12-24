# LangChain Persistent Memory Integration — Phased Implementation Prompt

## Purpose

Use this document as the implementation prompt for adding LangChain-backed persistent conversation memory and generation history to the existing RAG Test Case Generator. Execute one phase at a time, validate its exit criteria, and do not start the next phase until the current phase is reviewed.

## Prompt for the implementation agent

You are modifying the existing RAG Test Case Generator in this repository. Implement the phases below in order. Make small, compatible changes; preserve existing RAG, provider selection, prompts, output schema, validation, and UI behavior except where a phase explicitly extends them. Do not replace the current retrieval pipeline or migrate the project to TypeScript.

### Existing implementation to preserve

- The backend is an ES-module Node.js/Express application in `server/index.js`; it uses the MongoDB Node.js driver directly.
- The React/Vite frontend is under `client/` and is JavaScript/JSX.
- Test cases and user stories are already stored and searched in configured MongoDB collections. Their vector/BM25 indexes and document formats are unrelated to conversation history and must not be changed for this feature.
- RAG test generation is orchestrated in `client/src/components/processing/PromptSchemaManager.js`. Its “with RAG” path preprocesses the story, searches test cases and user stories, reranks/deduplicates/summarizes context, assembles a prompt, then calls `POST /api/test-prompt`. The baseline path also calls that endpoint without RAG context.
- `POST /api/test-prompt` in `server/index.js` uses the existing `chatCompletion` service, parses/repairs the generated output, and returns it. It is currently stateless: it does not persist conversations or generated test cases.
- Existing job tracking is used for ingestion jobs; do not repurpose it as generation history unless inspection proves that is necessary.
- The reference project has a LangChain conversational RAG chain and a `ChatMemoryManager`, but that manager uses `BufferMemory` with `ChatMessageHistory` from `in_memory`. Its conversation map and cached search results are process-local and are lost on restart. Treat it as a reference for conversation flow and prompt/history handling only, not as the persistent storage implementation.

### Integration boundaries and defaults

- Keep the existing MongoDB test-case/user-story collections and current retrieval/search behavior intact.
- Keep the existing provider/model/fallback behavior in `src/scripts/utilities/llmService.js`. Use LangChain for message history and context integration without switching model providers or silently changing generation semantics.
- Use `@langchain/core`'s `BaseListChatMessageHistory` with a small MongoDB-backed adapter. A per-message document is needed to provide a distinct memory-record ID and to keep message reads isolated from generation records; do not add `@langchain/mongodb` unless a future requirement justifies it. Use a separate `mongodb-history` npm alias for MongoDB 7 in this feature; do not migrate the existing RAG endpoints off their current MongoDB driver in this phase.
- Store conversation messages and generation-run records in a dedicated history collection, separate from the existing RAG collections. Use a configurable collection name (for example `GENERATION_HISTORY_COLLECTION`, with a documented safe default). Keep message-history reads/writes isolated from generation-run records.
- Generate opaque unique conversation IDs and execution IDs on the server (for example, `crypto.randomUUID()`); generate a unique memory-record ID per stored message. Do not accept client-supplied IDs as authority to overwrite another record. Return the IDs to the client and reuse only the selected conversation ID for follow-up turns.
- Preserve the original user story/query as the human turn. Do not store the fully expanded internal prompt as the user's message. Store generated structured test cases as generation metadata and as the assistant turn in a serializable form appropriate for future context.
- Conversation IDs must be retained by the frontend across browser restarts so a user can resume the same conversation. Do not add a global conversation listing or claim user isolation unless the application has an identity/authentication boundary; document the current access model and keep identifiers unguessable.
- Do not read, print, or copy secret values from `.env`. Update `.env.example` only with a non-secret setting if needed.
- Surface persistence/model errors explicitly. Do not return a success response when history or required generation metadata failed to save. Avoid logging raw prompts, user stories, generated cases, credentials, or full conversation contents.

### Target history record

Persist enough metadata to trace each attempt and each completed generation. Use a schema compatible with the selected LangChain history implementation; fields below describe the required information, not a mandate to duplicate data unnecessarily.

```text
Message record:
  memoryRecordId, conversationId, role, content, createdAt

Generation record:
  executionId, conversationId, status, mode (with-rag | without-rag),
  userQuery, processedQuery when available, generatedTestCases when successful,
  model/provider and usage metadata when available, createdAt, completedAt,
  error summary when failed (without secrets or raw prompt contents)
```

Use MongoDB indexes for conversation/message retrieval and execution lookup as appropriate. Make generation records distinguishable from LangChain message records so memory loading cannot mistake metadata records for chat turns. Confirm and document whether the implementation uses one dedicated history collection with safely isolated record types or multiple dedicated collections if the LangChain integration cannot safely share one.

## Phases

### Phase 0 — Repository audit and implementation design

**Goal:** Confirm the current call flow and settle the persistence shape before coding.

1. Trace both generation modes from `PromptSchemaManager.js` through `/api/test-prompt` and `chatCompletion`; verify exactly where the original story, assembled prompt, parsed output, RAG metadata, provider/model, and usage are available.
2. Inspect MongoDB connection/configuration patterns and existing tests. Reuse shared helpers/patterns where practical; do not change unrelated per-request Mongo connections in this phase.
3. Check compatible LangChain JavaScript package/API versions and confirm how Mongo-backed history serializes/deserializes messages and scopes reads/clears. Do not assume the reference project's in-memory implementation is durable.
4. Record the chosen collection layout, ID strategy, conversation resume mechanism, and error semantics in this document or a short implementation note before coding.

**Exit criteria:** The data flow and chosen storage/API design are stated; no application behavior has changed.

#### Phase 0 findings and design decisions

- Both actual test-generation paths (baseline and RAG) send a fully assembled prompt to `POST /api/test-prompt`; the original story and RAG details are available in the frontend before that call. The endpoint invokes the existing `chatCompletion`, parses the model output, and returns it. The frontend performs its own result construction and validation afterward.
- The endpoint is also called for AI comparative evaluation, which is not a test-case generation. Memory/history persistence must therefore be opt-in through generation-specific request metadata; requests without that metadata, including comparison calls, retain the current stateless behavior and response contract.
- Use a dedicated `generation_history` collection in the configured application database, separate from `test_cases` and `user_stories`. Keep LangChain message records and generation/conversation metadata distinguishable. Message-history operations must filter only message records (for example, by LangChain `sessionId`); generation records must not accidentally match that filter. Add indexes for message retrieval, conversation generation chronology, and unique execution IDs.
- The fixed `@langchain/mongodb` 1.3.2 history class was inspected: it stores a whole conversation as a `messages` array in one session document, so it cannot assign a separate MongoDB record ID to each message as required. Use a small adapter extending LangChain Core's `BaseListChatMessageHistory`, instead of adding `@langchain/mongodb`. Use `mongodb-history` (MongoDB 7.10.1, Node >=20.19) only for the history client; keep the existing root MongoDB 6 driver and RAG endpoints unchanged. Store one message per document with `recordType: "message"`, `conversationId`, a LangChain `StoredMessage`, a unique MongoDB `_id` (also exposed as `memoryRecordId`), and `createdAt`. Load/clear only records matching both `recordType: "message"` and the validated conversation ID.
- The repository previously declared no Node.js `engines` range. The current development runtime is Node 24.14.1. The user confirmed Node >=20.19 as the supported minimum for this integration; declare that floor and use `@langchain/core` 1.5.7 (or a newer compatible release). Do not use the older reference memory implementation as persistent storage.
- Create conversations explicitly through `POST /api/conversations`, returning a server-generated UUID. The frontend retains the active ID in local storage. Generation requests include an opt-in `generationContext` with the conversation ID, original user story, mode, and available processed-query/RAG metadata. The server validates that conversation and generates a new UUID execution ID for each attempt.
- Planned read APIs: `GET /api/conversations/:conversationId/history` for persisted LangChain turns and `GET /api/conversations/:conversationId/generations` for generation records. They return only the requested conversation and have no global listing. The existing `/api/test-prompt` remains backward-compatible; without `generationContext` it stays stateless. No API is added in Phase 0.
- Keep “Without RAG” as a true zero-context baseline: do not load prior LangChain turns into its prompt. Persist its generation record, but only RAG-mode turns participate in conversational prompt memory. This prevents the memory feature from changing the baseline comparison behavior.
- Write the generation record with a server-generated execution ID and status/timestamps; save structured parsed test cases and available provider/model/usage metadata on completion, and a sanitized error summary on failure. Persist the original query, never the expanded internal prompt. A persistence failure in an opted-in generation must be surfaced, not returned as a successful generation.
- The application has no user authentication in the inspected flow. Conversation IDs are opaque identifiers, not a substitute for authorization; do not claim user-level isolation. Keep new endpoints within the existing API trust boundary and avoid listing conversations.

### Phase 1 — MongoDB history storage foundation

**Goal:** Add a dedicated, testable storage foundation without changing generation behavior yet.

1. Add the required LangChain Core package and an isolated MongoDB 7 driver alias for history to the backend manifest and lockfile; do not add the LangChain MongoDB package because its bundled history stores conversation arrays rather than independently identified messages.
2. Reuse or introduce a shared MongoDB client lifecycle for history storage, matching existing configuration conventions and avoiding leaked clients.
3. Create the dedicated collection and required indexes idempotently at startup or through the repository's established initialization path.
4. Implement a persistence module for conversation messages and generation records. Enforce record separation and stable conversation/execution lookup.
5. Add focused tests for ID generation, inserts, ordered history retrieval, generation-record lookup, and isolation between message and generation records. Use a MongoDB test double or existing test conventions; do not require live credentials in the unit suite.

**Exit criteria:** The storage module can create/read both record types in isolation; current API and UI behavior is unchanged; targeted tests pass.

#### Phase 1 implementation record

- Added `src/scripts/utilities/generationHistory.js` with a dedicated MongoDB 7.10.1 history client, configurable `GENERATION_HISTORY_COLLECTION` (default `generation_history`), idempotent index initialization, UUID conversation/execution IDs, and a LangChain `BaseListChatMessageHistory` adapter that stores one message per document with a unique memory-record ID.
- Added conversation and generation-record storage operations, including running/completed/failed status handling. Message-history clearing is scoped to the `message` record type and conversation ID.
- Added focused unit tests using an in-memory collection test double. No production MongoDB connection was attempted in this phase.
- No HTTP API was added; the existing server routes and UI remain unchanged.
- Validation completed: targeted history tests passed (4/4), full backend test suite passed (28/28), and the frontend production build passed. Existing dependency audit still reports issues in the project dependency tree; changing unrelated application dependencies is outside this phase.

### Phase 2 — LangChain persistent memory service

**Goal:** Load and save conversational turns durably through LangChain-compatible history.

1. Implement a memory service that takes a conversation ID and obtains persisted history for that conversation from MongoDB.
2. Integrate LangChain's message/history abstractions and preserve role ordering and supported message content across process restarts.
3. Bound the history supplied to a generation request using a documented message/token budget; do not delete durable history just because only a bounded window is sent to the model.
4. Save the user turn and assistant turn only at the correct point in the generation lifecycle. Avoid duplicate turns on retries; make idempotency behavior explicit.
5. Keep existing provider/model and fallback execution in `chatCompletion`. Add prior conversation context to the effective prompt/messages without displacing required schema, current story, or current RAG evidence.
6. Handle an unknown conversation ID according to the agreed design. Do not silently create a different ID when a caller is attempting to resume a specific conversation.

**Exit criteria:** A focused test demonstrates that a saved exchange is loaded after constructing a fresh memory service (simulated process restart), and unrelated conversation IDs never share messages.

#### Phase 2 implementation record

- Added `src/scripts/utilities/conversationMemory.js`, a LangChain-backed service that reloads message history from the dedicated collection, returns prior turns as provider-neutral `user`/`assistant` messages, and saves human/AI exchanges by execution ID.
- Context is limited to the newest complete exchanges: at most 10 messages (5 exchanges) and 16,000 characters (approximately 4,000 tokens, depending on model/tokenizer). The durable history is not truncated or deleted when building the bounded prompt context.
- Repeated saves with the same execution ID and identical exchange are idempotent; partial or conflicting exchanges fail explicitly. A unique partial index enforces one message per role per execution.
- Added tests for fresh-service history reload, message order, idempotent/conflicting retries, bounds, and durable-history retention.
- No HTTP API or UI behavior was changed in this phase. `/api/test-prompt` is not yet wired to this service; that integration is Phase 3.
- Validation completed: full backend suite passed (30/30), and the frontend production build passed.

### Phase 3 — Persisted generation execution and metadata

**Goal:** Make each baseline and RAG generation traceable and persist its result.

1. Extend the frontend request to `/api/test-prompt` with the original user query, generation mode, conversation ID when resuming, and available non-sensitive RAG metadata. Keep the assembled prompt as the model input; do not use it as the stored human query.
2. Generate or validate `conversationId` and create a unique server-side `executionId` for every attempt. Return both IDs on success and appropriate failure responses.
3. Create a generation record with status before or during generation, then update it to completed with parsed generated test cases, metadata, and timestamps. On failure, mark the execution failed with a sanitized error summary. Do not record failed output as successful test cases.
4. Persist the LangChain human/assistant exchange only when the agreed success semantics are satisfied. Ensure generation metadata and message history cannot become inconsistent without an explicit error/recovery strategy.
5. Preserve the existing response fields consumed by the UI; add IDs and metadata without breaking current response parsing.
6. Support both with-RAG and without-RAG flows, including provider/model/fallback/usage information already returned by the endpoint.

**Exit criteria:** API tests verify a successful generation creates one execution record and corresponding conversation exchange; a failed LLM or persistence operation is not reported as a successful completed generation; existing response fields remain available.

#### Phase 3 implementation record

- Added `src/scripts/utilities/testPromptGeneration.js` to orchestrate the existing `/api/test-prompt` flow. Generation-specific requests create/reuse a validated conversation, create a unique execution record, use bounded prior context only for `with-rag`, and persist successful results and provider/usage metadata. LLM or persistence failures return an error and mark the execution failed; requests without `generationContext` remain stateless for comparative evaluation.
- The frontend now includes the original user story and generation mode in baseline and RAG generation requests, along with processed query and bounded retrieval metadata for RAG. It reuses returned IDs during the lifetime of the mounted component and includes those IDs in generation result/error objects. Browser-restart persistence remains Phase 4.
- Added validation for opt-in generation messages and a defensive route-level error response. No new route was added; the existing `POST /api/test-prompt` contract is extended compatibly.
- Focused endpoint/service tests cover first and resumed RAG generations, no prior memory in baseline mode, stateless compatibility, unique IDs, failed generation handling, unknown conversations, and malformed messages.
- Validation completed: all 33 backend tests passed and the frontend production build passed. No live MongoDB integration was run. The build reports the existing large-chunk advisory.

#### Phase 3 manual Postman test

1. Send `POST http://localhost:3001/api/test-prompt` with `Content-Type: application/json`.
2. Example first RAG generation body:

   ```json
   {
     "prompt": "Put the fully assembled RAG test-generation prompt here.",
     "temperature": 0.5,
     "maxTokens": 3000,
     "generationContext": {
       "mode": "with-rag",
       "userQuery": "As a patient, I can view my results.",
       "processedQuery": "patient view results",
       "ragMetadata": {
         "summary": "Short summary of the retrieved context.",
         "retrievedTestCaseCount": 2,
         "referencedTestCaseIds": ["TC_0001", "TC_0002"],
         "referencedUserStoryIds": ["US-123"]
       }
     }
   }
   ```

3. A successful response retains the existing generation fields and adds top-level `conversationId` and `executionId`. For a follow-up, resend the request with the returned `conversationId`. Use `"mode": "without-rag"` for baseline generation; it records generation metadata but does not load or save conversation turns.
4. An unknown conversation ID returns `404`; invalid generation metadata returns `400`; history initialization failure returns `503`; model or persistence failure returns `500` with the execution identifiers when available. Ensure MongoDB and an LLM provider are configured before testing. Requests without `generationContext` continue using the legacy stateless behavior.

### Phase 4 — Resume conversations in the frontend and expose history APIs

**Goal:** Let a user continue a conversation after navigating away or restarting the browser.

1. Persist the active `conversationId` in browser storage and send it for subsequent generation requests. Create a new conversation only when the user explicitly starts one or has no active ID.
2. Add minimal backend endpoints to create/resume a conversation and retrieve its messages or generation records by opaque conversation ID. Add clear/delete behavior only if needed and ensure it cannot clear unrelated records.
3. Restore the active conversation state on page load. Clearly handle expired/unknown IDs and backend errors; do not silently start a blank conversation that appears to be a successful resume.
4. Keep current result rendering and with-RAG/baseline controls working. Avoid building an unrelated chat UI or global history browser.
5. Ensure server-side validation limits IDs and query parameters and that returned data is scoped only to the requested conversation.

**Exit criteria:** A user can generate a test case, reload the page or restart the backend, continue using the same conversation, and retrieve the earlier generation metadata without changing existing RAG search results.

#### Phase 4 implementation record

- The frontend stores the active conversation UUID in `localStorage` under `generation_conversation_id`, restores it on mount, and fetches that conversation's message and generation history. It shows saved runs and load errors in the Test & Generate view; an explicit **New Conversation** action creates and selects a fresh conversation.
- Added `POST /api/conversations` to create a conversation and `GET /api/conversations/:conversationId/history` and `/generations` to retrieve record-type-isolated data. The GET endpoints accept `limit` from 1 to 100 (default 100), return results chronologically, validate UUIDs, and return 404 for unknown conversations. No global listing or delete endpoint was added.
- History API responses omit MongoDB internals and raw assembled prompts. The app has no authentication; access remains based on possession of an opaque conversation UUID, not user-level authorization.
- Added storage tests for ordered, scoped message/generation retrieval and list-limit validation. Validation completed: all 34 backend tests passed, frontend production build passed, and server/storage syntax checks passed. No live MongoDB integration was run. The build still reports the existing large-chunk advisory.

#### Phase 4 manual Postman tests

1. Create a conversation with `POST http://localhost:3001/api/conversations` and `Content-Type: application/json`. No request body is required. Expect `201` with `{ "conversationId": "<uuid>", "createdAt": "<timestamp>" }`.
2. Use that ID in the Phase 3 `POST /api/test-prompt` body, then retrieve messages with `GET http://localhost:3001/api/conversations/<uuid>/history?limit=100`.
3. Retrieve generation metadata with `GET http://localhost:3001/api/conversations/<uuid>/generations?limit=100`. The response contains chronological `generations` including execution ID, mode/status, original query, generated cases, provider/model, usage and timestamps.
4. Invalid UUIDs or limits outside 1–100 return `400`; valid but unknown UUIDs return `404`. The frontend performs these same calls automatically for its single active conversation.

### Phase 5 — End-to-end verification and operational hardening

**Goal:** Prove persistence, compatibility, and safe failure behavior.

1. Add integration tests for new conversation creation, follow-up context, resumed history after a fresh service instance, both generation modes, and generation-record retrieval.
2. Test unique conversation/execution/memory IDs, timestamp ordering, and independent conversations. Test persistence errors and failed generations.
3. Run the existing test suite and the smallest applicable build/check commands. Do not claim a live MongoDB integration test unless it was actually run against a configured test database.
4. Review API error payloads and logs to ensure secrets, raw prompts, user stories, and generated cases are not leaked.
5. Update directly related setup/API documentation and `.env.example` with the history collection setting if introduced.
6. Report changed files, migration/index setup, tests run and results, known limits, and any decision that still needs user input.

**Exit criteria:** All relevant tests pass; the end-to-end resume behavior is demonstrated; existing RAG/test-case and user-story collection behavior remains intact.

#### Phase 5 implementation record

- Extracted the conversation and test-prompt handlers into injectable Express routers, keeping the public paths and response shapes unchanged. This allows HTTP-level tests to run against an isolated collection test double without connecting to production MongoDB or an LLM provider.
- Added HTTP integration coverage for conversation creation, first generation, resumed RAG context after recreating the server/router, baseline context exclusion, stateless comparison compatibility, independent conversations, ordered history/run retrieval, ID uniqueness, malformed/unknown IDs, and invalid limits. Added explicit model-failure and message-persistence-failure tests; neither can yield a completed generation or usable memory turn.
- Reviewed the new persistence/API error handling: generation errors expose IDs and generic messages, stored error summaries are sanitized, history endpoints omit MongoDB internals and expanded prompts, and logs use error codes/names rather than conversation content.
- Validation completed: 36 backend tests passed, frontend production build passed, and syntax checks passed for the server, routers, storage module, and tests. The HTTP integration uses a test double; no live MongoDB integration was run. Existing dependency audit advisories remain outside this feature's scope, and the production build reports its existing large-chunk advisory.
- Remaining operational limitation: the application has no authentication. Conversation IDs are unguessable identifiers and the new APIs do not list conversations, but the ID is the access boundary; do not treat it as user-level authorization.

## Execution rule

At the start of each phase, inspect the current repository state and any changes made since the previous phase. Implement only that phase. Afterward, report the implementation and test results, then stop for review before continuing. Never modify or remove existing MongoDB test-case/user-story records as part of this feature.
