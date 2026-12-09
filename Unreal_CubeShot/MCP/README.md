# CubeShot MCP 도구

CubeShot이 등록하는 MCP 도구 8개와, 이 플러그인만 설치했을 때의 설정·호출 방법입니다. 설정 파일 처리, 작업 접수와 대기, 이력과 오류 계약처럼 두 플러그인에 공통인 내용은 [저장소의 MCP 안내](../../MCP/README.md)에 있습니다.

## 무엇을 하는가

| 도구 | 기능 |
| --- | --- |
| `cubeshot_status` | 프로젝트·API·실행 가능 상태 |
| `cubeshot_find_meshes` | query/root/limit로 메시 검색 |
| `cubeshot_preflight` | 배치 출력 검사. 파일을 만들지 않음 |
| `cubeshot_profiles` | 프리셋 list/get/save/delete |
| `cubeshot_job_start` | 순서가 고정된 배치 접수 |
| `cubeshot_job_status` | job_id 또는 request_id로 조회 |
| `cubeshot_job_control` | 취소 또는 검토한 복구 확인 |
| `cubeshot_export_png` | 이미 있는 Texture2D의 source를 PNG로 내보내기. 기본 overwrite=false |

촬영 기본값은 512, Orthographic, Transparent, Auto Fit이며 배치의 PNG 자동 저장은 꺼져 있습니다. `options`에는 resolution, projection, background, background_texture, solid_color, auto_fit, camera_distance, field_of_view, ortho_width, export_png, png_directions, trim_transparent, padding_pixels, quarter_turns를 넣습니다. Texture2D나 PNG를 교체하려면 `overwrite=true`를 명시해야 합니다. 단독 PNG 내보내기의 trim·padding·rotation은 원본 RGBA를 다시 샘플링하지 않습니다.

촬영을 완료까지 기다려 주는 단일 호출은 없습니다. `cubeshot_job_start`로 접수하고 `cubeshot_job_status`로 조회합니다.

## 사용법

### 설치와 실행

UE 5.8 Win64 Editor와 Python 3.11 이상이 필요합니다. 플러그인 폴더 전체를 프로젝트의 `Plugins`에 복사하고 Editor를 빌드합니다. Editor를 닫고 아래 명령을 실행한 뒤 다시 열어, Codex에서 프로젝트의 MCP 설정을 다시 로드합니다.

```powershell
python Plugins/Unreal_CubeShot/MCP/setup_mcp.py --dry-run
python Plugins/Unreal_CubeShot/MCP/setup_mcp.py
python -m pip install -r Plugins/Unreal_CubeShot/MCP/requirements.txt
python Plugins/Unreal_CubeShot/MCP/call_mcp.py --list-tools
python Plugins/Unreal_CubeShot/MCP/call_mcp.py cubeshot_job_start --arguments-file Plugins/Unreal_CubeShot/MCP/examples/job-start.json --wait
```

플러그인을 `Plugins/Unreal_CubeShot`에 둔 경우의 경로입니다. 프로젝트 밖에서 실행할 때는 `--project <전체경로.uproject>`를 붙입니다. 이 폴더의 CLI는 이 플러그인의 도구만 호출합니다. 다른 플러그인도 설치돼 있으면 setup이 프로젝트 전체를 검색해 통합 연결 `unreal_tools`에 함께 넣습니다.

### 요청 형식

검사(`preflight`)와 접수(`job_start`)는 같은 형식을 씁니다. 대상이 하나여도 `mesh_paths` 배열로 보냅니다.

```json
{"mesh_paths":["/Engine/BasicShapes/Cube.Cube"],"options":{"resolution":512},"overrides":{}}
```

옵션은 대상별 `overrides` → 공통 `options` → `profile_id`의 프리셋 → 기본값 순서로 적용됩니다. 접수에는 UUID `request_id`가 필요하고, CLI는 생략하면 만들어서 출력합니다. 예제는 `examples/*.json`에 `tool`/`arguments` 형식으로 있습니다. `--wait`, 재접수 규칙, 작업 상태, 복구 확인(`acknowledge_recovery`)은 [MCP 안내의 작업 접수·대기·재연결](../../MCP/README.md#작업-접수대기재연결)을 보세요.

### 기록 위치

| 내용 | 프로젝트 안의 경로 |
| --- | --- |
| CLI 호출 기록 | `Saved/CubeShot/MCPCalls` |
| 작업 기록 | `Saved/CubeShot/Jobs` |
| 프리셋 | `Saved/CubeShot/Profiles` |

## 검증 상태

이 도구들의 검증 상태는 저장소 전체와 같으며 [루트 README의 검증 상태](../../README.md#검증-상태) 한 곳에 적었습니다.

도구별 입력·출력 schema 문서(`tool-spec.json`, `TOOL_REFERENCE.md`)는 Editor의 실제 `tools/list` 응답을 캡처해 `MCP/generate_tool_docs.py`로 만듭니다. 2.0.0용 파일은 아직 만들지 않았습니다. 만드는 방법은 [MCP 안내의 schema와 문서 검사](../../MCP/README.md#실제-schema와-문서-검사)에 있습니다.
