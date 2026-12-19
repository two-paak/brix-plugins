# BRIX for Codex

BRIX 팀 문서와 업무에 접근하는 공식 MCP 플러그인입니다. 현재 버전은 원격 MCP 연결을 제공합니다. 업무별 스킬은 아직 포함하지 않습니다.

## 설치

Codex CLI 0.179.0에서 검증한 명령입니다. 먼저 `codex mcp list`로 기존 연결을 확인하세요. 이미 수동으로 등록한 brix가 있으면 아래 전환 절차를 따르세요.

```sh
codex plugin marketplace add two-paak/brix-plugins
codex plugin add brix@brix
codex mcp login brix
```

브라우저에서 BRIX 계정으로 로그인하고 접근 권한을 승인하세요. 새 Codex 세션에서 “BRIX에서 내 워크스페이스를 조회해 줘”라고 요청하세요. GitHub 저장소가 연결된 팀에서는 “현재 저장소의 BRIX 개발 가이드를 읽어 줘”로 확인할 수 있습니다.

## 기존 설정과 문제 해결

- 수동 연결을 유지할 때는 플러그인을 중복 설치할 필요가 없습니다. 전환할 때는 기존 설정을 백업하고 `codex mcp get brix`로 대상을 확인한 다음, 수동 등록만 `codex mcp remove brix`로 제거하고 설치하세요.
- 로그인은 브라우저와 CLI를 같은 컴퓨터에서 진행합니다. 48196 포트를 사용하는 다른 로그인 창을 종료한 뒤 다시 시도하세요. 플러그인은 서버 전용 콜백과 공개 OAuth 클라이언트 ID를 지정합니다. 개인 토큰을 저장소에 넣지 마세요.
- 저장소를 찾을 수 없으면 GitHub 원격 이름, BRIX 팀 배정 및 접근 권한을 관리자와 확인하세요.
- 업데이트할 때는 `codex plugin marketplace upgrade brix`로 목록을 갱신하고 `codex plugin add brix@brix`로 설치 버전을 확인하세요. 제거하려면 `codex plugin remove brix@brix`를 사용하세요.

## 개발

저장소 루트에서 `codex plugin marketplace add .`로 로컬 카탈로그를 등록할 수 있습니다. 배포 시 `plugins/brix/.codex-plugin/plugin.json`의 버전을 갱신하세요. 스킬은 `plugins/brix/skills/<name>/SKILL.md`에 추가합니다.
