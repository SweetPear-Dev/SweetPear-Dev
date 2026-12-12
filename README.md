<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/honey-pear-dark.svg">
  <img alt="꿀배코딩 · Honey Pear Coding" src="./assets/honey-pear-light.svg" width="100%">
</picture>

# 풀스택 개발자 꿀배코딩입니다

2015년부터 공공기관과 대학의 웹 서비스를 개발했고, 2022년부터는 **의료영상 뷰어와 실시간 협진 플랫폼**을 만들고 있습니다.

성능을 개선할 때는 사용자가 실제로 기다리는 구간을 먼저 찾습니다. 운영 중인 서비스를 바꿀 때는 이전 버전으로 돌아갈 방법부터 마련합니다.

| 영상 첫 로딩 | 무중단 전환 | CMS 재사용 |
| :---: | :---: | :---: |
| **30초 → 7~8초** | **병원 약 90곳** | **웹 개발 40건** |

## 공개 프로젝트

실무에서 마주친 문제를 공개 자료와 가상 데이터로 재현했습니다. 각 저장소에 실행 방법과 테스트를 담았습니다.

- **[viewport-first](https://github.com/SweetPear-Dev/viewport-first)** · 지구 관측 이미지 12장으로 요청 120건을 시뮬레이션합니다. 목록 중간으로 건너뛰면 순차 로딩과 화면 우선 로딩의 대기 시간을 비교할 수 있습니다.
- **[annotation-sync](https://github.com/SweetPear-Dev/annotation-sync)** · 확대율이 다른 두 지도에서 같은 지점을 표시합니다. 한쪽에서 점을 옮기면 다른 쪽에서도 같은 지형을 가리킵니다.
- **[multisite-cms-api](https://github.com/SweetPear-Dev/multisite-cms-api)** · 사이트별로 초안과 발행본을 분리합니다. 두 편집자가 같은 버전을 수정하면 먼저 저장한 글을 보호하고 두 번째 요청에 HTTP 409를 반환합니다.

<details>
<summary><strong>세 프로젝트 실행 화면 보기</strong></summary>

### 이미지 로딩 방식 비교

[![같은 이미지 여섯 장을 표시할 때의 로딩 시간과 전체 요청 범위 비교](https://raw.githubusercontent.com/SweetPear-Dev/viewport-first/main/docs/demo.png)](https://github.com/SweetPear-Dev/viewport-first)

### 지도 지점 동기화

[![100%와 220%로 확대한 가상 지도 위에서 같은 위치를 가리키는 세 지점](https://raw.githubusercontent.com/SweetPear-Dev/annotation-sync/main/preview.png)](https://github.com/SweetPear-Dev/annotation-sync)

### 사이트별 게시물 관리

[![수목원 관람 시간이 다른 초안과 현재 발행본을 나란히 표시한 편집 화면](https://raw.githubusercontent.com/SweetPear-Dev/multisite-cms-api/main/docs/editor.png)](https://github.com/SweetPear-Dev/multisite-cms-api)

</details>

## 오픈소스 활동

[**Cornerstone3D #2909**](https://github.com/cornerstonejs/cornerstone3D/issues/2909)에서 큰 뷰포트를 닫을 때 남은 영상이 확대되고 위치가 어긋나는 현상을 보고했습니다. 확대 배율은 그대로인데 WebGL 버퍼가 이전 크기로 남는 조건을 찾아 재현 코드와 수정안을 공유했습니다.

## 실무에서 해결한 문제

### 원격판독 플랫폼 전환

데스크톱 전용 판독 서비스를 웹으로 확장하는 프로젝트를 이끌었습니다. 웹과 Tauri 데스크톱 앱에서 함께 쓰는 뷰어를 React와 TypeScript로 개발하고, 백엔드는 Python과 FastAPI로 설계했습니다.

- **초기 로딩을 30초에서 7~8초로 줄였습니다.** 수백 장의 DICOM 영상 중 화면에 보이는 것부터 받아 디코딩하고 HTJ2K 압축을 적용했습니다.
- **병원 약 90곳의 판독 서비스를 중단 없이 전환했습니다.** 병원별로 1~4일간 두 시스템에 같은 영상을 보냈습니다. 새 시스템에서 정상적으로 판독할 수 있는지 확인한 뒤 기존 시스템을 종료했습니다.

### 실시간 원격 협진

화면 크기나 확대 배율이 다르면 한 사람이 가리킨 지점이 상대방 화면에서 어긋났습니다. 주석을 **원본 영상 좌표**로 변환해 Socket.IO로 공유하고 각 화면의 확대 배율과 이동량에 맞춰 다시 그렸습니다. 화상 통화에는 WebRTC를 사용했습니다.

### 의료영상 품질검사와 팀 리딩

검사를 의뢰하는 병원과 판정을 내리는 검사기관을 위해 두 플랫폼을 설계했습니다. 의료영상 저장·조회 시스템(PACS)을 직접 개발하고 원본 영상과 외부 모델의 판정 지표를 한 화면에서 비교할 수 있게 했습니다.

프로젝트 리더로서 프론트엔드 1명과 백엔드 2명의 작업을 배분하고 매일 코드를 리뷰했습니다. 검사기관 4곳의 현장 실증도 이끌었습니다.

### 공공 웹과 멀티사이트 CMS

권한 관리, 게시판, 메뉴, 통계 기능을 PHP와 CodeIgniter로 모듈화해 **공공기관·대학 웹 프로젝트 40건**에 재사용했습니다. 이후 Next.js와 FastAPI로 뉴스 사이트와 분양 현장별 사이트를 한곳에서 관리하는 CMS를 구축했습니다.

## 기술 스택

| 분야 | 사용 기술 |
| --- | --- |
| 프론트엔드 | ![TypeScript](./assets/stack/typescript.svg) ![React](./assets/stack/react.svg) ![Next.js](./assets/stack/nextdotjs.svg) |
| 백엔드 | ![Python](./assets/stack/python.svg) ![FastAPI](./assets/stack/fastapi.svg) |
| 실시간 통신 | ![WebRTC](./assets/stack/webrtc.svg) ![Socket.IO](./assets/stack/socketdotio.svg) |
| 데이터 | ![PostgreSQL](./assets/stack/postgresql.svg) ![MySQL](./assets/stack/mysql.svg) ![MariaDB](./assets/stack/mariadb.svg) |
| 배포 환경 | ![Docker](./assets/stack/docker.svg) ![Linux](./assets/stack/linux.svg) |
