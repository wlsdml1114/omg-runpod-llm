# 05. Pod에서 PyTorch로 LLM을 부산 사투리로 LoRA 파인튜닝하기

- **상태:** 검증됨 (스크립트 1회, 노트북 1회)
- **검증일:** 2026-11-18
- **발표:** PyTorch Day Korea 2026 Runpod 데모, 가짜연구소 「Runpod에 올려봄」(2026-11-24)
- **모델:** [`Qwen/Qwen3-1.7B`](https://huggingface.co/Qwen/Qwen3-1.7B) (Apache 2.0)
- **GPU:** NVIDIA GeForce RTX 4090 24GB × 1
- **PyTorch:** 2.13.0+cu132

표준어로 길게 답하는 Qwen3-1.7B를 부산 사투리 대화 60쌍으로 LoRA 학습해서, 같은 질문에 사투리로 짧게 답하게 바꿉니다. Hugging Face `Trainer` 없이 PyTorch 학습 루프를 그대로 써서, 데이터 → loss → 역전파 → 결과가 한눈에 보이게 했습니다.

| 질문 | 학습 전 | 학습 후 |
|---|---|---|
| GPU가 딥러닝에 왜 필요해? | GPU(그래픽 처리 단위)는 딥러닝에서 매우 중요한 역할을 하며, 그 이유는 다음과 같이 설명할 수 있습니다: … | 데이터 처리 속도가 빠르다 아이가. 한 번에 수백만 개의 데이터를 동시에 계산할 수 있어, 학습이 빨라진데이. |
| 파이썬에서 리스트는 뭐야? | 파이썬에서 **리스트**는 데이터를 저장하고 관리하는 가장 기본적인 자료형 중 하나입니다. … | 리스트는 아이가 여러 개의 데이터를 묶어 저장하는 기다. 예를 들어, [1,2,3]처럼 콤마로 구분한 숫자들이 하나의 변수에 담긴 거다. |

학습 전 답변은 80토큰에서 잘려 앞부분만 적었습니다. 두 질문 모두 학습 데이터에 없는 질문입니다.

## 1. Runpod 설정

Pod 만들기 화면에서 **PyTorch 2.13** 공식 템플릿을 고릅니다.

| 항목 | 설정 |
|---|---|
| Template | Runpod PyTorch 2.13.0 · CUDA 13.2.0 · Ubuntu 24.04 |
| 검증 이미지 | `runpod/pytorch:2.1.0-cu1320-torch2130-ubuntu2404` |
| Cloud | Secure Cloud |
| GPU | RTX 4090 × 1 (2026-11-18 표시가 $0.89/시간) |
| CUDA 필터 | 13.2 (이미지가 CUDA 13.2 빌드라서 호스트 드라이버도 13.2 이상이어야 합니다) |
| Container Disk | 30GB 이상 |
| Ports | `8888/http` (Jupyter) |

학습 중 GPU 메모리는 최대 7.79GB였습니다. 24GB보다 작은 카드(예: 16GB)에서도 돌아갈 가능성이 높지만 확인하지는 않았습니다.

## 2. 실행

### 노트북으로 (발표에서 쓴 방식)

1. Pod의 Jupyter를 열고 `busan_finetune.ipynb`와 `busan.jsonl`을 `/workspace`에 올립니다.
2. 위에서부터 순서대로 실행합니다. 학습 셀에서 loss 그래프가 실시간으로 그려지고, 마지막에 학습 전후 답변 표가 나옵니다.

### 터미널로

Jupyter의 Terminal에서:

```bash
cd /workspace
git clone https://github.com/wlsdml1114/omg-runpod-llm.git
cd omg-runpod-llm/tutorials/05-pytorch-lora-pod-qwen3-busan
pip install -r requirements.txt
python train.py
```

끝나면 `busan-lora/`(LoRA 어댑터, 약 34MB)와 `results.json`(step별 loss, 학습 전후 답변)이 생깁니다. 저장한 어댑터로 다른 질문을 해 보려면:

```bash
python ask.py "주말에 뭐 하면 좋을까?" "라면 맛있게 끓이는 법 알려줘"
python ask.py --base "주말에 뭐 하면 좋을까?"   # 어댑터 없이 원래 모델로 비교
```

설정을 바꿔 보려면 인자를 넘깁니다. 결과를 덮어쓰지 않게 `--out`과 `--report`도 같이 바꾸세요.

```bash
python train.py --epochs 4 --out busan-lora-e4 --report results-e4.json
python train.py --rank 16 --alpha 32 --out busan-lora-r16 --report results-r16.json
```

## 3. 학습 설정

| 항목 | 값 |
|---|---|
| 데이터 | `busan.jsonl` 질문·답변 60쌍 (직접 만든 부산 사투리 대화) |
| 프롬프트 | Qwen3 chat template, `enable_thinking=False` |
| loss | 답변 토큰만 (질문 부분 label은 `-100`) |
| LoRA | r=8, alpha=16, dropout 0.1 |
| LoRA 대상 | `q_proj` `k_proj` `v_proj` `o_proj` `gate_proj` `up_proj` `down_proj` |
| 학습 파라미터 | 8,716,288 / 1,729,291,264 (0.504%) |
| dtype | bfloat16 (모델 전체) |
| optimizer | AdamW, lr 1.5e-4, weight decay 0.01, OneCycleLR (warmup 20%) |
| batch / epoch | 8 / 8 → 64 step |
| gradient clip | 1.0 |
| seed | 42 |
| 생성 | greedy, `max_new_tokens=80`, `repetition_penalty=1.1` |

## 4. 측정값

두 번 모두 RTX 4090 × 1, 같은 설정, warm-up 없이 1회씩 실행했습니다.

| 실행 | 학습 시간 | loss (첫 step → 마지막 step) | 최대 GPU 메모리 |
|---|---:|---|---:|
| `train.py` ([evidence](evidence/talk-run-2026-11-18.json)) | 14.7초 | 5.478 → 1.572 | 7.79GB |
| 노트북 (발표 화면) | 17.0초 | 5.48 → 1.57 | 기록 안 함 |

- **측정 구간:** 첫 학습 step 시작부터 64번째 step 끝까지. 모델 다운로드, 모델 로딩, Pod 기동, 학습 전후 답변 생성, 어댑터 저장은 들어가지 않습니다.
- 노트북이 2.3초 더 걸린 것은 2 step마다 loss 그래프를 다시 그리는 시간이 들어갔기 때문으로 보입니다. 따로 나눠 재지는 않았습니다.
- epoch별 마지막 step loss: 1 epoch 4.86 → 2 epoch 3.81 → 4 epoch 2.23 → 8 epoch 1.57.

## 해석 범위

- 확인한 것: 데이터 60쌍, 1분이 안 되는 학습으로 답변 말투가 눈에 띄게 바뀐다.
- 확인하지 않은 것: 사투리가 자연스러운지, 답변 내용이 정확한지에 대한 평가. 위 두 질문은 예시이고 일반적인 성능 지표가 아닙니다.
- 데이터가 작아서 많이 학습하면 학습 데이터 문장을 그대로 외워 말하는 경향이 생길 수 있습니다. epoch을 줄이거나 데이터를 늘려 비교해 보세요.
- 학습 시간은 1회 측정값입니다. 다른 GPU, 다른 패키지 버전에서는 달라집니다.
- 2026-11-18 실행에서는 `transformers`·`peft` 버전을 고정하지 않고 그날 최신으로 설치했습니다. 이후 버전에서 API가 바뀌면 `requirements.txt`에 버전을 고정하세요.

## 끝나고

Pod는 멈추거나(Stop) 지우기(Terminate) 전까지 계속 과금됩니다. 어댑터가 필요하면 먼저 내려받거나 Hugging Face에 올린 뒤 Pod를 지우세요.

## 정적 검사

GPU 없이 데이터 형식, 노트북 출력 제거, 스크립트와 노트북의 설정 일치를 확인합니다.

```bash
python -m unittest discover -s tests -v
```
