# K-veman

뜻과 정확성은 지키고, 한국어 답변은 짧게.  
*Korean token-saving agent skill — concise, natural Korean without broken English-style telegraphese.*

영어식 깨진 문장을 번역하지 않고 한국어답게 압축하는 Codex / 에이전트 스킬입니다.

## 설치

### `npx skills` (권장)

```sh
npx skills add GPLaider/K-veman -a codex --yes
```

### 수동 설치 (macOS / Linux)

```bash
git clone https://github.com/GPLaider/K-veman.git
mkdir -p "$HOME/.codex/skills/k-veman"
cp K-veman/SKILL.md "$HOME/.codex/skills/k-veman/SKILL.md"
```

### 수동 설치 (Windows PowerShell)

```powershell
git clone https://github.com/GPLaider/K-veman.git
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.codex\skills\k-veman" | Out-Null
Copy-Item K-veman\SKILL.md "$env:USERPROFILE\.codex\skills\k-veman\SKILL.md"
```

### 제거

```bash
rm -rf "$HOME/.codex/skills/k-veman"
```

## 사용

대화에서 스킬을 호출합니다:

```text
$k-veman
```

항상 적용하려면 전역 `AGENTS.md`(예: `~/.codex/AGENTS.md`)에 아래 한 줄을 추가하세요:

```md
모든 응답에 `$k-veman` 스킬을 적용한다.
```

상세한 설명이 필요할 때는 "자세히 설명해 줘"처럼 요청하면 필요한 내용을 줄이지 않고 답변합니다. 보안·삭제·결제·법률·의료·순서가 중요한 절차나 결론을 바꾸는 예외는 생략하지 않습니다.

### 예시

- **입력:** "React 컴포넌트가 왜 계속 다시 렌더링돼?"
  - **출력:** "매 렌더링마다 객체 참조 변경. `useMemo`로 고정."
- **입력:** "DB 연결 풀링이 뭐야?"
  - **출력:** "열린 연결 재사용. 요청마다 새 연결·핸드셰이크 생성 안 함."

## 관련 프로젝트 및 출처

- 아이디어: [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) (지침과 예시는 한국어용으로 새로 작성)
- 유머/MZ 밈 버전: [GPLaider/mz-caveman](https://github.com/GPLaider/mz-caveman)

## 라이선스

[Apache License 2.0](LICENSE)
