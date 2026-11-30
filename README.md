# new-migration

lms-dev 브랜치에서 개발용 DB 마이그레이션 파일을 새로 만드는 Claude 스킬입니다. 사내 LMS의 협업자용 개발 환경(lms-dev 브랜치)에서 씁니다. 협업자의 에이전트가 개발 DB와 lms-dev 브랜치 안에서만 작업하도록 만든 스킬 3개 가운데 하나입니다.

## 하는 일

시작하기 전에 코드 안의 고정 데이터(목업)로 충분한지 사용자에게 묻고 새 테이블이 필요할 때만 진행합니다.

1. 다음 번호 찾기: lms-dev, 작업 트리, 열린 PR 제목에서 이미 쓰인 번호를 모아 1000번대의 다음 번호 결정. 운영 마이그레이션과 번호가 겹치지 않음
2. 파일 만들기: 행 단위 보안(RLS) 정책과 권한 부여(grant)를 같은 파일에 작성. 기존 테이블이나 함수에 변경이 필요하면 새 테이블이나 새 함수로 작성
3. 확인과 타입 추가: 권한 검사 스크립트 실행, 새 테이블의 타입 추가, 타입 검사
4. 번호 선점: 다른 협업자와 번호가 겹치지 않도록 그 번호를 제목에 넣은 초안 PR을 바로 열자고 제안

## 설치

LMS 개발 환경 저장소의 루트에서 실행합니다.

```
git clone https://github.com/studio-js/new-migration.git .claude/skills/new-migration
```

## 쓰는 법

```
/new-migration <주제>
```

사람이 명령으로 실행할 때만 동작합니다(`disable-model-invocation: true`).

## 파일 구성

| 경로 | 내용 |
|---|---|
| `SKILL.md` | 스킬 본문(51줄) |

## 요구 사항

- LMS 개발 환경 저장소. 스킬이 그 저장소의 폴더 구조와 스크립트에 맞춰져 있어서 다른 저장소에서는 그대로 쓸 수 없습니다.

## 관련 스킬

- [dev-db-apply](https://github.com/studio-js/dev-db-apply): 병합된 마이그레이션을 개발 DB에 적용
- [pr-check](https://github.com/studio-js/pr-check): 초안 PR 전 검사와 PR 본문 작성

## 라이선스

MIT License입니다. 전문은 `LICENSE` 에 있습니다.
