[![EgisLogo](https://user-images.githubusercontent.com/82925313/160987075-ce7eada9-91ca-4b72-beb6-396e142f90a2.png)](http://www.egiskorea.com/)

### Developers - https://egisos.com/
### Documentation
  * [Korean] https://egiscorp.gitbook.io/xdworld-webgl-manual
  * [English] https://egiscorp.gitbook.io/xdworld_global_manual
### Demos & Sandbox - https://sandbox.egiscloud.com

# Introduction

> XDWORLD ENGINE, a 3D GIS engine based on WebGL

![pd_3_img](https://user-images.githubusercontent.com/82925313/160986727-f473c308-7881-4342-8c08-e31566d93a3b.png)

## Features
-   웹 표준 기술 HTML5, WebGL 기반 3D 렌더링 지원
-   멀티 OS, 브라우저, No-Plugin 지원
-   3차원 공간데이터 웹 개발자를 위한 다양한 Javascript 웹 API 지원
-   거리, 면적 체적 계산 등 기본적인 3차원 분석기능 제공
-   다양한 도시계획 시뮬레이션 및 분석 기능 제공
-   공간정보 오픈플랫폼(V World) 데이터 서비스 가능
<br>

-   Supports 3D rendering based on web standard technologies HTML5 and WebGL
-   Multi OS, browser, and No-Plugin support
-   Provides a variety of JavaScript web APIs for 3D spatial data web developers
-   Offers basic 3D analysis functions such as distance, area, and volume calculations
-   Provides various urban planning simulation and analysis features
-   Capable of spatial information open platform (V World) data services

## Fields

-   GIS, UIS, LBS, 시설물관리, 조감도, 입지분석, 지형분석, 도시계획, 건축현장관리, 농지관리 등
(GIS, Urban Information Systems, Location-Based Services, Facility Management, Perspective Views, Site Analysis, Terrain Analysis, Urban Planning, Construction Site Management, and Agricultural Land Management.)

## Update
- 정기 배포 날짜는 **매월 첫째 주 월요일**입니다. 배포 일정이 변경될 경우, 현재 섹션에서 변동 사항을 확인하실 수 있습니다.

> [!CAUTION]
> $\color{red}{\text{2.32.0 버전에서 worker 파일이 업데이트되었습니다.}}$<br>
> $\color{red}{\text{해당 버전 이상으로 업데이트 시 worker 업데이트가 필요합니다.}}$<br>
> $\color{red}{\text{XDWorldWorker.js 및 XDWorldWorker.wasm 파일을 엔진과 같이 배포된 파일로 교체해 주시기 바랍니다.}}$
> 
> $\color{red}{\text{The worker files have been updated in version 2.32.0.}}$<br>
> $\color{red}{\text{When updating to version 2.32.0 or later, a worker file update is required.}}$<br>
> $\color{red}{\text{Please replace XDWorldWorker.js and XDWorldWorker.wasm with the files distributed with the engine.}}$

> [!IMPORTANT]
> CDN 버전 정책이 변경되었습니다.
>
> 기존 `latest`(안정화 버전)는 `stable`로 대체되었습니다.
> 
> * `stable` : 안정화된 정기 배포 버전
> * `latest` : 최신 배포 버전 (핫픽스 포함)

### 2.33.1 (2026/12/10)
#### 1. 지형 요청 중단 오류 수정
- 지구본에서 저고도로 하강할 때 지형 데이터 요청이 중단되어 지형이 흰색으로 표시되는 현상을 수정하였습니다.

#### 2. GeoParquet 기능 추가
- GeoParquet 데이터 지원 기능을 추가하였습니다.


### 2.33.0 (2026/12/07)
#### 1. 3D Tiles 클리핑 박스 지원
- 3D Tiles 레이어에도 클리핑이 적용되도록 추가하였습니다.
- 폴리곤은 객체 단위(`object.setClipping`)로 설정하지만, 3D Tiles는 타일이 시점에 따라 수시로 생성 · 해제되어 객체에 설정을 유지할 수 없으므로 레이어 단위로 적용합니다.
```javascript
layer.setTileClipping(true); // 3D Tiles 레이어에 클리핑 적용
layer.setTileClippingAlpha(0.3); // 잔상 알파(0 지움 / 0~1 잔상 / 1 클리핑 안 함)
```
- 잔상은 가장 앞면 한 겹만 그려 내부 구조가 여러 겹 겹쳐 보이지 않습니다. 모든 면을 누적해 보려면 WBOIT를 사용합니다.
```javascript
Module.getOption().setEnableWBOIT(true);
```
- 잔상 알파값이 0인 경우에는 보이지 않는 면이 선택되지 않도록 수정했습니다.

#### 2. 고지대 건물 레이어 미표시 현상 수정 [(이슈 #629)](https://github.com/EgisCorp/XDWorld/issues/629)
  * 지형이 높은 지역에서 건물 레이어가 카메라 방향에 따라 사라지던 현상을 수정하였습니다.

#### 3. glTF TEXCOORD_1 이상 지원 [(이슈 #630)](https://github.com/EgisCorp/XDWorld/issues/630)
- glTF 재질의 baseColorTexture.texCoord 속성에 지정된 텍스처 좌표 세트를 따르도록 수정하였습니다.

#### 4. 대용량 GLB 삭제 후 다시 불러올 때 엔진이 중단되던 현상 수정 [(이슈 #631)](https://github.com/EgisCorp/XDWorld/issues/631)
- 여러 노드가 같은 메시를 함께 쓰는 GLB 를 불러올 때, 노드마다 만든 메시 사본이 해제되지 않아 메모리가 쌓이던 문제를 수정하였습니다.

#### 5. glTF(GLB) 반복 메시 인스턴싱 옵션 추가
- 같은 메시를 여러 노드가 쓰는 경우 마지막 노드 위치 한 곳에만 표시되던 현상을 개선하기 위해 `loadFile` 에 `instancing` 옵션을 추가하였습니다.
- `true` 로 설정하면 반복 메시를 한 번만 만들어 모든 노드 위치에 함께 그립니다. 기본값은 `false` 이며 기존과 같이 동작합니다.
```javascript
model.loadFile({
    url: url,
    type: "glb",
    instancing: true // 같은 메시를 쓰는 모든 노드를 표시 (기본값 false)
});
```
- 반복 배치된 메시는 클릭 선택, 그림자, 가시권 분석 대상에서 제외됩니다.


### 2.33.1 (2026/12/10)
#### 1. Fixed Terrain Request Interruption Error
- Fixed an issue where terrain data requests were interrupted when descending to low altitudes on the globe, causing the terrain to appear white.

#### 2. Added GeoParquet Support
- Added support for GeoParquet data.


### 2.33.0 (2026/12/07)
#### 1. Added 3D Tiles Clipping Box Support
- Added support for applying clipping to 3D Tiles layers.
- While polygon clipping is set at the object level (`object.setClipping`), 3D Tiles clipping is applied at the layer level because tiles are continuously created and destroyed depending on the view, making it impossible to maintain settings on individual objects.
```javascript
layer.setTileClipping(true); // Apply clipping to 3D Tiles layer
layer.setTileClippingAlpha(0.3); // Afterimage alpha (0: hidden / 0–1: afterimage / 1: no clipping)
```
- The afterimage renders only the frontmost layer, preventing overlapping internal structures from showing. To view all layers cumulatively, enable WBOIT.
```javascript
Module.getOption().setEnableWBOIT(true);
```
- Fixed an issue where invisible surfaces were selectable when the afterimage alpha value was set to 0.

#### 2. Fixed High-Elevation Building Layer Display Issue [(Issue #629)](https://github.com/EgisCorp/XDWorld/issues/629)
  * Fixed an issue where building layers in high-elevation areas disappeared depending on the camera direction.

#### 3. Supported glTF TEXCOORD_1 and Higher [(Issue #630)](https://github.com/EgisCorp/XDWorld/issues/630)
- Updated glTF rendering to follow the texture coordinate set specified in the baseColorTexture.texCoord attribute of glTF materials.

#### 4. Fixed Engine Crash When Reloading Large GLB Files After Deletion [(Issue #631)](https://github.com/EgisCorp/XDWorld/issues/631)
- Fixed a memory leak issue where mesh copies created per node were not freed when loading GLB files containing shared meshes across multiple nodes, causing the engine to crash upon reloading.

#### 5. Added glTF (GLB) Repeated Mesh Instancing Option
- Added the `instancing` option to `loadFile` to improve an issue where meshes shared by multiple nodes were displayed only at the last node's location.
- When set to `true`, repeated meshes are created only once and rendered across all node locations. The default value is `false`, maintaining the previous behavior.
```javascript
model.loadFile({
    url: url,
    type: "glb",
    instancing: true // Display all nodes sharing the same mesh (default: false)
});
```
- Repeatedly instanced meshes are excluded from click selection, shadows, and viewshed analysis.

---

## [Previous Version Update](https://egiscorp.gitbook.io/xdworld-webgl-manual/release)

## Running XDWorld with Vue.js
  * https://egiscloud.com/siteData/vue/index.html
