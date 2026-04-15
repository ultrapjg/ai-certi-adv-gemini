# 사용자 프롬프트 기록 (User Prompt History)

이 파일은 실습 환경 구축 및 Ollama 마이그레이션 과정에서 사용자가 입력한 주요 지시사항을 기록한 문서입니다.

## 1. 파일 분석 시작
> windows 11 한글이야. 인코딩 잘하고 파이선 쥬피터노트북 파일이여서, 셀에 코드부분만 확인해서 분석해줘 @[실습] OpenAI API 활용.ipynb 파일먼저 /init

## 2. 폐쇄망 환경 대응 및 모델 마이그레이션
> 사내 폐쇄망에서 연습할거라, gpt랑, gemini등 공개모델 활용을 못해.
> llm모델을 아래의 코드로 변경해주고, 각 값들은 외부에서 env파일에 설정값으로 변경해줘. 원본소스는 주석처리 니가 햇다고 잘 작성해주고, 변경된 소스도 자세히 주석으로 달아줘. 팀원들이 공부할 때 비교할 수 있도록
> gpu가 16G+11G 가인데, 멀티모달 어느모델로 하는게 좋을지 고려해서 모델명 바꿔주고, 작업내용은 md파일에 잘 저장해줘 
>
> ```python
> ollama_llm = init_chat_model(
> model="qwen2.5-14b-inst-q4-k-m-rocky",
> model_provider="ollama",
> base_url="http://12.127.197.169:11434"
> )
> ```

## 3. 작업 결과물 Git 푸쉬
> 작한거 git에 푸쉬해줘

## 4. Git 저장소 초기 설정 (User Hint)
> echo "# ai-certi-adv-gemini" >> README.md
> git init
> git add README.md
> git commit -m "first commit"
> git branch -M main
> git remote add origin https://github.com/ultrapjg/ai-certi-adv-gemini.git
> git push -u origin main

## 5. 프롬프트 기록 및 추가 푸쉬
> 내가 입력한 프롬프트도 md파일 만들어서 푸쉬해줘
