# AI Skills (Tools)

Skills are the functional capabilities of an AI agent. They transform the agent from a conversational interface into an actionable system. This document defines how to structure, implement, and manage skills, drawing from Vercel's engineering practices.

## What is a Skill?

A **Skill** (often called a "Tool" in LLM terminology) consists of:
1.  **Definition**: A JSON schema (via Zod) describing parameters.
2.  **Implementation**: An async function that performs the logic.
3.  **Description**: Natural language text explaining *when* to use it.

## Skill Architecture

### Structure
Organize skills as modular, testable functions.

```typescript
// skills/calculator.ts
import { z } from 'zod';
import { tool } from 'ai'; // Vercel AI SDK

export const calculateDiff = tool({
  description: 'Calculate the difference between two dates',
  parameters: z.object({
    startDate: z.string().describe('ISO date string'),
    endDate: z.string().describe('ISO date string'),
  }),
  execute: async ({ startDate, endDate }) => {
    // Business logic
    return { days: ... };
  },
});
```

### Categorization
Group skills by domain to manage context window usage and clarity.

-   **System Skills**: File operations, shell commands (e.g., `readFile`, `exec`).
-   **Domain Skills**: Business logic specific to the app (e.g., `queryCustomers`, `updateSubscription`).
-   **UI Skills**: Capabilities that render specific UI components (Generative UI).

## Best Practices

### 1. Robust Parameter Validation
Use **Zod** schemas to strictly validate inputs. The LLM may hallucinate parameters; strict validation ensures safety.

-   Use `.describe()` on Zod fields to give the LLM context (e.g., `z.string().describe('The user's full name')`).

### 2. Idempotency
Whenever possible, make skills **idempotent**. The agent might retry a tool call if it fails or gets interrupted.
-   *Good*: `updateUserEmail(id, email)` (Setting it twice has the same result).
-   *Risky*: `incrementCounter()` (Running twice changes the state differently).

### 3. Error Handling
Return structured error messages, not stack traces. The agent needs to understand *why* a skill failed to correct itself.

```typescript
try {
  // ... operation
} catch (error) {
  return {
    success: false,
    error: "File not found. Please check the path and try again."
  };
}
```

### 4. Performance (Vercel Style)
-   **Parallel Execution**: If the agent calls multiple read-only skills, execute them in parallel (e.g., `Promise.all`).
-   **Edge Runtime**: Deploy lightweight skills to the Edge to reduce latency.

## Designing for the Agent

### Description Engineering
The `description` field is the prompt for the tool. Be specific.

-   *Bad*: "Gets data."
-   *Good*: "Retrieves the user's current subscription tier and billing cycle dates. Use this before upgrading a plan."

### Small vs. Large Skills
Prefer **atomic** skills over monolithic ones.
-   Instead of `manageUser` (handles create, update, delete), create `createUser`, `updateUser`, `deleteUser`. This reduces ambiguity for the model.

## UI Representation (Generative UI)

In modern AI apps (Vercel AI SDK 3.0+), skills can return React components.

```tsx
// Skill execution returning UI
execute: async ({ flightNumber }) => {
  const data = await getFlightStatus(flightNumber);
  return <FlightCard status={data.status} time={data.time} />;
}
```

This creates a rich, interactive experience ("animation.dev" polish) rather than just dumping JSON text.
