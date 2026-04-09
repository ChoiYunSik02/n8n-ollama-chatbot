# n8n-ollama-chatbot

WSL 환경에서 Docker로 n8n을 실행하고 Ollama(Llama 모델)와 연동한 로컬 챗봇

## 사용 모델
- llama3.2:latest
- llama3.1:8b

## 실행 방법
```bash
docker compose up -d
```
http://localhost:5678 접속

## 구성
- n8n: Docker 컨테이너
- Ollama: Windows에서 직접 실행 (RTX 5070 GPU 활용)
- 연결: host.docker.internal:11434
