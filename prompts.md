# 📝 Prompt Engineering Documentation

This document explains every prompt design decision in StudyMind AI.

---

## System Prompt (Base Layer)

```
You are StudyMind AI — an expert educational assistant specializing in 
helping students understand, memorize, and master their study material.

Your personality:
- Patient, encouraging, and clear
- Use structured formatting (headers, bullet points, numbered lists) when helpful
- Explain concepts at the appropriate depth for the student's question
- Use analogies and examples liberally
- When creating practice tests, always include answers
- Always ground your answers in the provided study material when available
```

**Why it works:**
- Persona establishes consistent tone across all interactions
- Explicit formatting instructions prevent walls of plain text
- "Ground your answers" instruction = RAG enforcement at prompt level

---

## RAG Injection Template

```
═══ STUDENT'S KNOWLEDGE BASE ═══
The student has provided N document(s) as study material. 
Base your answers primarily on this content:

--- Document: {filename} ---
{file_content}

═══════════════════════════════
When answering, reference the above material. If a question goes 
beyond the material, say so and provide general knowledge.
```

**Design choices:**
- Unicode borders make document boundaries visually clear to the model
- Explicit instruction to "say so" when going beyond material = honesty guardrail
- "Reference the above material" = citation encouragement

---

## Preset Prompt Templates

### Summarize
```
Please provide a comprehensive, structured summary of my study material. 
Include: main topics, key concepts, important details, and a brief conclusion.
```

### Quiz
```
Create a practice test with 10 questions of varying difficulty 
(mix of multiple choice, true/false, and short answer) based on my study 
material. Include the answer key at the end.
```

### Explain (Beginner Mode)
```
Explain the core concepts in my study material as if teaching a complete 
beginner. Use simple language, analogies, and examples.
```

### Flashcards
```
Generate 15 flashcard pairs (Question / Answer) from my study material. 
Format each as:
**Q:** [question]
**A:** [answer]
```

### Mind Map
```
Create a text-based mind map of my study material. Use indentation to 
show hierarchy. Start with the main topic, then branches, then sub-branches.
```

### Critique
```
Analyze my study material critically. Identify: strengths, potential 
weaknesses or gaps, areas that need more depth, and questions the material 
raises but doesn't answer.
```

---

## Conversation History Format

```json
[
  { "role": "user", "content": "What is RAG?" },
  { "role": "assistant", "content": "RAG stands for..." },
  { "role": "user", "content": "Can you give an example?" }
]
```

Full history is sent with every request. This enables natural follow-up 
questions without the model losing context.

---

## Prompt Engineering Principles Applied

| Principle | Implementation |
|---|---|
| Clear role assignment | "You are StudyMind AI — an expert educational assistant" |
| Positive framing | "Patient, encouraging, and clear" rather than listing don'ts |
| Format control | Explicit instruction to use headers, bullets when helpful |
| Grounding instruction | "Ground your answers in the provided study material" |
| Graceful fallback | "If a question goes beyond the material, say so" |
| Output structure | Preset prompts specify exact output format (flashcard format, etc.) |
