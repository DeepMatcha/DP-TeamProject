Design Patterns 2026 Term Project - Life Game
=============================================

GitHub: https://github.com/DeepMatcha/DP-TeamProject
기반:   HolubLife 1.02 (https://holub.com/software/life/index.html)
환경:   Java (JDK 25), Gradle, JUnit 5


제출 산출물 목록 및 요약
------------------------
1. README.txt
   제출 산출물 목록과 요약, GitHub 주소, 빌드·실행·테스트 방법.

2. 소스코드, 실행 파일(.class / .jar), JUnit 테스트 코드, 리소스
   - src/
     진입점(Life.java), 호스트 구현(com.holub.life.host), 비교용 기존
     Holub 참조 코드, 호스트·회귀 JUnit 5 테스트, 메뉴 리소스(menu.map.txt).
   - team-api/
     호스트·플러그인 공통 API(life-api), 플러그인 테스트용 fake 호스트
     (testkit), 계약 문서(API-CONTRACT.md, TEST-CONTRACT.md), 독립 컴파일 예제.
   - plugins/
     플러그인 6종(obstacle, food-aging, toroidal, view2d, view3d, codec)의
     소스코드, ServiceLoader 선언(META-INF/services), JUnit 5 테스트.
   - verification/desktop/
     패키징된 JAR·배포본에서 플러그인 로딩과 UI 동작을 확인하는 검증 하네스.
   - build/ (및 team-api/*, plugins/* 하위 build/)
     컴파일된 .class 파일, 실행 JAR(build/libs/game-of-life.jar),
     플러그인 JAR(build/libs/plugins/), 배포본(build/install/game-of-life/).

3. report.pdf
   프로젝트 보고서. 프로젝트 요약, 유스케이스 다이어그램(확장 기능 'E' 표기),
   기존 HolubLife 1.02 대비 변경 내용, 적용 패턴(Observer, Facade, Strategy,
   Adapter, Proxy, Memento, Registry)과 대안 검토, JUnit 테스트 결과,
   GitHub 진행 이력 및 팀원별 기여 요약.

4. demo.mp4
   설명·시연 영상. 구조 변경과 패턴 선택 설명, JUnit 테스트 설명, 기존
   기능과 플러그인 6종 동작 시연.

5. presentation.pdf
   최종 발표용 슬라이드.


빌드 및 실행
------------
  ./gradlew build                   컴파일, 테스트, JAR 및 plugins/ 생성
                                    (Windows는 .\gradlew.bat build)
  ./gradlew run                     개발 실행
  java -jar build/libs/game-of-life.jar
                                    JAR 직접 실행 (플러그인 경로 지정 시
                                    -Dlife.plugins.dir=/path/to/plugins)
  ./gradlew installDist             build/install/game-of-life/ 배포본 생성
  ./gradlew distZip                 zip 배포본 생성


플러그인
--------
플러그인 JAR 없이도 기본 Conway 규칙(64x64 유한 보드)과 기존 조작
(셀 클릭, Clear, Tick, 4단계 자동 진행·정지, .life 저장·불러오기)이
그대로 동작한다. 시작 시 설치된 플러그인은 모두 꺼져 있으며, 상단
Plugins 메뉴에서 실행 중 켜고 끌 수 있다.

  obstacle   벽 셀, 벽을 고려하는 Conway 규칙(기본 규칙 대체), 벽 도구(Tools)
  foodaging  먹이·확산 씨앗 셀, 노화·먹이 2단계 규칙
  toroidal   상하좌우를 잇는 경계
  view2d     플러그인 셀 표시용 보조 2D 창 (obstacle, foodaging 색상 등록 포함)
  view3d     관찰 전용 3D 창 (jMonkeyEngine, OpenGL 필요)
  codec      JSON·binary 전체 세션 저장·복원 (Grid > Session files)


테스트
------
  ./gradlew test                    전체 JUnit 5 테스트 (헤드리스에서는
                                    디스플레이가 필요한 Swing 테스트 제외)
  xvfb-run -a ./gradlew clean test  Linux에서 Swing 테스트 포함 전체 실행
  sh team-api/compile.sh            공통 API와 독립 컴파일 예제 확인
