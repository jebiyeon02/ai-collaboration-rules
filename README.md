# ai-collaboration-rules

코드를 작성할 때 나와 AI의 역할을 나누는 기준이다. 기준은 [ai-collaboration-rules.md](ai-collaboration-rules.md)에 있고, 바뀔 때마다 무엇이 왜 바뀌었는지를 커밋으로 남긴다.

## 사용

내 컴퓨터의 모든 프로젝트에 적용하려면 `~/.claude/CLAUDE.md`에 아래 한 줄을 둔다.

```
@~/02_Work/05_Skills/ai-collaboration-rules/ai-collaboration-rules.md
```

특정 프로젝트 저장소에 넣으려면 그 프로젝트 루트에서 실행한다.

```sh
cat ~/02_Work/05_Skills/ai-collaboration-rules/ai-collaboration-rules.md >> AGENTS.md
```
