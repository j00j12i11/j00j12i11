# 장지인 — AI 에이전트를 개발 주체로 쓰는 백엔드 개발자

Java/Spring 백엔드와 Kubernetes/GitOps 인프라를 다루며,
**AI 에이전트가 코드를 쓰고 사람이 정의·검증·판단하는 개발 방식**을 실제 프로젝트에서 운영합니다.

## How I work

- **정의** — 문제와 기술 리스크를 사람이 정의하고, 작업을 Issue → Branch → PR → CI 단위로 나눕니다.
- **구현** — AI 에이전트(Claude·Codex)가 합의된 요구사항과 완료 조건에 따라 구현·테스트·리팩터링을 수행합니다.
- **검증** — 결과는 육안 검토가 아니라 테스트·CI·자동 품질 게이트로 통제합니다. "AI가 짰으니 믿는다"가 아니라 **"검증되니 채택한다"**.
- **기록** — 의사결정은 ADR·결정 로그로 남겨 협업의 근간이 흔들리지 않게 합니다.

## Projects

| 프로젝트 | 무엇을 | 내 역할 · 기술 |
|---|---|---|
| [TripLog](https://github.com/jiinsuwan/triplog) | 여행 사진 EXIF 기반 여정 기록 웹 서비스 — **AI 에이전트 기반 2인 협업 개발** | log·core 트랙 담당, 협업 방법론 설계 · Spring Boot, JWT, Vue 3 |
| [도란채](https://github.com/paas-able/Doranchae) | 시니어 커뮤니티 (K-PaaS 공모전, 4인) | **인프라/CI-CD 전담** — NKS(K8s)·ArgoCD·GitOps 파이프라인 설계, svc-user 인증(Spring Security·JWT) |
| [PlanP](https://github.com/j00j12i11/planp) | P 성향 사용자를 위한 iOS 일정 앱 (1인 개발) | AI 멀티에이전트 파이프라인 설계, 검증 4종 자동 품질 게이트 · SwiftUI, WidgetKit |
| [Food In Eye](https://github.com/Food-in-Eye/FOOD-IN-EYE_server) | 시선 추적 데이터로 판매자 인사이트를 제공하는 음식 주문 서비스 (졸업프로젝트, 4인) | 팀 개발 리더, 서버 아키텍처 설계 · FastAPI, MongoDB, Docker, AWS |

## Stack

- **Backend** — Java·Spring Boot, Kotlin, Python·FastAPI
- **Infra/DevOps** — Kubernetes, ArgoCD, GitHub Actions, Docker, AWS, NHN Cloud, Nginx
- **DB** — MySQL, MongoDB

## Background

- 사이버보안 전공 — **보안은 개인의 주의력이 아니라 자동화된 구조로 막아야 한다**고 생각합니다. CI/CD를 직접 설계해 본 경험이 공급망 보안·DevSecOps에 대한 문제의식으로 이어졌습니다.
- 삼성청년SW아카데미(SSAFY) 15기 재학 중 (Java 트랙)
- 논문 공동저자 — 시선 추적 기반 모바일 커머스 사용자 분석 (JDCS Vol.24 No.5, 2023)

## Links

- 📝 기술 블로그: https://j00j12i11.github.io
