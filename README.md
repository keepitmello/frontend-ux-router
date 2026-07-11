# frontend-ux-router

An agent skill for coding agents (Codex, Claude Code, and similar) that routes frontend UI/UX work — creation, redesign, implementation, audits — through a user-path-first workflow instead of a data-model-first one.

## 빠른 소개

이 스킬은 코딩 에이전트가 프론트엔드 화면을 만들 때 "어떤 데이터가 있는가"가 아니라 "사용자가 무엇을 하려고 하는가"에서 출발하게 만드는 라우터입니다. 데이터부터 나열하는 화면, 코드 주석 같은 문구, 설명 없이 이해 불가능한 인터페이스를 막기 위해 경로 카드 작성, 엄격한 예산(주요 액션 1개, 인터랙션 요소 수 제한, 임의 인코딩 금지), 구현 후 삭제 패스, 렌더링된 경로 실사용 확인, 그리고 구현자가 아닌 제3자가 검증하는 "프레시 아이즈" 게이트를 강제합니다. SKILL.md가 규칙을 라우팅하고, references/ 아래 세부 워크플로우와 사례 문서가 실제 판단 기준을 제공합니다.

## What it fixes

Agents building frontends left unattended tend to reproduce the same failure mode: start from the fields the backend exposes, lay them out in a table or panel, label everything with its schema name, and call it done. The result is technically functional and practically unusable — the user cannot tell what to look at, what to click, or what happens next. This skill exists to interrupt that pattern before implementation, not to polish it afterward.

## Key mechanisms

- **Path card before components.** Actor, goal in the actor's own words, primary action, and success signal are written down first. If any of these needs internal terminology to express, the task isn't framed yet.
- **Hard budgets, checked mechanically, not judged.** One visually dominant primary action per view; a 5-element interactive cap on the initial view; zero invented color/icon/tone encodings that need a legend; a copy ban list against snake_case, raw enums, ids, timestamps, and schema nouns in visible text.
- **Mandatory deletion pass.** Every visible element must map to a purpose after implementation; anything that doesn't gets deleted or demoted, and the deleted list is part of the completion report.
- **Rendered-path walkthrough.** Entry, primary action, feedback, recovery, and resume are walked in the actual running interface at target and narrow viewports — a static screenshot or a successful build is not proof.
- **Fresh-eyes gate.** Comprehension is certified by a reviewer with zero implementation context, never by the person who built the screen. The reviewer gets only a persona line and screenshots (or a live route), answers a fixed set of comprehension questions, and returns PASS/FAIL. `VERIFIED` status requires a recorded PASS.
- **Stop-and-redesign triggers.** When a user or reviewer can't tell what to do, the response is to return to the path card, not to bolt on a tooltip, legend, or explanatory paragraph.

## Structure

- `SKILL.md` — the router. Non-negotiables that hold even if no reference file is loaded, plus a routing table to the specialist references below.
- `references/frontend-creation.md` — the main workflow: framing the path, hard budgets, content and copy rules, visual concept, implementation, deletion pass, rendered walkthrough, and the fresh-eyes gate.
- `references/fresh-eyes-review.md` — the independent reviewer protocol: contamination rules, the exact reviewer prompt, and grading.
- `references/task-design-failure-case-study.md` — a recorded real-world failure (a review/labeling screen that shipped technically working but incomprehensible) that motivated this skill, with root-cause analysis and the prevention playbook derived from it.
- Other `references/` subdirectories (`task-evidence-design.md`, `information-architecture/`, `performance-states-patterns/`, `nng-ux-heuristics/`, `visual-product-ui.md`, `creative-frontend-design.md`, `web-interface-guidelines.md`, `software-ux-research/`) are routed specialist guides — loaded only when the routing table in `SKILL.md` matches the task at hand.
- `agents/openai.yaml` — agent-specific routing metadata for the Codex/OpenAI harness.

## Install

Copy the whole directory into your agent's skills folder:

```bash
# Codex CLI
cp -R frontend-ux-router ~/.codex/skills/frontend-ux-router

# Claude Code
cp -R frontend-ux-router ~/.claude/skills/frontend-ux-router
```

No build step, no dependencies. The agent picks the skill up automatically through its `description` field in `SKILL.md` when a task matches (frontend pages/flows/dashboards, redesigns, UX audits, review/labeling surfaces, and similar).

## Status ladder

Completion is reported against a three-step ladder, not a binary done/not-done:

1. `IMPLEMENTED, RENDER VERIFICATION PENDING` — code exists but the rendered path hasn't been walked yet.
2. `IMPLEMENTED, FRESH-EYES PENDING` — the rendered walkthrough is done and a review packet is ready, but no independent reviewer has certified it.
3. `VERIFIED` — both the walkthrough and a fresh-eyes PASS are on record.

## Notes

This is used and updated frequently; expect the reference files to evolve as new failure patterns get folded in. No fabricated metrics or benchmark claims are attached to this skill — the case study is a real recorded incident, not a synthetic example.

Maintainers: see MAINTENANCE.md for the failure→case-study→rule improvement loop and sync workflow.
