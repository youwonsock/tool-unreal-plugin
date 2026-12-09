# CubeShot

Static Mesh를 여섯 방향에서 촬영해 방향별 Texture2D 에셋을 만드는 Unreal Editor 플러그인입니다. UE 5.8 Win64 Editor용이며 버전은 2.0.0입니다(`CubeShot.uplugin`의 `VersionName`). 버전별 변경은 [CHANGELOG](../CHANGELOG.md)에 있습니다.

## 무엇을 하는가

- 메시 하나마다 Front, Back, Left, Right, Top, Bottom 여섯 장의 Texture2D를 만듭니다. 여러 메시를 목록에 담아 한 번에 촬영합니다.
- 촬영 전에 여섯 방향 미리보기를 보면서 배경(Transparent, Solid Color, Texture), 투영(Perspective, Orthographic), 카메라 거리와 화각, 해상도를 조정합니다. Auto Fit을 켜면 카메라를 메시에 맞춥니다.
- 고른 방향을 PNG로도 저장합니다. 투명 외곽 trim, padding, 90도 단위 회전을 지원하며 픽셀을 다시 샘플링하지 않습니다.
- 이미 있는 Texture2D는 같은 UObject를 갱신하므로 그 텍스처를 쓰던 참조가 끊기지 않습니다.
- 도킹 탭과 MCP 도구 8개가 같은 실행 서비스와 작업 큐를 씁니다. 폴더 전체를 다른 프로젝트에 복사해 이 플러그인만 따로 쓸 수 있습니다.

### 출력 위치와 방향

`/Game/Props/SM_Chair.SM_Chair`를 촬영하면 `/Game/CubeShot/Props/SM_Chair/T_SM_Chair_<Direction>`에 저장합니다. 엔진·플러그인 메시도 촬영할 수 있으며 `/Game/CubeShot/_Mounts/<MountName>/...` 아래에 같은 구조로 저장합니다.

| 방향 | 카메라 위치 | 보는 축 | 이미지 위쪽 |
| --- | --- | --- | --- |
| Front | +X | -X | +Z |
| Back | -X | +X | +Z |
| Left | -Y | +Y | +Z |
| Right | +Y | -Y | +Z |
| Top | +Z | -Z | +X |
| Bottom | -Z | +Z | +X |

PNG는 프로젝트의 `Saved/CubeShot/MCPExports`에 저장합니다.

### 촬영과 저장 방식

- 촬영은 레벨과 분리된 Preview Scene에서 합니다.
- `SCS_SceneColorHDR`의 RGB와 inverse-opacity alpha를 함께 읽습니다. 2048 이하 출력은 2배 크기로 캡처한 뒤 premultiplied RGBA로 줄이고, 더 큰 출력은 목표 해상도로 바로 촬영합니다.
- Transparent 배경은 straight alpha로 저장하고 투명한 texel의 RGB를 주변 색으로 채웁니다(dilation). Solid와 Texture 배경은 선형 공간에서 합성하며, Texture 배경은 가운데를 기준으로 화면을 채우도록 잘라 맞춥니다.
- 해상도는 256~4096의 정사각형입니다. 2의 거듭제곱이 아닌 크기도 그대로 유지하며 그때는 mip을 만들지 않습니다.
- 최종 Texture2D는 BGRA8/sRGB, Default compression, World texture group, Clamp, Virtual Texture 비활성입니다.
- PNG의 trim은 알파가 0인 외곽만 잘라내고, padding은 0~64, 회전은 시계 방향 90도 단위 0~3입니다. padding은 원본 프레임 안에서 경계를 넓히는 방식이라 이미지 가장자리에서는 잘리며, 검은 여백을 새로 붙이지 않습니다. 알파가 0인 픽셀에 채워 둔 RGB도 그대로 둡니다. 파일은 같은 폴더의 임시 파일로 완성한 뒤 Win64의 atomic rename으로 교체합니다.

### 제한

- Opaque와 Masked 머티리얼을 지원합니다. Translucent, Additive, Refraction은 결과가 제한된다는 경고를 표시합니다.
- Nanite 메시는 fallback/LOD0으로 촬영하고 경고를 표시합니다.
- PIE/SIE 중이거나 NullRHI로 실행한 Editor에서는 촬영하지 않습니다.
- 여섯 개의 Unreal 패키지 저장은 원자적이지 않습니다. 일부만 저장된 경우 저장된 출력은 그대로 두고 결과에 알리며, 자동으로 되돌리지 않습니다.
- 생성은 Undo 대상이 아닙니다.
- 플러그인 바이너리를 갱신하면 Editor를 다시 시작해야 합니다. 동적 모듈 reload는 지원하지 않습니다.

## 사용법

### 설치

`Unreal_CubeShot` 폴더 전체를 프로젝트의 `Plugins/Unreal_CubeShot`에 복사하거나, 상위 폴더를 `.uproject`의 `AdditionalPluginDirectories`에 등록합니다. Editor 타깃을 빌드한 뒤 `Tools > CubeShot`을 엽니다. 엔진의 `ModelContextProtocol` 플러그인은 `.uplugin` 의존성으로 함께 켜집니다.

### 도킹 탭에서 촬영하기

1. Content Browser에서 Static Mesh를 여러 개 선택하고 `Use Content Browser Selection`을 누르거나 탭으로 끌어다 놓습니다. 같은 object path는 한 번만 들어갑니다.
2. 대상 이름을 누르면 그 행을 미리 보고 편집합니다. 체크 박스로 여러 행을 고르며 Select All, Clear Selection, Remove Selected를 쓸 수 있습니다. ↑/↓로 순서를 바꾸고 ×로 지웁니다.
3. 프리셋을 고르고 배경·카메라·해상도·PNG 옵션을 조정합니다. 편집한 값은 미리보기 중인 행에 저장되고, 바뀐 행에는 별표가 붙습니다. `Apply current options to checked rows`는 체크한 행들에 값을 복사합니다.
4. `Inspect all outputs`로 모든 대상의 출력, 경고, 오류, 덮어쓰기 여부를 확인합니다. 첫 오류에서 멈추지 않고 끝까지 검사하며, 오류가 하나라도 있으면 접수를 거부합니다.
5. `Start Capture Queue`로 실행합니다. 이미 있는 Texture2D나 PNG를 바꾸게 되면 실행할 때마다 교체를 확인합니다. 확인 뒤 필요한 패키지를 checkout하고 다시 검사해 통과해야 큐에 접수됩니다.
6. 결과 영역에서 진행 단계, 대상별 결과, 저장된 것과 실패한 것, dirty 패키지, staging 경로를 확인합니다. 출력 폴더 열기와 결과 복사를 할 수 있습니다.

작업은 탭을 닫아도 계속됩니다. 탭을 다시 열면 작업 기록과 결과가 보입니다. 결과 위의 기록 행을 고르면 이전 작업을 볼 수 있고, 만든 Texture2D를 Content Browser에서 찾아갈 수 있습니다. `Retry failed`와 `Run skipped`는 처음 접수한 옵션을 그대로 쓰는 새 작업이며, 검사와 덮어쓰기 승인을 다시 거칩니다.

행별 옵션이 어떻게 적용되는지, 프리셋 파일과 탭 상태가 어떻게 보관되는지는 FBX_Exporter와 같습니다. [루트 README의 공통 동작](../README.md#두-플러그인에-공통인-동작)에 적었습니다.

### 프리셋

| 프리셋 | 기본값 |
| --- | --- |
| Editor Default | 1024, Perspective, Transparent, Auto Fit, PNG 자동 저장 끔 |
| Item Icon | 512, Orthographic, Transparent, Auto Fit, PNG Front, trim=true, padding=8, rotation=0 |

사용자 프리셋은 `Saved/CubeShot/Profiles`에 저장합니다. 프리셋을 지정하지 않은 MCP 요청은 512, Orthographic, Transparent, Auto Fit, PNG 자동 저장 끔을 씁니다. 이것은 프리셋이 아니라 API 기본값입니다.

### 미리보기와 입력

- 미리보기는 방향당 최대 512px이며 입력 뒤 약 150ms를 기다렸다가 갱신합니다. 여섯 방향이 모두 준비되면 한꺼번에 바꿉니다. 방향 제목을 누르면 큰 창으로 봅니다.
- 작업 큐가 도는 동안과 PIE/SIE 중에는 미리보기를 멈춥니다. 기본 옵션을 편집하는 동안에는 미리보기를 비웁니다. 배치 접수는 미리보기가 끝났는지와 상관없이 전체 대상 검사 결과로 결정합니다.
- Solid Color는 **선형 RGBA**로 해석합니다. UI의 초기 색은 sRGB `#202020`입니다.
- Auto Fit이 계산한 값은 보관하는 옵션을 바꾸지 않습니다. Auto Fit을 끄면 그때 계산돼 있던 값을 수동 카메라 값으로 넘겨받습니다. 프리셋이 지정한 수동 값은 그대로 둡니다.
- 오류가 있는 입력도 행을 바꾸거나 편집기를 다시 만들었을 때 그대로 돌아옵니다. 예를 들어 텍스처를 아직 고르지 않은 Texture 배경은 그 선택과 오류가 함께 남고, 다른 컨트롤을 만져도 이전의 유효한 배경으로 돌아가지 않습니다. 초기화, 프리셋, 일괄 적용으로 값을 덮어쓴 범위의 오류만 사라집니다.
- 프리셋 확인창이 떠 있는 동안 탭이나 모듈이 닫히면, 확인창에서 돌아온 뒤에도 닫힌 UI와 미리보기 리소스를 다시 만들지 않습니다.

### 진행, 취소, 복구

작업은 다음 순서로 실행합니다: 검사와 리소스 준비 → 방향별 캡처와 staging → 재검사와 checkout → 패키지 여섯 개 변경·저장 → 선택한 PNG 게시. 캡처 하나가 한 단계이고 단계 사이마다 Editor에 tick을 양보합니다. 한 번에 작업 하나만 실행합니다.

GPU 캡처와 UObject 접근은 게임 스레드에서 합니다. 픽셀 합성, staging PNG 인코딩과 검증, 최종 PNG 게시는 소유권을 넘겨받은 raw 픽셀만 가지고 worker 스레드에서 합니다. 4096 출력은 방향별 버퍼를 저장한 뒤 해제하므로 여섯 방향의 HDR 버퍼를 동시에 들고 있지 않습니다. 고해상도 캡처, shader 컴파일, 패키지 저장 중에는 UI와 MCP 응답이 늦어질 수 있습니다.

- **소스 변경 감지**: 실행 중에 소스 메시, 머티리얼 부모, 사용 텍스처, 외부 material function이 바뀌면 패키지를 바꾸기 전에 `source_changed`로 중단합니다. 접수한 경로와 옵션은 접수 시점 값으로 고정되지만, 소스 UObject를 통째로 복제해 두지는 않습니다.
- **취소**: GPU 호출을 강제로 끊지 않고 안전한 단계 경계에서 적용합니다. worker가 staging 파일을 쓰는 중이면 끝난 뒤에 정리합니다. 패키지 저장을 시작한 메시는 저장과 PNG 게시를 마치고, 그 뒤 대상부터 중단합니다. 마지막 메시가 이미 끝났다면 취소를 요청했어도 성공으로 끝날 수 있습니다.
- **PIE/SIE 진입**: 다음 안전한 경계에서 확인해 중단합니다. 플레이를 자동으로 끝내지 않습니다.
- **부분 실패**: 결과에 `saved`, `failed`, `dirty_packages`, `errors`, `recovery_staging`으로 알립니다. staging 정리에 실패해도 경로와 경고를 남깁니다.
- **Editor 재시작**: 끝나지 않은 작업은 `interrupted`로 기록하고 다시 실행하지 않습니다. 저장·게시 도중에 끊긴 출력은 복구를 확인하기 전까지 예약이 유지됩니다. `Acknowledge reviewed recovery`는 이 예약만 풀며 파일을 되돌리거나 지우지 않습니다. dirty 상태인 패키지가 남아 있으면 풀리지 않으니, 출력과 staging을 확인하고 패키지 저장이나 변경 취소를 먼저 해결하세요.

### MCP

도구 목록, 설치 명령, 요청 예제는 [MCP/README.md](MCP/README.md)에 있습니다. 별도 MCP 서버 프로세스나 다른 프로젝트의 스크립트 폴더는 필요하지 않습니다. MCP와 실행 큐는 확인창을 띄우지 않으므로 덮어쓰기는 요청에 `overwrite=true`를 명시해야 합니다.

## 검증 상태

CubeShot의 검증 상태는 저장소 전체와 같으며, 무엇을 실행했고 무엇을 실행하지 못했는지는 [루트 README의 검증 상태](../README.md#검증-상태) 한 곳에 적었습니다. 아래는 이 플러그인에 들어 있는 Automation 테스트(`CubeShot.Editor`)가 무엇을 검사하도록 작성됐는지에 대한 설명이며, 실행 결과가 아닙니다.

- 촬영 수학, RHI 캡처, 이미지 처리, 에셋 writer, view-model, MCP, 단계별 취소, staging 정리 실패, 부분 저장, PNG atomic 교체, 옵션 호환성. 공통 런타임 테스트도 플러그인에 함께 들어 있습니다.
- `Writer.CancelPendingPixelWorker`: 실제 worker를 gate로 멈춰 두고 대기 중 취소, 파일 수명, 게임 스레드 callback 없이 끝나는지를 봅니다.
- `Capture.RHI.OutputSweep`: 257(2의 거듭제곱이 아닌 크기), Solid/Texture 배경 256, 최대 4096의 실제 GPU·worker 출력을 검사하고 `Saved/UnrealTools/V12/Images`에 PNG와 메모리 기록을 남깁니다. 실제 RHI 촬영 테스트는 DX12로 렌더링하는 Editor가 필요합니다.
- `MCP.SourceChangeBeforeCommit`, `MCP.ExternalFunctionPropertyChangeBeforeCommit`: 메모리 fixture와 별도 패키지의 material function을 실제로 바꿔 저장 전 중단을 검사합니다.
- `MCP.RealPlaySessionPolicy`: `Saved/UnrealTools/V12/Projects` 아래의 검증용 Editor에서만 실제 PIE/SIE를 띄워 status·preflight·접수 차단을 확인하고 자기 세션을 끝냅니다. 사용자 프로젝트에서는 실행 상태를 바꾸지 않습니다.
- `MCP.RegistrationGeneration`: 다른 스레드에서 접수한 요청이 등록 해제·재등록 뒤에 안전하게 차단되는지 봅니다.
- `UI.LayoutScreenshots`: 실제 Slate 패널에 Engine Cube를 띄워 1280×720과 1920×1080 PNG를 `Saved/UnrealTools/V12/UI`에 저장하고, 미리보기 여섯 장에 메시가 그려졌는지와 탭을 닫았다 열었을 때 기록이 남는지를 검사합니다.
- `UI.MultiSelectionAndWholePreflight`: 여러 행의 편집·제거·순서, 전체 오류 검사, 접수 거부를 검사합니다.

`1168a18`부터 추가한 workspace·프리셋 관련 테스트와 Editor에서 이어서 확인할 항목은 [WORKSPACE_VALIDATION.md](../MCP/WORKSPACE_VALIDATION.md)에 있습니다.
