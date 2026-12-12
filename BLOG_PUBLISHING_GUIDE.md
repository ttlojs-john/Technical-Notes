# 🤖 Technical-Notes 블로그 자동 게시 참조 가이드 (AI Bot Publishing Guide)

> **목적**: AI 봇(Hermes, OpenClaw 등)이 `Technical-Notes` Quartz 블로그에 새 기술 문서를 작성·커밋·배포하기 전에 반드시 참조해야 하는 **폴더 분류, 파일명/문서 번호 규칙, 마크다운 양식, Quartz 설정 및 배포 체크리스트**입니다.

---

## 1. 저장소 및 폴더 구조 (Repository & Folder Structure)

Quartz 빌드 대상 콘텐츠는 모두 `content/` 디렉터리 하위에 위치합니다.  
**새 글을 작성할 때는 반드시 주제에 맞는 기존 폴더를 선택하거나, 기존 시리즈와 무관한 주제라면 적절한 폴더를 사용하세요.**

| 폴더 경로 (`content/...`) | 주제 및 포함 범위 | 현재 마지막 번호 | 비고 |
| :--- | :--- | :--- | :--- |
| `AI_Security_&_MLOps/` | OS/컨테이너 보안, 텔레그램 실시간 관제, Shirudo 자율 방어, Zero-Trust 네트워크, LLM 파인튜닝(QLoRA) 등 | `05` | 보안·MLOps·LLM 실전 글 기본 대상 |
| `Edge_AI/` | **K3s 클러스터 기반 Edge AI 멀티모달 번역 & eBPF Cilium SOC** 단일 프로젝트 전용 | `16` (고정) | ⚠️ **관련 없는 신규 주제를 넣지 말 것** |
| `openclaw/` | OpenClaw, Hermes 멀티 에이전트, Quartz 자동 배포 파이프라인, 에이전트 테스트 | 날짜/슬러그형 | 에이전트/자동화 아키텍처 글 |
| `LangChain/` | LangChain, FastAPI + Next.js LLM 오케스트레이션 | - | `LangCain/`은 레거시 폴더이므로 신규 글은 `LangChain/` 사용 |
| `AI-Governance/` | AI 거버넌스, 가드레일, 샌드박스 운영 노트 | - | 정책/거버넌스 관련 |
| `Personal Website/` | `chaeyul.uk` 인프라, Quartz 블로그, Grafana/Prometheus 모니터링 | `07` | 블로그/모니터링 인프라 변경 시 |
| `Account Management/` | AD 외부 계정 관리 도구 | - | - |
| `Excel_Analyzer/` | ITSM 엑셀 티켓 분석기 | - | - |
| `PDF_APPS/` | PDF 프로 보안 편집기 | - | - |
| `Self-study German/` | 독일어 학습 웹앱 | - | - |
| `images/` | 공용 이미지 저장소 (`/images/...` 경로 참조) | - | 문서 전용 이미지는 해당 문서 폴더에 `NN_...`로 저장 가능 |

---

## 2. 파일명 및 문서 번호 규칙 (Naming & Numbering Convention)

1. **파일명 형식**: 반드시 **영문 `snake_case` + 2자리 순번 접두사**를 사용합니다. (파일명에 한글·공백·특수문자 사용 금지)
   - 한국어 문서: `NN_english_descriptive_slug.md` (예: `06_ebpf_tetragon_runtime_policy.md`)
   - 영문 번역본이 있는 경우: `NN_english_descriptive_slug_EN.md`
2. **문서 번호 (`NN`) 확인 절차**:
   - 대상 폴더(`content/<Folder>/`)의 기존 파일 목록을 먼저 조회하고, 가장 큰 번호 `max(NN)` 다음 번호(`NN + 1`, 2자리 0-패딩: `01`, `02`, ..., `09`, `10`)를 부여합니다.
3. **이미지/다이어그램 파일명**:
   - 해당 문서와 같은 번호 접두사를 사용합니다: `NN_diagram_name.png` 또는 `NN_diagram_name.svg`
   - 마크다운 본문에서는 상대 경로(`./NN_diagram_name.png`) 또는 `/images/...`로 참조합니다.

---

## 3. 표준 문서 양식 (Document Template)

모든 신규 문서는 **Quartz 메타데이터(YAML Frontmatter)** 와 **기존 기술 블로그 시각 양식(이모지 H1, 요약 인용문, 언어 선택 배너, 문서 이동 목차)** 을 함께 갖춰야 합니다.

```markdown
---
title: "06. 문서 제목 (영문 부제)"
date: YYYY-MM-DD
tags:
  - Tag1
  - Tag2
  - Tag3
description: "한 줄로 요약한 문서 설명 (update_index.py 및 Quartz 메타 설명에 사용됨)"
---

# 🛡️ 06. 문서 제목 (English Subtitle)
> **핵심 아키텍처 및 기술 요약 한 줄 (굵게 강조)**

> [!TIP]
> 🌐 **Language / 언어 선택**: **🇰🇷 한국어 전용 문서 (Korean)**
<!-- 영문 버전이 함께 있는 경우 아래 형식 사용:
> 🌐 **Language / 언어 선택**: **[🇰🇷 한국어 (현재 문서)](./06_file_name.md)** | **[🇺🇸 Switch to English (영문 버전으로 전환)](./06_file_name_EN.md)**
-->

---

## 🔗 문서 이동 (Navigation)
- [01. 이전 문서 제목](./01_prev_doc.md)
- **[06. 현재 문서 제목](./06_current_doc.md)**

---

## 1. 개요 및 도입 배경 (Overview & Background)

(본문 작성 — Mermaid 다이어그램, 코드 블록, 표, 스크린샷 등을 명확하게 구성)
```

### 작성 시 주의사항
- **Frontmatter 필수**: `date: YYYY-MM-DD`가 있어야 Quartz `RecentNotes`와 `update_index.py`의 최신 게시물 표에 정확한 날짜가 표시됩니다.
- **제목 번호 일치**: Frontmatter `title`의 번호(`06.`), H1 제목의 번호(`06.`), 파일명 접두사(`06_`)가 반드시 일치해야 합니다.
- **기존 문서 Navigation 동기화**: 시리즈 폴더에 새 문서를 추가할 때는 해당 폴더 내 직전 문서(또는 전체 문서)의 `## 🔗 문서 이동 (Navigation)` 목록에도 새 문서를 추가하거나, 최소한 새 문서의 Navigation이 현재 폴더의 모든 문서를 가리키도록 유지합니다.
- **내부 링크 검증**: 다른 폴더의 문서를 링크할 때는 `./` 대신 Quartz 위키링크(`[[Folder/file_stem|표시 제목]]`) 또는 정확한 상대 경로(`../Folder/file.md`)를 사용합니다.

---

## 4. Quartz 설정 및 블로그 구성 (`quartz.config.ts`, `quartz.layout.ts`, `custom.scss`)

봇이 Quartz 설정을 변경하거나 트러블슈팅할 때 참고하는 핵심 구성입니다.

- **기본 설정 (`quartz.config.ts`)**:
  - `pageTitle`: `"Technical-Notes"`
  - `baseUrl`: `"doc.chaeyul.uk"`
  - `defaultDateType`: `"modified"` (`CreatedModifiedDate` 우선순위: `frontmatter` → `git` → `filesystem`)
  - `ignorePatterns`: `["private", "templates", ".obsidian"]` (공개 제외 폴더)
  - `GitHubFlavoredMarkdown`, `ObsidianFlavoredMarkdown`, `TableOfContents`, `CrawlLinks(shortest)`, `Latex(katex)` 활성화
- **레이아웃 (`quartz.layout.ts`)**:
  - 좌측 사이드바: `PageTitle`, `Search`, `Darkmode`, `Explorer` (`"📂 폴더 및 문서 탐색"`, 기본 접힘 `collapsed`), `RecentNotes` (`"🆕 최신 게시물 (Recent Updates)"`, `limit: 7`, `showTags: true`)
  - 우측 사이드바: `Graph`, `TableOfContents`, `Backlinks`
- **한글 폰트 및 스타일 (`quartz/styles/custom.scss`)**:
  - `Pretendard` 웹폰트(`v1.3.9` CDN) 적용 (`--bodyFont`, `--headerFont`)
  - 본문 `line-height: 1.72`, `word-break: keep-all`, 이미지 둥근 모서리/테두리/그림자 및 표 스타일 적용

---

## 5. 인덱스 자동화 및 배포 파이프라인 (`update_index.py` & GitHub Actions)

1. **`update_index.py` (루트 및 `content/update_index.py` 동기화)**:
   - `content/` 폴더를 스캔하여 `index.md`(한국어)와 `index_EN.md`(영문)를 자동 생성합니다.
   - 상단에 **`🆕 최신 게시물 (Recent Updates)`** 표(게시일 · 폴더 · 문서 제목 · 파일명 · 요약)를 자동으로 구성합니다.
   - YAML Frontmatter(`title`, `date`, `description`)와 본문 H1/요약을 파싱하므로, Frontmatter만 올바르게 작성하면 인덱스가 깨지지 않습니다.
   - 새 폴더를 생성한 경우 `update_index.py`의 `CATEGORY_META_KR` 및 `CATEGORY_META_EN`에 폴더 설명을 추가하세요.
2. **GitHub Actions**:
   - `.github/workflows/auto_index.yml`: `main` 브랜치에 `.md` 파일이 푸시되면 `python update_index.py`를 실행해 `index.md`, `index_EN.md`, `content/index.md`, `content/index_EN.md`를 자동 갱신·커밋합니다.
   - `.github/workflows/deploy.yml`: `npx quartz build` 실행 후 `public/` 아티팩트를 GitHub Pages(`doc.chaeyul.uk`)로 배포합니다.

---

## 6. 게시 전 최종 체크리스트 (Pre-Publish Checklist)

커밋 및 푸시 전 AI 봇은 아래 항목을 순서대로 확인해야 합니다.

- [ ] **폴더 적합성**: 글의 주제가 선택한 폴더(`AI_Security_&_MLOps`, `openclaw`, `Edge_AI` 등)와 일치하는가?
- [ ] **파일명 & 순번**: 영문 `snake_case`이며, 해당 폴더의 기존 최대 번호 + 1(`NN_...`)을 사용했는가?
- [ ] **Frontmatter**: `title`, `date` (`YYYY-MM-DD`), `tags`, `description`이 모두 작성되었는가?
- [ ] **제목 및 양식**: `# <이모지> NN. 제목`, `> **한 줄 요약**`, `> [!TIP]` 언어 배너, `## 🔗 문서 이동 (Navigation)`이 포함되었는가?
- [ ] **이미지/링크 검증**: 본문에 참조한 모든 이미지(`./NN_...` 또는 `/images/...`)와 문서 링크가 실제로 존재하는가?
- [ ] **인덱스 및 빌드 테스트**: 로컬에서 `python update_index.py` 및 `npx quartz build`가 오류 없이 통과하는가?
