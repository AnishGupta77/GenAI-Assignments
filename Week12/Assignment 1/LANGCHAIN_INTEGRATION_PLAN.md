# LangChain Integration and Model-Switching Plan

## Objective

Integrate LangChain into the User Story-to-Test Case Generator and implement configurable model switching with fallback behavior.

The implementation must preserve:

- Jira story connection and story retrieval.
- Existing test-case form fields.
- Existing Zod response validation.
- Existing React UI behavior.
- Existing Groq support as the initial default provider.

## Reference

Review the existing LangChain project as a pattern reference:

- `C:\Users\gamit\Desktop\GENAI-TestLeaf\Langchain\qa-qa-bot-ts_memory\qa-bot-ts`

Relevant implementation patterns include:

- `src/lib/models/factory.ts`
- `src/lib/models/testleafChat.ts`
- `src/lib/models/index.ts`
- `src/lib/chain.ts`
- `src/config/index.ts`
- `src/lib/prompts.ts`

Do not copy unrelated QA/RAG, memory, document, or MongoDB functionality. Reuse only model factories, LangChain chains, prompt templates, provider adapters, and structured-output patterns that are relevant.

## Current Implementation

The application currently has:

- `/api/jira/connect` for Jira Cloud authentication and story retrieval.
- `/api/generate-tests` for test-case generation.
- Direct Groq HTTP calls in `backend/src/llm/groqClient.ts`.
- Prompt construction in `backend/src/prompt.ts`.
- Zod schemas in `backend/src/schemas.ts`.
- React model metadata rendering in `frontend/src/App.tsx`.
- Provider configuration in the workspace `.env` file.

The direct Groq implementation will become a compatibility wrapper or be replaced by the LangChain model factory.

---

## Phase 1: Dependencies and Configuration

### Goals

- Install LangChain packages in the backend.
- Introduce provider-neutral environment configuration.
- Preserve backward compatibility during migration.
- Prevent credentials from being logged or exposed.

### Changes

1. Update `backend/package.json` with compatible LangChain dependencies.
2. Add only provider packages that will be supported.
3. Keep Groq as the default provider.
4. Add provider configuration to the root `.env` or `.env.example`:

```env
MODEL_PROVIDER=groq
TEMPERATURE=0.2
MAX_TOKENS=4096
REQUEST_TIMEOUT_MS=30000
MAX_RETRIES=2
RETRY_DELAY_MS=1000
MODEL_FALLBACKS=groq/openai/gpt-oss-120b,openai/gpt-4o-mini
```

5. Add provider-specific variables:

```env
GROQ_API_KEY=
GROQ_MODEL=openai/gpt-oss-120b
OPENAI_API_KEY=
OPENAI_MODEL=gpt-4o-mini
ANTHROPIC_API_KEY=
ANTHROPIC_MODEL=claude-3-5-sonnet-20241022
TESTLEAF_API_KEY=
TESTLEAF_MODEL=gpt-4o-mini
TESTLEAF_API_BASE=
```

6. Preserve existing `groq_API_KEY`, `groq_API_BASE`, and `groq_MODEL` variables temporarily only if backward compatibility is required.
7. Ensure environment loading happens before model creation.
8. Replace API-key logging with key presence or masked suffixes only.

### Verification

- Dependencies install successfully.
- Backend starts with Groq configured.
- Backend starts safely with missing optional providers.
- No API key is printed in startup or request logs.

---

## Phase 2: LangChain Model Factory

### Goals

- Replace provider-specific direct HTTP logic with a reusable LangChain model factory.
- Support runtime provider/model selection.

### Changes

Create or update files under `backend/src/llm/`:

- `modelFactory.ts`
- `providerTypes.ts`
- `langChainClient.ts`
- Optional compatibility wrapper for `groqClient.ts`

Support:

- Groq using `@langchain/groq`.
- OpenAI using `@langchain/openai`.
- Anthropic using `@langchain/anthropic`.
- Testleaf or another OpenAI-compatible API using a custom `BaseChatModel`, if it is configured.

Use a selection shape such as:

```ts
type ModelSelection = {
  provider: 'groq' | 'openai' | 'anthropic' | 'testleaf'
  model: string
  temperature: number
}
```

The factory must:

- Validate provider names.
- Validate temperature.
- Reject missing provider credentials.
- Validate model names.
- Return provider/model metadata.
- Support runtime provider/model overrides.
- Reuse or cache appropriately without retaining credentials in the frontend.

### Verification

- Groq creates a valid LangChain chat model.
- OpenAI creates a valid LangChain chat model when configured.
- Anthropic creates a valid LangChain chat model when configured.
- Missing credentials produce clear configuration errors.
- Unsupported providers are rejected.

---

## Phase 3: LangChain Test-Case Chain

### Goals

- Use LangChain prompt templates and chains for test-case generation.
- Preserve structured Zod validation.

### Changes

Create a LangChain generation chain that:

1. Uses `ChatPromptTemplate`.
2. Uses the existing `SYSTEM_PROMPT`.
3. Uses the existing `buildPrompt(request)` output.
4. Invokes the selected LangChain chat model.
5. Produces the test-case JSON.
6. Parses provider content safely.
7. Validates the result using `GenerateResponseSchema`.
8. Separates provider failures from response-format failures.
9. Returns token usage from LangChain/provider metadata when available.

Preserve the existing response shape:

```ts
{
  cases: [...],
  model: 'provider/model',
  promptTokens: number,
  completionTokens: number
}
```

Model-generated `promptTokens` and `completionTokens` must not be trusted. Populate these values from provider usage metadata or defaults.

Handle:

- Markdown code fences.
- Extra text surrounding JSON.
- Missing fields.
- Invalid JSON.
- Zod validation failures.
- Empty model responses.
- `<think>...</think>` or other provider-specific wrapper text, only if a supported model requires it.

Do not label an invalid JSON response as a provider outage.

### Verification

- Existing Groq generation still produces valid test cases.
- `GenerateResponseSchema` accepts valid responses.
- Invalid model JSON is reported clearly.
- Markdown-fenced JSON is parsed safely.
- Token usage is populated where available.

---

## Phase 4: Model-Switching API

### Goals

- Allow runtime selection of provider/model.
- Expose configured model choices without exposing credentials.

### Request Changes

Update `GenerateRequestSchema` and `GenerateRequest` to support optional fields:

```ts
provider?: string
model?: string
taskType?: 'test-case-generation' | 'fast' | 'comprehensive'
```

### Available Models Endpoint

Add:

```text
GET /api/models
```

Return provider/model information only:

```ts
{
  models: [
    {
      provider: 'groq',
      model: 'openai/gpt-oss-120b',
      label: 'Groq - GPT OSS 120B'
    },
    {
      provider: 'openai',
      model: 'gpt-4o-mini',
      label: 'OpenAI - GPT-4o Mini'
    }
  ],
  defaultModel: {
    provider: 'groq',
    model: 'openai/gpt-oss-120b'
  }
}
```

Do not include API keys, authorization headers, environment variables, or internal endpoints.

### Generation Endpoint

Update `/api/generate-tests` to:

1. Validate the request.
2. Resolve the requested provider/model.
3. Resolve task-specific model selection.
4. Create the LangChain model.
5. Execute the generation chain.
6. Execute fallback behavior when applicable.
7. Validate the final structured response.
8. Return provider/model metadata and usage.

### Verification

- `/api/models` returns only configured providers.
- `/api/models` never exposes credentials.
- Default model generation works.
- Runtime model selection works.
- Invalid provider/model selections are rejected clearly.

---

## Phase 5: Model-Switching UI

### Goals

- Add a model selector to the existing test-case form.
- Preserve the existing Jira and test-case workflows.

### Changes

Add:

- Provider/model dropdown loaded from `/api/models`.
- Task-type dropdown:
  - `Standard test-case generation`
  - `Fast`
  - `Comprehensive`
- Selected model metadata in the generated-results section.
- Clear UI error messages for provider/model failures.
- Optional fallback status if fallback occurred.

Update `generateTests()` to include:

```ts
{
  provider,
  model,
  taskType
}
```

Update the frontend types if needed.

Keep existing:

- Jira connection controls.
- Story selection.
- Story title.
- Summary.
- Acceptance criteria.
- Description.
- Additional information.
- Test-case expansion behavior.

Do not expose API keys in frontend state or network payloads.

### Verification

- UI loads configured models.
- Default model is selected on first load.
- Switching models changes the backend request.
- Selected model appears in results.
- Fallback or provider errors are understandable in the UI.

---

## Phase 6: Fallback and Task-Specific Selection

### Goals

- Implement resilient provider/model switching.
- Add bounded retries for transient and rate-limit failures.
- Select models based on task requirements.

### Configuration

Example environment variables:

```env
MODEL_FALLBACKS=groq/openai/gpt-oss-120b,openai/gpt-4o-mini,anthropic/claude-3-5-sonnet-20241022
FAST_MODELS=groq/openai/gpt-oss-120b,openai/gpt-4o-mini
COMPREHENSIVE_MODELS=openai/gpt-4o-mini,anthropic/claude-3-5-sonnet-20241022
```

### Task-Specific Selection

- `fast`: prefer a low-latency model.
- `comprehensive`: prefer a higher-quality model.
- `test-case-generation`: use the configured default or the user-selected model.

### Fallback Behavior

For a selected model:

1. Try the explicit selection first.
2. Try configured fallback models afterward.
3. Remove duplicate provider/model entries.
4. Skip providers without required configuration.
5. Stop after all available options fail.

Fall back for:

- HTTP `429`.
- Timeouts.
- HTTP `404` or model-not-found responses.
- HTTP `502`, `503`, and `504`.
- Model unavailable, disabled, deactivated, or deprecated responses.
- Provider-level server errors.

Do not retry or fall back for:

- Invalid frontend or API input.
- Invalid Jira story fields.
- Invalid Zod response from application data.
- Invalid API key or forbidden-access responses, unless an intentionally configured fallback is allowed.

For HTTP `429`:

- Retry the same model with bounded exponential backoff.
- Use `MAX_RETRIES` and `RETRY_DELAY_MS`.
- Then continue to the next fallback model.

Track attempts:

```ts
{
  attempts: [
    {
      provider: 'groq',
      model: 'openai/gpt-oss-120b',
      status: 'rate_limited',
      fallback: true
    }
  ],
  selectedModel: 'openai/gpt-4o-mini'
}
```

The attempt metadata may be logged or included in the response. If included in the response, avoid provider implementation details and secrets.

### Verification

- HTTP `429` retries and then falls back.
- Model-not-found errors fall back.
- Timeouts fall back.
- Explicit selection is attempted before fallbacks.
- Duplicate fallback entries are removed.
- Unconfigured providers are skipped.
- Exhausted fallbacks return a clear error.

---

## Phase 7: Testing

### Unit Tests

Add focused tests for:

- Model factory provider selection.
- Missing API-key handling.
- Invalid provider/model handling.
- Groq default configuration.
- Frontend generate-request payload.
- LangChain prompt construction.
- JSON extraction and parsing.
- Zod response validation.
- HTTP `429` fallback.
- Model-not-found fallback.
- Timeout fallback.
- Authentication failure behavior.
- Exhausted fallback behavior.
- Task-specific model selection.
- `/api/models` credential safety.

Mock LangChain models for unit tests. Do not make real provider calls in normal unit-test runs.

### Integration or Manual Tests

Add one provider-controlled integration test or script that can make real calls only when credentials are explicitly configured.

Do not commit real credentials.

### Verification Commands

```powershell
npm install
npm run typecheck
npm run build
npm test
npm run dev
```

---

## Phase 8: Security and Documentation

### Changes

1. Add or update `.env.example`.
2. Remove real credentials from source-controlled files.
3. Document supported providers.
4. Document model environment variables.
5. Document fallback behavior.
6. Document task-specific model selection.
7. Document `/api/models`.
8. Document `/api/generate-tests`.
9. Ensure API keys are never logged or returned.
10. Keep Jira credentials in memory only.
11. Regenerate credentials that may already have been exposed.

### Credential Rotation Required

Before real testing, rotate credentials that were previously stored or displayed in workspace files, including:

- Groq API keys.
- OpenAI API keys.
- Jira API tokens.
- Anthropic or Testleaf credentials, if used.

### Security Verification

- `.env` is excluded from source control.
- `.env.example` contains placeholders only.
- Startup logs do not print credentials.
- API error responses do not expose provider credential values.
- Frontend requests do not contain provider API keys.
- Jira credentials are not persisted.

---

## End-to-End Acceptance Criteria

The implementation is complete when:

1. Jira story retrieval continues to work.
2. Existing test-case generation works with Groq.
3. At least one additional provider can be selected.
4. `/api/models` returns configured model choices.
5. The React UI allows model switching.
6. Runtime model selection reaches the LangChain backend.
7. HTTP `429` uses bounded retry and fallback.
8. Model-not-found uses fallback.
9. Timeout uses fallback.
10. Invalid credentials return a clear provider configuration/authentication error.
11. Exhausted fallback returns an actionable error.
12. Task-specific model selection works.
13. Generated test cases match `GenerateResponseSchema`.
14. API credentials are never exposed or logged.
15. Tests pass for model selection and fallback behavior.
