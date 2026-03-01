# Instructor Guide: Introduction to AI-Powered Web Applications

## Module Overview

In this module, learners explore what makes a web application “AI-powered,” reviewing architectures, APIs, and real-world use cases that enhance interactivity and intelligence. The session transitions students from thinking about deterministic web apps (Input A = Output B) to probabilistic AI apps (Input A = Generated Output B).

## Learning Objectives

By the end of this session, students will be able to:

* Explain the core components and workflows that enable AI integration within web applications.


* Differentiate between standard deterministic web logic and probabilistic AI-driven logic.
* Analyze the architecture of an AI application, specifically identifying how data flows between the Client, Server, and AI API.
* Identify the tools required for an AI-enabled development environment (Node.js, React, OpenAI API).



## Session Pacing Guide (120 Minutes total)

| Duration | Segment | Instructor Action |
| --- | --- | --- |
| **20 min** | **Intro: Deterministic vs. Probabilistic** | Define "AI-Powered." Contrast a standard keyword search vs. semantic search. Discuss the shift from "retrieving data" to "generating data." |
| **30 min** | **Core Architecture (The Stack)** | Whiteboard the Client (React) -> Server (Node.js) -> AI Provider (OpenAI) flow. Emphasize why the Node.js layer is mandatory (Security). |
| **25 min** | **The Request/Response Workflow** | Walk through the lifecycle of a request. Discuss "Latency" and "Asynchronous" handling (loading states). |
| **15 min** | **Real-World Use Cases** | Brainstorming session. Move beyond "Chatbots" to discuss summarization, data extraction, and personalization. |
| **30 min** | **Case study: Analyzing AI App Architecture** | Facilitate the "Reverse Engineering" Case study. Help students use DevTools to find the API payload in a live AI app. |

---

## Delivery Notes & Teaching Tips

### 1. Introduction: The "Creative Chef" Analogy

* **Context:** If you used the "Restaurant" analogy in previous web fundamentals courses, upgrade it here.
* *Standard Web App:* The Chef follows a strict recipe. If you order a burger, you get the exact burger defined in the menu (Database).
* *AI Web App:* The Chef is creative. You say, "Make me something that tastes like a rainy day in Paris," and the Chef (AI Model) *invents* a dish on the fly. It might be slightly different every time (Probabilistic).



### 2. Core Architecture: The "Middleman" is Key

* **Safety First:** Beginners often try to call OpenAI directly from React.
* **Teaching Prop:** Hold up a house key. Ask, "Would you tape this to your front door?" Explain that putting an API Key in frontend code is exactly that.
* **Diagram:** Draw a brick wall between the Client and the AI. The Node.js server is the only door through that wall.



### 3. The Workflow: Handling "Thinking Time"

* **User Experience (UX):** AI is slower than a database query.
* **Demo:** Show a live AI app. Point out the "Typing..." animation. Ask students what would happen if that animation wasn't there (Users would think the app froze).
* **Technical Term:** Reinforce **Asynchronous** behavior. The browser sends the request and *waits*.



### 4. Real-World Examples

* **Prompt:** Ask students, "What is the most boring part of filling out forms?"
* **Application:** Discuss how AI can take a photo of a receipt and autofill the form (Data Extraction). This helps them see AI as a utility, not just a chatbot.

---

## Case study Guide: Analyzing AI App Architecture

**Case study Objective:** Analyze an existing AI web app and diagram its data flow and API dependencies.

### Setup

* **Target Site:** Use the OpenAI Playground or a provided sample AI-enabled React app.
* **Tools:** Chrome/Firefox Developer Tools (Network Tab).

### Common Student Issues & Solutions

* **Issue:** "I don't see any request in the Network tab."
* *Solution:* They likely opened the tab *after* the page loaded. Have them clear the Network log, keep it open, and *then* hit the "Submit/Send" button in the chat interface.


* **Issue:** "I can't find the text I sent."
* *Solution:* Guide them to the **Payload** (or Request Body) tab within the specific network request. Show them the JSON structure (`messages: [{role: "user", content: "..."}]`).


* **Issue:** "Why is the response split into pieces?"
* *Solution:* They might be seeing a **Streamed** response. If so, this is a great teaching moment about "Streaming" vs. "One-time" responses. If it's too confusing, stick to a non-streaming example for now.



### Debrief Questions

At the end of the Case study, ask:

1. "Did you see the API Key in the browser's Network tab?" (Hopefully NO. If they did, discussing *why* that's bad—or if it was a client-side only demo, why that's insecure—is valuable).
2. "What was the `model` name listed in the payload?" (e.g., `gpt-3.5-turbo` or `gpt-4`).

---

## Resources for the Instructor

* **Reference:** [OpenAI API Reference](https://platform.openai.com/docs/api-reference) - Keep this open to verify parameter names if students ask (e.g., `temperature`, `max_tokens`).
* **Concept Ref:** [MDN Asynchronous JavaScript](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Asynchronous) - Useful if students struggle with the concept of "waiting" for the AI.
* **Whiteboard Prompt:** Draw the flow: `User -> React -> Node (Add Key) -> OpenAI -> Node -> React -> User`. Keep this visible throughout the class.