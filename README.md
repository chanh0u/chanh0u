<p>
<a href="https://playground.chanhou.synology.me/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
    <img src="./assets/banner-light.svg" width="100%" alt="기업이 AI를 실제 업무에 쓸 수 있는 환경을 만듭니다. 정찬호, MLOps / ML Platform Engineer">
  </picture>
</a>
</p>

금융·보험·공공 분야에서 AI 플랫폼을 구축해 왔습니다. 쿠버네티스 위에 분석 환경과 학습, 서빙, 모니터링을 올리고, 폐쇄망의 GPU 서버에서 LLM을 운영하는 일을 주로 합니다.

**[블로그·포트폴리오](https://playground.chanhou.synology.me/)** · **[기술 노트](https://playground.chanhou.synology.me/lab)** · **[홈랩 환경](https://playground.chanhou.synology.me/homelab)**

### 만들고 있는 것

집에 있는 k3s 서버와 NAS에서 직접 운영합니다. 소스는 대부분 비공개라서, 링크는 소개와 구성도 페이지로 연결됩니다.

| 프로젝트 | 하는 일 |
| :-- | :-- |
| **[AI Orbit](https://playground.chanhou.synology.me/services/aiorbit)** | ML·LLM의 개발부터 배포, 모니터링까지 한곳에서 운영하는 플랫폼<br>`Spring Boot` `React` `Kubernetes` `vLLM` |
| **[메소 포켓](https://playground.chanhou.synology.me/services/mesopocket)** | 메이플스토리 주간 보스 수익을 정산하고 강화 비용을 계산하는 웹 서비스 (운영 중)<br>`React` `TypeScript` `FastAPI` `MariaDB` |
| **[RallyForm](https://playground.chanhou.synology.me/services/rallyform)** | 테니스 스윙 영상을 분석해 타점 타이밍을 음성으로 알려주는 웹앱<br>`FastAPI` `MediaPipe` `WebRTC` |
| **[StoryTune](https://playground.chanhou.synology.me/services/storytune)** | 이야기를 장면으로 나눠 뮤직비디오로 만드는 서비스<br>`Node.js` `ComfyUI` `ffmpeg` |
| **[HEARTLINE](https://playground.chanhou.synology.me/services/heartline)** | 관계와 대화의 맥락을 이어가는 AI 캐릭터 대화<br>`FastAPI` `PostgreSQL` `LiteLLM` |
| **[PICKPET](https://playground.chanhou.synology.me/services/pickpet)** | 돌봄과 대화를 기억하는 AI 펫 게임<br>`Unity` `FastAPI` `pgvector` |
| **[Team Builder](https://github.com/chanh0u/ClaudeSubAgent)** | 역할별 Claude 서브에이전트를 골라 개발팀을 꾸리는 도구 (소스 공개)<br>`React` `FastAPI` `Claude Code` |

### 다루는 기술

**LLM 서빙·LLMOps**<br>
![vLLM](https://img.shields.io/badge/vLLM-1f2a25?style=flat-square)
![LiteLLM](https://img.shields.io/badge/LiteLLM-1f2a25?style=flat-square)
![Ollama](https://img.shields.io/badge/Ollama-1f2a25?style=flat-square&logo=ollama&logoColor=white)
![NVIDIA CUDA, MIG](https://img.shields.io/badge/CUDA%20%C2%B7%20MIG-1f2a25?style=flat-square&logo=nvidia&logoColor=white)

**플랫폼·인프라**<br>
![Kubernetes](https://img.shields.io/badge/Kubernetes-1f2a25?style=flat-square&logo=kubernetes&logoColor=white)
![Istio](https://img.shields.io/badge/Istio-1f2a25?style=flat-square&logo=istio&logoColor=white)
![Rancher](https://img.shields.io/badge/Rancher-1f2a25?style=flat-square&logo=rancher&logoColor=white)
![GitLab CI/CD](https://img.shields.io/badge/GitLab%20CI%2FCD-1f2a25?style=flat-square&logo=gitlab&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-1f2a25?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-1f2a25?style=flat-square&logo=grafana&logoColor=white)
![AWS EKS](https://img.shields.io/badge/AWS%20EKS-1f2a25?style=flat-square)

**백엔드·프론트엔드**<br>
![Java](https://img.shields.io/badge/Java-1f2a25?style=flat-square)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-1f2a25?style=flat-square&logo=springboot&logoColor=white)
![Python](https://img.shields.io/badge/Python-1f2a25?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-1f2a25?style=flat-square&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-1f2a25?style=flat-square&logo=react&logoColor=white)
![Vue.js](https://img.shields.io/badge/Vue.js-1f2a25?style=flat-square&logo=vuedotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-1f2a25?style=flat-square&logo=postgresql&logoColor=white)

### 기술 노트에서 골라 읽기

- [GPU 세대와 서빙 엔진 선택](https://playground.chanhou.synology.me/lab?note=mlops-gpu-serving-engine)
- [GPU MIG와 Prometheus 모니터링](https://playground.chanhou.synology.me/lab?note=mlops-gpu-mig-prometheus)
- [LLM Gateway 보안 구성](https://playground.chanhou.synology.me/lab?note=mlops-llm-gateway-security)

<sub>AWS Certified Developer – Associate · 정보처리기사 · SQLD</sub>
