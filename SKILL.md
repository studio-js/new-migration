---
name: new-migration
description: lms-dev 에 새 1000번대 마이그레이션 파일을 만든다. 번호 정하기, RLS·grant, 타입 손추가까지. 사람이 /new-migration <주제> 로 부를 때만 쓴다.
disable-model-invocation: true
---

# /new-migration <주제>

AGENTS.md §3.1 을 따른다. 먼저 목업(코드 안 고정 데이터)으로 충분한지 사용자에게 한 번 묻고, 표가 꼭 필요할 때만 진행한다.

## 1. 다음 번호 찾기

1. `git fetch origin lms-dev`
2. 이미 쓰인 번호를 모은다. 세 곳을 모두 본다.
   - lms-dev: `git ls-tree --name-only origin/lms-dev supabase/migrations/`
   - 내 작업 트리: `supabase/migrations/` 의 파일 이름
   - 열린 PR 제목의 `(마이그 1xxx)`: `gh pr list --repo <owner>/<repo> --base lms-dev --state open --json number,title`
3. 1000 이상 번호 가운데 최댓값 + 1 이 다음 번호다. 하나도 없으면 1001.

## 2. 파일 만들기

`supabase/migrations/<번호>_<snake_case_주제>.sql` 을 아래 형식으로 만든다.

```sql
-- <번호>_<주제>.sql — lms-dev 실험(운영 원장 밖). 왜 이 표가 필요한지 한국어로 한두 줄.
create table public.<표> (
  id bigint generated always as identity primary key,
  created_at timestamptz not null default now()
  -- 필요한 열
);
alter table public.<표> enable row level security;
grant select, insert, update, delete on public.<표> to service_role;
-- identity·serial 열이 있으면 그 시퀀스 권한도 같은 파일에 둔다(없으면 insert 가 permission denied 로 죽는다).
grant usage, select on sequence public.<표>_id_seq to service_role;
-- authenticated·anon 에 열어야 하면 정책(create policy)과 grant 를 함께 적고 이유를 주석으로 남긴다.
```

- 기존 표·함수·정책에 `alter`·`create or replace` 를 쓰지 않는다. 필요하면 새 표·새 함수를 만든다.
- `supabase/migrations/README.md`(운영 원장)는 고치지 않는다.

## 3. 확인과 타입

1. `node scripts/check-migration-grants.mjs` 를 실행해 결과 출력을 보여 준다.
2. 새 표의 타입을 `src/lib/supabase/database.types.ts` 에 손으로 더한다(기존 표 항목의 형식을 따른다).
3. `npx tsc --noEmit` 을 실행한다.

## 4. 번호 선점

사용자에게 「번호를 선점하려면 지금 draft PR 을 `(마이그 <번호>)` 제목으로 열자」고 제안한다.
푸시와 PR 생성은 사용자가 확인한 뒤에만 한다(`/pr-check` 를 쓰면 검사까지 함께 실행된다).
dev DB 적용은 PR 이 병합된 뒤 `/dev-db-apply` 로 한다. 지금 SQL 을 dev DB 에 보내지 않는다.
