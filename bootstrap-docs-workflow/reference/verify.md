# bootstrap-docs-workflow — 가드 검증 (건너뛰지 않는다)

`SKILL.md` §3 설치 직후 이 파일의 주입을 **전부** 돌린다. 통과만 하는 검사는 커버리지처럼 보여 없는 것보다 나쁘다.

### §B checks, and why each exists

| 검사 | 막는 실패 |
| --- | --- |
| 문자 수 | 줄 수만 보면 **긴 표 행 하나가 예산을 삼키는 것**을 놓친다 |
| 한 줄 길이 | 위와 같은 원인. 한 행에 요약을 밀어넣는 게 실제 비대화 경로였다 |
| 섹션 본문 줄 수 | 섹션 하나가 문서를 삼키는 것 |
| 허용 섹션 목록 | **섹션 스프롤** — 비대화의 1차 경로 |
| 백틱 경로 존재 | 파일을 옮기고 문서를 안 고치면 **허브가 조용히 거짓말한다** |
| `D-번호` 해결 | 없는 결정을 가리키는 참조 |
| 계약 줄 ↔ 상수 | 상한을 **문서만 고쳐** 몰래 올리는 것 |
| 스캔 sanity | 목록·정규식이 0건을 반환해 **검사가 통과처럼 보이며 무의미해지는 것** |

The last one matters most: a guard that silently scans nothing passes forever and reads as coverage.
Structure only — sentence wording, rule order, and whether a rule is *correct* are deliberately not
checked. A guard that reddens on every copy edit gets weakened by the team.

### Then verify the guard actually fires

Non-negotiable. Inject a violation per check and confirm each blocks:

```bash
cp CLAUDE.md /tmp/hub.bak
printf '\n## 몰래 추가한 섹션\n- x\n' >> CLAUDE.md        # 허용 목록 밖 섹션
bash scripts/check-docs-budget.sh; echo "expect 1, got $?"
cp /tmp/hub.bak CLAUDE.md

sed -i 's/전체 `4000자`/전체 `99999자`/' CLAUDE.md        # 문서만 상한 올리기
bash scripts/check-docs-budget.sh; echo "expect 1, got $?"
cp /tmp/hub.bak CLAUDE.md
bash scripts/check-docs-budget.sh                          # back to green
```

Also worth injecting: a 300-char line, a `docs/` path that doesn't exist, a `D-999` reference, and a
`claude-md-sections.txt` whose entries are all commented out (that last one must fail as
"파싱 0건", not pass silently).

**And a gitignored runtime path** — a clean checkout or CI will not have it, so it must not be
reported as missing; an unignored missing path must still block. The exemption only applies when
the parent directory exists — an ignored directory pattern also matches nonexistent paths, and a
typo under it (`web-app/.next/없는파일.js`) must not pass silently:

```bash
mkdir -p runtime && printf 'runtime/\n' >> .gitignore   # 무시 디렉터리가 실재해야 런타임 경로로 인정
cp CLAUDE.md /tmp/hub.bak
sed -i 's|`docs/recovery.md`|`docs/recovery.md` `runtime/app.pid`|' CLAUDE.md
bash scripts/check-docs-budget.sh; echo "expect 0, got $?"   # 상위 runtime 실재 + .gitignore 무시 — 통과(제외로 표시)
sed -i 's|`runtime/app.pid`|`runtime/never-created.pid`|' CLAUDE.md
bash scripts/check-docs-budget.sh; echo "expect 0, got $?"   # 같은 무시 디렉터리 안 — 여전히 제외
sed -i 's|`runtime/never-created.pid`|`runtime/missing/app.pid`|' CLAUDE.md
bash scripts/check-docs-budget.sh; echo "expect 1, got $?"   # 상위 runtime/missing 이 없다 — HARD(오타 차단)
sed -i 's|`runtime/missing/app.pid`|`unignored/missing.pid`|' CLAUDE.md
bash scripts/check-docs-budget.sh; echo "expect 1, got $?"   # 무시 안 된 없는 경로 — HARD
cp /tmp/hub.bak CLAUDE.md; git checkout .gitignore; rm -rf runtime
```

**And the reading-protocol checks specifically** — these are the ones that protect the first line
of defence, so a silent pass here is the most expensive kind:

```bash
sed -i 's/^## ★ Phase 0/## Phase 0/' docs/todo.md          # ★ 마커 제거
bash scripts/check-docs-budget.sh; echo "expect 1, got $?"  # 브리핑이 현재 Phase 를 못 찾는다
git checkout docs/todo.md

printf '\nx\n%.0s' {1..40} >> docs/session-log.md          # 항목 하나를 비대하게
bash scripts/check-docs-budget.sh; echo "expect 1, got $?"  # 총 줄 수는 여전히 초록이다
git checkout docs/session-log.md
```

The second one is the point of the whole unit-vs-total distinction: the file-level cap does **not**
fire, and without the per-entry check the guard reports all-green while the briefing has doubled.

**And the split-layout checks** (skip on a single-file log) — a split that drifts reads as green
unless these fire:

```bash
sed -i '1s/D-001/D-009/' docs/decisions/D-001.md            # 파일 이름 ≠ 첫 헤딩
bash scripts/check-docs-budget.sh; echo "expect 1, got $?"
git checkout docs/decisions/D-001.md
printf '\n## D-099. 남은 본문\n\nx\n' >> docs/decisions.md   # split 인데 인덱스 파일에 본문
bash scripts/check-docs-budget.sh; echo "expect 1, got $?"
git checkout docs/decisions.md
```

**And the environment checks** — these catch a guard that judges the same commit differently in a
hook than in your shell, or skips a section without saying so:

```bash
LC_ALL= LANG= bash scripts/check-docs-budget.sh | grep -E '문자 수|브리핑 출력'
bash scripts/check-docs-budget.sh             | grep -E '문자 수|브리핑 출력'   # 두 값이 같아야 한다

chmod -x scripts/session-brief.sh                          # 실행 비트만 빠진 설치
bash scripts/check-docs-budget.sh | grep '브리핑 출력'      # 여전히 재야 한다 (건너뛰면 안 된다)
chmod +x scripts/session-brief.sh
```

If `docs/decisions.md` has no index table, the script hard-fails by design (both layouts) — that table is what the
session-start protocol reads, so its absence breaks the whole scheme.

**And the enforcement wiring (self-check)** — a hook script existing is not the same as it running:

```bash
bash scripts/self-check.sh; echo "expect 0, got $?"           # 설치·배선·상한 (로컬 훅이 한 번 돈 뒤 — 로그가 비면 exit 1)
python3 -m json.tool .claude/settings.json >/dev/null         # 훅 배선 JSON 이 유효한가
CI=true bash scripts/self-check.sh; echo "expect 0, got $?"   # CI 모드 — .git/hooks 없는 클린 체크아웃
CI=1 bash scripts/self-check.sh; echo "expect 0, got $?"      # CI=1 도 CI 모드
CI=false bash scripts/self-check.sh; echo "expect 1, got $?"  # CI=false 는 로컬 모드 — 훅이 없으면 exit 1
CI=0 bash scripts/self-check.sh; echo "expect 1, got $?"      # CI=0 도 로컬 모드

cp .claude/settings.json /tmp/settings.bak
sed -i 's/pre-read-size.sh/unwired-hook/' .claude/settings.json  # 훅 하나를 빼 본다
bash scripts/self-check.sh; echo "expect 1, got $?"
cp /tmp/settings.bak .claude/settings.json
bash scripts/self-check.sh; echo "expect 0, got $?"
```

If `scripts/hooks/` is installed, self-check must name each missing wiring (not just
`pre-commit-test`), and a `.claude/settings.json` that is not valid JSON must exit 1.

**And the gate's failure collection (`check.sh`)** — it must not stop at the first failing step:

```bash
# conf 의 GATE_STEPS 에 일부러 실패하는 두 단계를 넣고 돌린다 (원래 conf 는 백업)
cp scripts/docs-budget.conf /tmp/conf.bak
cat >> scripts/docs-budget.conf <<'EOF'
GATE_STEPS='fail-one|bash -c "echo one-cause >&2; exit 1"
fail-two|bash -c "echo two-cause >&2; exit 3"
ok|true'
EOF
out=$(bash scripts/check.sh); rc=$?
echo "expect 1, got $rc"; printf '%s\n' "$out" | grep -E 'one-cause|two-cause|✗ 게이트 실패 .* 2단계 실패: fail-one fail-two'
cp /tmp/conf.bak scripts/docs-budget.conf
```

**And the commit hook's failure message (`pre-commit-test.sh`)** — the gate runs every step, so the
deny reason must keep every failing step's cause instead of only the last 30 lines. For `check.sh`
output it lifts the `✗ 게이트 실패` summary line first, then a head + tail per failing step (25 tail
lines each when several fail, 40 when one, 10 for a source-size block); any other runner's output
gets a plain 60-line tail:

```bash
# 훅은 node 가 있어야 JSON 을 낸다(없으면 stderr 로 사유를 내고 exit 2). git commit 을 담은 훅 JSON 을 표준입력으로 준다.
cp scripts/docs-budget.conf /tmp/conf.bak
cat >> scripts/docs-budget.conf <<'EOF'
GATE_STEPS='fail-one|bash -c "seq 1 60; echo one-cause >&2; exit 1"
fail-two|bash -c "echo two-cause >&2; exit 1"
ok|true'
EOF
payload='{"tool_input":{"command":"git commit -m hook-check"}}'
printf '%s' "$payload" | bash scripts/hooks/pre-commit-test.sh |
  python3 -c 'import json,sys; print(json.load(sys.stdin)["hookSpecificOutput"]["permissionDecisionReason"])' |
  grep -E '게이트 실패|fail-one 실패|fail-two 실패|one-cause|two-cause|줄 생략'
# expect: 요약 줄(fail-one fail-two) + fail-one 머리(…줄 생략)와 꼬리(one-cause) + fail-two 머리와 원인(two-cause)

cat >> scripts/docs-budget.conf <<'EOF'
TEST_CMD='bash -c "seq 1 100; exit 1"'
EOF
printf '%s' "$payload" | bash scripts/hooks/pre-commit-test.sh |
  python3 -c 'import json,sys; r=json.load(sys.stdin)["hookSpecificOutput"]["permissionDecisionReason"]; b=r.split("\n\n",1)[1].splitlines(); print(len(b), b[0], b[-1])'
# expect: 60 41 100 — check.sh 형식이 아닌 러너는 꼬리 60줄
cp /tmp/conf.bak scripts/docs-budget.conf
```

Finally, run `bash scripts/session-brief.sh` and read the output. It should be a few thousand
characters, end at the index table (no decision bodies, at most `DEC_ROWS` index rows), and print
exactly one todo phase.
