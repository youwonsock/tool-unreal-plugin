# tool-unreal-plugin

Unreal Engine 5.8 Editor에서 Static Mesh를 다루는 Editor 플러그인 두 개를 담은 저장소입니다.

| 플러그인 | 하는 일 |
| --- | --- |
| [CubeShot](Unreal_CubeShot/README.md) | Static Mesh를 앞·뒤·좌·우·위·아래 여섯 방향에서 촬영해 Texture2D 에셋으로 저장합니다. 고른 방향은 PNG로도 내보냅니다. |
| [FBX_Exporter](Unreal_FBX_Exporter/README.md) | Static Mesh를 FBX와 PBR 텍스처 세트(PNG)로 내보내 Unity 같은 외부 툴에서 쓸 수 있게 합니다. |

두 플러그인의 버전은 2.0.0입니다. **2.0.0 코드는 아직 Unreal Editor에서 빌드하거나 실행하지 않았습니다.** Editor에서 실행한 기록은 1.2.0까지이고, 2.0.0은 Unreal 없이 도는 검사만 통과한 상태입니다. 자세한 범위는 [검증 상태](#검증-상태)에, 버전별 변경은 [CHANGELOG.md](CHANGELOG.md)에 적었습니다.

## 무엇을 하는가

두 플러그인은 만드는 결과물만 다르고 일하는 방식은 같습니다.

- **도킹 탭**: Content Browser에서 고른 메시 여러 개를 목록에 담고 행마다 옵션을 따로 정합니다. 자주 쓰는 옵션은 프리셋으로 저장합니다.
- **실행 전 검사**: 만들어질 출력, 덮어쓰게 될 기존 출력, 경고와 오류를 모든 대상에 대해 미리 보여 줍니다. 오류가 하나라도 있으면 배치 전체를 접수하지 않습니다.
- **작업 큐**: 접수한 배치를 단계로 나눠 실행하고 단계 사이마다 Editor에 tick을 양보합니다. 취소는 안전한 단계 경계에서 적용합니다. Editor를 다시 시작했을 때 끝나지 않은 작업은 `interrupted`로 표시하고 자동으로 다시 실행하지 않습니다.
- **MCP 도구**: 메시 검색, 검사, 접수, 조회, 취소를 MCP 도구로도 제공합니다. CubeShot이 8개, FBX_Exporter가 7개입니다. GUI와 MCP는 같은 서비스와 작업 큐를 호출하므로 어느 쪽으로 실행해도 같은 규칙이 적용됩니다.

플러그인 폴더 하나만 다른 프로젝트에 복사해도 저장소의 나머지 없이 빌드·설치할 수 있게 구성했습니다. 두 플러그인을 함께 설치하면 MCP 연결 `unreal_tools` 하나에서 15개 도구를 씁니다.

### 저장소 구성

| 경로 | 내용 |
| --- | --- |
| `Unreal_CubeShot/`, `Unreal_FBX_Exporter/` | 플러그인. 각자의 옵션·배치 계획·실행 서비스, Slate GUI, MCP 어댑터, 촬영/추출 구현이 `Source/`에 있습니다. |
| `Shared/Native/` | GUI와 MCP가 함께 쓰는 C++ 런타임의 원본입니다. 작업 큐, 프리셋, 출력 예약, 복구, 이력을 맡습니다. |
| `MCP/` | Python 쪽 원본입니다. MCP 설정 설치기, 호출 CLI, 도구 문서 생성기와 테스트가 있습니다. |
| `Scripts/` | `sync_runtime.py`가 위 두 원본을 각 플러그인 안으로 복사합니다. `test_workspace.py`는 Unreal 없이 돌리는 C++ 검사입니다. |

GUI는 선택·편집·확인·결과 표시를, MCP 어댑터는 JSON schema·스레드 전환·응답 포장을 맡고, 실제 판단과 실행은 둘이 공유하는 서비스에 있습니다. 탭의 상태(대상 목록, 행별 옵션, 편집 중인 입력)는 Unreal 없이 컴파일되는 상태 코어 `UnrealToolsWorkspace.h`와 플러그인별 controller가 관리하고, Slate 코드는 화면 표시와 확인창만 다룹니다.

## 사용법

### 설치

1. UE 5.8 Win64 Editor가 필요합니다. MCP를 쓰려면 Python 3.11 이상도 필요합니다.
2. `Unreal_CubeShot`이나 `Unreal_FBX_Exporter` 폴더를 프로젝트의 `Plugins` 아래에 복사합니다. 플러그인은 `.uplugin`으로 찾으므로 폴더 이름은 바꿔도 됩니다(플러그인 문서의 예시 경로는 `Plugins/Unreal_CubeShot`, `Plugins/FBX_Exporter`). 이 저장소를 통째로 두고 쓰려면 저장소 폴더를 `.uproject`의 `AdditionalPluginDirectories`에 등록합니다.
3. Editor 타깃을 빌드합니다. 엔진의 `ModelContextProtocol` 플러그인은 `.uplugin` 의존성으로 함께 켜집니다.
4. Editor의 `Tools` 메뉴에서 `CubeShot` 또는 `FBX Exporter` 탭을 엽니다.

탭 사용 순서, 옵션, 출력 규칙은 플러그인마다 다릅니다. [CubeShot README](Unreal_CubeShot/README.md)와 [FBX_Exporter README](Unreal_FBX_Exporter/README.md)를 보세요.

### MCP로 호출

Editor를 닫고 프로젝트 루트에서 설정을 설치한 뒤 Editor를 다시 엽니다.

```powershell
python tool-unreal-plugin/MCP/setup_mcp.py --project <프로젝트>.uproject --dry-run
python tool-unreal-plugin/MCP/setup_mcp.py --project <프로젝트>.uproject
python -m pip install -r tool-unreal-plugin/MCP/requirements.txt
python tool-unreal-plugin/MCP/call_mcp.py --list-tools
```

촬영과 추출은 `job_start`로 접수하고 `job_status`로 조회합니다. 설정 파일 처리, CLI, 요청 형식, 오류 계약은 [MCP 안내](MCP/README.md)에 있습니다.

### 두 플러그인에 공통인 동작

옵션은 행마다 따로 보관합니다. `Edit defaults for new targets`에서 정한 기본 옵션은 **그 뒤에 추가하는 대상에만** 복사됩니다. 기존 행을 선택하거나 편집 화면을 여는 것만으로는 옵션이 바뀌지 않습니다.

- 행을 편집하면 그 행만 바뀝니다. 프리셋도 지금 편집 중인 범위(기본 옵션 또는 그 행)에만 적용됩니다.
- `Apply current options to selected/checked rows`는 지금 편집 중인 값을 체크한 행들에 복사합니다. 체크 선택과 편집·미리보기 대상은 서로 별개이고, 실행은 목록 순서를 따릅니다.
- 행의 `Reset`이나 `Reset to defaults`는 현재 기본 옵션을 그 행에 복사합니다.
- 검사·실행·일괄 적용·프리셋 저장 전에 입력을 확정합니다. 잘못된 입력을 마지막 유효 값으로 조용히 바꾸지 않습니다.
- 기본 옵션에 오류가 있으면 새 대상 추가와 기본값 복사를 막지만, 이미 올바르게 구성한 행은 실행할 수 있습니다. 대상 행에 오류가 있으면 배치 전체를 접수하지 않습니다.
- 프리셋을 지워도 이미 복사된 옵션은 남습니다. 재시도는 작업 기록에 남은 원래 옵션을 쓰며 덮어쓰기는 다시 승인해야 합니다.

탭의 상태는 플러그인 모듈이 Editor 세션 동안 갖고 있습니다. 탭을 닫았다 열면 대상·옵션·편집 범위·이력 선택이 그대로 돌아옵니다. Editor를 다시 시작하면 실행하지 않은 목록은 비워지고, 작업 기록과 저장한 사용자 프리셋은 남습니다.

프리셋은 프로젝트의 `Saved/<플러그인>/Profiles`에 JSON으로 저장합니다. 기본 프리셋은 고치거나 지울 수 없고, 사용자 프리셋은 저장·삭제·가져오기·내보내기를 할 수 있습니다. 출력 덮어쓰기 승인은 프리셋에 담지 않습니다. 저장·읽기·가져오기는 같은 검증을 거치며 공백뿐인 표시 이름은 거부합니다. 같은 ID의 파일이 이미 있으면 손상됐거나 지원하지 않는 형식이어도 교체 승인이 필요합니다. GUI는 확인창을 띄우고 MCP는 `overwrite=true`를 요구하며, 거절하면 기존 파일을 그대로 둡니다.

작업 이력의 결과는 작업 ID와 작업 revision 기준으로 20개까지 캐시합니다. 다른 작업이 진행 중이어도 보고 있는 과거 결과를 다시 조회하지 않으며, 새로고침과 탭 재개방은 상태를 다시 확인합니다. 작업 서비스가 다시 만들어지면(예: MCP 재등록) 주소와 revision이 같아도 인스턴스 세대 번호(`UnrealToolsServiceInstance.h`)로 구분해 캐시와 표시 작업 pin을 새 서비스에 연결합니다. 세대 번호는 작업 기록이나 MCP 응답에 저장하지 않습니다.

### 공통 코드를 고칠 때

`Shared/Native/`와 `MCP/`가 원본이고 각 플러그인 안의 사본은 배포본입니다. 원본을 고친 뒤 동기화하며 배포본은 직접 고치지 않습니다.

```sh
python3 Scripts/sync_runtime.py           # 원본을 두 플러그인으로 복사
python3 Scripts/sync_runtime.py --check   # 원본과 배포본이 다른지만 확인
python3 Scripts/test_workspace.py
python3 -m unittest discover -s MCP/tests -q
python3 -m unittest discover -s Unreal_CubeShot/MCP/tests -q
```

`--python-only`는 C++ 헤더 동기화를 건너뜁니다. 원본 헤더가 빠져 있으면 오류로 처리합니다. Python 테스트는 `MCP/requirements.txt`를 설치한 가상환경에서 실행합니다.

## 검증 상태

**지금 저장소에 있는 2.0.0 코드는 Unreal Editor에서 빌드한 적이 없고, Automation 테스트도 실행한 적이 없습니다.** 커밋 `64f7def` 뒤에 들어간 세 커밋(`1168a18` workspace controller 분리, `297c98f` 2.0.0 구형 호환 제거, `b12c868` 프리셋 검증 수정)을 Unreal이 설치되지 않은 환경에서 작업했기 때문입니다.

확인하지 못한 것은 다음과 같습니다.

- UE 5.8 Win64 Editor 타깃 빌드. C++가 컴파일되는지부터 확인되지 않았습니다.
- 두 플러그인의 Automation 테스트(`CubeShot.Editor`, `FBX_Exporter.Editor`). 테스트 코드는 저장소에 있지만, 위 세 커밋에서 새로 쓰거나 고친 테스트를 포함해 2.0.0 코드로는 실행하지 않았습니다.
- 실제 MCP 도구 등록(8개/7개)과 호출.
- Slate UI 동작, GPU 촬영과 베이크, Texture2D·PNG·FBX의 실제 출력.
- UAT `BuildPlugin`으로 만든 독립 패키지.
- 실제 `tools/list` 응답으로 만드는 `tool-spec.json`과 `TOOL_REFERENCE.md`. 2.0.0용은 아직 만들지 않았습니다.

따라서 이 저장소의 README들이 설명하는 동작은 2.0.0 코드가 하도록 작성된 내용이며, 2.0.0을 실행해 확인한 결과가 아닙니다.

Unreal 없이 실행한 검사는 아래와 같습니다. 2026-10-24의 마지막 변경(`b12c868`) 때 기록한 결과이고, 상세는 [MCP/WORKSPACE_VALIDATION.md](MCP/WORKSPACE_VALIDATION.md)에 있습니다.

| 검사 | 기록된 결과 | 확인하는 범위 |
| --- | --- | --- |
| `python3 Scripts/test_workspace.py` | 원본과 두 배포본 각각 상태 코어 25개, 서비스 세대 9개 통과. Slate 소유권 정적 검사 2개 통과 | `UnrealToolsWorkspace.h`와 `UnrealToolsServiceInstance.h`를 Unreal 헤더 없이 컴파일해 실행합니다. UE 타입을 쓰는 controller와 Slate 코드는 컴파일하지 않습니다. |
| `python -m unittest discover -s MCP/tests -q` | 88개 통과 | 설정 설치, 연결, 호출 CLI, 문서 생성의 계약입니다. MCP 전송은 모의 세션이며 실제 Editor 서버에 연결하지 않습니다. |
| `python -m unittest discover -s Unreal_CubeShot/MCP/tests -q` | 1개 통과 | 플러그인 하나만 복사한 상태의 설치 smoke입니다. |
| `python3 Scripts/sync_runtime.py --check` | 일치 | 원본과 두 플러그인 배포본의 파일이 같은지 봅니다. |

Editor에서 실제로 실행한 기록은 1.2.0 시점의 것만 있습니다. [MCP/VALIDATION.md](MCP/VALIDATION.md)가 그 기록(검증 기준일 2026-10-16, UE 5.8 Win64 Editor)입니다. 거기서 가리키는 증거 파일은 당시 작업 프로젝트에 있고 이 저장소에는 없습니다. 그 결과를 2.0.0 코드의 결과로 넘겨받지 않습니다.

Editor가 있는 환경에서 이어서 확인할 항목은 [WORKSPACE_VALIDATION.md의 후속 확인 목록](MCP/WORKSPACE_VALIDATION.md#unreal-환경에서의-후속-확인)에 정리돼 있습니다.

## 문서

- [CubeShot README](Unreal_CubeShot/README.md), [CubeShot MCP 도구](Unreal_CubeShot/MCP/README.md)
- [FBX_Exporter README](Unreal_FBX_Exporter/README.md), [FBX_Exporter MCP 도구](Unreal_FBX_Exporter/MCP/README.md)
- [MCP 안내](MCP/README.md): 설치, 설정, CLI, 작업 접수와 오류 계약
- [CHANGELOG.md](CHANGELOG.md): 버전별 변경
- [MCP/VALIDATION.md](MCP/VALIDATION.md): 1.2.0 시점의 Win64 Editor 실행 기록
- [MCP/WORKSPACE_VALIDATION.md](MCP/WORKSPACE_VALIDATION.md): `64f7def` 이후 변경과 Unreal 없이 실행한 검사의 기록
