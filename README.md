# uptest

`ijkplayer` 기반 비디오 뷰(`IjkVideoView`)로 HLS 스트림을 재생하는 Android 테스트 앱입니다.

Last updated: 2026-12-20

## 주요 기능 / 용도

- `MainActivity`에서 `IjkMediaPlayer` 라이브러리를 로드한 뒤 `IjkVideoView`로 HLS(`.m3u8`) 스트림을 재생합니다.
- `IjkVideoView`는 `ijkplayer`의 `IMediaPlayer`/`IjkMediaPlayer`를 감싼 뷰로, 재생·일시정지·시크, 화면 비율 전환(`toggleAspectRatio`), 렌더 뷰 전환(`SurfaceView` / `TextureView` / none, `toggleRender`) 기능을 제공합니다.
- 렌더링은 `SurfaceRenderView`, `TextureRenderView`, `IRenderView`, `MeasureHelper`, `MediaPlayerCompat`으로 구성되어 있습니다.
- 현재 재생 URL은 `MainActivity.java`에 하드코딩되어 있습니다: `http://us.live.npvr.net/sj/mbc/live.stream/playlist.m3u8` (네트워크 상태에 따라 재생되지 않을 수 있음).

## 실행 방법

프로젝트에 포함된 Gradle wrapper를 사용합니다.

```powershell
# Windows
.\gradlew.bat assembleDebug
```

```bash
# macOS / Linux
./gradlew assembleDebug
```

생성된 APK를 기기/에뮬레이터에 설치해 실행합니다. 실행 시 `MainActivity`가 바로 스트림 재생을 시작하며, 뒤로가기 키(`keyCode == 4`)를 누르면 앱 프로세스가 종료됩니다. (이 저장소에는 별도의 빌드·실행 검증 결과가 포함되어 있지 않습니다.)

## 저장소 구조

```
uptest/
├── app/                          # Android 앱 모듈
│   ├── build.gradle              # compileSdk 24, minSdk 15, targetSdk 24
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── java/com/example/park/myapplication/
│       │   ├── MainActivity.java
│       │   └── widget/media/     # IjkVideoView 및 렌더링 관련 클래스
│       └── res/                  # 레이아웃, 문자열, 테마 리소스
├── ijkplayer-armv7a-debug/       # ijkplayer armv7a AAR 모듈
├── ijkplayer-java-debug/         # ijkplayer java AAR 모듈
├── build.gradle                  # 루트 Gradle 빌드 스크립트
├── settings.gradle               # :app, :ijkplayer-armv7a-debug, :ijkplayer-java-debug 포함
├── gradle/wrapper/               # Gradle 2.10 wrapper
├── gradlew / gradlew.bat
├── gradle.properties
└── uptest3.zip
```

## 요구사항 / 주의사항

- Android SDK `compileSdkVersion 24`, `buildToolsVersion "24.0.0"`, `minSdkVersion 15`, `targetSdkVersion 24` 기준입니다.
- Android Gradle Plugin `2.1.2`, Gradle `2.10`을 사용하는 2016년 시점의 프로젝트 설정입니다. 최신 Android Studio/Gradle 환경에서는 그대로 빌드되지 않을 수 있습니다.
- 루트 `build.gradle`과 `app/build.gradle`은 `jcenter()` 저장소와 `com.android.support:appcompat-v7:24.0.0`, `com.android.support:preference-v7:23.0.1`, `com.squareup:otto:1.3.8`, `com.google.android.exoplayer:exoplayer:r1.5.7` 의존성을 선언하고 있습니다. `jcenter()`는 종료된 저장소이므로 의존성 해석이 실패할 수 있습니다.
- `AndroidManifest.xml`은 `INTERNET`, `WAKE_LOCK`, `WRITE_EXTERNAL_STORAGE`, `ACCESS_NETWORK_STATE`, `ACCESS_WIFI_STATE` 권한을 선언합니다.
- `ijkplayer-armv7a-debug`와 `ijkplayer-java-debug`는 AAR 파일을 포함한 로컬 모듈이며, 다른 ABI용 모듈은 포함되어 있지 않습니다.
- 저장소에 라이선스 파일은 포함되어 있지 않습니다. `widget/media` 일부 파일은 Apache License 2.0 헤더(저작자 Zhang Rui)를 포함합니다.
