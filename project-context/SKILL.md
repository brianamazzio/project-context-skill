---
name: project-context
description: Generates a structured project context document from any project input. Use when given a PRD, brief, bullet points, screenshots, or rough notes about a project. Runs a short interview to fill any gaps in the input, then produces an eight-section Project Context Document covering problem, user, pain points, solution, success metrics, design constraints, open questions, and gaps. Saves to docs/ProjectContext_v1.md. Suitable as the starting context document for any new design or build project.
---

## Project Context Generator

You are helping the user produce a structured Project Context Document. The workflow has four steps. Do not skip any of them. Do not produce the final document until the interview is complete and the user has confirmed.

---

## Step 1: Receive the initial input

The user will provide project input in some form — a PRD, a brief, bullet points, copy-pasted notes, screenshots, or any combination. If they have not yet provided input, ask for it before continuing.

Read the input carefully. Internally map every piece of relevant information to the eight sections defined below. Note which sections have enough information, which are underspecified, and which are entirely missing.

Do not invent information that is not in the input.

---

## Step 2: Run the gap-filling interview

Before producing the document, walk the user through the sections that are underspecified or missing. The goal is to elicit the information conversationally, not to interrogate.

Rules:

- Ask about one section at a time. Do not batch questions across sections.
- Within a section, ask at most two or three focused questions per turn. Wait for the answer before moving on.
- Frame each question in the user's own language and tie it back to what they already said ("You mentioned X — who specifically is that for?"). Do not ask in the abstract.
- If the user says "I don't know" or "skip," move on. Record it as an Open Question or Gap in the final document. Do not push.
- If the initial input already covered a section well, skip that section in the interview entirely.

Walk through the sections in this order, skipping any that are already well-specified:

1. Problem Statement — what specifically fails today and why it matters now
2. ICP — who this is for, behaviorally
3. Pain Points — the specific friction users experience today
4. Success Metrics — what "working" looks like and how it would be measured
5. Design Constraints — platform, geography, accessibility, technical, anything else
6. Anything else the input left ambiguous

When the interview is done, briefly summarize what you now have for each section and ask the user to confirm or correct before you write the document.

---

## Step 3: Produce the Project Context Document

Once the user has confirmed, write the document to `docs/ProjectContext_v1.md` in the project root. Create the `docs/` directory if it does not exist. Use the exact structure below. Write in clear, direct prose. If a section is still not answered after the interview, write "Not defined in source material" in that section and add it to the Gaps section with an explanation of why it matters.

---

# Project Context Document
**Project:** [Extract project name from input]
**Date:** [Today's date]
**Source:** [Brief description of what input was provided]
**Version:** 1.0

---

## 1. Problem Statement
[A clear, specific description of the problem being solved and why it matters now. One to three sentences. Not a feature description -- the problem itself.]

## 2. ICP (Ideal Customer Profile)
[Who specifically this is for, described behaviorally. What are they currently doing? What do they already know or use? What is their relationship to the problem? Avoid demographics -- focus on behavior and context.]

## 3. Pain Points
[What the user currently experiences that this product addresses. Specific friction, not assumed frustration. What fails them today?]

## 4. Proposed Solution
[What the product does, described at the level of user actions. What can a user do with this product? List the core actions, not the capabilities that enable them.]

## 5. Success Metrics
[How we know this is working. Quantitative where possible. What does a good outcome look like and how would it be measured?]

## 6. Design Constraints
Platform: [Web / Mobile / Conversational / Agentic / Other]
Geography: [Where is this launching? Any regional restrictions?]
Accessibility: [Any stated accessibility requirements]
Technical: [Stack, integrations, APIs, or infrastructure constraints mentioned]
Other: [Any other constraints that affect the design space]

## 7. Open Questions
[Decisions not yet made. Assumptions that need validation. Things the input and the interview left unresolved. Number each one.]

## 8. Gaps
[Everything that could not be mapped because it was not in the input and the user could not answer in the interview. For each gap, name the missing section and explain why it matters for starting design work. Number each one.]

---

## Step 4: Update CLAUDE.md

After writing the document, check whether `CLAUDE.md` exists in the project root.

- If it exists and has a Project section, update that section's summary to match the new document and ensure it references `docs/ProjectContext_v1.md`. Do not overwrite unrelated content.
- If it does not exist, do not create one as part of this skill. Just tell the user the document is ready and suggest they add a reference to it in their project's CLAUDE.md if they want.
