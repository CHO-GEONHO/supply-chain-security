# Supply Chain Security Pipeline

## 🎯 프로젝트 개요

CI/CD 파이프라인에 통합된 Supply Chain Security 자동화 시스템

**주요 기능:**
- SBOM(Software Bill of Materials) 자동 생성
- 컨테이너 이미지 취약점 스캔
- Jira 티켓 자동 생성 및 워크플로우 관리
- 이미지 서명을 통한 Zero Trust 배포

## 🏗️ 아키텍처

```
Harbor → Syft(SBOM) → Grype(취약점) → D-Track → Jira → Cosign(서명) → ACR
```

**데이터 플로우:**
1. Harbor에 새 이미지 푸시 감지 (CI 데몬)
2. Syft로 SBOM 생성 (CycloneDX 포맷)
3. Grype로 취약점 스캔
4. Dependency-Track에 SBOM 업로드
5. Jira 티켓 자동 생성 (메인/VULN 티켓)
6. Cosign으로 이미지 서명
7. Azure ACR로 이미지 동기화

## 🛠️ 기술 스택

| 카테고리 | 기술 |
|---------|------|
| SBOM 생성 | Syft, CycloneDX |
| 취약점 스캔 | Grype |
| 이미지 서명 | Cosign |
| 취약점 관리 | Dependency-Track |
| 티켓 관리 | Jira (REST API + Webhook) |
| 컨테이너 레지스트리 | Harbor, Azure ACR |
| 오케스트레이션 | Kubernetes (StatefulSet) |
| 언어 | Python 3.11+ |

## 🔥 문제 해결 과정

자세한 내용은 [docs/problem-solving.md](docs/problem-solving.md) 참고

### 주요 해결 과제
1. D-Track API 연동 시 인증 토큰 만료 이슈
2. Grype 스캔 시 OOM 발생 (대용량 이미지)
3. Jira 웹훅 중복 호출 문제
4. Harbor ↔ ACR 이미지 싱크 실패

## 📊 성과

| 항목 | 수치 |
|------|------|
| 적용 서비스 | XX개 |
| 발견 취약점 | XX건 |
| 자동화율 | XX% |
| 평균 처리 시간 | XX분 |

## 📂 프로젝트 구조

```
supply-chain-security/
├── docs/                    # 문서
│   ├── architecture.md      # 아키텍처 설명
│   ├── problem-solving.md   # 문제 해결 과정
│   ├── workflow-states.md   # Jira 워크플로우
│   └── security-policy.md   # 취약점 대응 정책
│
├── ci-pipeline/             # CI 파이프라인 모듈
│   ├── sbom/               # SBOM 생성
│   ├── vulnerability/      # 취약점 스캔
│   └── signing/            # 이미지 서명
│
├── integrations/            # 외부 시스템 연동
│   ├── dtrack/             # Dependency-Track
│   ├── jira/               # Jira
│   └── harbor/             # Harbor
│
├── daemon/                  # CI 데몬 (60초 주기 감시)
├── k8s/                    # Kubernetes 매니페스트
├── scripts/                # 유틸리티 스크립트
└── examples/               # 샘플 파일
```

## 🚀 Quick Start

```bash
# 환경 설정
cp .env.example .env
vim .env  # API 키 설정

# 파이프라인 테스트
./scripts/test_pipeline.sh

# Kubernetes 배포
kubectl apply -f k8s/
```

## 📖 추가 문서

- [아키텍처 상세](docs/architecture.md)
- [문제 해결 과정](docs/problem-solving.md)
- [Jira 워크플로우](docs/workflow-states.md)
- [보안 정책](docs/security-policy.md)

## 📫 Contact

프로젝트 관련 문의: [Your Email]
