---
title: "Remember this: Agent state and memory with ADK"
source: "https://cloud.google.com/blog/topics/developers-practitioners/remember-this-agent-state-and-memory-with-adk/"
author:
  - "[[Megan O'Keefe]]"
  - "[[Amit Maraj]]"
published: 2025-08-01
created: 2026-06-10
description: "Discover how Agent Development Kit (ADK) enables AI agents to remember information within and across user sessions through short-term state and long-term memory, enhancing personalization and contextual awareness. Explore ADK's session and memory storage options, including SQL databases and Vertex AI Agent Engine."
tags:
  - "clippings"
---
Developers & Practitioners

##### Megan O'Keefe

Senior Staff Developer Advocate

##### Amit Maraj

AI Developer Relations Engineer

Imagine that you're a developer, and your friend is learning to code for the first time. They're struggling with some concepts, like Python [dictionaries](https://docs.python.org/3/tutorial/datastructures.html#dictionaries).

But you have an idea! What if you could design an AI agentthat could help your friend learn complex topics in a conversational way? What if that agent could even be personalizedto your friend’s learning style, remember your friend's past performance, and adjust the learning plan in real time? With agent state and memory,all of this is possible. In this post, we'll explore how, with [Agent Development Kit (ADK)](https://google.github.io/adk-docs/sessions/).

![https://storage.googleapis.com/gweb-cloudblog-publish/images/AgentBanner.max-900x900.png](https://storage.googleapis.com/gweb-cloudblog-publish/images/AgentBanner.max-900x900.png)

## The Python Tutor agent

We'll start by designing a simple, conversational agent with ADK. This agent uses [Gemini 2.5 Flash](https://cloud.google.com/vertex-ai/generative-ai/docs/models/gemini/2-5-flash) as its model, leveraging its reasoning capabilities. The agent also relies on a set of function toolsthat allow the agent to progress through a simple quiz on Python dictionaries.

For example, here's the `start_quiz` tool, which kicks off a new quiz workflow. (More on `state` in a minute!)