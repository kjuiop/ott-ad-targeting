---
name: pr-review
description: 현재 브랜치의 열린 PR을 리뷰하고 코멘트를 등록합니다
---

현재 브랜치의 열린 PR을 찾아 코드 리뷰를 작성합니다.
이 프로젝트는 면접 준비용이라, 코멘트는 **무엇이 문제인지와 왜 문제인지**를 설명하고, 필요하면 관련 면접 꼬리질문을 한 줄 덧붙입니다.

다음 순서로 진행하세요:

1. 현재 브랜치의 PR 번호를 확인합니다:
   ```
   gh pr view --json number,title,body,url
   ```

2. PR의 변경 diff를 가져옵니다:
   ```
   gh pr diff
   ```

3. 변경된 파일 목록을 확인합니다:
   ```
   gh pr view --json files
   ```

4. 아래 관점에서 리뷰를 수행합니다:
   - **데이터 누수**: 서빙 시점에 알 수 없는 값을 피처로 쓰는지, train/test가 시간 기준으로 나뉘는지
   - **학습-서빙 피처 일치**: 피처 이름·순서·범주 인코딩이 Python과 Kotlin에서 같은지
   - **라벨·지표**: 라벨 정의가 문서와 같은지, 불균형 데이터에 맞는 지표(AUC, PR-AUC, logloss)를 쓰는지
   - **Kotlin 관용구**: null 안정성(`!!` 남용, 플랫폼 타입), `val`/불변 컬렉션, `data class`, Java식 코드가 남아 있는지
   - **에러 처리**: 모델 로딩 실패, 잘못된 요청 값, 예외 누락
   - **성능**: 요청마다 모델을 다시 읽는지, 요청 경로의 blocking 호출, 불필요한 객체 생성
   - **테스트**: 누락된 테스트 케이스, 경계값(기준선 바로 위/아래 점수) 검증
   - **코드 컨벤션**: 네이밍, 패키지 구조

5. PR에 이미 달린 **기존 코멘트**를 가져와 중복을 방지합니다:
   ```
   gh api repos/{owner}/{repo}/pulls/{pr_number}/comments --jq '[.[] | {path: .path, line: .line, body: .body}]'
   gh api repos/{owner}/{repo}/issues/{pr_number}/comments --jq '[.[] | {body: .body}]'
   ```
   - 기존 코멘트와 **동일하거나 유사한 지적**은 등록하지 않습니다

6. 리뷰 코멘트를 **라인별로** PR에 등록합니다:
   - 전체 요약 댓글 하나로 올리지 않고, 지적 사항마다 해당 파일·라인에 직접 코멘트를 답니다
   - PR의 최신 커밋 SHA를 먼저 확인합니다:
     ```
     gh pr view --json commits --jq '.commits[-1].oid'
     ```
   - 라인 코멘트는 GitHub REST API로 등록합니다:
     ```
     gh api repos/{owner}/{repo}/pulls/{pr_number}/comments \
       --method POST \
       --field body="🤖 Claude Review

코멘트 내용" \
       --field commit_id="<커밋 SHA>" \
       --field path="파일 경로" \
       --field line=<라인 번호> \
       --field side="RIGHT"
     ```
   - `owner`와 `repo`는 `gh repo view --json owner,name`으로 확인합니다
   - `line`은 diff 기준 **변경된 라인(+줄)**의 번호를 사용합니다
   - 지적할 라인이 없는 종합 의견은 PR review comment로 남깁니다:
     ```
     gh pr review --comment --body "🤖 Claude Review

..."
     ```

7. 리뷰 결과를 처리합니다:
   - **새로 등록한 코멘트가 0개**이면 → PR에 LGTM 코멘트를 등록합니다:
     ```
     gh api repos/{owner}/{repo}/issues/{pr_number}/comments \
       --method POST \
       --field body="🤖 Claude Review — LGTM ✅

새로 발견된 이슈가 없습니다. 머지 가능합니다."
     ```
   - **새로 등록한 코멘트가 1개 이상**이면 → 수정 필요 항목 목록을 출력합니다.
   - 중복으로 건너뛴 항목도 함께 요약합니다.

주의사항:
- 열린 PR이 없으면 안내 메시지 출력 후 중단
- 코드를 직접 수정하지 않음 — 리뷰 코멘트만 작성
- 댓글 하나로 묶어서 올리지 않음 — 반드시 지적 사항별로 해당 라인에 개별 코멘트 등록
- **사용자에게 확인을 요청하지 않음** — 리뷰 코멘트 등록 전 별도 승인 없이 바로 진행합니다
