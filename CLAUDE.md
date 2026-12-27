# ott-ad-targeting

> "티빙에서 광고를 한다면": 시청 로그 → LightGBM 광고 반응(클릭·완주) 점수 → 점수 기준선 이상 시청자에게만 송출하는 서버, 그리고 타겟팅 전후 성과와 피처 중요도 insight.
> OTT Ad Tech 백엔드 면접 준비용 사이드 프로젝트.

---

## ⚠️ 필수 작업 규칙

### 학습 코드는 사용자가 직접 쓴다
- `model/`(Python)과 `serving/`(Kotlin) 코드는 **사용자가 직접 작성**한다. Claude는 이 코드를 만들거나 고치지 않는다.
- Claude는 단계마다 무엇을 왜 만드는지 설명하고, 질문에 답하고, 사용자가 쓴 코드를 리뷰한다.
- Kotlin은 처음이므로 Java와 다른 점을 짚어 준다.
- 설명과 리뷰에는 면접에서 나올 만한 꼬리질문을 함께 적는다.
- 예외: 템플릿·스킬·문서(`docs/`) 같은 프로젝트 셋팅 파일은 사용자가 요청하면 Claude가 작성할 수 있다.
- 사용자가 다니는 회사의 코드·데이터·내부 용어는 쓰지 않는다.

### 작업 흐름
1. 이슈 생성 (`/issue-create`)
2. `feature/{이슈번호}` 브랜치를 `develop`에서 생성
3. `/plan` → `docs/claude/plan/issue/` 아래에 계획 문서 작성 → 사용자 확인
4. 개발 (사용자가 직접)
5. `/pr-create` → `develop` 대상 PR
6. `/pr-iterate` → 리뷰 ↔ 수정 반복 → LGTM → squash merge

### 브랜치·커밋 규칙
- 브랜치명: `feature/{이슈번호}`
- 커밋 메시지: `[#이슈번호] type: 요약` (type: feat, fix, refactor, docs, chore, test)
- 기본 브랜치: `develop` (PR 대상), `main`

---

## 구조

| 디렉터리 | 내용 | 기술 |
|---|---|---|
| `model/` | 합성 시청 로그 생성, LightGBM 학습, 피처 중요도·성과 분석 | Python, LightGBM |
| `serving/` | 광고 요청 → 점수 계산 → 기준선 이상이면 송출 | Kotlin, Spring Boot |
| `docs/` | 설계 문서, 계획(`docs/claude/plan/`), Q&A(`docs/claude/question/`) — **로컬 전용(`.gitignore`), 레포에 올리지 않음** | Markdown |

## 리뷰 관점 (이 프로젝트 공통)
- **데이터 누수**: 서빙 시점에 알 수 없는 값을 피처로 쓰지 않는가, train/test가 시간 기준으로 나뉘는가
- **학습-서빙 피처 일치**: 피처 이름·순서·범주 인코딩이 Python과 Kotlin에서 같은가
- **라벨 정의**: 클릭·완주 라벨 정의가 문서와 코드에서 같은가
- **Kotlin 관용구**: null 안정성(`?`, `!!` 남용), `data class`, 불변(`val`), 확장 함수
- **서빙 성능**: 모델은 기동 시 한 번 로드하는가, 요청 경로에 blocking 호출이 없는가
