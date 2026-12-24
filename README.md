# Toonflix (`WebtoonService_Flutter`)

Flutter로 구현한 웹툰 목록·상세 조회 학습용 앱입니다. 외부 API에서 받아온 웹툰 정보와 썸네일 이미지를 `FutureBuilder`로 비동기 렌더링하고, 화면 전환 시 `Hero` 애니메이션과 에피소드 목록 탐색을 제공합니다.

## 주요 기능

- **오늘의 웹툰 목록 (`HomeScreen`)**
  - `ApiService.getTodaysToons()` 결과를 `FutureBuilder`로 구독해 로딩 중에는 `CircularProgressIndicator`, 수신 후에는 가로 방향 `ListView.separated`로 렌더링합니다.
  - `Webtoon` 위젯에 `title`, `thumb`, `id`를 전달합니다.
- **웹툰 상세 및 회차 조회 (`DetailScreen`)**
  - `StatefulWidget`의 `initState()`에서 `ApiService.getToonById(id)`와 `ApiService.getLatestEpisodesById(id)`를 호출합니다.
  - `Hero(tag: widget.id)`로 썸네일(`Image.network`) 전환 애니메이션을 적용하고, 줄거리(`about`), 장르(`genre`), 연령 등급(`age`)과 `Episode` 목록을 `SingleChildScrollView`로 표시합니다.
- **외부 링크 이동**
  - `url_launcher` 패키지를 의존성에 포함해 회차/외부 페이지 연결을 지원합니다.

## 기술 스택 및 의존성

- **SDK**: Dart `>=2.18.6 <3.0.0`, Flutter
- **주요 패키지** (`pubspec.yaml` 기준)
  - `http`: `^0.13.5` (REST API 통신)
  - `url_launcher`: `^6.1.7` (외부 URL 실행)
  - `cupertino_icons`: `^1.0.2`

## 프로젝트 구조 (확인된 범위)

```text
lib/
├── models/
│   ├── webtoon_model.dart
│   ├── webtoon_detail_model.dart
│   └── webtoon_episode_model.dart
├── screens/
│   ├── home_screen.dart        # HomeScreen (StatelessWidget + FutureBuilder)
│   └── detail_screen.dart      # DetailScreen (StatefulWidget + initState)
├── services/
│   └── api_service.dart        # ApiService (getTodaysToons, getToonById, getLatestEpisodesById)
└── widget/
    ├── webtoon_widget.dart     # Webtoon 카드 위젯
    └── episode.dart            # Episode 항목 위젯
