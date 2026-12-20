# Gallery 에디션

Gallery는 System · Cloud · Container 시리즈가 함께 사용하는 실습 앱이다. 비즈니스(사양)는 하나로 유지하고, 실행 기반(런타임 계열)마다 필요한 기능만 담은 에디션을 따로 둔다. 에디션은 코드를 공유하지 않는 독립 프로젝트이고, 같은 사양과 인수 시나리오를 통과한다.

## 1. 사양 (spec)

모든 에디션이 지키는 계약이다. 사양이 바뀌면 `spec-v{N}` 을 올리고 모든 에디션에 이식한다.

| 항목 | 내용 |
|------|------|
| 기능 | 이미지 등록(설명 포함) · 목록 조회 · 삭제. 재시작 · 교체 후 데이터 유지 |
| 데이터 | `item` 테이블(`spec/schema.sql`). 업로드 파일은 저장소 어댑터에 저장 |
| 화면 · 경로 | `GET /` 목록 화면, `POST /new` 업로드(multipart), `GET /{id}/delete` 삭제 |
| 포트 | `8080` |
| 상태 확인 | `/actuator/health/liveness` · `/actuator/health/readiness` (container), `/health` (dotnet: 동등 경로) |
| 설정 계약 | DB 주소 · 계정, 저장소 유형 · 경로를 환경 변수로 지정(`spec/contract.md`) |
| 화면 표시 | 푸터에 호스트 식별자(hostname)와 버전 |
| 인수 시나리오 | `spec/scenario.sh` — 등록 → 조회 → 삭제 → 재조회 → 재시작 후 유지 |

## 2. 에디션

| 에디션 | 실행 기반 | 소비 시리즈 | 포함 | 제외 |
|------|------|------|------|------|
| `host` | JVM · 리눅스 VM (systemd) | System(Linux · Data 07.03), Cloud(AWS · Azure · NCP · GCP Fundamentals, Terraform Core) | 파일 · journal 로그(`logfile` 프로필), 저장소 어댑터 local · S3 · Azure Blob · NCP Object, H2 · MariaDB/MySQL | Dockerfile, 컨테이너 전용 설정 |
| `container` | 컨테이너 이미지 · Kubernetes | Docker Core, Kubernetes Core, Cloud Native, Azure Fundamentals 09 | stdout(JSON) 로그, 환경 변수 설정, Probe, 비root(UID 10001), Dockerfile(Gallery 형식), 저장소 어댑터 local · S3. (v2.1~) Micrometer 메트릭 | `logfile` 프로필, Azure Blob · NCP 어댑터 |
| `dotnet` | ASP.NET Core · Windows Server(IIS) | System(Windows Server 06, Data 07.04) | Dapper, Provider · ConnectionString, IIS `web.config` | — |

## 3. 저장소 배치 (learning-series)

목표 배치다. 지금은 첫 태그를 기존 위치에 붙였고, 시리즈 문서를 태그 고정으로 바꾼 뒤 이 배치로 옮긴다(태그 안의 옛 경로는 그대로 유지되므로 이미 나간 문서가 깨지지 않는다).

```text
Workloads/gallery/
├── spec/                 schema.sql · contract.md · scenario.sh
├── host/                 Spring Boot
├── container/            Spring Boot (Dockerfile)
├── dotnet/               ASP.NET Core
├── EDITIONS.md           이 문서
└── CHANGELOG.md          사양 · 에디션 변경 이력
```

| 에디션 | 현재 위치 (이동 전) |
|------|------|
| `host` | `Cloud/Workloads/gallery-spring-boot` |
| `container` | `Container/Workloads/gallery-spring-boot` |
| `dotnet` | `Cloud/Workloads/gallery-asp-dotnet` |

## 4. 버전 · 태그

| 대상 | 규칙 |
|------|------|
| 사양 | `spec-v{N}` (비즈니스 변경 시) |
| 에디션 소스 | git 태그 `gallery-{에디션}-v{x.y.z}`. 만든 태그는 옮기지 않는다 |
| 시리즈 소비 | 문서는 태그를 고정해 받는다. `git clone --branch gallery-host-v1.0.0 --depth 1 --filter=blob:none --sparse {repo}` |
| 공개 이미지 | `dkrcore/gallery:{x.y}` 는 `container` 태그에서만 빌드 · 게시. 재빌드 · 태그 이동 금지. 다중 아키텍처(amd64 · arm64), OCI 레이블(source · revision · version) |
| 실패 시연용 태그 | 게시하지 않는 이름을 쓴다(예: `0.0-notfound`) |

## 5. 레지스트리

| 레지스트리 | 역할 | 이름 · 태그 |
|------|------|------|
| Docker Hub `dkrcore/gallery` | 기준(공개) | `{x.y}` |
| ECR · ACR · Artifact Registry | 수강생 계정으로 이전 | 시리즈 네이밍 규칙. 태그는 원본 태그 유지. 다이제스트를 유지하는 복사(`docker buildx imagetools create` · `crane copy`) 후 다이제스트 대조 |
| CI 빌드 실습 저장소(gallery-eks 등) | 실습 저장소가 관리 | 커밋 SHA 태그. `UPSTREAM` 에 출처 에디션 기록 |
| jar · publish 산출물(GCS · IIS 배포) | 에디션 태그에서 생성 | 파일 이름에 버전 (`gallery-host-1.0.0.jar`) |

## 6. 실습 저장소의 출처 기록

gallery-ec2 · gallery-eks · 수강생 템플릿 저장소는 루트에 `UPSTREAM` 을 둔다.

```text
gallery: container@v2.0.0
local-changes: (없음 | 목록과 이유)
```

## 7. 변경 절차

1. 사양 변경이 필요하면 `spec/` 과 CHANGELOG를 먼저 고친다
2. 에디션마다 이식 PR을 낸다. 인수 시나리오 통과 결과를 PR에 남긴다
3. 병합 후 에디션 태그를 만든다. `container` 는 태그에서 이미지를 게시한다
4. 시리즈 문서는 필요한 시점에 고정 태그를 올린다(이미 끝난 강의는 그대로 둔다)

## 8. 태그 목록

| 태그 | 커밋 | 소스 경로 (태그 시점) | 산출물 |
|------|------|------|------|
| `gallery-host-v1.0.0` | `96ab3d2` (2026-10-20) | `Cloud/Workloads/gallery-spring-boot` | — |
| `gallery-dotnet-v1.0.0` | `31d3548` (2026-10-19) | `Cloud/Workloads/gallery-asp-dotnet` | — |
| `gallery-container-v1.0.0` | `0a74197` (2026-10-23) | `Container/Docker Core/08 Docker Compose/06 [실습] Gallery - Compose 전환/gallery` | `dkrcore/gallery:1.0` |
| `gallery-container-v2.0.0` | `2a412e1` (2026-10-28) | `Container/Workloads/gallery-spring-boot` | `dkrcore/gallery:2.0` |

첫 태그는 2026-12-20에 그때까지 강의에서 사용한 상태 그대로 붙였다.
