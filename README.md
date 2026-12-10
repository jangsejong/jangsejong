<div align="center">

# 👋 Sejong Jang (Toma)

**AIA / Artificial Intelligence @ 시너지온 기업부설연구소 TSP팀**

Building **On-Premise LLM Systems · RAG Pipelines · Agentic Development**

온프레미스 환경에서 **LLM 서비스를 설계하고 운영 배포**합니다.<br>
수집(ETL)부터 데이터셋 생성, RAG, 온디바이스 AI까지 **AI 서비스 전 주기**를 다룹니다.

</div>

---

## 🧠 About Me

- **폐쇄망 RAG 챗봇** 설계 → 구축 → 배포·운영 (외교부)
- **AI 자율제조 국책 R&D** (주관기관): 절단조건 최적화·결함 검출 AI 모델, 학습 데이터셋 설계·구축
- **FastAPI + React/Next.js + PostgreSQL/Qdrant** 기반 SaaS·업무 플랫폼 풀스택 개발 (프로젝트 관리 플랫폼, 큐레이션 SaaS)
- **생성형 AI POC**: AI 롤플레이 트레이닝 — 음성 합성, 발음 명료도(GOP) 분석, 루브릭 자동평가
- **온디바이스 AI**: Flutter + Gemma 온디바이스 추론 (LiteRT)
- **AI 데이터 파이프라인**: 멀티소스 수집·정제 → PDF→QnA 데이터셋 생성 → LLM Judge 평가
- **보안 자동화**: 보안 점검·조치 자동화 플랫폼
- **Claude Code 기반 Agentic 개발 환경** 구축 (멀티에이전트 리뷰·훅·자동화), **MCP 서버 오픈소스 공개** (tistory-mcp · PyPI)

---

## ⚙️ Tech Stack

**Programming**

<img src="assets/badges/python.svg"/> <img src="assets/badges/typescript.svg"/> <img src="assets/badges/dart.svg"/> <img src="assets/badges/java.svg"/> <img src="assets/badges/powershell.svg"/>

**AI / LLM**

<img src="assets/badges/ollama.svg"/> <img src="assets/badges/gemma.svg"/> <img src="assets/badges/hugging-face.svg"/> <img src="assets/badges/claude.svg"/> <img src="assets/badges/mcp.svg"/> <img src="assets/badges/pytorch.svg"/> <img src="assets/badges/tensorflow.svg"/> <img src="assets/badges/scikit-learn.svg"/> <img src="assets/badges/langchain.svg"/> <img src="assets/badges/langgraph.svg"/> <img src="assets/badges/vllm.svg"/> <img src="assets/badges/machine-learning.svg"/> <img src="assets/badges/rag-bge-m3-bm25-rrf.svg"/>

**Backend / Frontend**

<img src="assets/badges/fastapi.svg"/> <img src="assets/badges/spring-boot.svg"/> <img src="assets/badges/next-js.svg"/> <img src="assets/badges/react.svg"/> <img src="assets/badges/vite.svg"/> <img src="assets/badges/tailwind-css.svg"/> <img src="assets/badges/shadcn-ui.svg"/> <img src="assets/badges/vue-js.svg"/> <img src="assets/badges/flutter.svg"/> <img src="assets/badges/pyside6.svg"/> 

**Data**

<img src="assets/badges/postgresql.svg"/> <img src="assets/badges/qdrant.svg"/> <img src="assets/badges/sqlite.svg"/> <img src="assets/badges/bigquery.svg"/> <img src="assets/badges/apache-spark.svg"/> <img src="assets/badges/apache-airflow.svg"/> <img src="assets/badges/redis.svg"/> <img src="assets/badges/celery.svg"/>

**DevOps / Infra**

<img src="assets/badges/docker.svg"/> <img src="assets/badges/kubernetes.svg"/> <img src="assets/badges/k3s.svg"/> <img src="assets/badges/grafana.svg"/> <img src="assets/badges/mlflow.svg"/> <img src="assets/badges/dvc.svg"/> <img src="assets/badges/linux-wsl2.svg"/>

---

## 🚀 Featured Projects (2027)

> 현재 소속에서 수행 중인 프로젝트와 개인 오픈소스(tistory-mcp)입니다. 업무 프로젝트는 특성상 대부분 private 저장소이며, 내용은 일반화해 소개합니다. 문의 주시면 소개 가능한 범위에서 설명드립니다.

| 프로젝트 | 소개 | 핵심 기술 | 상태 |
|---|---|---|---|
| **프로젝트 관리 플랫폼** | 모듈형 프로젝트 관리 웹 플랫폼 — 설치 환경별 기능 모듈 구성, 전자서명 기반 라이선스 | FastAPI · React(Vite) · PostgreSQL | 🏗 개발 중 |
| **온디바이스 접근성 도우미** | 온디바이스 AI 스마트폰 접근성 도우미 — 앱 자동 분류 큰글씨 런처·음성 명령 실행·생활 루틴 추천 | Flutter · Gemma 4 E2B on-device · LiteRT-LM | ✅ 완료 |
| **AI 위험 판별 서비스** | 다중 신호 기반 위험 판별 PWA — 예방·탐지·사후 대응 단계별 안내 | Next.js 15 · FastAPI · Spring Boot · GCP Cloud Run | ✅ 완료 |
| **큐레이션 SaaS** | 다중 소스 일일 자동 수집 + 시맨틱 임베딩 매칭 큐레이션 | FastAPI · Next.js 15 · PostgreSQL · Qdrant | ✅ 운영 |
| **qna-dataset-generator** | PDF→QnA 데이터셋 다단계 파이프라인 — 시맨틱 청킹, LLM Judge 평가, ROUGE 중복·과복사 검증, 멀티호스트 GPU 병렬 | Python · Ollama · pdfplumber | ✅ 완료 |
| **AI 코딩 사용량 대시보드** | Claude Code 토큰 사용량 대시보드 — 로컬 JSONL 로그 파싱 기반 증분 수집·멱등 적재·시각화 | FastAPI · PostgreSQL · Grafana | ✅ 완료 |
| [**tistory-mcp**](https://github.com/jangsejong/tistory-mcp) | 티스토리 블로그 운영을 AI 클라이언트의 MCP 도구로 노출 — 세션 기반 API 어댑터, 마크다운→HTML 변환, 발행 안전 게이트(비공개 기본·삭제 확인·호출 상한), PyPI 배포(`uvx tistory-mcp`) | Python · MCP SDK · httpx · Playwright | ✅ v0.2.0 · 공개 · PyPI |
| **WSL2 디스크 회수 도구** | WSL2 가상디스크 용량 회수 자동화 — 부팅 없는 fstrim, 기본 dry-run, 볼륨 삭제 경로 없음 | PowerShell · Pester | ✅ v0.3.2 |
| **AI Usage Hub** | 조직 AI/LLM 사용량 통합 모니터링 — 2계층 수집(Admin API + LiteLLM 게이트웨이), Shadow AI 가시화, 인원 단위 비용 집계 | FastAPI · Next.js · LiteLLM | 🧪 POC |

이 외에도 **신규 솔루션 기획·설계**, **문서 작성 자동화**, **원격 인프라 구성** 등 기획·자동화 작업을 병행합니다.

---

## 💼 Career Projects

| 프로젝트 | 수행 내용 | 분야 |
|---|---|---|
| **자율제조 기반 조선용 알루미늄 초후판 고품질·고효율 절단시스템 개발** (2026~) | 국책 R&D 과제(주관기관) — 절단 공정 수준 진단, 합금·두께·형상별 AI 학습 데이터셋 설계·구축, **절단조건 최적화·결함 검출 AI 모델 개발**, 탄소배출 분석·통합 운영 플랫폼 개발, 실증 인프라 구축·운영 및 M&V 검증 | AI · 자율제조 R&D |
| **외교부 폐쇄망 RAG 챗봇** (2026) | 외교부 폐쇄망 환경에 단일 Docker 컨테이너 RAG 챗봇을 **설계·구축하고 배포·운영** — 하이브리드 검색(bge-m3 + 형태소 BM25 + RRF), PII 필터·안전 게이트, 출처 하이라이트 (FastAPI · Ollama(Gemma) · Vue 3) | LLM · RAG |
| **교보생명 AI 롤플레이 트레이닝** (2026) | 교보생명을 고객사로, AI 가상 상대 롤플레이 트레이닝 **POC 개발** — 루브릭 자동평가, 발음 명료도(GOP) 분석, 문서 기반 사실검증 (Next.js · Ollama · wav2vec2 · CosyVoice2) | Generative AI · POC |
| **지방재정 지능화 서비스 구축사업** (2025) | 과기정통부·NIA 초거대 AI 서비스 개발 지원사업 공공과제(한국지역정보개발원 발주 · 행정안전부 협력) — 지방재정정책지원시스템 '정책도움e' 생성형 AI 서비스의 기반이 되는 **지방재정 데이터 ETL 파이프라인 구축 및 DB 설계·마이그레이션** 수행 | AI · Data Engineering |
| **글로벌 가상피팅 커뮤니티 플랫폼 구축 연구과제** (2024) | 중소기업기술정보진흥원(TIPA) R&D 과제 — 2D/3D Hybrid Virtual Try-on 엔진 개발을 통한 글로벌 가상피팅 커뮤니티 플랫폼 구축, **연구원으로 참여** | Computer Vision · R&D |
| **대상(주) 시장 데이터 대시보드** (2024) | 청정원·종가 브랜드의 식품기업 대상(주)을 고객사로, 시장·커머스 데이터를 **매주 크롤링·정제하여 대시보드로 제공** | Data Pipeline |
| **바노바기 마케팅 데이터 분석** (2024) | 성형외과에서 출발해 화장품 브랜드로 확장한 메디컬 뷰티 그룹 바노바기의 **마케팅 데이터 분석** 수행 | Marketing Analytics |
| **SPC 생성형 AI 신제품 개발 플랫폼 'SGPD'** (2023) | 시장 트렌드 빅데이터 분석에 ChatGPT·Stable Diffusion을 결합, 키워드 입력만으로 제품 아이디어·설명·샘플 이미지를 생성하는 플랫폼(SPC삼립 베이커리 부문 우선 도입) — **프로토타입 개발** | Generative AI |
| **베트남 Korea IT School(KITS) 사업** (2022) | NIPA(정보통신산업진흥원)의 베트남 현지 SW 개발자 양성 프로그램 'Korea IT School' — **PM으로 사업 수행 관리** | Global ICT · PM |
| **AI 알고리즘 개발자 전환** (2021) | K-디지털 트레이닝 이수를 계기로 **AI 알고리즘 개발자로 전환** — 이후 AI/LLM 프로젝트 수행 | Career Transition · AI/ML |
| **사내 프로젝트 개발** (~2020) | **Python 개발자**로 다수 사내 프로젝트 개발 참여 | Python Development |

---

## 🎯 Current Focus

- **On-Premise LLM 서비스** — RAG, 서빙, 오프라인 패키징·배포
- **On-Device AI** — Gemma 4 + LiteRT, 저사양 기기 안정 추론
- **Agentic Development** — Claude Code 멀티에이전트 워크플로, 자동 코드리뷰, MCP 서버 개발
- **AI 데이터 파이프라인** — 수집 → 정제 → 데이터셋 생성 → LLM 평가

---

## 📝 Writing

- [티스토리 블로그를 AI 와 함께 쓰기 — 비공식 MCP 서버 tistory-mcp 를 공개합니다](https://hcmvietnam.tistory.com/98) (2026-10)
- [Claude Code 6개월 써보고 정리한, Claude 잘 쓰는 법 (CLAUDE.md·훅·메모리·검증)](https://hcmvietnam.tistory.com/94) (2026-10)
- [Claude Opus 5.5 vs Fable 5.1, 그래서 뭘 써야 할까?](https://hcmvietnam.tistory.com/93) (2026-10)
- [Claude MCP 생태계 정리: AI 개발자를 위한 필수 MCP 추천](https://hcmvietnam.tistory.com/92) (2026-10)
- Blog : https://hcmvietnam.tistory.com

---

## 📫 Contact

GitHub : https://github.com/jangsejong<br>
Email : sjjang@synergion.com<br>
Phone : 010-8931-이육구일

---

<div align="center">

⭐ **Building the future with AI & Data**

</div>

<!--
Changelog
### v2.12.5 (2026-12-10)
- Data에 Apache Airflow 배지 추가

### v2.12.4 (2026-12-10)
- Data에 Apache Spark 배지 추가
- DevOps / Infra의 Kubernetes(k3s) 배지를 Kubernetes(k8s)·K3s 두 개로 분리

### v2.12.3 (2026-12-10)
- Tech Stack에 DevOps / Infra 묶음 분리(Docker·Kubernetes·Grafana·MLflow·DVC·Linux), 기존 Data / Infra는 Data로 변경

### v2.12.2 (2026-12-10)
- Tech Stack AI / LLM에 TensorFlow·Machine Learning 배지 추가

### v2.12.1 (2026-12-10)
- Tech Stack AI / LLM에 LangChain·LangGraph·vLLM 배지 추가

### v2.12.0 (2026-12-10)
- Tech Stack 배지 14종 추가(실사용 의존성 기준): Java·PowerShell, MCP·PyTorch·scikit-learn, Spring Boot·Vite·Tailwind CSS·shadcn/ui·PySide6, Redis·Celery·MLflow·DVC (저장소 내 SVG)

### v2.11.0 (2026-12-10)
- About Me를 주요 작업 기준으로 갱신 — 폐쇄망 RAG 챗봇 배포·운영, 국책 R&D, 업무 플랫폼 풀스택, 생성형 AI POC, MCP 오픈소스 공개 반영

### v2.10.0 (2026-12-10)
- Featured Projects 제목을 2027로 변경
- RAG 챗봇(외교부 폐쇄망 배포·운영)·AI 롤플레이 트레이닝(교보생명)을 Featured에서 Career Projects로 이동

### v2.9.1 (2026-12-10)
- Career Projects 국책 R&D 과제의 수행 내용(주관기관 담당 기술) 추가

### v2.9.0 (2026-12-10)
- 배지 이미지를 저장소 내 SVG(assets/badges)로 전환 — 외부 이미지 프록시가 막힌 네트워크에서 엑스박스로 보이던 문제 해결
- Career Projects에 국책 R&D 과제명 추가, Featured Projects에 프로젝트 관리 플랫폼 추가
- 비공개 저장소명 2건을 일반명으로 변경, 안내문에 개인 오픈소스 구분 표기

### v2.8.0 (2026-12-10)
- Writing 섹션에 블로그 글 3건 추가(tistory-mcp 공개 글, Claude 모델 비교, MCP 생태계 정리)
- tistory-mcp PyPI 발행 반영(`uvx tistory-mcp`), wslim 상태 v0.3.2로 갱신
- 사용량 대시보드 상태 운영 → 완료로 정정, Tech Stack에 React 배지 추가

### v2.7.0 (2026-10-27)
- tistory-mcp 공개 저장소 링크 추가(Public 전환), 상태 v0.2.0, 설명에 티스토리 명시

### v2.6.0 (2026-10-16)
- Featured Projects·About Me·헤더 문구를 대외비 기준으로 일반화 — 고객 유형·도메인·공모전·국책과제·팀명 표기 제거, 프로젝트명 일반화, 내부 산출물 수치 제거
- 📝 Writing 섹션 추가: 블로그 글 「Claude Code 6개월 써보고 정리한, Claude 잘 쓰는 법」 링크와 블로그 주소

### v2.5.0 (2026-09-17)
- Featured Projects에 tistory-mcp·wslim 등 3종 추가
- 저장소 링크 2건 제거 — 비공개로 전환되어 방문자에게 404였음
- 상태 표기 정정, Current Focus에 MCP 서버 개발 추가

### v2.4.0 (2026-08-24)
- 공개 저장소 링크 추가, 설명 보강, 상태 갱신

### v2.3.0 (2026-07-13)
- Career Projects에 TIPA 가상피팅 연구과제(2024, 2D/3D Hybrid Virtual Try-on, 연구원 참여) 추가
- 현재 소속(시너지온 기업부설연구소 TSP팀) 헤더·Featured Projects 안내문에 반영

### v2.2.0 (2026-07-13)
- Career Projects에 커리어 타임라인 3행 추가: 베트남 KITS 사업 PM(2022), K-디지털 트레이닝→AI 개발자 전환(2021), Python 개발자 사내 프로젝트(~2020)
- 표를 연도 내림차순으로 정렬

### v2.1.0 (2026-07-13)
- Career Projects 섹션 추가: 지방재정 지능화(ETL/DB), SPC SGPD 프로토타입, 대상(주) 크롤링 대시보드, 바노바기 마케팅 분석 (공개 뉴스 기반 맥락 보강)

### v2.0.0 (2026-07-13)
- 프로필 전면 개편: 2026 프로젝트 포트폴리오 반영 (RAG/온디바이스/SaaS/보안/데이터 파이프라인)
- 깨진 GitHub Stats 카드(YOUR_VERCEL_DOMAIN 플레이스홀더) → ghchart + streak-stats로 교체
- Tech Stack 배지 실사용 스택 기준 갱신 (Ollama/Gemma/FastAPI/Next.js/Flutter/Qdrant/k3s)
-->
