# 변경 기록

CubeShot, FBX_Exporter, MCP Python 런타임의 버전별 변경을 한곳에 적습니다. 세 가지는 같은 버전 번호를 쓰며, 기준은 각 `.uplugin`의 `VersionName`과 `MCP/unreal_tools_mcp/__init__.py`의 `__version__`입니다.

버전마다 무엇을 실행해 확인했는지는 [README의 검증 상태](README.md#검증-상태)에 적었습니다.

## 2.0.0 — 2026-10-24

커밋 `297c98f`, `b12c868`. 두 플러그인, MCP API, Python 런타임의 버전을 2.0.0으로 올렸습니다. 1.x와 호환을 유지하던 코드를 걷어낸 버전이라 1.x의 호출 형식·설정·작업 기록은 그대로 쓸 수 없습니다.

### 구형 호환 제거 (`297c98f`)

두 플러그인 공통:

- 완료될 때까지 기다리던 단일 실행 도구 `cubeshot_generate`, `fbx_exporter_export`와 그 비동기 어댑터를 제거했습니다. 촬영·추출은 `job_start`로 접수하고 `job_status`로 조회하며 `job_control`로 취소하거나 복구를 확인합니다.
- 등록하는 MCP 도구는 CubeShot 8개, FBX_Exporter 7개입니다. 1.2.0에서는 각각 9개와 8개였습니다.
- preflight는 `mesh_paths`·`options`·`profile_id`·`overrides` 형식의 배치 요청만 받습니다. 대상이 하나여도 배열로 보내며, 구형 `mesh_path`와 최상위 옵션 입력은 거부합니다.
- 플러그인별 MCP 서버 테이블(`cubeshot`, `fbx_exporter`) 설정의 병합, API 1.x manifest와 생성 상태의 자동 이전, capabilities 객체 변환, 이전 작업 응답 형식 변환을 제거했습니다. 구형 서버 테이블이 남아 있으면 setup과 CLI가 이름을 알려 주고 거부하므로 직접 지워야 합니다.
- manifest는 `api_version`, `minimum_runtime_version`, `capabilities`, `job_tools`를 반드시 선언해야 합니다. 이전 `compatible_tool_sets`는 제거했습니다.
- `.uplugin`의 `Whitelist*`/`Blacklist*` 키를 더는 해석하지 않습니다. `PlatformAllowList/DenyList`, `TargetAllowList/DenyList`, `SupportedTargetPlatforms`만 봅니다.
- 비활성 플러그인의 manifest는 읽지 않습니다. 비활성 구버전이 함께 설치돼 있어도 현재 플러그인의 설정·목록·호출을 막지 않으며, 활성 구버전은 거부합니다.
- 완료 시각이 없는 작업 기록을 파일 수정 시각으로 채워 주던 보정을 제거했습니다. 형식이 맞지 않는 기록은 고치지 않고 진단으로 남기며 원문을 보존합니다.
- `MCP/sync_runtime.py`, `cubeshot_common.py`, CLI의 `run_calls`/`default_project` 어댑터, 인자만 담던 export 예제를 제거했습니다. 동기화 스크립트는 `Scripts/sync_runtime.py` 하나이고, 요청 예제는 각 플러그인의 `MCP/examples/job-start.json`입니다.
- API 1.x로 캡처한 `tool-spec.json`과 `TOOL_REFERENCE.md`를 제거했습니다. 2.0.0 Editor의 실제 `tools/list` 응답으로 다시 만들어야 하며, 아직 만들지 않았습니다.

CubeShot:

- 단독 PNG 내보내기 `cubeshot_export_png`의 `overwrite` 기본값은 false입니다. 기존 파일을 바꾸려면 true를 명시해야 합니다.
- ViewModel은 미리보기와 표시 검증만 맡고, 저장을 실행할지는 controller가 판단합니다. 쓰지 않던 UI·촬영 wrapper를 제거했습니다.

FBX_Exporter:

- 이전 작업 프로젝트의 설정에서 출력 경로를 가져오던 이관 코드를 제거했습니다. 지금은 `/Script/FBX_Exporter.FBX_ExporterSettings`만 읽고, 읽는 과정에서 설정을 저장하지 않습니다.
- 쓰지 않던 대화상자 wrapper를 제거했습니다.

### 프리셋 검증과 복구 표시 (`b12c868`)

- 프리셋의 저장·읽기·가져오기가 같은 검증을 씁니다. 공백뿐인 표시 이름은 거부하고, 저장에 실패해도 편집 중인 옵션을 지우지 않습니다.
- 같은 ID의 프리셋 파일이 손상됐거나 지원하지 않는 형식이어도 덮어쓰려면 승인이 필요합니다. GUI는 확인창을 띄우고 MCP는 `overwrite=true`를 요구합니다.
- FBX_Exporter의 복구 journal 파일을 지우거나 되돌리면, 열려 있는 작업 이력의 누락 표시·경고·복사용 JSON에 반영됩니다.

## 1.2.0 — 2026-10-18 ~ 2026-10-24

커밋 `64f7def`, `1168a18`. 1.2.0의 마지막 커밋은 `1168a18`입니다.

### 작업 큐, 도킹 탭, MCP 도입 (`64f7def`)

- GUI와 MCP가 함께 쓰는 C++ 공통 런타임(`Shared/Native`)과 Python MCP 런타임(`MCP/`)을 추가하고, `Scripts/sync_runtime.py`로 각 플러그인에 배포하도록 했습니다.
- 두 플러그인에 프리셋, 단계 실행 작업 큐, MCP 도구를 넣고 FBX_Exporter에 도킹 탭을 추가했습니다(CubeShot의 도킹 탭은 1.0.0부터 있었습니다). GUI와 MCP는 같은 옵션 정규화·전체 배치 계획·출력 예약 검사를 씁니다.
- CubeShot: GUI는 전체 검사, 덮어쓰기 확인, 필요한 패키지 checkout, 재검사를 거친 뒤에만 큐에 접수합니다. MCP와 실행 큐는 확인창을 열지 않습니다. Nanite 메시는 fallback/LOD0으로 촬영하고 경고를 표시합니다. 자동 PNG는 저장한 Texture2D를 다시 읽지 않고 그 작업의 staging 이미지를 씁니다.
- FBX_Exporter: MaterialBaking의 기존 linear 모드를 베이크가 끝나면 되돌리고 HDR 모드는 건드리지 않습니다. Material JSON과 FBX 연결 규칙은 1.0.0과 같습니다.
- 이 시점의 Win64 Editor 실행 기록이 [MCP/VALIDATION.md](MCP/VALIDATION.md)입니다(검증 기준일 2026-10-16).

### workspace controller 분리 (`1168a18`)

- 행별 옵션, 입력 초안, 프리셋, 접수 snapshot, 작업 이력 관리를 Slate UI에서 떼어 공통 상태 코어(`UnrealToolsWorkspace.h`)와 플러그인별 controller로 옮겼습니다.
- 기본 옵션을 바꿔도 이미 추가한 행은 바뀌지 않게 했습니다. 기존 행은 직접 편집, 프리셋, 일괄 적용, 초기화로만 바뀝니다.
- 작업 서비스가 다시 만들어지면 인스턴스 세대 번호로 구분해 결과 캐시와 표시 작업 pin을 새 서비스에 연결합니다.
- MCP API·schema와 프리셋·작업 기록 형식은 바꾸지 않았습니다.
- 변경 내용과 그때 실행한 검사는 [MCP/WORKSPACE_VALIDATION.md](MCP/WORKSPACE_VALIDATION.md)에 있습니다.

## 1.0.0 — 2026-08-22 ~ 2026-09-01

- `87f6516` (2026-08-22): FBX_Exporter 추가.
- `5f224f9` (2026-08-23): CubeShot 추가.
- `88946d2` (2026-09-01): FBX_Exporter 보강.

`VALIDATION.md`가 언급하는 1.1은 이 저장소의 커밋으로 남아 있지 않습니다. `.uplugin`의 `VersionName`은 `88946d2`까지 1.0.0이고 `64f7def`에서 1.2.0이 됩니다.
