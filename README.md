# 본디 (BONDI)

> 훼손된 문화유산의 모습과 복원 결과를 같은 자리에서 비교하는 VR 박물관입니다.

## 프로젝트 소개

유물의 완성된 복원 모형만 보면 어느 부분이 자료에 남아 있었고 어느 부분을 추정했는지 알기 어렵습니다. 본디는 사진과 3D 자료를 바탕으로 만든 손상·복원 모델을 한 전시물에 연결합니다. 관람자는 유물을 여러 각도에서 살펴보고 두 상태를 전환하며 무엇이 달라졌는지 직접 확인할 수 있습니다.

### 인왕제색도 VR 체험

집과 소나무 사이를 지나며 인왕산을 올려다보고, 공중으로 올라 산등성이를 따라 비행할 수 있습니다.

| 지상 이동 | 비행 |
| :---: | :---: |
| ![집과 소나무가 보이는 지상에서 이동하는 모습](docs/images/inwang-move.gif) | ![지상에서 떠올라 산등성이 위를 비행하는 모습](docs/images/inwang-flight.gif) |

### 인왕제색도 3D 변환 실패 사례

**Matrix-3D**로 그림 한 장을 입체화한 결과입니다. 시점을 산 안쪽으로 옮기면서 능선과 표면이 어떻게 이어지는지 살펴봤습니다.

![Matrix-3D로 생성한 산의 표면을 여러 시점에서 살펴보는 모습](docs/images/inwang-matrix3d.gif)

**Blender MCP**로도 두 차례 변환을 시도했습니다. 첫 번째 결과는 정면에서 보이던 산이 옆에서 보면 얇게 보입니다. 두 번째 영상에서는 시점을 가까이 옮겨 산과 나무의 형태를 확인할 수 있습니다.

| Blender MCP 첫 번째 시도 | Blender MCP 두 번째 시도 |
| :---: | :---: |
| ![첫 번째 모델을 돌려 산의 정면과 얇은 옆면을 비교하는 모습](docs/images/inwang-blender-mcp-1.gif) | ![두 번째 모델에서 산과 나무에 가까이 다가가는 모습](docs/images/inwang-blender-mcp-2.gif) |

### DEM으로 만든 인왕산 지형

수치표고모델(DEM)의 높이값으로 인왕산 지형을 만들었습니다. Blender에서 지형을 회전하면 능선과 골짜기의 굴곡을 여러 방향에서 확인할 수 있습니다.

![Blender에서 회색 인왕산 지형 모델을 회전하는 모습](docs/images/inwang-dem.gif)

| 높이 표현 | 실제 지형 표현 |
| :---: | :---: |
| ![높이 표현 모델을 회전해 봉우리의 높낮이를 살펴보는 모습](docs/images/inwang-dem-height.gif) | ![실제 지형 표현 모델을 여러 각도에서 살펴보는 모습](docs/images/inwang-dem-real.gif) |

[Unreal 프로젝트의 인왕산 지형 메시](vr/testproj/Content/Museum/Inwang/terrain_real/StaticMeshes/terrain_real.uasset)

### VR 전시관 둘러보기

![VR 전시관에서 유물을 돌려 살펴보고 산수 공간을 비행하는 모습](docs/images/demo.gif)

[본디 VR 체험 영상 보기](https://bondi-vr-video.pages.dev/)

## 주요 기능

- **유물 모델 생성과 복원** — 사진으로부터 3D 후보를 생성하거나 기존 3D 자료를 사용해 결손 형상과 표면 색상을 복원합니다.
- **VR 전시 관람** — 인왕제색도 전용 공간 등 전시 레벨을 이동하며 유물을 살펴보고, 설명 패널과 손상·복원 상태를 함께 확인합니다.
- **자산별 결과 관리** — 유물 ID를 기준으로 입력 자료, 가공 결과, 전시용 모델을 모아 복원 결과의 근거를 추적합니다.

## 담당 역할

**김채원 · 인왕제색도 2D → 3D 변환 및 Unreal Engine 5 레벨 제작**

### 평면 회화를 입체 전시로 변환

그림 한 장으로 접하던 인왕제색도를 VR 공간 안에서 둘러볼 수 있도록 2D 작품을 3D 장면으로 옮겼습니다. 저장소에는 그림, 집, 소나무, 안개 레이어에 해당하는 장면 자산이 남아 있습니다. [인왕제색도 장면 자산](vr/testproj/Content/Museum/Inwang)

### Unreal Engine 5 전용 레벨 제작

변환한 장면을 `L_Inwang` 레벨로 구성했습니다. 전시장 안에서 이 작품을 만나고 이동하며 감상할 수 있게 한 작업으로, 저장소에서 장면 자산과 최종 레벨을 함께 확인할 수 있습니다. [인왕제색도 레벨](vr/testproj/Content/Museum/Levels/L_Inwang.umap)

## 기술 스택

| 영역 | 기술 | 사용 목적 |
| --- | --- | --- |
| 3D 생성·복원 | Python, PyTorch, TripoSR, Blender | 사진 기반 모델 생성, 메시·재질 가공과 결과 비교 |
| VR 전시 | Unreal Engine 5.8, Blueprint, OpenXR | 가상 전시 공간, 컨트롤러 입력과 유물 상호작용 |
| PC VR 시연 | Meta Quest 2, SteamVR, ALVR | PC에서 렌더링한 전시를 헤드셋으로 무선 전송 |
| 팀 자산 도구 | FastAPI, Three.js | 팀원이 브라우저에서 3D 자료를 검색하고 미리보기 |

## 아키텍처 특징

`사진·스캔 자료 → 형상·색상 복원 → 유물별 자산 검수 → Unreal 전시 모델 → VR에서 상태 전환`

- **복원과 관람을 분리했습니다.** 시간이 걸리는 생성·복원은 전시 전에 수행합니다. VR 클라이언트는 미리 준비한 모델을 표시하므로 관람 중에는 AI 모델이나 추론 서버를 실행할 필요가 없습니다. [AI 작업 구조](ai/README.md) · [VR 프로젝트](vr/testproj/README.md)
- **관측 근거를 모델과 함께 남깁니다.** 단일 사진 경로에서는 보이지 않는 면의 3D 형상부터 추정이 들어갑니다. 입력 사진, 손상 상태 모델, 추가 복원 결과를 구별해 무엇을 비교하는지 기록합니다. [프로젝트 명세](docs/PROJECT_MASTER_SPEC.md) · [설계 결정 기록](docs/DECISIONS.md)

## 저장소 구조

```text
ai/            사진 기반 3D 생성, 형상·색상 복원과 평가
assets/        유물별 원본 자료와 가공 결과
vr/testproj/   Unreal 프로젝트, 전시 맵과 Blueprint
tools/         Blender와 Unreal 보조 스크립트
infra/         팀 내부 자산 카탈로그와 운영 도구
docs/          제품 명세, 결정 기록, VR 시연 설정
```

[문서 목록](docs/README.md) · [팀 협업 규칙](CONTRIBUTING.md)

## 실행 방법

1. Git LFS를 설치한 PC에서 `git lfs install`을 실행하고 `git clone https://github.com/Varix2T/pjt_BONDI.git`으로 복제합니다.
2. Unreal Engine 5.8에서 `vr/testproj/testproj.uproject`를 엽니다. 기본 맵은 박물관이며, 인왕제색도는 `/Game/Museum/Levels/L_Inwang`에서 볼 수 있습니다.
3. PC에서 SteamVR를 OpenXR 런타임으로 지정하고 ALVR 대시보드를 엽니다.
4. 같은 네트워크에 연결한 Meta Quest 2에서 ALVR 앱을 실행합니다. 헤드셋 연결을 확인한 뒤 Unreal Editor에서 **플레이 → VR 프리뷰**를 선택합니다.

[VR 스트리밍 설정](docs/vr-streaming-setup.md) · [외부 에셋과 공개 범위](THIRD_PARTY_NOTICES.md)

## 라이선스

팀 공동 산출물을 포트폴리오 열람 목적으로 공개합니다. 코드·문서·콘텐츠의 이용 조건과 외부 에셋별 출처는 별도 문서에 안내되어 있습니다. [라이선스 전문](LICENSE.md) · [외부 자산 및 공개 범위](THIRD_PARTY_NOTICES.md)
