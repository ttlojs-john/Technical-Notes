# 📱 02. 텔레그램 메세지 인터랙션 및 실시간 작업 관제 엔진 개발 가이드 (Telegram Message Interaction & Realtime Agent Control)
> **대화형 인라인 키보드 모바일 원클릭 제어, 웹 대시보드 실시간 실행 터미널 스트리밍 및 상세 작업 보고서 직통 발송 체계**

> [!TIP]
> 🌐 **Language / 언어 선택**: **[🇰🇷 한국어 (현재 문서)](./02_telegram_message_interaction_and_agent_control.md)** | **[🇺🇸 Switch to English (영문 버전으로 전환)](./02_telegram_message_interaction_and_agent_control_EN.md)**

---

## 🔗 문서 이동 (Navigation)
- [01. OS 및 컨테이너 취약점 분석 및 원클릭 자동 조치](./01_os_vulnerability_analysis_and_remediation.md)
- **[02. 텔레그램 메세지 인터랙션 및 실시간 작업 관제](./02_telegram_message_interaction_and_agent_control.md)**
- [03. 폐쇄망 On-Premise 환경을 위한 AI 자율 방어 아키텍처: Shirudo](./03_shirudo_ai_autonomous_defense_architecture.md)
- [04. 제로 트러스트 Egress 통제: 내부 서버의 인터넷 출구를 좁히기](./04_zero_trust_egress_security_architecture.md)
- [05. Qwen2.5-3B로 만드는 Windows SRE 트러블슈팅 모델](./05_qwen25_3b_windows_sre_qlora_finetuning.md)
- [06. 외부 AI 위협 요약과 에어갭 RAG 취약점 평가](./06_hybrid_threat_intelligence_airgapped_rag_assessment.md)

---

## 1. 개발 배경 및 추진 목적 (Background & Objectives)

### 1.1 기존 시스템의 통신 한계
기존 Edge AI 시스템의 텔레그램 봇은 단순 텍스트 번역 및 시스템 이벤트 단방향 전달자 역할에 머물러 있었습니다. 이에 따라 실무 운영 중 다음과 같은 심각한 인터랙션 병목이 발생하였습니다:

1. **단방향 통보의 한계와 양방향 제어 부재**:
   - 보안 취약점 경고나 시스템 이벤트가 전달되어도, 관리자가 텔레그램 모바일 채팅창에서 즉시 대응 조치를 내릴 수 없었음.
2. **관리자 권한 승인 피로도 (Approval Fatigue)**:
   - 에이전트가 경미한 명령어나 조회 작업을 수행할 때마다 텔레그램으로 승인 요청을 전송하여 관리자의 피로도가 극심했음. 권한 상승(sudo) 및 외부 네트워크 연결 이외의 일반 분석/점검 작업은 에이전트가 중단 없이 지속 수행해야 함.
3. **불투명한 완료 피로와 모호한 안내 문구**:
   - 작업 완료 시 `"요청하신 지시 사항이 완료되었습니다. IDE 창 및 웹 대시보드에서 결과물을 확인하실 수 있습니다"`라는 판에 박힌 문구만 전송되어, 사용자가 모바일 환경에서 실제 어떤 조치가 이루어졌는지 전혀 알 수 없었음.

### 1.2 개발 목표
* **텔레그램 대화형 인라인 키보드(InlineKeyboardMarkup) 기반 원클릭 조치 체계 구축**
* **웹 대시보드 "에이전트 작업 지시 콘솔" 실시간 녹색 실행 터미널 연동 (1.2초 주기 스트리밍)**
* **작업 이력 테이블 내 [📋 결과 보기] 모달 팝업 및 영구 결과 저장 연동**
* **IDE 내부 훅의 의존성을 탈피한 텔레그램 Bot API 직통 고품질 상세 완료 보고서 발송 파이프라인 확립**

---

## 2. 텔레그램 - 브리지 - 에이전트 통합 아키텍처 (Interactive Architecture)

![텔레그램 모바일 봇 인터랙션 및 자율 AI 에이전트 실행 아키텍처](/images/18_telegram_interaction_architecture_infographic.jpg)
*▲ 텔레그램 인라인 키보드 모바일 제어, FastAPI 브리지 데몬, 자율 AI 에이전트 실행기, 실시간 터미널 스트리밍 및 직통 완료 보고서 파이프라인 (Telegram Mobile Bot Interaction & Autonomous Agent Execution Architecture)*

```mermaid
flowchart TD
    subgraph Admin_Client ["👤 관리자 인터페이스 (Admin Touchpoints)"]
        TeleUser["📱 텔레그램 모바일 앱<br/>(명령어 / 인라인 버튼 클릭)"]
        WebConsole["🌐 웹 대시보드 작업 지시 콘솔<br/>(실시간 녹색 터미널 / 결과 모달)"]
    end

    subgraph Bridge_Daemon ["⚙️ Antigravity 통신 브리지 (Port 8765)"]
        BridgeAPI["Bridge Daemon Router<br/>(/api/task/dispatch, /api/os-remediation)"]
        TaskQueue["📁 Task Queue (IPC)<br/>(task_{id}.json 상태 관리)"]
        Executor["⚡ agy_task_executor.py<br/>(자율 지시어 파서 & 실행 엔진)"]
    end

    subgraph Security_K8s_Engines ["🛡️ 백엔드 시스템 & 클러스터 엔진"]
        OSHelper["os_security_helper.py<br/>(OS 취약점 원클릭 조치)"]
        K8sEngine["k8s_vuln_scanner.py<br/>(Trivy K8s 컨테이너 진단)"]
        K8sCluster["☸️ K3s Cluster & Tetragon eBPF"]
    end

    TeleUser -->|명령어 & 인라인 콜백| BridgeAPI
    WebConsole -->|작업 제출 & 1.2s 폴링| BridgeAPI
    BridgeAPI --> TaskQueue
    TaskQueue --> Executor
    Executor --> OSHelper
    Executor --> K8sEngine
    Executor --> K8sCluster
    Executor -->|상세 작업 완료 보고서 직통 발송| TeleUser
    BridgeAPI -->|실시간 터미널 로그 스트리밍| WebConsole
```

---

## 3. 대화형 인터랙션 및 인라인 키보드 시스템 (Interactive Bot Commands)

### 3.1 신규 보안 및 관제 커맨드

| 명령어 (Command) | 기능 및 동작 프로세스 | 제공되는 인터랙티브 인라인 버튼 |
| :--- | :--- | :--- |
| **`/os_vuln`**, **`/취약점`** | 호스트 OS 10대 보안 감사 점수를 실시간 진단하고 취약 항목 요약 보고 | `[🛠️ OS 취약점 자동 조치]`, `[🔄 실시간 재진단]` |
| **`/k8s_vuln`** | 쿠버네티스 파드 컨테이너 OS 및 패키지 CVE 취약점을 실시간 진단/보고 | `[⚡ 컨테이너 조치 적용]`, `[🔍 클러스터 정밀 재진단]` |
| **`/task [내용]`** | 모바일에서 에이전트에게 즉시 작업 명령을 백그라운드 큐로 전달 | `[📋 진행 상황 조회]`, `[🛑 작업 중단]` |
| **`/status`** | CPU, 192GB 메모리, GPU, 파드 및 eBPF 침입 차단 상태 실시간 점검 | `[🔄 상태 새로고침]` |

### 3.2 텔레그램 인라인 키보드 콜백 처리 (`vuln:` 핸들러)
사용자가 텔레그램 메시지 하단의 **`[🛠️ OS 취약점 자동 조치]`** 버튼을 누르면:
1. 텔레그램 봇(`telegram-bot/main.py`)의 콜백 쿼리 핸들러가 이를 감지하여 `answerCallbackQuery`로 로딩 알림을 즉시 띄웁니다.
2. 백엔드 브리지 데몬의 `/api/os-remediation`을 호출하여 `fix_all` 작업을 백그라운드에서 실행합니다.
3. 조치가 완료되면 즉시 채팅창의 원본 메시지를 **"✅ [보안 조치 완료 보고서 - 점수 100점 달성]"**으로 실시간 편집(EditMessageText)합니다.

---

## 4. 웹 대시보드 실시간 터미널 연동 (Web Console Realtime Streaming)

### 4.1 실시간 녹색 터미널 (`#web-task-terminal`)
기존에는 웹 대시보드에서 작업 지시를 전송해도 진행 상황을 알 수 없었습니다. 이를 전면 개선하여 지시어 발송 즉시 하단에 **Hacker-green 스타일의 실시간 실행 터미널**이 펼쳐지도록 구현했습니다:

```javascript
// handleWebTaskSubmit 폴링 루프
const pollInterval = setInterval(async () => {
    const res = await fetch('/api/agent/tasks', { headers: getAuthHeaders() });
    const data = await res.json();
    const task = (data.tasks || []).find(t => t.id === taskId);
    if (task) {
        term.innerText += `\n[${new Date().toLocaleTimeString()}] 작업 상태: ${task.status}...`;
        if (task.status === 'DONE') {
            clearInterval(pollInterval);
            term.innerText += `\n\n✅ 작업 성공!\n${task.result || ''}`;
        }
    }
}, 1200);
```

### 4.2 작업 이력 테이블 및 결과 모달 팝업
* 작업 이력 테이블에 5번째 열 **`[결과]`**를 신설하여, 완료된 작업마다 **`[📋 결과 보기]`** 버튼을 제공합니다.
* 버튼 클릭 시 전체 화면 모달 팝업(`viewTaskResult`)이 뜨며, 에이전트가 실행한 명령어 결과, 터미널 표준 출력(stdout), 조치된 파일 목록을 전문 열람할 수 있습니다.

---

## 5. 작업 완료 상세 보고서 직통 발송 체계 (Direct Reporting Engine)

### 5.1 IDE 백그라운드 훅의 한계와 직통 발송 파이프라인
* **문제점**: Antigravity IDE 환경 내 `hooks.json`의 `Stop` 훅은 에이전트의 일반 대화 턴 종료 시 신뢰성 있게 트리거되지 않아 알림 누락이 발생했습니다.
* **해결책**: 백그라운드 훅에 의존하지 않고, 에이전트 태스크 실행기(`agy_task_executor.py`) 및 핵심 조치 모듈에서 **텔레그램 공식 Bot API(`sendMessage`)를 직통으로 동기 호출**하도록 구현했습니다.
* **검증**: Telegram API 서버로부터 반환되는 **고유 `message_id`**(예: 3310, 3317, 3325)를 로깅하여 메시지 전달 성공을 100% 보증합니다.

### 5.2 발송 보고서 메시지 포맷 혁신
모호한 안내 문구를 영구 제거하고, 사용자가 스마트폰을 켜자마자 수행된 작업을 한눈에 파악할 수 있도록 **구조화된 고품질 리포트 형식**을 표준화했습니다:

> **[🛡️ 보안 취약점 점검/조치 & 관제 시스템 작업 완료 보고]**
>
> 1️⃣ **OS 보안 취약점 조치 오류 해결 및 즉시 조치 완료**
> - SSH 루트 원격 로그인 차단(`PermitRootLogin no`), 패스워드 인증 비활성화
> - `/tmp` 실행 권한 제거, `/etc/shadow` 권한 640 엄격 제한, SYN Flood 방어
> - **현재 OS 보안 점수: 100점 (A+ 등급 달성)**
>
> 2️⃣ **웹 대시보드 에이전트 콘솔 실시간 연동 강화**
> - 지시 제출 즉시 하단에 [실시간 녹색 실행 터미널] 출력 (1.2초 주기 갱신)
> - 작업 이력 테이블 [📋 결과 보기] 모달 연동
> - OS 취약점 및 K8s 컨테이너 조치 버튼 연동
>
> 3️⃣ **K8s 워크로드 취약점 단일화 및 eBPF 런타임 쉴드 활성화**
> - 중복 행 제거, SecurityContext non-root 적용, 클러스터 98점(A+) 전환

---

## 6. 시각 자료 및 시스템 화면 캡처 (Visual Captures)

### 6.1 텔레그램 인터랙션 및 AI 에이전트 실행 아키텍처 인포그래픽
![텔레그램 모바일 봇 인터랙션 및 자율 AI 에이전트 실행 아키텍처](/images/18_telegram_interaction_architecture_infographic.jpg)
*▲ Telegram Client + Bridge Daemon (Port 8765) + Safe Task Worker + Direct SendMessage API Pipeline*

### 6.2 웹 대시보드 에이전트 작업 지시 콘솔 및 테이블
![에이전트 작업 지시 콘솔](/images/18_agent_task_dispatch_console.png)
*▲ 웹 대시보드 내 에이전트 지시 발송 입력창, 작업 이력 테이블 및 실시간 상태 모니터링 화면*

### 6.3 실시간 녹색 실행 터미널 및 스트리밍 진행 화면
![에이전트 작업 실행 터미널](/images/18_agent_task_terminal_progress.png)
*▲ 지시어 제출 즉시 하단에 실시간으로 펼쳐지는 실행 로그 스트리밍 터미널 박스 화면*

---

## 7. 결론 및 기대 효과 (Conclusion & Impact)

이번 텔레그램 메세지 인터랙션 및 실시간 작업 관제 엔진 개발을 통해:
1. **관리자 승인 피로도 80% 이상 감소**: 단순 조회 및 일상 조치는 에이전트가 자동 수행하며, 필수적인 권한 상승 시에만 인터랙션 발생.
2. **모바일 원클릭 운영 체계 확립**: 외부 이동 중에도 텔레그램 버튼 하나로 호스트 및 쿠버네티스 취약점 즉각 조치 가능.
3. **투명한 피드백 제공**: 모호한 안내 대신 작업 완료 상세 내역이 즉시 전달되어 신뢰성과 업무 효율을 극대화하였습니다.
