# 내 목소리 TTS — 작업 인수인계 메모

새 세션에서 이 파일만 읽으면 이어서 작업할 수 있도록 정리한 문서.

## 사용자 규칙 (모든 앱 공통)
- 사용자에게는 항상 한국어로 답한다.
- 뒤로가기: 이전 행동(선택 모드·수정 중·열린 창) 취소 또는 이전 화면으로.
- 홈(첫 화면)에서 뒤로가기 → "앱을 종료하겠습니까?" → "예"면 종료.
- 작업은 단계마다 커밋·푸시하고 설치 가능한 APK를 전달한다("중간중간 적용").

## 현재 상태 (0.3.0, versionCode 3)
- 패키지 `com.happyfamily.voicetts`, Kotlin + Jetpack Compose, minSdk 29, targetSdk 35.
- 작업 브랜치 `ccr-7bb00a24-cdoyew` (main에는 아직 합치지 않음, PR 없음).
- 최신 설치 파일: `release/my-voice-tts-0.3.0.apk`.
- **실제 휴대폰에서 아직 검증되지 않음.** 자동 테스트(엔진 8개, 화면 1개)와 Robolectric 렌더링 캡처로만 확인.
  마이크 녹음, 자동 넘김, 실제 소리 품질, 시스템 TTS 등록, 벨소리 지정은 사용자 확인 대기 중.

## 구조
- `engine/` 순수 Kotlin (JVM 테스트 가능)
  - `Hangul.kt` 발음 규칙, `TextNormalizer.kt` 숫자·영문 읽기와 녹음 키
  - `Synthesizer.kt` 이어붙이기 합성: 통째 녹음 문구 우선 → 음절(CV)+받침(VC) 조각
  - `Dsp.kt` 무음 자르기, 파형 맞춰 잇기, WSOLA 빠르기, 리샘플(톤)
  - `Denoise.kt` 전력 스펙트럼 차감 잡음 제거 (Hann 1024/256)
  - `UtteranceDetector.kt` 말 한 번 자동 자르기
- `data/Prompts.kt` 녹음 제안 목록, `data/VoiceStore.kt` 녹음 저장·목소리 팩·데이터셋·설정(잡음 제거, 톤)
- `audio/` 녹음기·재생기, `tts/` 시스템 TTS 엔진, `Exporter.kt` WAV·벨소리·공유
- `ui/` 화면. 디자인 원본은 `docs/design/` (아이콘 원본, 홈·녹음 시안)

## 결정 사항과 이유
- 녹음 단위: 음절 334 + 받침 56 = 390개면 모든 한글 조합 가능. 발음상 같은 모음은 합쳐서 수를 줄임.
- 44.1kHz 16bit 모노 WAV로 원본 보관. 잡음 제거·톤은 원본을 바꾸지 않고 읽을 때 적용.
- 고정 서명 키 `keystore/sideload.jks`(비밀번호 voicetts)를 저장소에 포함: 업데이트 설치 시 녹음이 지워지지 않게 하려는 것.
  이 키를 잃거나 바꾸면 기존 앱 위에 덮어 설치가 안 된다.
- 잡음 제거는 진폭 차감이 목소리를 7~10% 왜곡해서 전력 차감으로 바꿈(왜곡 약 1.5%).
- 릴리스 빌드는 R8 축소 사용(2MB). 디버그 빌드는 DSP가 느리므로 전달은 릴리스로.
- 어두운 모드 없음(시안이 밝은 화면만 있음).

## 빌드 환경 (클라우드 세션에서 다시 해야 하는 것)
- Android SDK가 기본 설치되어 있지 않다. `dl.google.com`에서 commandline-tools를 받아
  `platforms;android-35`, `build-tools;35.0.0`, `platform-tools` 설치 후 `local.properties`에 `sdk.dir=` 지정.
- Maven Central이 프록시에서 간헐적으로 404 → `settings.gradle.kts`에 구글 미러를 먼저 두었다.
- `./gradlew testDebugUnitTest assembleRelease` (화면 캡처는 `app/build/shots/`).
- GitHub Actions(`.github/workflows/build.yml`)가 푸시마다 APK를 아티팩트로 올림. 성공 여부는 확인한 적 없음.

## 남은 일 / 다음 후보
1. 사용자 실기기 피드백 반영 (자동 넘김 감도, 이어붙인 소리 품질).
2. "완벽한" 목소리: 지금은 조각 이어붙이기라 또박또박 끊기는 느낌. AI 학습 모델을 앱에서 불러 쓰는 기능은 없음
   (데이터셋 내보내기까지만 있음).
3. main 합치기/PR은 사용자가 요청하면.
