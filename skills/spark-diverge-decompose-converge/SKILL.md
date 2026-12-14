---
name: spark-diverge-decompose-converge
description: Run a structured 3-step product and feature planning workflow (发散 -> 分解 -> 收敛) and write all three stages incrementally into the same single Spark canvas. Use when the user wants to brainstorm new features or modes, deepen requirements, run a diverge-decompose-converge design process, or organize multi-step planning in @Spark or a shared canvas before implementing V1.
---
# Spark Diverge-Decompose-Converge

Execute a 3-stage planning workflow (发散 -> 分解 -> 收敛) step by step inside a single Spark canvas so every stage builds directly on the previous stage and the full reasoning chain stays visible in one place.

## When to Use

- The user wants to brainstorm, deepen requirements, or design a new feature, game mode, or product workflow.
- The user asks for a "发散 -> 分解 -> 收敛" or 3-step structured ideation process.
- The user mentions `@Spark`, a whiteboard, or a single canvas to hold iterative planning before building V1.

## Single-Canvas Layout Convention

Keep all three stages in ONE canvas rather than creating separate canvases per step. A single canvas makes it easy to trace how raw ideas narrow down into the final V1 plan.

Arrange the canvas into three distinct, non-overlapping zones from left to right (or top to bottom if the canvas is vertical):

- **Zone 1 (Left): 01 发散 - 需求深化与脑暴**
- **Zone 2 (Middle): 02 分解 - 模块与维度拆解**
- **Zone 3 (Right): 03 收敛 - V1 MVP 与落地路线**

Keep cards concise, scannable, and spaced cleanly so newly added zones never overlap earlier zones. When the canvas supports edges or arrows, connect key insights from Zone 1 -> Zone 2 -> Zone 3 to show selection lineage.

## Steps

### Step 1: 准备唯一画布与上下文

1. Confirm whether the user already named an existing Spark canvas. If yes, reuse it; otherwise create one new canvas titled after the topic (e.g. `<主题> - 发散分解收敛规划`).
2. If the request relates to an existing project or codebase, briefly inspect the current structure first so brainstorming stays grounded in real constraints.

### Step 2: 阶段一 - 发散 (Diverge)

1. Deepen the user's raw idea across multiple angles: core user pain points, real usage scenarios, interaction/experience variations, adjacent modes, and high-leverage twists.
2. Avoid premature filtering or implementation nitpicking during this stage; aim for breadth and clear differentiation between directions.
3. Write the Stage 1 cards into **Zone 1** of the canvas.
4. Verify Zone 1 is saved and readable on the canvas before moving to Stage 2.

### Step 3: 阶段二 - 分解 (Decompose)

1. Read back the Stage 1 output from **Zone 1** of the canvas as the explicit input for this step.
2. Break the strongest directions from Zone 1 into structured, concrete dimensions:
   - Core loop and rules
   - Data / content schema and authoring workflow
   - UI / interaction ergonomics and edge cases
   - Orthogonal combinations (which features compose cleanly without duplicating code)
   - Technical risks and dependencies
3. Write the Stage 2 breakdown into **Zone 2** of the same canvas, linking back to the corresponding Zone 1 themes.
4. Verify Zone 2 is saved and does not collide with Zone 1 before moving to Stage 3.

### Step 4: 阶段三 - 收敛 (Converge)

1. Read back **Zone 1** and **Zone 2** from the canvas as the explicit input for convergence.
2. Synthesize a crisp, executable plan:
   - **V1 MVP Scope**: The minimum high-impact slice that delivers end-to-end value right away.
   - **Explicit Non-Goals / V2+ Backlog**: What is intentionally deferred so V1 stays tight.
   - **Implementation Checklist & Verification Criteria**: Concrete build order, files/modules affected, and how to test V1.
3. Write the Stage 3 plan into **Zone 3** of the same canvas, connecting selected Zone 2 modules into the V1 scope.
4. Return a concise summary in chat highlighting the V1 scope, key trade-offs, and a direct reference to the single canvas, ready for the user to approve or start V1 implementation.

## Gotchas

- **Do not create 3 separate canvases.** Always append Zone 2 and Zone 3 to the exact same canvas created in Step 1 so the user can review the full progression in one view.
- **Do not skip sequential grounding.** Never write all three stages in one blind batch; complete and persist each stage to the canvas, then base the next stage on the persisted canvas content.
- **Prevent card overlap.** When updating the same canvas across three stages, explicitly offset coordinates or place each stage in its own column/section so text remains legible.
- **Keep cards scannable.** Put concise bullets on canvas cards instead of walls of prose; save deep code details for actual V1 implementation.
