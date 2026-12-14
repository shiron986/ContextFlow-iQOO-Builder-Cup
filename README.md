# ContextFlow
### Resume your work, not your search for where you left off.

**iQOO Builder Cup 2026 | Productivity Track | Round 1 — Idea Proposal**

## Executive summary
ContextFlow is a mobile-first AI assistant that preserves the working context of unfinished tasks and reconstructs it after interruptions. It turns user-shared screenshots, camera scans and voice notes into structured checkpoints, retrieves relevant past context and recommends the next actionable step. The goal is to reduce the time and mental effort required to resume work.

## Problem statement
Students, developers and knowledge workers frequently switch between assignments, conversations and meetings. Conventional task lists record what must be done, but often omit why a task matters, what has already been attempted and where to resume. Reconstructing these details creates avoidable overhead.

## Proposed solution
A user starts a work session, shares relevant screenshots or records a short voice checkpoint before switching tasks. ContextFlow extracts the task objective, completed steps, unresolved issues and supporting evidence. On return, it retrieves the checkpoint and generates a concise recovery card with a suggested next step. The user can correct the card and mark progress.

## Example scenario
A student is implementing array rotation in Java when a meeting interrupts their work. They share a screenshot and say, “Brute force is complete; need to implement the reversal approach.” Later, ContextFlow displays the objective, last completed step, unresolved work and original screenshot reference. The student resumes without reconstructing the entire session.

## Innovation and differentiation
- **Context recovery rather than task scheduling:** preserve the state of work, not just a deadline.
- **Multimodal checkpoints:** combine screenshots, camera scans and voice notes into one structured session.
- **Evidence-grounded recovery:** link recommendations to the original checkpoint and distinguish facts from AI suggestions.
- **Adaptive recovery:** user corrections update session memory and improve future retrieval.
- **Privacy-first mobile design:** explicit capture, local storage and on-device extraction where practical.

These are proposed differentiators, not claims of worldwide market uniqueness.

## Mobile relevance
| Phone capability | Purpose |
|---|---|
| Android share sheet | Receive user-selected screenshots and text |
| Camera | Capture handwritten notes or whiteboards |
| Microphone | Record short, intentional voice checkpoints |
| On-device OCR | Extract text using ML Kit |
| Local storage | Keep checkpoints available offline |
| Notifications | Offer user-configured resume reminders |

The MVP does not continuously record screens, read private messages or require unrestricted cross-app access. Optional activity signals are future work subject to Android permissions and platform rules.


## Agentic AI workflow
1. **Capture:** accept explicit user input and associate it with a work session.
2. **Understand:** extract goals, progress, blockers and evidence into a validated schema.
3. **Retrieve:** search the current session and relevant historical checkpoints.
4. **Plan:** propose the next step, flag missing context and avoid inventing completed actions.
5. **Verify:** validate output structure and evidence references; request clarification when needed.
6. **Adapt:** store user-approved corrections and updated progress.

The agent selects retrieval or clarification based on available evidence. It does not autonomously execute external tasks in the MVP.

## Technology stack
| Layer | Proposed technology |
|---|---|
| Android UI | Kotlin, Jetpack Compose |
| OCR | Google ML Kit |
| Voice | Android SpeechRecognizer (offline availability varies) |
| Local database | Room / SQLite |
| AI reasoning | FastAPI with Gemini API, subject to access |
| Retrieval | Session filtering and semantic embeddings; FAISS if needed |
| Orchestration | Lightweight state machine; LangGraph optional |
| Reminders | WorkManager for deferrable work |
| Backend deployment | Docker |

## Prototype scope and roadmap
| Date | Deliverable |
|---|---|
| Dec 16 | Session creation, UI and local storage |
| Dec 17 | Screenshot sharing, OCR and voice input |
| Dec 18 | Structured extraction, retrieval and recovery cards |
| Dec 19 | Integration, privacy controls and scenario testing |
| Dec 20 | Polish, demo video and prototype documentation |

**MVP acceptance criteria:** create a session, capture a screenshot or voice note, save a checkpoint, reopen the session, generate a grounded recovery card and correct or delete it.

## Privacy and security
Capture is opt-in. Users preview data before sending it to a cloud model. Local data is protected using Android app-private storage; encryption and secure key management are planned. Avoid storing secrets and sensitive screenshots. Provide deletion controls and disclose cloud processing. No background microphone recording or automatic external actions.

## Real-world impact and evaluation
Target users include students, developers, professionals and people managing multiple responsibilities. We propose a small consent-based usability study comparing task resumption with and without ContextFlow. Measure median time to resume, accuracy of recovered context, next-step usefulness, correction rate and user satisfaction. Report observed results rather than claiming untested time savings.

## Alignment with judging criteria
| Criterion | Proposed evidence |
| Innovation (25) | Multimodal, evidence-linked context recovery |
| Mobile relevance (25) | Camera, share sheet, voice and local OCR |
| Feasibility (25) | Narrow Android MVP and five-day plan |
| Real-world impact (25) | Measurable reduction in task-resumption overhead |

## Project status
*Idea proposal only.** No working prototype, benchmark results or completed integrations are claimed. The architecture and stack are proposed and may change after testing. The team should review and personalize this proposal before submission.
