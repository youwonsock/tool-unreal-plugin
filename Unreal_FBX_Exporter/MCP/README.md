# FBX_Exporter MCP 도구

FBX_Exporter가 등록하는 MCP 도구 7개와, 이 플러그인만 설치했을 때의 설정·호출 방법입니다. 설정 파일 처리, 작업 접수와 대기, 이력과 오류 계약처럼 두 플러그인에 공통인 내용은 [저장소의 MCP 안내](../../MCP/README.md)에 있습니다.

## 무엇을 하는가

| 도구 | 기능 |
| --- | --- |
| `fbx_exporter_status` | 프로젝트·API·출력 기본 경로·실행 가능 상태 |
| `fbx_exporter_find_meshes` | query/root/limit로 메시 검색 |
| `fbx_exporter_preflight` | LOD0/UV0, 출력 경로, 덮어쓰기 필요 여부 검사. 파일을 만들지 않음 |
| `fbx_exporter_profiles` | 프리셋 list/get/save/delete |
| `fbx_exporter_job_start` | 순서가 고정된 배치 접수 |
| `fbx_exporter_job_status` | job_id 또는 request_id로 조회 |
| `fbx_exporter_job_control` | 취소 또는 검토한 복구 확인 |

기본 출력 위치는 현재 프로젝트의 `Saved/FBX_Exporter/Exports`이고, 기본 해상도는 2048, 모든 맵 선택, 임베드 끔입니다. `options`에는 output_root, resolution, maps, embed_textures, reuse_direct_textures, output_layout을 넣습니다. `maps: []`는 FBX만 만드는 geometry-only이며 NullRHI에서도 쓸 수 있습니다. `overwrite=true`는 그 메시의 출력 폴더를 사용자 파일까지 포함해 통째로 교체하므로, 먼저 preflight로 교체 범위를 확인하세요.

추출을 완료까지 기다려 주는 단일 호출은 없습니다. `fbx_exporter_job_start`로 접수하고 `fbx_exporter_job_status`로 조회합니다.

## 사용법

### 설치와 실행

UE 5.8 Win64 Editor와 Python 3.11 이상이 필요합니다. 플러그인 폴더 전체를 프로젝트의 `Plugins`에 복사하고 Editor를 빌드합니다. Editor를 닫고 아래 명령을 실행한 뒤 다시 열어, Codex에서 프로젝트의 MCP 설정을 다시 로드합니다.

```powershell
python Plugins/FBX_Exporter/MCP/setup_mcp.py --dry-run
python Plugins/FBX_Exporter/MCP/setup_mcp.py
python -m pip install -r Plugins/FBX_Exporter/MCP/requirements.txt
python Plugins/FBX_Exporter/MCP/call_mcp.py --list-tools
python Plugins/FBX_Exporter/MCP/call_mcp.py fbx_exporter_job_start --arguments-file Plugins/FBX_Exporter/MCP/examples/job-start.json --wait
```

플러그인을 `Plugins/FBX_Exporter`에 둔 경우의 경로입니다. 프로젝트 밖에서 실행할 때는 `--project <전체경로.uproject>`를 붙입니다. 이 폴더의 CLI는 이 플러그인의 도구만 호출합니다. 다른 플러그인도 설치돼 있으면 setup이 프로젝트 전체를 검색해 통합 연결 `unreal_tools`에 함께 넣습니다.

### 요청 형식

검사(`preflight`)와 접수(`job_start`)는 같은 형식을 씁니다. 대상이 하나여도 `mesh_paths` 배열로 보냅니다.

```json
{"mesh_paths":["/Engine/BasicShapes/Cube.Cube"],"options":{"resolution":2048},"overrides":{}}
```

옵션은 대상별 `overrides` → 공통 `options` → `profile_id`의 프리셋 → 기본값 순서로 적용됩니다. 접수에는 UUID `request_id`가 필요하고, CLI는 생략하면 만들어서 출력합니다. 예제는 `examples/*.json`에 `tool`/`arguments` 형식으로 있습니다. `--wait`, 재접수 규칙, 작업 상태, 복구 확인(`acknowledge_recovery`)은 [MCP 안내의 작업 접수·대기·재연결](../../MCP/README.md#작업-접수대기재연결)을 보세요.

### 기록 위치

| 내용 | 프로젝트 안의 경로 |
| --- | --- |
| CLI 호출 기록 | `Saved/FBX_Exporter/MCPCalls` |
| 작업 기록 | `Saved/FBX_Exporter/Jobs` |
| 프리셋 | `Saved/FBX_Exporter/Profiles` |

## 검증 상태

이 도구들의 검증 상태는 저장소 전체와 같으며 [루트 README의 검증 상태](../../README.md#검증-상태) 한 곳에 적었습니다.

도구별 입력·출력 schema 문서(`tool-spec.json`, `TOOL_REFERENCE.md`)는 Editor의 실제 `tools/list` 응답을 캡처해 `MCP/generate_tool_docs.py`로 만듭니다. 2.0.0용 파일은 아직 만들지 않았습니다. 만드는 방법은 [MCP 안내의 schema와 문서 검사](../../MCP/README.md#실제-schema와-문서-검사)에 있습니다.
