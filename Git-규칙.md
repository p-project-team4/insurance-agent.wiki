# Git 규칙

## 브랜치

| 브랜치 | 용도 |
| --- | --- |
| `main` | 안정 버전·최종 제출용 |
| `develop` | 기본 브랜치. 개발·통합 |
| `feature/번호-이름`, `fix/번호-이름`, `chore/번호-이름` | 이슈 하나당 하나. 최신 `develop`에서 만든다 |

`main`, `develop`에는 직접 푸시나 강제 푸시를 하지 않습니다.

## 작업 순서

1. **이슈 만들기**: Feature / Bug / Chore 템플릿 중 하나로 만들고 담당자를 지정합니다. 유형 라벨(`enhancement`, `bug`, `chore`)과 영역 라벨(`frontend`, `backend`, `agent`)을 붙입니다.
2. **브랜치 만들기**
   ```bash
   git switch develop
   git pull
   git switch -c feature/12-search
   ```
3. **커밋**: `feat(backend): ...`, `fix(frontend): ...`, `docs: ...`처럼 유형(영역): 내용 형식으로 씁니다.
4. **PR 열기**: 대상은 `develop`. 본문에 이슈를 완료하면 `Closes #12`, 후속 작업이 남으면 `Refs #12`를 적습니다. PR 템플릿을 채웁니다.
5. **리뷰**: 팀원 1명 이상 승인을 받습니다.
6. **머지**: **Squash and merge**. 머지된 브랜치는 자동 삭제됩니다.

안정 버전을 `main`에 올릴 때는 `develop` → `main` PR을 열고 **Create a merge commit**으로 반영합니다.

## 참고

- 비공개 저장소일 때는 Free 요금제라 브랜치 보호를 걸 수 없어 팀 규칙으로 운영했습니다. 이제 공개 저장소라 Free 요금제에서도 **Settings → Branches**에서 `main`·`develop`에 PR과 승인 1건을 요구하도록 설정할 수 있습니다.
- PR이 열리면 Discord 채널로 알림이 옵니다. 설정 방법은 [README](https://github.com/p-project-team4/insurance-agent/tree/develop#discord-pr-알림-설정)에 있습니다.
