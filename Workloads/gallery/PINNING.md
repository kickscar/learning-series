# Gallery 태그 고정 대상

시리즈 문서와 실습 소스가 Gallery를 main 경로에서 직접 받는 곳의 목록이다. 각 시리즈의 정리 작업(1차 정리 · 2차 리뷰) 때 그 시리즈의 흐름으로 태그 고정을 반영하고, 반영한 행은 지운다. 모두 반영되면 코드를 `Workloads/gallery/` 로 옮긴다(EDITIONS.md §3).

## 고정 방식

```bash
$ git clone --depth 1 --branch gallery-host-v1.0.0 --filter=blob:none --sparse \
    https://github.com/kickscar/learning-series.git
$ cd learning-series
$ git sparse-checkout set Cloud/Workloads/gallery-spring-boot
```

- `--branch {태그}` 로 받으면 main이 바뀌어도 같은 소스를 받는다. 태그 안의 경로는 태그 시점 경로다(EDITIONS.md §8)
- 수강생 저장소로 복사하는 방식(Azure · NCP)은 복사 원본을 태그로 안내하고, 수강생 저장소에 `UPSTREAM` 을 둔다(EDITIONS.md §6)

## 대상 (2026-12-20 조사)

구분: **명령** = 소스를 받는 명령 · 스크립트(태그 고정 필요), **경로** = 경로 언급만(이동 때 갱신), **사용자 소스** = 실습 소스(.tf · UserData · cloud-init). 사용자 소스는 사용자가 직접 고친다.

### AWS Fundamentals — host

| 파일 | 구분 |
|------|------|
| `05 …/01 ELB와 Target Group/UserData.sh` | 사용자 소스 |
| `05 …/04 [실습] Gallery - Auto Scaling Group/UserData.sh` | 사용자 소스 |
| `06 …/04 [실습] Gallery - S3 연동/UserData.sh` | 사용자 소스 |
| `07 …/04 [실습] Gallery - RDS(MariaDB) 연동/UserData.sh` | 사용자 소스 |
| `.claude/draft/05.01 · 05.02 · 06.03 · 07.03` | 명령 |

### Azure Fundamentals — host (09.04는 container)

| 파일 | 구분 |
|------|------|
| `05 …/09 [실습] Gallery - VM Scale Set 적용/cloud-init.yaml` | 사용자 소스 |
| `06 …/05 [실습] Gallery - Blob Storage 연동/cloud-init.yaml` · README | 사용자 소스 · 경로 |
| `07 …/04 [실습] Gallery - MySQL 연동/cloud-init.yaml` · README | 사용자 소스 · 경로 |
| `09 …/04 [실습] Gallery - Container Apps 배포/README.md` | 명령 (container 에디션 태그, `az acr build` 태그를 에디션 버전으로) |
| `README.md`, `.claude/draft/03.04 · 04.07 · 09.04`, `.claude/docs/examples/gallery-lab/ex1 · ex2` | 명령 · 경로 (`workloads` 소문자 경로 정정 포함) |

### NCP Fundamentals — host

| 파일 | 구분 |
|------|------|
| `.claude/draft/03.04 · 04.08 · 05.05 · 06.04 · 07.03` | 명령 (수강생 저장소 복사 원본을 태그로) |
| `.claude/plan/06-object-storage.md`, `.claude/memory/verified-facts.md` | 경로 |

### GCP Fundamentals — host

| 파일 | 구분 |
|------|------|
| `.claude/draft/03.05` | 명령 (GCS에 올리는 jar도 태그에서 빌드, 파일 이름에 버전) |

### Terraform Core — host

| 파일 | 구분 |
|------|------|
| `04 …/templates/user_data.sh.tpl`, `05 …/modules/workload/templates/user_data.sh.tpl`, `07 …/04 · 05 …/user_data.sh.tpl`, `09 …/03 …/user_data.sh.tpl`, `10 …/05 …/infra/modules/workload/templates/user_data.sh.tpl` | 사용자 소스 |
| `.claude/draft/02.06 · 04.04 · 05.03`, `CLAUDE.md`, `.claude/plan/series-hierarchy.md` | 명령 · 경로 |
| gallery-ec2 저장소 | 반영 완료(UPSTREAM, PR #7) |

### Azure IaC with Terraform — host (계획 단계)

| 파일 | 구분 |
|------|------|
| `.claude/plan/series-hierarchy.md`, `.claude/skills/write/gallery/template.md` | 경로 (작성 시작 전 태그 고정 방식으로) |

### System — host · dotnet

| 파일 | 구분 |
|------|------|
| `OS - Linux/.claude/plan/assignments.md` | 경로 (`System/Workloads` → host 태그 경로) |
| `OS - Windows Server` 06 · `Data - Database Engineering` 07.04 | 명령 (publish 산출물을 dotnet 태그에서 생성, 파일 이름에 버전) |

### Container — container

| 파일 | 구분 |
|------|------|
| Docker Core `CLAUDE.md` · `.claude/plan/series-hierarchy.md` · `05-build-optimization.md` | 경로 (이미지는 이미 `dkrcore/gallery:1.0 · 2.0` 고정) |
| Kubernetes Core `06.06` draft · 이관본 · 샘플 | **`2.1` 게시 전 필수**: 실패 시연 태그 `2.1` 을 게시하지 않는 이름(예: `0.0-notfound`)으로 바꾼다 |
| Cloud Native `.claude/plan/series-hierarchy.md` · `08-gitops-release.md` | 경로 |
| gallery-eks 저장소 | 반영 진행(container v2.0.0 교체, PR #28) |
