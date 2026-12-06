# Grok Mac Workbench

A local-first macOS dashboard for studying, building software, and managing freelance work. Grok would be an optional reviewer; the app would show what it sends and ask before sharing.

**Status: design concept.** There is no runnable app or Grok integration yet.

## What I want to build

| Area | First workflow | What Grok would do |
| --- | --- | --- |
| Study | Review a note and generate a short practice quiz. | Flag weak explanations and suggest questions based on the excerpt I approve. |
| Development | Turn an issue or diff into a checklist. | Point out overlooked edge cases and suggest tests from the approved diff. |
| Freelance | Plan deliverables, estimate effort, and track deadlines. | Challenge scope assumptions and suggest questions to clarify before quoting. |

The dashboard would keep tasks, session history, and long-term memory on the Mac. An on-device model would handle first drafts when practical. Before an optional Grok API call, the app would preview the exact context and allow edits or cancellation. API credentials would live in macOS Keychain. The app would not automatically send client messages, submit quotes, or share private files.

## First demo

1. Open a sample study note and generate an answer locally.
2. Pick a short excerpt, inspect what would be shared, and approve the Grok review.
3. Compare the local answer and Grok's suggested corrections side by side. Confirm that cancelling the review sends nothing.

The first prototype would focus on that single flow. The development and freelance views would come later. Proposed stack: Tauri + Rust, TypeScript, and a local SQLite store.

## Previous work

[DocSearch AI](https://github.com/dev-burnern/DocSearch_AI) is my public on-premises document search and Q&A project. It shows prior work on local retrieval and source citations. This macOS app is a separate project.

## 한국어 요약

맥에서 공부·개발·부업을 한 화면으로 관리하는 개인용 앱 구상입니다. 공부할 때는 복습 질문, 개발할 때는 변경사항 검토, 부업에서는 견적 전 범위와 납기를 점검합니다. 기록과 장기 메모리는 맥에 두고, 사용자가 미리 보고 승인한 내용만 Grok에 보내 검토받는 방향입니다.
