# hakuX Integrated QA2

## Android 통합 QA2 코드 13 · 2026-12-16

**[Android APK 다운로드](https://github.com/OldManCraveGuitars-bit/XBOX-Fatal-Frame-II-Crimson-Butterfly-Kr/releases/download/v0.81/hakuX-Integrated-QA2-code13.apk)** · [대응 소스와 라이선스](https://github.com/OldManCraveGuitars-bit/XBOX-Fatal-Frame-II-Crimson-Butterfly-Kr/releases/download/v0.81/hakuX-Integrated-QA2-code13-source.zip) · [SHA-256](https://github.com/OldManCraveGuitars-bit/XBOX-Fatal-Frame-II-Crimson-Butterfly-Kr/releases/download/v0.81/hakuX-Integrated-QA2-code13-SHA256SUMS.txt)

중간 저장 후 캐시를 정리하는 시간을 줄였습니다. 스파이크아웃에서는 로그아웃해도 열려 있는 Xbox Live 캐시 파일 때문에 중간 저장이 막히던 문제도 고쳤습니다. 실제 게임 세이브를 기록 중일 때는 계속 중간 저장을 차단합니다.

게임 중 **뒤로 가기 → Save state → 빈 슬롯**으로 저장하고 **Load state**에서 같은 슬롯을 불러오세요. 첫 저장은 캐시 복사에 몇 초 걸릴 수 있습니다. 저장이 끝날 때까지 앱을 종료하지 마세요.

**hakuX Integrated QA2**를 한 번 설치하면 령 II, 환마 귀무자, 렌타 히어로 No.1, 스파이크아웃을 실행할 수 있습니다.

- **기존 통합 QA2를 쓰고 있다면** 앱을 삭제하지 말고 업데이트하세요. 같은 패키지와 서명을 사용해 기존 설정과 세이브를 유지합니다.
- **QA1, FFII QA, Spikeout KR 또는 공식 앱을 쓴다면** QA2가 별도 설치됩니다. 원래 앱의 Xbox 하드 디스크 메뉴에서 일반 세이브를 ZIP으로 내보내고 QA2로 가져오세요. 같은 슬롯은 교체되므로 먼저 백업하고, 새 앱에서 불러오기를 확인할 때까지 기존 앱을 보관하세요.
- hakuX 1.3.0 기반 비공식 테스트판입니다. ARM64 Android 9 이상과 Vulkan 지원 GPU가 필요합니다. 기존 드라이버 설정을 유지하며 Turnip을 자동 설치하지 않습니다. 기기에 따라 별도 호환 드라이버가 필요할 수 있습니다.

령 II 촬영 화면 백화, 귀무자 배경 가림, 렌타 히어로 부팅 문제와 스파이크아웃 실행 파일 로드 제한 수정을 유지했습니다. 스파이크아웃 동영상의 대사를 양쪽에서 들을 수 있고 트레이닝 중 캐릭터도 바꿀 수 있습니다.

게임 패치와 패처는 기존 v0.81 버전을 그대로 사용하세요. 이전 에뮬레이터 파일은 보관용입니다. 새 APK는 `1.3.0-integrated-qa2-savefix`(코드 13)입니다. APK SHA-256은 `2eb3a23db61df7eda73d991a3dc5581c5703041fac941ae721c6f23e4aaa9b52`입니다.

# 이전 QA1 기록

원 개발자의 공식 배포가 아닌 **hakuX 1.3.0 기반 비공식 통합 테스트판**입니다.
기존 `hakuX FFII QA`와 같은 식별자·서명으로 업데이트되며 앱 이름이
`hakuX Integrated QA`로 바뀝니다. 공식 hakuX와 기존 Spikeout QA는 별도 앱입니다.

- 패키지: `com.rfandango.haku_x.ffiiqa`
- 버전: `1.3.0-integrated-qa1` / code 10
- 확인 기기: Retroid Pocket Nova / Android 13 / Adreno 740
- 드라이버: 기존 Turnip Gen8 V38. 시스템 GPU 드라이버나 펌웨어를 고치지 않습니다.
- 설치: APK를 기기에 옮겨 설치한 뒤, 게임 폴더를 지정하고 보유한 ROM을 실행합니다.
  신규 설치는 사용자 설정과 Vulkan 드라이버 선택이 필요합니다.

## 통합 내용

1. 령2: 겹친 렌더 타깃의 전체 쓰기 순서 대신 실제 겹친 영역의 쓰기 순서를 비교해
   촬영 화면이 반복 합성되면서 하얗게 타는 현상을 수정합니다.
2. 귀무자: RAM에서 깊이 버퍼로 복사된 D24S8 배경 가림 데이터를 실제 Vulkan
   깊이 이미지에도 반영합니다. 부분 복사 바깥의 깊이·스텐실을 보존하고 확대 시
   최근접으로 복제합니다. 특정 상자나 몬스터를 강제로 숨기는 방식이 아닙니다.
3. 스파이크아웃: 실행 파일 구역 제한256→512. 일본판398개/한글판399개를
   읽을 수 있게 했던 기존 로더 수정을 포함합니다. 기존 R8 자동 설치는 포함하지 않습니다.

## 검증 범위

- 귀무자: 같은 장면의 벽 뒤 상자·붉은 물체가 가려지고 앞 캐릭터는 표시됨.
  1x/3x 확인, 기기 앱에서 약60FPS 및 인접 방 화면 확인.
- 깊이 복사를 비대칭 네 조각으로 나눈 결과가 전체 복사와1x/3x 각각3프레임에서
  픽셀 단위로 동일했습니다. 해당 장면의 부분 복사 경계를 확인한 검사입니다.
- 령2: 같은 저장 지점에서 백화가 사라지고 문과 초록 조준원이 보임.
  기기 앱3x, 촬영 모드 끄기/켜기 확인.
- 스파이크아웃: 기기에서 통합 코어로399개 구역을 해석하고 부팅 영상 및
  한국어 플레이어 선택/이름 입력 화면까지 확인. 업데이트 앱에서 아이콘 표시.

귀무자 특정 몬스터 조우, 령2 귀신 조우, 스파이크아웃 전체 플레이와 전 게임
전체 구간은 미검증입니다. 새 깊이 업로드는 선형 정수 D24S8 경로를 대상으로 합니다.

## 소스와 라이선스

[hakuX v1.3.0](https://github.com/rfandango/hakuX/tree/v1.3.0)
커밋 `a90f01ee4629977b36a76175cbd781d383056293` 기반입니다.
GPL-3.0과 원 구성 요소별 라이선스를 유지합니다. 실제 변경 소스, 고정 FEX·의존성,
라이선스, 빌드/패키징 스크립트는 같은 릴리스의
`hakuX-Integrated-QA-source-20261123.zip`에 있습니다.
공식1.3.0 프런트엔드 DEX/리소스는 유지하고 네이티브 코어와 앱 식별·버전·라벨을
바꿨습니다. 소스 묶음의 BUILD.txt에 재빌드 방법을 적었습니다.
ROM·세이브·서명 개인 키는 소스 묶음에 포함하지 않습니다.
