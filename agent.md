# AI Agent Architecture & Best Practices

This document outlines the architecture and best practices for building AI agents, synthesizing principles from Vercel's development standards and Emil Kowalski's animation.dev philosophy.

## Core Philosophy

An AI Agent is not just a chatbot; it is an intelligent interface that bridges user intent with system capabilities. The goal is to create interactions that feel:

1.  **Fluid**: Seamless transitions between thinking, acting, and responding.
2.  **Transparent**: Clear indication of what the agent is doing (using tools, processing).
3.  **Performant**: Low latency, streaming responses, and optimistic UI updates.

## Agent Loop Architecture

The agent follows a standard cognitive loop:

1.  **Perceive**: Receive user input and context (current state, files, history).
2.  **Plan**: Determine the necessary steps to achieve the goal.
3.  **Act (Use Skills)**: Select and execute specific capabilities (tools).
4.  **Observe**: Analyze the output of the action.
5.  **Respond**: Communicate results to the user or iterate.

## UI/UX & Interaction Design (animation.dev)

Interactions should be polished and respectful of the user's attention.

### 1. Motion and Feedback
Avoid jarring content jumps. Use layout animations when messages appear or expand.

-   **Streaming Text**: Render markdown incrementally.
-   **Tool Invocation**: Visually represent tool usage (e.g., a "Thinking..." indicator that expands into "Checked database").
-   **Optimistic Updates**: If an agent triggers an action (like "Create Ticket"), show the ticket UI immediately in a pending state.

### 2. State Management
The agent's state should be finite and predictable.

-   `Idle`: Waiting for input.
-   `Thinking`: Processing intent (show subtle pulse/shimmer).
-   `Acting`: Executing a skill (show specific activity indicator).
-   `Streaming`: Delivering content.

## Vercel Development Practices

### 1. Vercel AI SDK Integration
Use the [Vercel AI SDK](https://sdk.vercel.ai/docs) to standardize agent communication.

-   **`useChat`**: Manage chat state, optimistic updates, and automatic streaming.
-   **`streamText`**: On the server, stream text and tool calls to reduce Time To First Byte (TTFB).

### 2. React Server Components (RSC)
Leverage RSC for fetching data and defining server-side tools.

-   Define tools on the server to keep API keys secure.
-   Stream the UI directly from the server where appropriate (e.g., `GenerativeUI`).

### 3. Component Composition
Follow the "Introducing React Best Practices" guide:

-   **Composition over Inheritance**: Build small, reusable UI components for agent messages (e.g., `<UserMessage />`, `<AgentMessage />`, `<ToolResult />`).
-   **Server vs. Client**: Keep heavy logic on the server; use Client Components only for interactivity (animations, forms).

### 4. Type Safety
Ensure end-to-end type safety for agent inputs and outputs using TypeScript and Zod.

```typescript
// Example: Typed Tool Definition
import { z } from 'zod';

const weatherTool = tool({
  description: 'Get the weather',
  parameters: z.object({
    location: z.string(),
  }),
  execute: async ({ location }) => { ... }
});
```
