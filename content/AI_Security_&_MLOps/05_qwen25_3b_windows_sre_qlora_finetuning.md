---
title: "05. Qwen2.5-3B로 만드는 Windows SRE 트러블슈팅 모델"
date: 2026-12-08
tags:
  - Qwen2.5
  - FineTuning
  - QLoRA
  - Kaggle
  - WindowsServer
  - SRE
  - LocalLLM
  - MLOps
description: "Microsoft Support 문서를 정제해 Windows 장애 대응용 Qwen2.5-3B 모델을 QLoRA로 학습하고 온디맨드 API로 연결하는 흐름과 실전 주의사항"
---

# 🤖 05. Qwen2.5-3B로 만드는 Windows SRE 트러블슈팅 모델 (Windows SRE QLoRA Fine-Tuning)

> **Microsoft Support 문서를 정제해 Qwen2.5-3B를 QLoRA로 학습하고, 장애 원인·진단 명령·해결 절차를 답하는 온디맨드 모델로 연결한 실전 가이드**

> [!TIP]
> 🌐 **Language / 언어 선택**: **🇰🇷 한국어 전용 문서 (Korean)**

---

## 🔗 문서 이동 (Navigation)
- [01. OS 및 컨테이너 취약점 분석 및 원클릭 자동 조치](./01_os_vulnerability_analysis_and_remediation.md)
- [02. 텔레그램 메세지 인터랙션 및 실시간 작업 관제](./02_telegram_message_interaction_and_agent_control.md)
- [03. 폐쇄망 On-Premise 환경을 위한 AI 자율 방어 아키텍처: Shirudo](./03_shirudo_ai_autonomous_defense_architecture.md)
- [04. 제로 트러스트 Egress 통제: 내부 서버의 인터넷 출구를 좁히기](./04_zero_trust_egress_security_architecture.md)
- **[05. Qwen2.5-3B로 만드는 Windows SRE 트러블슈팅 모델](./05_qwen25_3b_windows_sre_qlora_finetuning.md)**
- **[06. 외부 AI 위협 요약과 에어갭 RAG 취약점 평가](./06_hybrid_threat_intelligence_airgapped_rag_assessment.md)**

---

## 프로젝트 개요

목표는 Windows Server와 클라이언트 장애 증상을 입력하면 다음 순서로 답하는 소형 언어모델을 만드는 것입니다.

1. 원인 분석
2. 진단 명령어
3. 해결 방안
4. 주의사항

베이스 모델은 `Qwen/Qwen2.5-3B-Instruct`, 학습 방식은 4-bit NF4 QLoRA입니다. LoRA 설정은 `r=16`, `lora_alpha=32`이며, 학습된 어댑터는 Hugging Face Hub에 올린 뒤 FastAPI와 Cloudflare Tunnel을 통해 온디맨드 API로 제공하는 구성입니다.

![Windows SRE Qwen2.5-3B 파인튜닝 및 배포 흐름](./05_qwen_windows_sre_finetuning.png)
*▲ 로컬에서 Microsoft 문서를 정제하고 Kaggle T4에서 QLoRA 학습을 진행한 뒤, Hugging Face 어댑터를 추론 API에 연결하는 흐름. 그림의 1,867개 샘플과 학습 상태는 해당 실행 기록의 값이며, 모델 품질을 입증하는 독립 평가 결과는 아닙니다.*

## 전체 흐름

- **Windows 로컬 PC**에서 `SupportArticles-docs` 문서를 파싱하고 ChatML 형식의 JSONL 데이터로 정리합니다.
- 단종된 구형 Windows 관련 데이터는 목표 범위에 맞춰 제외합니다. 기록상 2,349건에서 1,867건을 남겼습니다.
- **Kaggle T4 환경**에서 4-bit NF4 QLoRA로 Qwen2.5-3B를 학습합니다.
- 어댑터를 Hugging Face Hub에 저장하고 추론 서버에서 불러옵니다.
- **FastAPI + Cloudflare Tunnel**을 통해 Slack 또는 내부 도구에서 호출할 수 있도록 연결합니다.

그림에는 Kaggle T4 두 장, 총 32GB라고 표시되어 있지만 예시 코드는 `CUDA_VISIBLE_DEVICES=0`과 `device_map={"": 0}`을 사용해 GPU 0 하나만 선택합니다. 따라서 이 실행 코드가 두 GPU를 함께 학습에 사용한다고 보면 안 됩니다. 두 장의 VRAM이 자동으로 하나의 메모리 풀처럼 합쳐지는 것도 아닙니다.

---

## 1단계: 문서 정리와 데이터셋 생성

Windows PC에서 가상환경을 활성화하고 문서 변환 스크립트를 실행합니다.

```powershell
cd C:\llm_dataset
.\venv\Scripts\Activate.ps1
python msdocs_to_chatml.py
```

로컬 API를 사용한다면 서버가 제공하는 실제 모델 ID를 확인합니다. `404 model not found`가 나오면 API 주소의 `/v1` 경로와 모델 ID부터 점검합니다.

```powershell
(Invoke-RestMethod -Uri "http://127.0.0.1:8790/v1/models").data
```

레거시 OS 문서를 제외하고 UTF-8 JSONL 파일을 생성하는 예시입니다.

```powershell
python -c "
kept = []
legacy = ['Windows 2000', 'Server 2003', 'Windows XP', 'Windows Vista']
with open('windows_troubleshooting_sft.jsonl', encoding='utf-8') as f:
    for line in f:
        if not any(old in line for old in legacy):
            kept.append(line)
with open('windows_troubleshooting_clean.jsonl', 'w', encoding='utf-8') as out:
    out.writelines(kept)
print(f'정제 완료: {len(kept)}건 유지')
"
```

이 방식은 줄 전체에서 키워드가 있는지 검사합니다. 따라서 문서 본문에 구형 OS가 비교 목적으로 언급된 경우도 제외될 수 있습니다. 실제 데이터에서는 `messages`의 사용자 질문과 답변을 확인해 필터 기준을 조정하고, 중복 제거와 샘플 품질 검수도 별도로 하는 편이 안전합니다.

한글 인코딩은 PowerShell 파이프를 거치지 않고 UTF-8로 직접 읽어 확인합니다.

```powershell
python -c "import json; print(json.loads(open('windows_troubleshooting_clean.jsonl', encoding='utf-8').readline())['messages'][2]['content'][:250])"
```

---

## 2단계: Kaggle 준비

1. 정제한 `windows_troubleshooting_clean.jsonl` 파일을 Kaggle Dataset으로 올립니다.
2. Kaggle Notebook에서 GPU 가속기를 활성화하고 데이터셋을 Input으로 추가합니다.
3. 예시 코드는 `/kaggle/input/` 아래의 JSONL 파일을 재귀 탐색하므로, 업로드 경로가 달라도 파일을 찾을 수 있습니다.

당시 기록은 Kaggle T4 x2 환경을 전제로 하지만, 노트북 세션에서 실제 제공된 GPU 모델과 개수는 실행 시 `nvidia-smi` 등으로 확인해야 합니다. Kaggle의 가용 자원은 세션과 시점에 따라 달라질 수 있습니다.

---

## 3단계: 4-bit QLoRA 학습

Kaggle의 기본 패키지를 대규모로 강제 업그레이드하기보다 필요한 패키지만 설치하는 접근을 사용했습니다.

```python
!pip install -q bitsandbytes trl
```

아래는 실행 기록을 바탕으로 정리한 학습 코드입니다. `HF_TOKEN`은 코드에 직접 넣지 말고 Kaggle Secrets 등에 보관한 뒤 환경 변수로 전달합니다. 토큰이 없으면 학습을 시작하지 않도록 확인합니다.

```python
import os
os.environ["CUDA_VISIBLE_DEVICES"] = "0"  # CUDA를 사용하는 라이브러리 import 전에 설정

import glob
import torch
from datasets import load_dataset
from huggingface_hub import login
from transformers import AutoModelForCausalLM, AutoTokenizer, BitsAndBytesConfig
from peft import LoraConfig, prepare_model_for_kbit_training, get_peft_model
from trl import SFTTrainer, SFTConfig

HF_TOKEN = os.environ.get("HF_TOKEN")
if not HF_TOKEN:
    raise RuntimeError("Kaggle Secrets 또는 환경 변수에 HF_TOKEN을 설정하세요.")
login(token=HF_TOKEN)

BASE_MODEL = "Qwen/Qwen2.5-3B-Instruct"
OUTPUT_DIR = "/kaggle/working/qwen2.5-3b-win-sre-lora"
HF_REPO_ID = "ohjohn/qwen2.5-3b-win-sre-lora"

jsonl_files = glob.glob("/kaggle/input/**/*.jsonl", recursive=True)
if not jsonl_files:
    raise FileNotFoundError("Kaggle Input에서 .jsonl 파일을 찾지 못했습니다.")
DATASET_PATH = jsonl_files[0]
print(f"데이터셋 경로: {DATASET_PATH}")

bnb_config = BitsAndBytesConfig(
    load_in_4bit=True,
    bnb_4bit_quant_type="nf4",
    bnb_4bit_compute_dtype=torch.float16,
    bnb_4bit_use_double_quant=True,
)

tokenizer = AutoTokenizer.from_pretrained(BASE_MODEL, token=HF_TOKEN)
if tokenizer.pad_token is None:
    tokenizer.pad_token = tokenizer.eos_token

model = AutoModelForCausalLM.from_pretrained(
    BASE_MODEL,
    quantization_config=bnb_config,
    device_map={"": 0},
    token=HF_TOKEN,
)
model = prepare_model_for_kbit_training(model)

lora_config = LoraConfig(
    r=16,
    lora_alpha=32,
    target_modules=[
        "q_proj", "k_proj", "v_proj", "o_proj",
        "gate_proj", "up_proj", "down_proj",
    ],
    lora_dropout=0.05,
    bias="none",
    task_type="CAUSAL_LM",
)
model = get_peft_model(model, lora_config)

raw_dataset = load_dataset("json", data_files=DATASET_PATH, split="train")
legacy_keywords = ("Windows 2000", "Server 2003", "Windows XP", "Windows Vista")
raw_dataset = raw_dataset.filter(
    lambda row: not any(word in str(row["messages"]) for word in legacy_keywords)
)
print(f"학습 대상 레코드: {len(raw_dataset)}")
split_dataset = raw_dataset.train_test_split(test_size=0.1, seed=42)

training_args = SFTConfig(
    output_dir=OUTPUT_DIR,
    max_length=2048,
    per_device_train_batch_size=2,
    gradient_accumulation_steps=8,
    num_train_epochs=2,
    learning_rate=2e-4,
    lr_scheduler_type="cosine",
    warmup_steps=10,
    fp16=True,
    bf16=False,
    logging_steps=20,
    eval_strategy="steps",
    eval_steps=50,
    save_strategy="steps",
    save_steps=100,
    save_total_limit=2,
    optim="paged_adamw_8bit",
    report_to="none",
)

trainer = SFTTrainer(
    model=model,
    args=training_args,
    train_dataset=split_dataset["train"],
    eval_dataset=split_dataset["test"],
    processing_class=tokenizer,
)

trainer.train()
trainer.model.save_pretrained(OUTPUT_DIR)
tokenizer.save_pretrained(OUTPUT_DIR)
trainer.model.push_to_hub(HF_REPO_ID, token=HF_TOKEN)
tokenizer.push_to_hub(HF_REPO_ID, token=HF_TOKEN)
print(f"업로드 완료: https://huggingface.co/{HF_REPO_ID}")
```

데이터셋에 `messages` 필드가 있는 대화형 형식이라도, 실제 tokenizer의 chat template와 TRL 버전에 맞는지 먼저 작은 샘플로 점검해야 합니다. 이 글은 특정 시점의 패키지 조합에서 얻은 작업 기록이며, `trl`과 `transformers` API는 바뀔 수 있습니다. 노트북에서 버전을 확인하고 소규모 테스트를 거친 뒤 전체 학습을 시작하세요.

### 학습 설정에서 볼 점

- `load_in_4bit=True`, `nf4`, `float16`으로 기본 가중치 메모리 사용량을 줄입니다.
- LoRA는 지정한 attention 및 MLP projection 모듈에 적용합니다.
- `max_length=2048`은 샘플이 잘리는 지점과 GPU 메모리 사용량에 영향을 줍니다.
- 학습/평가 데이터는 `seed=42`로 9:1 분할합니다.
- 코드의 GPU 선택은 단일 GPU입니다. 멀티 GPU 학습이 필요하면 분산 학습 설정과 메모리 배치를 따로 설계해야 합니다.

그림에 표시된 `Epoch 2 / 266 Steps`, 98% GPU 사용률은 특정 실행 시점의 화면 값입니다. 손실 곡선이나 높은 GPU 사용률만으로 답변 품질이 확인되지는 않습니다. 평가 세트에서 정확성, 명령어 안전성, 구버전 문서 혼입, 환각 여부를 따로 점검해야 합니다.

---

## 4단계: 추론 서버에 어댑터 연결

학습한 LoRA 어댑터를 기존 FastAPI 추론 서버에서 베이스 모델과 함께 불러오는 예시입니다.

```python
from transformers import AutoModelForCausalLM, AutoTokenizer
from peft import PeftModel
import torch

BASE_MODEL = "Qwen/Qwen2.5-3B-Instruct"
ADAPTER_MODEL = "ohjohn/qwen2.5-3b-win-sre-lora"

# HF_TOKEN은 환경 변수나 Secret Manager에서 읽고 코드에 하드코딩하지 않습니다.
tokenizer = AutoTokenizer.from_pretrained(BASE_MODEL, token=HF_TOKEN)
base_model = AutoModelForCausalLM.from_pretrained(
    BASE_MODEL,
    torch_dtype=torch.float16,
    device_map="auto",
    token=HF_TOKEN,
)
model = PeftModel.from_pretrained(base_model, ADAPTER_MODEL, token=HF_TOKEN)
model = model.merge_and_unload()
model.eval()
```

어댑터를 병합하면 추론 시 모델을 단순하게 배포할 수 있지만, 메모리 요구량과 저장 크기가 커질 수 있습니다. 양자화 모델에서 병합하는 경우 지원 경로와 병합 후 정밀도도 확인해야 합니다. 서비스 전에는 모델 로드, 응답 형식, 동시 요청, 메모리 한도를 실제 서빙 환경에서 테스트하세요.

---

## 자주 만난 오류와 대응

| 증상 | 확인할 점 |
|---|---|
| `No module named 'openai'` | 새 PowerShell 세션에서 가상환경을 다시 활성화했는지 확인합니다. |
| 모델 ID `404` 또는 API 경로 오류 | `/v1` 경로와 `/v1/models`에 표시되는 실제 모델 ID를 확인합니다. |
| PowerShell에서 한글이 `???`로 출력 | 파이프 인코딩 문제인지 구분하기 위해 Python에서 UTF-8 파일을 직접 읽습니다. |
| Hermes SSH 브리지 키 경로 오류 | 스크립트가 기대하는 경로와 실제 키 경로, 실행 사용자, 권한을 먼저 확인합니다. 임의로 키를 복사하거나 권한을 넓히지 말고, 호스트의 승인된 키 관리 방식에 맞춰 수정합니다. |
| Cloudflare Tunnel `1033` | 모델 로딩과 터널 기동이 끝난 뒤 요청합니다. |
| `/v1`에서 `Not Found` | 루트 경로 대신 `/v1/models` 등 실제 구현된 엔드포인트를 호출합니다. |
| `pip install -U`가 오래 멈추거나 버전 충돌 | 전체 스택을 한꺼번에 올리지 말고, 현재 환경에서 필요한 의존성만 설치한 뒤 버전을 기록합니다. |
| Hugging Face 로그인에서 `UnicodeEncodeError` | 한글 플레이스홀더가 아닌 유효한 토큰을 Secret 환경 변수로 전달했는지 확인합니다. 토큰은 노트북 출력이나 저장소에 남기지 않습니다. |
| Kaggle에서 JSONL 파일을 찾지 못함 | 고정 경로를 가정하지 말고 Input 마운트와 파일명을 확인합니다. 필요하면 재귀 탐색을 사용합니다. |
| `max_seq_length` 인자 오류 | 설치된 TRL 버전의 `SFTConfig`가 지원하는 인자를 확인합니다. 이 기록의 설정은 `max_length`를 사용합니다. |
| `warmup_ratio` 인자 오류 | 버전에 따라 지원 인자가 다를 수 있습니다. 이 기록은 `warmup_steps`를 사용합니다. |

---

## 마무리

이 구성의 장점은 Microsoft 문서 기반으로 범위를 좁힌 소형 모델을 만들고, 필요한 때만 호출하는 흐름을 직접 구성할 수 있다는 점입니다. 반대로 데이터 품질과 평가가 약하면, 파인튜닝을 했다는 사실만으로 장애 진단이 신뢰할 만해지지는 않습니다.

운영에 쓰기 전에는 실제 장애 로그로 별도 테스트 세트를 만들고, 위험한 명령 제안이나 추측성 답변을 검토해야 합니다. 학습 데이터를 갱신할 때는 출처와 라이선스, 문서 날짜도 함께 관리하는 편이 좋습니다.

*기준 모델:* `Qwen/Qwen2.5-3B-Instruct`  ·  *어댑터:* [`ohjohn/qwen2.5-3b-win-sre-lora`](https://huggingface.co/ohjohn/qwen2.5-3b-win-sre-lora)
