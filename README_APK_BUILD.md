# Focus Badge APK 만들기

## 방법 1: Android Studio
1. Android Studio에서 이 폴더를 엽니다.
2. Gradle Sync가 끝날 때까지 기다립니다.
3. 상단 메뉴에서 `Build > Build Bundle(s) / APK(s) > Build APK(s)`를 누릅니다.
4. 생성 위치: `app/build/outputs/apk/debug/app-debug.apk`

## 방법 2: GitHub Actions로 자동 APK 생성
Android Studio 빌드가 안 되면 이 방법을 사용하세요.

1. GitHub에 새 저장소를 만듭니다.
2. 이 ZIP의 압축을 푼 전체 파일을 저장소에 업로드합니다.
3. GitHub 저장소의 `Actions` 탭으로 이동합니다.
4. `Build Focus Badge APK` 워크플로를 선택합니다.
5. `Run workflow`를 누릅니다.
6. 완료 후 하단 Artifacts에서 `FocusBadge-debug-apk`를 다운로드합니다.
7. 그 안의 `app-debug.apk`가 설치 파일입니다.

## 앱 기능
- 뽀모도로 집중/휴식 타이머
- 날짜별 성공 여부 확인
- 하루 목표 달성 배지
- 하루 최대 성공 배지
- 연속 성공 배지
- 하단 탭바: 홈 / 기록 / 배지 / 설정
- SharedPreferences 기반 로컬 저장
