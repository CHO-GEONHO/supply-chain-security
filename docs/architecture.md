# Architecture

Supply Chain Security Pipeline의 전체 아키텍처를 설명합니다.

## 시스템 개요

```
┌─────────────┐     ┌──────────┐     ┌─────────┐     ┌──────────┐     ┌──────────┐
│   Harbor    │────▶│   Syft   │────▶│  Grype  │────▶│ D-Track  │────▶│   Jira   │
│  (Registry) │     │  (SBOM)  │     │  (Scan) │     │ (Vuln DB)│     │(Ticketing)│
└─────────────┘     └──────────┘     └─────────┘     └──────────┘     └──────────┘
       │                                                                      │
       │                                                                      ▼
       │            ┌──────────┐                                    ┌─────────────┐
       └───────────▶│  Cosign  │───────────────────────────────────▶│   Azure ACR │
                    │  (Sign)  │                                    │  (Registry) │
                    └──────────┘                                    └─────────────┘
```

## 컴포넌트 설명

### 1. Harbor (Source Registry)
- 사내 Private Container Registry
- 모든 이미지의 시작점
- Tag Push 이벤트 감지

### 2. CI Daemon (감시자)
- 60초 주기로 Harbor 신규 이미지 감지
- Kubernetes StatefulSet으로 배포
- 이미지 다이제스트 기반 중복 방지

### 3. SBOM 생성 (Syft)
- CycloneDX JSON 포맷
- 패키지 의존성 추출
- 라이선스 정보 수집

### 4. 취약점 스캔 (Grype)
- CVE 데이터베이스 매칭
- Critical/High 우선 필터링
- JSON 리포트 생성

### 5. Dependency-Track
- SBOM 중앙 관리
- 취약점 추적
- 프로젝트별 대시보드

### 6. Jira 통합
- 메인 티켓 자동 생성 (이미지당)
- VULN 서브 티켓 생성 (취약점당)
- 웹훅 기반 상태 동기화

### 7. 이미지 서명 (Cosign)
- 서명 완료된 이미지만 ACR로 전송
- Zero Trust 보안 모델
- 서명 검증 정책 적용

### 8. Azure ACR (Destination Registry)
- 프로덕션 환경 레지스트리
- 서명된 이미지만 저장
- Kubernetes 배포 시 사용

## 데이터 플로우

### 1. 이미지 Push 이벤트
```
Developer → Git Push → CI/CD → Harbor Push
```

### 2. SBOM & 취약점 스캔
```
CI Daemon → Pull Image → Syft → Grype → JSON Report
```

### 3. 취약점 관리
```
JSON Report → D-Track API → Project Update → Vulnerability List
```

### 4. 티켓 생성
```
Vulnerability List → Jira API → Main Ticket → VULN Sub-tickets
```

### 5. 이미지 배포
```
Cosign Sign → ACR Push → Kubernetes Pull → Signature Verify
```

## 보안 고려사항

### 인증 관리
- D-Track: API Key (Secret)
- Jira: Bearer Token (Secret)
- Harbor: Username/Password (Secret)
- ACR: Service Principal (Secret)

### 네트워크
- 모든 API 통신 HTTPS
- Kubernetes Secret으로 자격증명 관리
- Private Endpoint 사용 (가능 시)

## 확장성

### 수평 확장
- CI Daemon: StatefulSet Replicas 증가
- 이미지 범위를 Replica 개수로 샤딩

### 성능 최적화
- SBOM 캐싱 (동일 레이어 재사용)
- 병렬 스캔 (멀티프로세싱)

## 모니터링

### 메트릭
- 스캔 완료 시간
- 발견 취약점 수 (심각도별)
- API 호출 실패율

### 로그
- 각 단계별 로그 수집
- Elasticsearch 연동 (선택)

---

**버전:** 1.0
**마지막 업데이트:** 2026-01-XX
