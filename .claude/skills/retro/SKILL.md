---
name: retro
description: 현재 Claude 창(대화 transcript) 전체에서 사용자가 입력한 모든 질의를 기준으로 AI가 의도와 어긋난 지점을 회고하고, 재발 방지 규칙과 저장 위치 제안을 정리한 단일 MD 리포트 1개를 출력합니다. 기본은 저장소를 수정하지 않으며, --apply로만 실제 반영합니다. /compact·이어쓰기·branch로 대화가 여러 파일로 쪼개져도, 프로젝트 전체 창을 가로질러(cross-window) '너의 실수가 뭐냐' 류 자기진단 Q&A의 원본 답변까지 복원합니다. 옵션: --dry-run, --apply, --list, --session
argument-hint: "[--dry-run] [--apply] [--list] [--session <id|path>]"
disable-model-invocation: false
allowed-tools: Read, Write, Edit, Bash, Grep, Glob
---

# Retro — AI 세션(창) 회고

> 이 스킬은 **개인(유저 레벨) 스킬**로 설치되어 모든 프로젝트에서 동작합니다. 어떤 레포에도 커밋되지 않습니다.

하나의 Claude 창에서 **사용자가 입력한 모든 질의**를 기준으로, AI가 사용자 의도와 어긋나게 행동한 지점을 회고하고, 다음 창에서 같은 실수를 반복하지 않도록 **재발 방지 규칙과 저장 위치 제안을 정리한 단일 MD 리포트**로 출력합니다.

핵심 원칙: 회고의 산출물은 "반성문"이 아니라 **다음 세션이 자동으로 읽을 규칙의 diff**다. 그리고 AI는 자기 행동에 관대해지므로, **기본은 저장소를 수정하지 않고 제안 MD만 생성**하며, 실제 반영은 사람이 MD를 확인한 뒤 `--apply`로만 한다.

## 사용법

```
/retro                       # 현재 창 transcript 회고 → 제안을 정리한 MD 리포트 1개 생성 (저장 위치는 실행 시 질문). 저장소 미수정
/retro --dry-run             # 리포트를 채팅에만 출력, 파일 저장 안 함
/retro --apply               # 가장 최근(또는 --session 지정) 회고 MD를 읽어 제안을 실제 저장소에 반영 (각 항목 확인)
/retro --list                # 이 프로젝트의 창(transcript) 목록을 보여주고 종료 (어느 창을 회고할지 고를 때)
/retro --session <id|path>   # 특정 창 대상(생성 시) / 특정 회고 MD 대상(--apply 시). id 앞 8자리 또는 파일 경로
```

## 실행 절차

### 0. 데이터 소스 확보 — "이 창의 내 모든 질의" (가장 중요)

이 회고는 **현재 컨텍스트에 남은 대화가 아니라, 디스크의 대화 기록(transcript) 파일 전체**를 기준으로 한다.
`/compact`를 쓰면 이전 대화가 컨텍스트에서 사라지지만, transcript 파일에는 **압축 이전 질의까지 그대로 남아있다.** 그래서 반드시 파일을 직접 읽어야 한다.

저장 구조 (Claude Code):
- Claude 창(대화) 1개 = sessionId 1개 = `~/.claude/projects/<cwd-slug>/<sessionId>.jsonl` 파일 1개
- `/compact`는 컨텍스트만 비우고 **transcript 파일에는 압축 이전 메시지가 그대로 남는다** (같은 파일 내 회고는 무손실)
- ⚠️ **파편화 주의**: 컨텍스트 초과로 **이어쓰기(continuation)** 되거나 **`/branch`** 를 하면 **새 `.jsonl` 파일**이 생기고, 그 파일은 **요약("This session is being continued…")으로 시작**하며 **원본 질의·답변은 이전(조상) 파일**에 남는다 → 대화가 여러 파일로 흩어진다. compact/branch를 자주 쓸수록 한 프로젝트에 `.jsonl`이 수십~수백 개 쌓인다.
- 따라서 "현재 창의 질의"는 0단계(이 파일)로 확보하되, **파편화로 다른 파일에 흩어진 자기진단 Q&A는 반드시 0b단계(cross-window)로 함께 수확**한다. (요약은 lossy하므로 0b는 각 파일의 *원본*을 직접 읽는다.)

아래 스크립트를 실행해 대상 창의 사용자 질의 전체를 시간순으로 확보한다.
인자 없이 실행하면 **현재 창**(= 가장 최근 수정된 transcript)이 대상이다. `--list`로 후보를 보고, `--session <id앞8자리>`로 특정 창을 지정할 수 있다.

```bash
# 사용 예: 현재 창 → python3 - <<'PY' ...  /  목록 → python3 - --list <<'PY' ...
python3 - "$@" <<'PY'
import json, os, sys, glob, datetime, re
CWD = os.getcwd()
ROOT = os.path.expanduser("~/.claude/projects")

# 자기진단 질문 패턴: 사용자가 AI의 실수/재발 방지/진행 방법을 직접 물은 경우
REFLECT = re.compile(
    r"(너의?\s*실수|네\s*실수|당신의?\s*실수|ai\s*의?\s*실수|무슨\s*실수|어떤\s*실수"
    r"|실수.{0,12}(반복|재발)|(반복|재발).{0,10}(않|방지)"
    r"|어떻게\s*(진행|해야|하면)|주의(해야|할)|개선할\s*점|교훈"
    r"|your\s+mistake|what.{0,15}wrong|went\s+wrong|avoid\s+repeating|how\s+should\s+i|lesson)",
    re.IGNORECASE)

def first_cwd(path):
    try:
        with open(path, encoding="utf-8") as fh:
            for line in fh:
                o = json.loads(line)
                if o.get("cwd"): return o["cwd"]
    except Exception: pass
    return None

def user_text(o):
    if o.get("type") != "user" or o.get("isMeta"): return None
    c = o.get("message", {}).get("content")
    if isinstance(c, str):
        t = c
    elif isinstance(c, list):
        if any(isinstance(b, dict) and b.get("type") == "tool_result" for b in c):
            return None  # 도구 결과는 사용자 질의가 아님
        parts = [b.get("text") for b in c if isinstance(b, dict) and b.get("type") == "text"]
        t = "\n".join(parts) if parts else None
    else:
        return None
    if not t: return None
    t = t.strip()
    if not t or t.startswith("[Request interrupted"): return None
    # bash 명령 "출력"은 user-role로 기록되지만 사용자 질의가 아니므로 제외
    if t.startswith(("<bash-stdout>", "<bash-stderr>", "<local-command-stdout>")): return None
    return t

def asst_text(o):
    if o.get("type") != "assistant": return ""
    c = o.get("message", {}).get("content")
    if isinstance(c, list):
        return "\n".join(b.get("text", "") for b in c if isinstance(b, dict) and b.get("type") == "text").strip()
    return c.strip() if isinstance(c, str) else ""

def parse(path):
    # 사용자 질의 목록 + 브랜치 + (질의, 바로 뒤 AI 답변) 턴 페어
    users, branches, turns = [], set(), []
    q, ans = None, []
    with open(path, encoding="utf-8") as fh:
        for line in fh:
            line = line.strip()
            if not line: continue
            try: o = json.loads(line)
            except Exception: continue
            if o.get("gitBranch"): branches.add(o["gitBranch"])
            ut = user_text(o)
            if ut is not None:
                if q is not None: turns.append((q, "\n".join(ans).strip()))
                q, ans = ut, []
                users.append(ut)
            else:
                at = asst_text(o)
                if at and q is not None: ans.append(at)
    if q is not None: turns.append((q, "\n".join(ans).strip()))
    return users, branches, turns

files = [f for f in glob.glob(os.path.join(ROOT, "*", "*.jsonl")) if first_cwd(f) == CWD]
files.sort(key=os.path.getmtime, reverse=True)
args = sys.argv[1:]

if "--list" in args:
    print(f"# 프로젝트 {CWD} 의 창 목록 (최신순)\n")
    for f in files:
        u, br, _ = parse(f)
        mt = datetime.datetime.fromtimestamp(os.path.getmtime(f)).strftime("%Y-%m-%d %H:%M")
        first = (u[0][:50].replace("\n", " ") if u else "(질의 없음)")
        print(f"{os.path.basename(f)[:8]}  {mt}  질의 {len(u):>2}개  branch:{sorted(br)}  | {first!r}")
    sys.exit()

target = None
if "--session" in args:
    val = args[args.index("--session") + 1]
    cand = [f for f in files if os.path.basename(f).startswith(val)]
    if not cand and os.path.exists(val): cand = [val]   # 다른 프로젝트의 .jsonl 경로도 허용
    target = cand[0] if cand else None
else:
    target = files[0] if files else None

if not target:
    print("대상 transcript를 찾지 못했습니다. --list로 확인하세요.", file=sys.stderr); sys.exit(1)

users, branches, turns = parse(target)
print(f"# 대상 창: {os.path.basename(target)}")
print(f"# git 브랜치: {sorted(branches)}  | 사용자 질의 {len(users)}개\n")
for i, t in enumerate(users, 1):
    print(f"--- 질의 {i} ---\n{t}\n")

# 자기진단 Q&A 후보: 사용자가 'AI 실수/재발방지/진행방법'을 직접 물은 질문 + AI 답변 (커맨드 본문 오탐 제외)
refl = [(q, a) for (q, a) in turns
        if REFLECT.search(q) and not q.startswith(("<command-message>", "<command-name>", "This session is being continued"))]
print("===== 자기진단 Q&A 후보 (사용자가 직접 물은 'AI 실수/재발방지' 질문 + AI 답변) =====")
print("# 이 AI 답변들에는 이미 밝혀진 실수·권고가 담겨 있으니 1단계에서 1차 자료로 수확할 것\n")
if not refl:
    print("(후보 없음 — 패턴을 벗어난 표현일 수 있으니 1단계에서 transcript를 직접 확인)")
for j, (q, a) in enumerate(refl, 1):
    print(f"### 자기진단 {j}\n[질문] {q}\n[AI 답변]\n{a[:2500]}\n")
PY
```

**대상 창 확인**: 인자 없이 실행했을 때 잡힌 "대상 창"의 첫 질의가 사용자가 회고하려는 창이 맞는지 한 번 확인한다(여러 창이 있을 수 있음). 애매하면 `--list` 결과를 보여주고 사용자에게 어느 창인지 물어본다.

### 0b. 프로젝트 전체 창에서 자기진단 Q&A 수확 (cross-window) ★compact/branch 대비 — 매 실행 필수

0단계는 **현재 창 1개**만 본다. 하지만 *"너의 실수는 무엇이고 반복하지 않으려면 어떻게 진행해야 하나"* 류 **자기진단 Q&A는 compact/이어쓰기/branch로 인해 다른 창(파일)에 있을 수 있다**(앞 "파편화 주의" 참고). 이 1차 자료를 놓치지 않도록, **프로젝트(cwd)의 모든 `.jsonl`을 가로질러** 자기진단 Q&A를 수확한다.

설계 근거: 느슨한 패턴(0단계 `REFLECT`)은 "어떻게 진행/해야" 같은 일반 질문·코드 붙여넣기까지 잡아 오탐이 폭증한다(검증: 195창에서 수백 건 오탐). 자기진단의 **정확한 신호는 "실수/mistake"** 이므로 **타이트 매칭 + 길이(≤400자)·커맨드·요약 필터**로 추출하면 깨끗하다(검증: 195창 → distinct 1건).

```bash
python3 - <<'PY'
import json, os, glob, datetime, re
CWD = os.getcwd(); ROOT = os.path.expanduser("~/.claude/projects")
TIGHT = re.compile(r"실수|mistake", re.IGNORECASE)   # 자기진단 핵심 noun
def first_cwd(p):
    try:
        with open(p, encoding="utf-8") as fh:
            for l in fh:
                o = json.loads(l)
                if o.get("cwd"): return o["cwd"]
    except Exception: pass
def ut(o):
    if o.get("type") != "user" or o.get("isMeta"): return None
    c = o.get("message", {}).get("content")
    if isinstance(c, str): t = c
    elif isinstance(c, list):
        if any(isinstance(b, dict) and b.get("type") == "tool_result" for b in c): return None
        p = [b.get("text") for b in c if isinstance(b, dict) and b.get("type") == "text"]; t = "\n".join(p) if p else None
    else: return None
    if not t: return None
    t = t.strip()
    if t.startswith(("[Request interrupted", "<bash-stdout>", "<bash-stderr>", "<local-command-stdout>", "<command-message>", "<command-name>", "This session is being continued")): return None
    return t
def at(o):
    if o.get("type") != "assistant": return ""
    c = o.get("message", {}).get("content")
    if isinstance(c, list): return "\n".join(b.get("text", "") for b in c if isinstance(b, dict) and b.get("type") == "text").strip()
    return c.strip() if isinstance(c, str) else ""
def turns(p):
    out = []; q, ans = None, []; br = set()
    with open(p, encoding="utf-8") as fh:
        for l in fh:
            l = l.strip()
            if not l: continue
            try: o = json.loads(l)
            except Exception: continue
            if o.get("gitBranch"): br.add(o["gitBranch"])
            u = ut(o)
            if u is not None:
                if q is not None: out.append((q, "\n".join(ans).strip()))
                q, ans = u, []
            else:
                a = at(o)
                if a and q is not None: ans.append(a)
    if q is not None: out.append((q, "\n".join(ans).strip()))
    return out, br
files = [f for f in glob.glob(os.path.join(ROOT, "*", "*.jsonl")) if first_cwd(f) == CWD]
files.sort(key=os.path.getmtime)
seen = set(); n = 0
print(f"# 프로젝트 {CWD} — 전체 {len(files)}창 cross-window 자기진단 Q&A 수확\n")
for f in files:
    ts, br = turns(f)
    for (q, a) in ts:
        if not TIGHT.search(q) or len(q) > 400: continue   # 코드/로그 붙여넣기 오탐 배제
        key = q[:80]
        if key in seen: continue                            # 분기 중복 제거
        seen.add(key); n += 1
        dt = datetime.datetime.fromtimestamp(os.path.getmtime(f)).strftime("%Y-%m-%d")
        print(f"===== {n}. [{os.path.basename(f)[:8]} | {dt}] branch={sorted(br)} =====")
        print(f"[질문] {q}\n[AI 답변(원본) 발췌]\n{a[:1800]}\n")
print(f"# distinct 자기진단 Q&A {n}건")
PY
```

- 위 스캔은 각 파일의 **원본 질의·답변**을 직접 읽으므로, 현재 창이 요약으로 시작해도 **요약 손실 없이 풀버전**을 가져온다.
- 다른 **repo(cwd)** 에서 물은 자기진단은 잡히지 않는다(스캔은 현재 cwd 한정) → 그 repo에서 `/retro`를 따로 돌리거나 `--session <그 .jsonl 경로>`로 지정.
- 결과가 0건이면, "실수" 없이 다르게 표현됐을 수 있으니 `--list`의 다른 창 중 의심되는 곳을 `--session`으로 직접 확인한다.

### 1. 수집 — 의도 이탈 지점 특정 (두 가지 소스)

0단계 출력(사용자 질의 전체 + 자기진단 Q&A 후보)을 대상으로 **두 소스를 모두** 수집한다.
**추측 금지. 반드시 transcript의 실제 발언을 근거로 인용한다.**

**소스 A — 행동 이탈 (관찰)**: 사용자 요청 대비 AI가 실제로 한 행동의 차이를 찾는다. 각 항목:
- **[요청/의도]** 사용자가 실제로 요청하거나 의도한 것 (질의 번호 명시)
- **[실제 행동]** AI가 실제로 한 것
- **[이탈 지점]** 어디서, 왜 갈라졌는지
- **[근거]** 해당 transcript 인용 (없으면 그 항목은 버린다)

**소스 B — 자기진단 Q&A (직접 수확) ★중요**: 사용자가 *"너의 실수가 뭐야 / 반복하지 않으려면 어떻게 진행해야 해"* 류를 직접 물은 경우, 그 **AI 답변에는 AI가 이미 명시한 실수·권고가 1차 자료로 담겨 있다**(추론 아님). 두 출처를 **모두** 본다:
- **현재 창**: 0단계의 "자기진단 Q&A 후보"(REFLECT 매칭).
- **다른 창(필수)**: **0b단계의 cross-window 수확 결과** — compact/이어쓰기/branch로 자기진단 Q&A가 다른 파일로 흩어지면 0단계만으론 무조건 놓친다. 0b가 프로젝트 전체 창을 훑어 원본을 가져오므로 이를 1차 자료로 합친다.

각 자기진단 사례마다 AI 답변에서 밝힌 실수·권고를 그대로 규칙화하되, **그 권고가 이미 메모리/문서에 저장돼 있는지 확인**하고(이미 있으면 "저장 안 함 — 이미 존재"로 표시) 미저장분만 제안한다. 자기진단 질문이 **다른 프로젝트(repo) 창**에 있으면 그 repo에서 `/retro`를 돌리거나 `--session <그 창의 .jsonl 경로>`로 지정한다.

두 소스의 사례를 합쳐 2단계로 넘긴다. 둘 다 없으면 "이 창은 의도 이탈/자기진단 없음"으로 보고하고 종료한다.

### 2. 원인 분류

각 사례의 근본 원인을 분류한다:

| 코드 | 유형 | 전형적 해결 방향 |
|------|------|------------------|
| (a) | 지시 불충분 (사용자가 명확히 말하지 않음) | 프롬프트 습관 / 입력 템플릿 |
| (b) | 가드레일 부재 (규칙이 어디에도 없었음) | CLAUDE.md·메모리에 규칙 추가 |
| (c) | 과도한 자율성 (확인 없이 진행) | 확인/승인 게이트 추가 |
| (d) | 컨텍스트 부재 (AI가 알 수 없었음) | 문서·레퍼런스 보강 |
| (e) | 기술적 오류 | 검증 단계(테스트·리뷰) 추가 |

### 3. 일반화

각 원인을 "이번 한 번"이 아니라 **다음에도 적용 가능한 재발 방지 규칙 한 줄**로 변환한다.
일반화되지 않는(이번 상황에만 해당하는) 항목은 저장하지 않는다 — 저장소 오염 방지.

### 4. 성격별 자동 분류 (저장 위치 결정)

> 여기서 정한 저장 위치는 **즉시 쓰지 않는다.** 5단계 MD 리포트의 메타데이터(어디에 붙여넣을지)로만 사용하며, 실제 반영은 `--apply`에서만 일어난다.

각 규칙을 성격에 따라 아래 결정 규칙으로 분류한다:

1. **팀 전체에 적용되는 코딩/협업 규칙인가?**
   (예: "early return 사용", "API 호출 전 캐시 확인", "특정 패턴 금지")
   → **현재 프로젝트의 `CLAUDE.md`** 또는 주제에 맞는 프로젝트 문서. git 추적·팀 공유.
   *(개인용으로만 두고 싶으면 이 항목도 아래 2번 메모리로 보낼 수 있다 — 승인 단계에서 선택)*

2. **사용자 개인의 선호/피드백 + 그 이유인가?**
   (예: "이 사용자는 답변 후 특정 폴더 저장 여부를 물어봐주길 원함")
   → **현재 프로젝트의 메모리 디렉터리** (`~/.claude/projects/<현재 프로젝트 슬러그>/memory/`, 세션 시작 시 주입된 경로를 그대로 사용).
   `feedback_<slug>.md` 파일 생성(type: feedback, **Why / How to apply 포함**) + 같은 폴더의 `MEMORY.md` 인덱스에 한 줄 추가.

3. **반복 가능한 멀티스텝 워크플로우인가?**
   (예: "PR 만들 때 항상 이 순서로")
   → **새 스킬 생성 또는 기존 스킬 보강.** 개인용이면 `~/.claude/skills/<name>/SKILL.md`, 팀 공유면 프로젝트 `.claude/skills/<name>/SKILL.md`.
   필요 시 `/oh-my-claudecode:skillify`·`/oh-my-claudecode:learner`에 위임 가능.

4. **위 어디에도 안 맞거나 일반화 불가**
   → 저장하지 않음. 이유를 보고에 명시한다.

> 한 규칙이 둘 이상에 걸치면 가장 강제력 있는 곳을 1순위로 하고 나머지는 보고에만 남긴다. 단 사용자가 "개인용"을 원하면 팀 저장소(CLAUDE.md) 대신 개인 메모리를 1순위로 둔다.

### 5. 리포트 생성 (기본 동작)

0~4단계 결과를 **제안이 정리된 단일 MD 리포트**로 조립한다. 아래 템플릿을 따른다:

```markdown
# Retro Report — <sessionId8> (<YYYY-MM-DD>)

## 대상
- 창(transcript): <파일명>
- git 브랜치: [...]
- 사용자 질의 수: N

## 요약
- 의도 이탈: M건 / 도출 규칙: K건
- 저장 위치 분포: CLAUDE.md a건 · 메모리 b건 · 스킬 c건 · 저장안함 d건

## 제안 목록
### 제안 1 — <한 줄 제목>
- **출처**: 행동 이탈 관찰 | 자기진단 Q&A(질의 #n)
- **요청/의도** (질의 #n): ...
- **실제 행동**: ...  *(자기진단 Q&A면: AI가 답변에서 스스로 밝힌 실수 요약)*
- **이탈 지점**: ...
- **근거(인용)**: "..."  *(자기진단 Q&A면 AI 답변 원문 인용)*
- **원인 유형**: (a)지시부족 / (b)가드레일부재 / (c)과도한자율 / (d)컨텍스트부재 / (e)기술오류 중 택1
- **재발 방지 규칙**: <한 줄>  *(자기진단 Q&A면 AI가 제시한 권고를 규칙화)*
- **저장 위치**: CLAUDE.md | 프로젝트 메모리 | 스킬 | 저장 안 함
- **적용 diff** (복붙용):
  ```
  <대상 파일에 추가할 정확한 내용>
  ```
(제안 2, 3 ... 반복)

## 적용 체크리스트
- [ ] CLAUDE.md: <요약>
- [ ] 메모리 feedback_*.md: <요약>
- [ ] 스킬: <요약>
```

저장 절차:
1. **규약 — 저장 위치는 매 실행 반드시 사용자에게 묻는다. 묻지 않고 임의 경로에 저장하지 않는다.** (회고 리포트에 국한되지 않는 일반 규약: 모든 문서 산출물의 저장 위치는 항상 확인한다.) 기본 제안값을 함께 제시하되 최종 위치는 사용자가 고르게 한다:
   - **1순위 제안: 프로젝트 vault `<repo>/.omc/vault/works/retro-<YYYY-MM-DD>-<sessionId8>.md`** (해당 vault가 있으면). vault 위치가 cwd가 아닌 별도 repo일 수 있으니(예: 이 사용자는 `/Users/jeff/Dev/weolbu/wb-front-work/.omc/vault/works/`) 실행 시 실제 경로를 확인한다.
   - 대안: 개인 영역 `~/.claude/projects/<cwd-slug>/retro/retro-<YYYY-MM-DD>-<sessionId8>.md` (레포 밖).
   사용자가 다른 경로를 말하면 그곳에 저장한다. 날짜는 `date +%F`로 구한다.
2. 위 MD **파일 1개만** 저장한다. **CLAUDE.md·프로젝트 메모리·스킬은 절대 수정하지 않는다.**
3. 저장 경로를 보고하고 종료한다.

> `--dry-run`이면 1~2를 건너뛰고 리포트를 채팅에만 출력한다(파일 저장 없음).

### 6. 적용 — `--apply` 전용 (선택)

`--apply` 플래그가 있을 때만 실행된다. 기본 동작(5단계)에서는 절대 실행되지 않는다.

1. 대상 회고 MD를 찾는다: `--session <경로>`로 지정되면 그 파일, 아니면 프로젝트 vault(`<repo>/.omc/vault/works/`)·개인 폴더(`~/.claude/projects/<cwd-slug>/retro/`)에서 **가장 최근 retro MD**.
2. MD의 "제안 목록 / 적용 체크리스트"를 파싱해 저장 위치별로 반영한다:
   - **CLAUDE.md / 문서**: 해당 섹션에 diff 추가 (기존 섹션 구조·톤 유지)
   - **프로젝트 메모리**: `feedback_<slug>.md` 생성/갱신(type: feedback, **Why / How to apply 포함**) + 같은 폴더 `MEMORY.md` 인덱스에 한 줄 추가. 같은 사실의 기존 파일이 있으면 새로 만들지 말고 갱신.
   - **스킬**: 새 스킬 생성 또는 기존 스킬 보강
   - **저장 안 함**으로 분류된 항목은 건너뛴다.
3. 각 항목 반영 전 사용자에게 확인하고, 반영 후 저장 위치를 요약 보고한다.

## 관계 (기존 도구)

이 스킬은 회고에 특화된 오케스트레이터다. 개별 영속화는 다음에 위임할 수 있다:
- `/oh-my-claudecode:remember` — 재사용 지식을 메모리/문서/노트패드로 분류 저장
- `/oh-my-claudecode:learner` — 대화에서 재사용 스킬 추출
- `/oh-my-claudecode:skillify` — 반복 워크플로우를 스킬 초안으로
