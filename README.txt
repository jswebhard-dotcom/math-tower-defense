혼합계산 타워 디펜스 — 완전 오프라인 Android APK 빌드 패키지
=============================================================

이 프로젝트는 외부 인터넷 권한(INTERNET)이 전혀 없는 순수 오프라인 WebView 앱입니다.
게임 본체(app/src/main/assets/index.html)와 앱 아이콘이 모두 APK 안에 내장되어 있어
설치 후 크롬·와이파이 없이 단독 실행됩니다.

[방법 1: Android Studio 없이 GitHub Actions로 APK 자동 빌드 (가장 쉬움)]
1. GitHub(https://github.com)에 새 저장소(Repository)를 만듭니다.
2. 이 ZIP의 압축을 푼 내용 전체(.github 폴더 포함)를 저장소에 업로드합니다.
3. 저장소 상단 [Actions] 탭 → 'Build Offline Android APK' → [Run workflow] 클릭
4. 약 1~2분 뒤 완료된 작업 아래 [Artifacts]에서 `math-tower-defense-apk`를 다운로드합니다.
5. 압축을 풀면 `app-debug.apk` 파일이 나옵니다. 이 파일을 갤럭시탭으로 옮겨 터치하면 설치 완료!
   ('출처를 알 수 없는 앱 설치 허용' 안내가 뜨면 한 번 허용해 주세요.)

[방법 2: PC에 Android Studio가 있을 때]
1. Android Studio에서 이 폴더(`math-tower-defense-android`)를 엽니다.
2. 상단 메뉴 Build → Build Bundle(s) / APK(s) → Build APK(s) 클릭
3. 생성된 `app/build/outputs/apk/debug/app-debug.apk`를 태블릿으로 옮겨 설치합니다.

[주요 기능]
- 크롬·와이파이 완전 불필요 (INTERNET 권한 없음, 모든 자산 APK 내장)
- 전체화면 몰입모드 + 화면 꺼짐 방지(FLAG_KEEP_SCREEN_ON)
- 가로/세로 자유 회전, 뒤로가기 2회 종료 확인
- Web Audio BGM/효과음 자동 활성화
