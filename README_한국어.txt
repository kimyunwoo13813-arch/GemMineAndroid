보석 광산 ULTIMATE - Android APK 프로젝트

이 압축 파일은 Android Studio에서 APK를 빌드할 수 있는 프로젝트 소스입니다.
현재 실행 환경에는 Android SDK와 Gradle 빌드 도구가 없어, 서명된 APK 바이너리를 여기서 직접 컴파일하지는 못했습니다.

APK 만들기
1. PC에 Android Studio를 설치합니다: https://developer.android.com/studio
2. Android Studio에서 이 압축을 푼 GemMineAndroid 폴더를 엽니다.
3. Gradle Sync가 끝날 때까지 기다립니다.
4. 상단 메뉴 Build > Build Bundle(s) / APK(s) > Build APK(s)를 선택합니다.
5. 빌드가 끝나면 app/build/outputs/apk/debug/app-debug.apk 파일을 휴대폰으로 옮겨 설치합니다.
6. 휴대폰에서 출처를 알 수 없는 앱 설치를 허용하라는 안내가 나오면 Android 설정에서 해당 설치 앱(예: 파일)을 허용합니다.

앱 정보
- 앱 이름: 보석 광산
- 패키지 ID: com.akustudio.gemmine
- 최소 Android: 6.0 (API 23)
- 앱은 crazygemmine.netlify.app 게임 사이트를 WebView로 표시합니다.
- 인터넷 연결이 필요합니다.
- 게임 진행 저장은 게임 사이트의 브라우저 저장소 정책에 따릅니다.

주의
- debug APK는 테스트·개인 설치용입니다.
- Google Play에 게시하려면 별도의 release 서명과 Play Console 등록 절차가 필요합니다.
