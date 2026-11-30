# ai-collaboration-rules

코드를 작성할 때 나와 AI의 역할을 나누는 기준이다. 기준은 [ai-collaboration-rules.md](ai-collaboration-rules.md)에 있고, 바뀔 때마다 무엇이 왜 바뀌었는지를 커밋으로 남긴다.

## 사용

이 기준은 나에게만 적용한다. 팀 저장소의 `AGENTS.md`나 `CLAUDE.md`에 넣으면 팀원의 AI에도 적용되므로 넣지 않는다. 대신 홈 디렉터리의 전역 설정으로 내 컴퓨터의 모든 프로젝트에 적용한다.

먼저 이 저장소를 아래 경로에 clone한다. 아래 설정은 모두 이 경로를 가리킨다.

```sh
git clone https://github.com/jebiyeon02/ai-collaboration-rules.git ~/02_Work/05_Skills/ai-collaboration-rules
```

### Claude Code

`~/.claude/CLAUDE.md`에 아래 한 줄을 둔다.

```
@~/02_Work/05_Skills/ai-collaboration-rules/ai-collaboration-rules.md
```

### Codex

Codex는 `@` import를 읽지 않는다. `~/.codex/AGENTS.md`를 기준 파일의 심볼릭 링크로 만든다. 복사하지 않으므로 기준을 고치면 바로 반영된다.

```sh
ln -sf ~/02_Work/05_Skills/ai-collaboration-rules/ai-collaboration-rules.md ~/.codex/AGENTS.md
```

`~/.codex/AGENTS.md`에 이미 내용이 있으면 이 명령이 덮어쓴다. 먼저 내용을 확인한다.
