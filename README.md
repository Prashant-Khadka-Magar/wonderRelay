# WonderRelay

**Create. Analyze. Evolve.**

An AI-assisted video creation, editing, and social media analytics platform designed to help creators produce short-form content, understand its performance, and improve their future content.

> **Project status:** Planning and MVP design. The features described below represent the intended product, not a claim of completed implementation.

## Overview

Content creators often use separate tools for scriptwriting, media generation, video editing, publishing preparation, and performance analysis. WonderRelay brings these workflows into a unified application while allowing creators to retain control over their content.

The platform consists of two independently usable, interconnected workspaces:

| Workspace | Purpose |
| --- | --- |
| **Studio** | Create, customize, edit, and export videos using AI-generated or user-provided assets. |
| **Analytics** | Connect social accounts, monitor published content, and discover actionable performance insights. |

A shared content intelligence layer connects production with performance analysis, helping creators make more informed decisions about future videos.

## Features

### Studio — Video Creation and Editing

- Generate or manually enter video ideas, titles, and scripts.
- Create scene-based storyboards from scripts.
- Generate images or upload existing images and video clips.
- Generate AI voice-overs or upload recorded narration.
- Add background music, sound effects, and synchronized subtitles.
- Automatically assemble scenes, visuals, narration, and audio.
- Preview videos, replace assets, reorder scenes, and adjust scene timing.
- Export short-form videos as MP4 files.
- Generate platform-specific titles, descriptions, and hashtags.

Studio is designed to support three creation modes:

| Mode | Description |
| --- | --- |
| Fully automated | Start with an idea and allow AI to generate and assemble the video. |
| AI-assisted | Provide selected assets and let AI generate the remaining components. |
| Manual assembly | Provide your own content and use the platform to assemble and render it. |

Users can review and replace generated assets before exporting. Publishing remains manual.

### Analytics — Social Media Performance

- Connect eligible social accounts through official OAuth authorization flows.
- Import published videos and retrieve authorized performance statistics.
- View platform-specific metrics such as views, likes, comments, shares, and audience growth where available.
- Track historical performance and compare individual videos using permitted metrics.
- Associate published videos with their original Studio projects by selecting an imported video or providing its URL.
- Use Analytics independently for content created outside WonderRelay.

Target platforms are YouTube Shorts, Instagram Reels, Facebook Reels, and TikTok. The MVP prioritizes YouTube; other integrations are planned for later releases.

### Content Intelligence

The planned intelligence layer will combine permitted performance data with available content characteristics, such as topics, script structure, hooks, video length, and scene timing.

It will help creators identify successful content patterns, investigate possible reasons for underperformance, and generate evidence-based suggestions for future videos. Recommendations can be used to start a new project in Studio.

Advanced analysis is subject to sufficient data, platform capabilities, and applicable API policies. Recommendations describe potential improvements, not guaranteed outcomes or proven causal relationships.

## How It Works

```mermaid
flowchart TD
    A[Content idea or existing assets] --> B[Studio: script and storyboard]
    B --> C[Generate or upload media]
    C --> D[Assemble, preview and edit]
    D --> E[Export video and metadata]
    E --> F[Creator publishes manually]
    F --> G[Link or import published video]
    H[Connected social accounts] --> G
    G --> I[Analytics dashboard]
    I --> J[Content intelligence and recommendations]
    J --> B
```

A Studio project can be associated with multiple published videos across different platforms. Published videos do not require a Studio project, enabling analytics-only usage.

## Proposed System Architecture

```mermaid
flowchart TD
    U[Web application] --> API[Modular backend API]
    API --> S[Studio module]
    API --> A[Analytics module]
    API --> I[Content intelligence module]
    API --> DB[(Relational database)]
    S --> Q[Background job queue]
    A --> Q
    Q --> W[Background workers]
    W --> AI[AI service providers]
    W --> R[Video rendering engine]
    W --> P[Official social media APIs]
    W --> M[(Media storage)]
    W --> DB
    I --> DB
```

The proposed architecture uses a modular monolith with background workers for long-running tasks, including media generation, rendering, and analytics synchronization. This keeps the initial deployment manageable while maintaining clear boundaries between features.

### Proposed Technology Stack

| Layer | Candidate technology |
| --- | --- |
| Frontend | React, TypeScript |
| Backend | Node.js, TypeScript |
| Database | PostgreSQL |
| Background processing | Redis and BullMQ |
| Video rendering | FFmpeg |
| Media storage | S3-compatible object storage |
| AI generation | Provider-agnostic LLM, image, and text-to-speech integrations |
| Social integrations | OAuth 2.0 and official platform APIs |
| Testing and deployment | Automated tests, Docker, GitHub Actions |

These are candidate technologies, not finalized implementation decisions.

## MVP Roadmap

The initial target is an eight-week functional MVP focused on short-form, vertical videos.

| Phase | Planned deliverables |
| --- | --- |
| Weeks 1–2 | Project foundation, authentication, project management, script and storyboard workflows |
| Weeks 3–4 | Image uploads and generation, narration, media storage, subtitles |
| Weeks 5–6 | Automatic assembly, basic scene editor, background music, MP4 export, publishing metadata |
| Weeks 7–8 | YouTube authorization, video import and linking, basic analytics dashboard, integration testing and deployment |

Future releases may introduce additional social integrations, advanced timeline editing, AI-generated video clips, scene-level retention analysis where permitted, and more sophisticated content recommendations.

## Security and Platform Compliance

- Request only the permissions needed for each social integration.
- Keep social account credentials and AI provider secrets on the server; never request users' social media passwords.
- Encrypt stored authorization tokens and isolate each user's projects, media, and analytics.
- Handle expired tokens, API rate limits, synchronization failures, and unavailable metrics.
- Respect platform-specific data retention, deletion, display, and derived-metric policies. Do not assume metrics from different platforms are directly comparable.
- Use appropriately licensed media and provide controls for account disconnection and data deletion.

API access, application review, media generation costs, and rendering performance are key dependencies that may affect MVP delivery.

## Getting Started

The project is currently in the planning stage. Repository setup, environment variables, installation commands, and development instructions will be documented once the implementation and technology stack are established.

## Project Goals

WonderRelay is being developed as a professional software engineering portfolio project with potential for future commercialization. It aims to demonstrate practical full-stack development, AI integration, asynchronous job processing, multimedia rendering, secure third-party API integration, and data-driven product design.

EverWondered, a curiosity-driven educational media brand, is the intended initial real-world use case for validating the platform's production and analytics workflows.

---

**WonderRelay — From an idea to a video, from performance to the next idea.**