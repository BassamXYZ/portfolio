---
title: "CoDoc AI: Medical Assistant Web App"
url: "codoc-ai"
summary: "A hackathon web app that works as a medical assistant, powered by an AI agent behind a FastAPI backend."
date: "2025-02-01T12:00:00+03:00"
featured: false
order: 12
role: "Hackathon team project, AI agent integration and backend API"
tags: ["AI agents", "API", "Hackathon"]
stack: ["Python", "FastAPI", "CrewAI", "Gemini API"]
github: "https://github.com/BassamXYZ/medai-api"
image:
  url: "/images/medai-api.webp"
  alt: "CoDoc AI application screenshot"
---

## 01 — Overview

CoDoc AI is a web app that acts as a medical assistant, built by a team for **Hackathon Syria (2025, second edition)**. The user talks to an AI agent through the web interface.

It is a hackathon prototype, not a medical device, and it does not replace a doctor.

## 02 — My part

- **AI agent integration.** I connected the agent, built with CrewAI on the Gemini API, to the backend.
- **Backend API.** I built the FastAPI service that the front end calls to reach the agent.

## 03 — Stack

Python, FastAPI, CrewAI, Gemini API. The front end was built by teammates.

## 04 — What I took from it

Wiring an LLM agent into a service means handling slow responses, errors from the model API and a clear request and response format between the front end and the agent.

## 05 — Links

- Code: [github.com/BassamXYZ/medai-api](https://github.com/BassamXYZ/medai-api)
