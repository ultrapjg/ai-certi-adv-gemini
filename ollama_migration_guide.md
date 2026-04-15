# Ollama Migration Guide (사내 폐쇄망 LLM 실습 환경 구축)

본 가이드는 OpenAI API 기반의 기존 실습 코드를 사내 폐쇄망 환경에서 **Ollama**를 활용하여 로컬 LLM으로 전환하는 과정을 요약합니다.

## 1. 환경 구성 (Environment Setup)

### `.env` 파일 설정
보안 및 유연한 모델 관리를 위해 외부 설정값(`.env`)을 사용합니다.

```env
# Ollama 서버 주소
OLLAMA_BASE_URL="http://12.127.197.169:11434"

# 텍스트 전용 모델 (Qwen2.5 14B)
# Q4 양자화 모델로 약 9GB의 VRAM을 소모하며 27G 환경에서 매우 쾌적하게 동작합니다.
OLLAMA_TEXT_MODEL="qwen2.5-14b-inst-q4-k-m-rocky"

# 멀티모달(시각) 모델 (Llama 3.2 Vision 11B)
# 약 10GB의 VRAM을 소모하며, 16G + 11G 듀얼 GPU 환경에서 텍스트 모델과 동시에 로드하여 사용하기 최적입니다.
OLLAMA_VISION_MODEL="llama3.2-vision"
```

## 2. 하드웨어 고려사항 (Hardware Specification)

*   **보유 자원**: GPU 16GB + 11GB (총 27GB VRAM)
*   **모델 배치 전략**:
    *   **Text Model (`qwen2.5:14b`)**: 약 9GB VRAM 점유. 추론 성능과 속도 사이의 균형이 가장 뛰어납니다.
    *   **Vision Model (`llama3.2-vision:11b`)**: 약 10GB VRAM 점유. 이미지 묘사 및 OCR 성능이 로컬 모델 중 최상위권입니다.
    *   **결과**: 두 모델을 동시에 로드(약 19~20GB)하더라도 약 7~8GB의 여유 VRAM이 남으므로, 긴 컨텍스트(KV Cache) 처리에도 안정적입니다.

## 3. 코드 변경 사항 (Key Code Changes)

### 라이브러리 추가 설치
```bash
!pip install langchain-ollama langchain-core python-dotenv
```

### 초기화 방식 변경 (LangChain `init_chat_model`)
OpenAI 직접 호출 대신 LangChain의 통합 인터페이스를 사용하여 모델 교체 효율성을 높였습니다.

```python
from langchain.chat_models import init_chat_model
import os
from dotenv import load_dotenv

load_dotenv()

# [변경됨] Ollama LLM 초기화
ollama_llm = init_chat_model(
    model=os.getenv("OLLAMA_TEXT_MODEL"),
    model_provider="ollama",
    base_url=os.getenv("OLLAMA_BASE_URL")
)
```

### 호출 방식 및 응답 처리
*   **호출**: `client.chat.completions.create(...)` → `ollama_llm.invoke(...)`
*   **응답**: `response.choices[0].message.content` → `response.content`
*   **스트리밍**: `client.chat.completions.create(stream=True)` → `ollama_llm.stream(...)`

## 4. 팀원 학습 포인트
1.  **OpenAI-Compatible API**: Ollama는 OpenAI의 API 규격과 호환되는 엔드포인트를 제공하므로, 최소한의 수정으로 기존 코드를 재사용할 수 있습니다.
2.  **Model Offloading**: 로컬 GPU 환경에서 모델의 크기(Billion 단위)와 양자화(Quantization) 수준에 따라 필요한 VRAM을 계산하는 습관을 기릅니다.
3.  **Vision Model**: 이미지 데이터는 텍스트와 달리 Base64 인코딩을 거쳐 전달되며, 로컬 모델에서도 수준 높은 분석이 가능함을 확인합니다.
