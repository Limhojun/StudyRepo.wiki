# mago3djs

## 1. mago3djs란?
웹 GIS 플랫폼(Cesium...)을 이용한 다중 블록 가시화(3D) 시스템
## 2. mago3djs 주요 특징/서비스
- 카메라 고도를 기준으로 LOD (Level-of-Detail)를 적용하는 렌더링 기법
  - 높은 고도 (ROI 넓음, Detail Level 낮음)<br>
  <img src = "http://i.imgur.com/3URMicL.jpg" width ="300">

  - 낮은 고도 (ROI 협소, Detail Level 높음)<br>
  <img src = "http://i.imgur.com/wXMOEym.jpg" width = "300">

## 3. mago3djs 아키텍처
<img src = "http://i.imgur.com/MSNORUG.png" width="400">

#### 3.1 mago3djs
- REST API : 3d data 송수신 API
- Data Structure : 3d data를 담고 관리하는 container
- Manager : 데이터 수신부터 가시화까지 모든 process 관리
- Accelerator : frustum & occlusion culling, indexnig, Lod 등 성능 개선을 위한 algorithm 로직 수행
- Renderer : 최종 3d data 가시화

#### 3.2 Cesium
- Connector : Cesium이 mago3D가 다루는 데이터를 취급할 수 있게 삽입된 pipeline

-----------

## 1. 디렉토리
- data : f4d 데이터가 저장됨
- build : gulp를 이용해서 project를 build 하면 자동 생성되는 디렉토리
  - build/mago3d : Javascript 파일을 압축 혹은 통합한 min 파일이 저장됩니다.
  - build/documentaion : jsdoec으로 자동 생성됩니다.
- external : 외부 Javascript library를 저장합니다.
 - external/jasmine : jasmine 테스트 라이브러리
- node_modules : node package
- src
  - src/engine/cesium : cesium customizing source
  - src/mago3d : Javascript 소스
  - src/mago3d/images 이미지 폴더
- test : 테스트 소스 jasmine은 spec 이란 이름을 사용하지만 범용적으로 test 라고합니다.

## 2. 개발 환경
(추가 수정)
 - java8
 - eclipse neon(필수)
 - node

## 3. 웹서버 설정
### 3.1 node

### 3.2 apache

##### httpd.conf

아파치 홈 디렉토리 ServerRoot "c:/apache"
ServerName localhost:80

DocumentRoot "C:\git\repository\mago3djs"

eclipse node plugin을 사용하는 경우 server.js를 cesium 꺼 복사해서 돌려 보니 잘 된다. port만 80번으로 변경 했는데...

나중에 어떤걸 사용할지 결정해야 함
