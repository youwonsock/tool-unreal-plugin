# FBX_Exporter

Content Browser에서 고른 Static Mesh를 FBX와 PBR 텍스처 세트로 내보내는 Unreal Editor 플러그인입니다. Unity 같은 외부 툴에서 후처리할 수 있는 형태로 꺼내는 것이 목적입니다. UE 5.8 Win64 Editor용이며 버전은 2.0.0입니다(`FBX_Exporter.uplugin`의 `VersionName`). 버전별 변경은 [CHANGELOG](../CHANGELOG.md)에 있습니다.

## 무엇을 하는가

- 여러 Static Mesh를 한 번에 내보냅니다. 메시마다 폴더 하나와 FBX 파일 하나를 만듭니다.
- `Base Color`, `Normal`, `Mask`, `Occlusion`, `Emission`, `Opacity/Opacity Mask` 맵을 골라서 내보냅니다. 고른 맵만 베이크하고 FBX에 연결하고 JSON에 기록합니다. 맵을 모두 끄면 텍스처 참조가 없는 FBX만(geometry-only) 만듭니다.
- 베이크 해상도는 `512`, `1024`, `2048`, `4096`이며 기본값은 `2048`입니다.
- 머티리얼에 직접 연결된 원본 Texture2D를 쓸 수 있으면 베이크하지 않고 그대로 재사용할 수 있습니다.
- `Embed selected textures in FBX`를 켜면 외부 PNG와 같은 바이트를 FBX 안에 넣습니다. 끄면 `Textures/...` 상대 경로로 연결합니다.
- FBX SDK 2020.2로 후처리해 LOD0의 polygon material index를 검증하고 머티리얼과 텍스처를 연결합니다.
- 기존 메시 폴더를 덮어쓸 때는 폴더 전체가 교체된다는 것을 알리고, 임시 staging을 거쳐 실패하면 기존 폴더와 백업이 남도록 합니다.
- 도킹 탭과 MCP 도구 7개가 같은 실행 서비스와 작업 큐를 씁니다. 플러그인 폴더만 다른 프로젝트에 옮겨도 그 프로젝트에서 메시 검색·사전 검사·추출을 쓸 수 있으며, 특정 작업 프로젝트나 CubeShot, 프로젝트별 Python 스크립트에 의존하지 않습니다.

Unreal 에셋은 수정하지 않습니다. Unity 머티리얼, Unity 메타데이터, 머티리얼 설정 파일은 만들지 않으므로 외부 툴에서 직접 구성해야 합니다.

### 출력 구조

출력 루트 아래에 메시 이름으로 폴더가 생깁니다. 파일명에 쓸 수 없는 문자는 `_`로 바뀌고, 슬롯 이름이 대소문자를 무시했을 때 겹치면 `_Slot<index>`가 붙습니다.

```text
<출력 루트>/
└─ <메시 이름>/
   ├─ <메시 이름>.fbx
   ├─ <메시 이름>_Materials.json   # 맵을 하나 이상 고른 경우
   └─ Textures/                    # 맵을 하나 이상 고른 경우
      ├─ <머티리얼 슬롯>_BaseColor.png
      ├─ <머티리얼 슬롯>_Normal.png
      ├─ <머티리얼 슬롯>_Mask.png
      ├─ <머티리얼 슬롯>_Occlusion.png
      ├─ <머티리얼 슬롯>_Emission.png
      └─ <머티리얼 슬롯>_Opacity.png
```

머티리얼이 Masked 블렌드 모드이면 마지막 파일은 `OpacityMask.png`가 됩니다.

임베드를 켜도 외부 `Textures` 폴더는 함께 만듭니다. 임베드를 읽지 못하는 프로그램에서 쓰거나 직접 다시 연결·편집할 때 쓰기 위해서입니다. 임베드를 껐다면 FBX와 `Textures` 폴더를 함께 옮겨야 합니다. 실제 텍스처 연결 정보는 FBX 안에 있고, JSON은 맵·색 공간·재질 규칙을 적어 둔 메타데이터입니다. Blender, Maya, 3ds Max 같은 3D 제작 프로그램(DCC)이 자동으로 읽는 파일은 아닙니다.

`Mask.png`의 채널 구성:

| 채널 | 값 |
| --- | --- |
| R | Metallic |
| G | Ambient Occlusion |
| B | `255` 고정값 |
| A | `1 - Roughness`로 계산한 Smoothness |

`Opacity`/`OpacityMask` PNG는 RGB와 A 모두 `1=불투명`입니다. `BaseColor`를 고르면 Opacity 맵을 따로 고르지 않아도 BaseColor의 알파에 Opacity 또는 OpacityMask가 들어갑니다. Emission 베이크의 실제 스케일은 FBX의 `EmissiveFactor`와 `UE_PBR_EmissionScale`, JSON의 `emissionScale`에 기록합니다.

### Material JSON (schemaVersion 1)

맵을 하나 이상 고르면 `<메시 이름>_Materials.json`을 만듭니다. 최상위에는 `sourceStaticMesh`, `fbxFile`, `bakeResolution`, `selectedMaps`, `texturesEmbedded`, `maskLayout`, `opacityConvention`, `materials`가 들어갑니다. `materials`의 각 항목은 `fbxMaterialIndex`, `sourceSlots[{slotIndex,slotName}]`, nullable `materialPath`, `blendMode`, `baseColorAlpha`, `emissionScale`, `maps[{map,file,colorSpace}]`를 기록합니다. DCC가 FBX의 투명도 표준 속성을 다르게 해석할 때는 JSON의 `opacityConvention`과 FBX 머티리얼의 `UE_PBR_OpacityConvention`(`1=Opaque`)을 기준으로 삼으세요.

### 텍스처와 FBX의 세부 규칙과 제한

- 메시에 유효한 LOD0 렌더 데이터가 있어야 합니다. 텍스처를 내보내려면 UV0와 렌더링이 되는 Editor가 필요하며, `-nullrhi`에서는 geometry-only만 됩니다.
- 직접 재사용은 그 머티리얼 속성이 엔진에서 활성 상태일 때만 합니다. 예를 들어 기본 volumetric translucent 머티리얼의 Metallic/Roughness는 엔진 기본값으로 베이크하며, 비활성 입력에 연결된 원본 텍스처로 이 규칙을 건너뛰지 않습니다.
- 직접 재사용하는 소스는 Texture2D의 SRGB/legacy gamma 설정을 반영해 RGBA32F 선형 데이터로 읽습니다. 리사이즈, 채널 선택, HDR 정규화를 마친 뒤 최종 PNG에서만 8-bit로 바꿉니다.
- HDR Emission은 최대 RGB와 1 이상인 `emissionScale`로 정규화합니다. 되돌릴 때는 sRGB PNG의 RGB를 선형으로 decode한 뒤 scale을 곱합니다. 베이크 경로와 직접 재사용 경로 모두 FBX와 JSON에 scale을 기록합니다.
- FBX는 바이너리 형식이고 LOD0과 Vertex Color를 포함합니다. Collision과 Source Mesh는 포함하지 않습니다. 빠졌거나 쓰이지 않는 머티리얼 슬롯은 경고로 알립니다.
- Runtime Virtual Texture, Substrate Front Material, Custom HLSL은 경고를 낼 수 있으며, 외부 툴의 셰이더로 변환해 주지 않습니다.
- 파일명은 Windows 예약 이름과 끝의 점·공백을 처리합니다. 대소문자를 정규화한 경로가 겹치면 배치를 거부합니다.

## 사용법

### 설치

UE 5.8 환경에서 플러그인 폴더 전체를 다음처럼 둡니다. 엔진의 `ModelContextProtocol` 플러그인이 필요하며 `FBX_Exporter.uplugin`의 의존성으로 함께 켜집니다. 이 엔진 플러그인과 C++ API가 없는 엔진 버전에서는 호환 작업을 먼저 해야 합니다.

```text
<프로젝트>/Plugins/FBX_Exporter/
├─ FBX_Exporter.uplugin
├─ Source/
├─ Config/
├─ MCP/
└─ README.md
```

프로젝트 파일을 생성하고 대상 엔진으로 Editor를 빌드한 뒤 플러그인을 켭니다. 다른 엔진 버전에서 만든 `Binaries`/`Intermediate`를 그대로 쓰는 것은 지원하지 않습니다. 배포용 패키지는 엔진의 `RunUAT BuildPlugin`으로 만들 수 있고, `Config/FilterPlugin.ini`가 README와 MCP 폴더를 패키지에 포함합니다.

저장소를 통째로 프로젝트 안에 두고 쓸 때는 `.uproject`에 `AdditionalPluginDirectories: ["tool-unreal-plugin"]`을 넣어 저장소 폴더를 참조합니다. `Plugins` 아래에 직접 복사했다면 이 설정은 필요 없습니다.

### 도킹 탭에서 내보내기

`Tools → FBX Exporter`로 탭을 엽니다. Content Browser의 `Export Static Meshes + Textures` 메뉴는 선택한 메시를 이 탭에 추가합니다.

1. Content Browser 선택이나 드래그 앤 드롭으로 메시를 추가합니다. 같은 에셋 경로는 한 번만 들어갑니다. 행의 Up/Down/Remove로 순서를 바꾸고, 체크박스로 여러 대상을 골라 옵션을 한꺼번에 적용하거나 지웁니다.
2. 프리셋 `PBR`(2048, 모든 맵, 직접 재사용 켬, 임베드 끔)이나 `Geometry Only`를 고릅니다. Geometry Only에서는 해상도와 텍스처 관련 옵션이 비활성화됩니다.
3. 출력 루트, 맵, 임베드, 경로 레이아웃을 정합니다. 행의 `Edit options`를 누르면 같은 컨트롤로 그 대상만 편집합니다. `Preserve asset path`는 `/Game/A/SM_X.SM_X`를 `<출력 루트>/Game/A/SM_X`로 내보냅니다.
4. `Inspect output plan`으로 모든 대상에 대해 만들어질 FBX·JSON·슬롯별 PNG 파일명, 교체될 폴더와 기존 파일, 경고와 충돌을 확인합니다. 모든 대상을 끝까지 검사한 뒤 오류를 모아 보여 줍니다.
5. 기존 폴더를 교체할 때만 승인 체크박스를 켜고 `Queue export`를 누릅니다. 이 승인은 프리셋에 저장되지 않고 접수하면 꺼집니다.
6. 결과에서 출력 폴더 열기, 경로 복사, 첫 PNG 미리보기, 결과 JSON 복사, 실패 재시도, 미실행 항목 실행을 할 수 있습니다. 기록을 골라 이전 작업도 봅니다. 재시도는 새 작업이며 덮어쓰기를 다시 확인합니다.

탭을 닫아도 접수한 작업은 계속되고, 다시 열면 작업 기록과 결과가 보입니다.

행별 옵션이 어떻게 적용되는지, 프리셋 파일과 탭 상태가 어떻게 보관되는지는 CubeShot과 같습니다. [루트 README의 공통 동작](../README.md#두-플러그인에-공통인-동작)에 적었습니다. 아래는 이 플러그인에만 해당하는 내용입니다.

- **출력 루트**: 탭의 기본 출력 루트는 프로젝트 설정에 저장된 값, 없으면 `<프로젝트>/Exports/StaticMeshTextures`입니다. 마지막으로 쓴 출력 폴더를 프로젝트 설정에 저장해 다음에 다시 씁니다. MCP의 기본값 `Saved/FBX_Exporter/Exports`와는 다릅니다. 프리셋을 적용해도 지금 편집 중인 범위의 출력 루트는 바뀌지 않습니다.
- **프리셋**: 사용자 프리셋은 `Saved/FBX_Exporter/Profiles`에 저장합니다. 고른 사용자 프리셋이 지워지면 새로고침이나 탭 재개방 때 선택만 PBR로 돌아가고, 편집한 옵션과 출력 경로는 남습니다.
- **고급 JSON**: 접혀 있는 Advanced 영역의 JSON은 현재 행의 **부분 수정**입니다. `{"maps":[]}`는 해상도와 출력 경로는 두고 맵만 끕니다. `{}`는 아무것도 바꾸지 않으며, 기본값으로 돌아가려면 `Reset to defaults`를 씁니다. 잘못된 JSON 원문은 고치거나 덮어쓸 때까지 남고, 포커스를 옮기거나 다른 컨트롤을 만져도 오류를 숨기지 않습니다.
- **맵 선택과 초안**: 출력 경로나 JSON이 잘못된 상태에서도 맵을 켜고 끈 것은 현재 초안에 쌓입니다. 경로만 고치면 쌓아 둔 맵 선택이 그대로 적용되고, 먼저 입력한 유효한 JSON이 나중의 맵 선택을 되돌리지 않습니다.
- **검사 결과의 유효성**: 대상이나 옵션을 바꾸면 출력 계획의 요약과 상세가 함께 "다시 검사 필요"로 바뀝니다. 초기화, 프리셋, 일괄 적용으로 값을 덮어쓴 범위의 입력 오류만 사라집니다.
- **결과 JSON 복사**: `Copy result JSON`은 지금 보고 있는 이력의 결과를 그대로 복사하고, 작업 이력이 없으면 빈 문자열을 복사합니다.

### 단계 실행과 취소

작업은 검사 → geometry → 슬롯·맵 의존 그룹 → 파일 구성 → 검증 → 게시 → 정리 순서로 실행하고, 단계 사이마다 Editor에 tick을 양보합니다. 한 번에 FBX 작업 하나만 실행합니다.

UObject 접근, 렌더링, FBX SDK 호출은 게임 스레드에서 합니다. PNG 쓰기는 소유권을 넘긴 픽셀과 경로만 작업 스레드로 보냅니다. PNG를 저장하면 픽셀 버퍼를 바로 해제해 모든 슬롯·맵의 float 버퍼가 쌓이지 않게 합니다. GPU 베이크와 FBX SDK 호출이 도는 동안에는 응답과 취소 처리가 늦어질 수 있습니다.

- **취소**: `Request cancel`은 안전한 단계 경계에서 적용합니다. 게시를 시작한 메시의 출력은 끝까지 마칩니다. 마지막 메시가 이미 끝났다면 취소를 요청했어도 작업이 성공으로 끝날 수 있습니다.
- **실패**: 첫 실패가 나면 그 뒤 대상은 `skipped`로 처리합니다.
- **PIE/SIE**: 플레이가 시작되면 다음 안전한 경계에서 중단합니다.
- **소스 변경**: 에셋 경로와 옵션은 접수 시점 값으로 고정합니다. 메시, 머티리얼, 사용 텍스처를 실행 중에 강하게 참조하고, 바뀐 것을 감지하면 게시 전에 `source_changed`로 실패합니다.
- **Editor 재시작**: 끝나지 않은 작업은 `interrupted`로 표시하고 다시 실행하지 않습니다. 작업 기록은 `Saved/FBX_Exporter/Jobs`에 있습니다.

### 출력 보호와 복구

기존 폴더를 통째로 교체할 때는 새 staging을 만든 뒤 journal에 원본·staging·backup 경로와 파일 목록을 적습니다. 기존 파일을 옮기고 새 파일을 게시한 다음, 새 파일의 바이트를 모두 staging과 비교하고 commit을 기록합니다.

- commit 전에 실패하면 백업으로 복원을 시도합니다. 복원도 실패하면 staging·backup·journal을 남기고 그 출력 위치를 다시 쓰지 못하게 막습니다.
- commit 뒤에 백업 정리가 실패하면 작업은 성공으로 두고 경고를 따로 냅니다. 새 출력은 그대로 두며, 일부가 지워진 백업으로 되돌리지 않습니다.
- 게시 도중 강제 종료됐다면 재시작 뒤 "복구 필요" 상태로 남습니다. 남은 파일을 확인한 뒤 `Acknowledge inspected recovery`나 MCP의 `fbx_exporter_job_control`(`acknowledge_recovery`)로 차단을 풉니다. 이 동작은 파일을 되돌리거나 지우지 않습니다.

복구 journal은 `Saved/FBX_Exporter/Recovery`에 저장합니다. 실제 백업은 출력 루트의 staging 옆 `_Previous` 디렉터리에 남습니다. 자동으로 지워 주지 않으니 경고와 결과에 나온 경로를 직접 확인하세요. journal 파일을 지우거나 되돌리면 열려 있는 이력의 누락 표시, 경고, 복사용 JSON에 반영됩니다. 이 표시는 저장된 작업 기록과 실행 옵션을 바꾸지 않습니다.

### MCP

도구 구현·등록·입력 검사는 이 플러그인 안에 있고, 통신 서버는 엔진의 `ModelContextProtocol`을 함께 씁니다. 여러 플러그인을 같이 설치하면 각자 자기 이름으로 도구를 등록하며, 이 플러그인이 내려갈 때는 자기 도구만 해제하고 공용 서버는 끄지 않습니다.

MCP의 기본 출력 위치는 **현재 프로젝트**의 `Saved/FBX_Exporter/Exports`이고 `output_root`에 절대경로를 주면 바꿀 수 있습니다. 기존 메시 출력 폴더는 `overwrite: true`를 명시했을 때만 사용자 파일까지 포함해 통째로 교체합니다. MCP는 확인창을 띄우지 않습니다.

도구 목록, 설치 명령, 요청 예제는 [MCP/README.md](MCP/README.md)에 있습니다.

## 검증 상태

FBX_Exporter의 검증 상태는 저장소 전체와 같으며, 무엇을 실행했고 무엇을 실행하지 못했는지는 [루트 README의 검증 상태](../README.md#검증-상태) 한 곳에 적었습니다. 아래는 이 플러그인에 들어 있는 Automation 테스트(`FBX_Exporter.Editor`)가 무엇을 검사하도록 작성됐는지에 대한 설명이며, 실행 결과가 아닙니다. 기능 설명을 검증 결과로 읽지 마세요.

- 단위 수준: 파일명, Mask 채널, 맵 의존성, 현재 출력 설정 조회, 게시 복원, 부분 백업 삭제 뒤 commit 보존, 복원 실패 시 journal 차단과 해제, sRGB ramp와 float HDR 소스, 비활성 속성의 직접 재사용 거부, MCP 등록과 스키마, 엔진 Cube의 geometry 출력, 덮어쓰기 보호.
- 공통 작업 런타임: 접수 멱등성, 취소, 중단 복구, 프리셋, 단계 실행 계약.
- UI 상태: 다중 선택, 중복 추가 때 선택·순서 유지, 선택 대상의 옵션 스냅샷, 선택 제거 뒤 순서. MCP를 등록 해제했다 다시 등록했을 때 이전 요청이 `EDITOR_INTERRUPTED`로 한 번만 끝나는지도 봅니다.
- `Integration.GPUAndEmbeddedRoundTrip`: 임시로 만든 두 슬롯 메시로 실제 GPU 베이크, Normal/Opacity/Mask/HDR 픽셀, 선택 맵, FBX SDK 재import, 임베드 PNG 바이트, 4096 처리를 검사하고 메모리 수치를 기록합니다.
- `Integration.WorkspaceScreenshots`: 테스트가 소유한 창에 실제 탭을 띄워 두 화면 크기의 PNG를 저장하고 최소 내용 크기를 검사합니다. 사용자의 Editor 창 크기는 바꾸지 않습니다.
- `Integration.SourceChanged`: Editor 프레임마다 실제 단계 runner를 진행시키다가 geometry 이후에 머티리얼 의존성을 바꿔 `source_changed`와 게시 차단을 검사합니다.
- `Integration.GuardedPublishingCrash`: 일반 실행에서는 꺼져 있습니다. 전용 fixture 프로젝트와 두 개의 명시적 플래그가 있을 때만, 원본의 첫 파일을 백업으로 옮긴 직후 journal과 checkpoint를 저장하고 종료 코드 86으로 프로세스를 끝냅니다. 재시작 뒤의 차단과 복구 승인은 외부에서 따로 확인하는 절차입니다.

테스트는 Session Frontend의 Automation Tests에서 `FBX_Exporter.Editor` 접두사로 실행합니다. 렌더링이 필요한 테스트(GPU 베이크, 재import, 임베드)와 독립 패키지 확인은 별도 테스트 프로젝트에서 하도록 돼 있습니다. `1168a18`부터 추가한 workspace·프리셋·복구 캐시 테스트와 Editor에서 이어서 확인할 항목은 [WORKSPACE_VALIDATION.md](../MCP/WORKSPACE_VALIDATION.md)에 있습니다.
