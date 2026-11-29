Design Patterns 2026 Term Project - Life Game
=============================================

GitHub: https://github.com/DeepMatcha/DP-TeamProject
원본 기준: HolubLife 1.02 (https://holub.com/software/life/index.html)
구현 환경: Java (JDK 25), Gradle, JUnit 5


제출 산출물 목록 및 요약
------------------------
1. README.txt
   제출 ZIP에 포함된 전체 산출물 목록과 요약, GitHub 주소, 빌드·실행·
   테스트 방법을 적었다.

2. 소스코드, 실행 파일(.class / .jar), JUnit 테스트 코드, 리소스·데이터

   [공통 API 및 테스트 킷]
   - team-api/life-api/
     호스트와 플러그인이 공유하는 공개 API(com.holub.life.api).
     API 계약은 team-api/API-CONTRACT.md, 최소 검증 범위는
     team-api/TEST-CONTRACT.md에 있다.
   - team-api/testkit/
     플러그인 단독 JUnit 테스트용 fake 호스트·세션·이웃 보드와
     자체 테스트(src/test/java/com/holub/life/testkit/FakeHostTest.java).
   - team-api/examples/, team-api/compile.sh
     공통 API만 참조하는 호스트·플러그인·View 독립 컴파일 확인 예제.

   [호스트 소스코드 및 기존 참조 코드]
   - src/main/java/com/holub/life/
     진입점(Life.java)과 회귀 비교용 기존 Holub 참조 코드
     (Cell, Resident, Neighborhood, Direction, Storable).
   - src/main/java/com/holub/ui/Colors.java,
     src/main/java/com/holub/asynch/ConditionVariable.java
     기존 Holub 참조 코드가 사용하는 색상 상수와 조건 변수.
   - src/main/java/com/holub/life/host/
     호스트 구현. 불변 보드 모델(HostBoardModel), 세대 계산 엔진
     (HostGameEngine), 명령 직렬화 컨트롤러(HostController), 모듈 등록부
     (HostRegistry), ServiceLoader 플러그인 로더(PluginDirectory),
     기존 .life 어댑터(LegacyLifeCodec), Swing 기본 창(SwingLifeView).

   [플러그인 모듈 및 JUnit 테스트]
   - plugins/obstacle/
     벽 셀 타입(ObstacleType), 벽을 고려하는 Conway 규칙(ObstacleConwayRule,
     활성 시 기본 Conway 규칙 대체), 벽 배치 도구(WallTool) 및 JUnit 테스트.
   - plugins/food-aging/
     먹이(FoodType)·확산 씨앗(BurstSeedType) 타입, 노화(AgingRule)·먹이
     (FoodRule) 2단계 규칙 및 JUnit 테스트.
   - plugins/toroidal/
     상하좌우 경계를 잇는 토로이달 Accessor(ToroidalAccessor) 및 JUnit 테스트.
   - plugins/view2d/
     타입별 색 등록(CellPainters)으로 플러그인 셀을 그리는 보조 2D 창
     (Board2dView) 및 JUnit 테스트.
   - plugins/view3d/
     jMonkeyEngine 기반 관찰 전용 3D 보드 창(Board3dView) 및 JUnit 테스트.
   - plugins/codec/
     확장 셀 타입, 셀 속성, SimulationPlan을 포함하는 전체 세션 JSON·
     binary 저장/복원 코덱(JsonSnapshotCodec, BinarySnapshotCodec) 및
     JUnit 테스트.

   [호스트 JUnit 테스트 및 배포본 검증]
   - src/test/java/com/holub/life/
     기존 Conway 비교 테스트(LegacyConwayTest.java)와 호스트 단위·통합·
     UI 테스트(src/test/java/com/holub/life/host/*Test.java).
   - verification/desktop/
     패키징된 JAR과 배포본에서 플러그인 탐색·UI 조작·세션 저장/복원을
     확인하는 검증 하네스(DesktopMergeAcceptance.java, README.md).

   [리소스 및 데이터]
   - src/main/resources/com/holub/ui/test/menu.map.txt
     기존 Holub 메뉴 리소스 파일.
   - plugins/*/src/main/resources/META-INF/services/com.holub.life.api.LifePlugin
     ServiceLoader가 각 플러그인 JAR을 찾을 때 읽는 서비스 선언 파일.
   - 테스트용 .life 패턴 및 JSON·binary 세션 파일은 JUnit 테스트 실행 시
     임시 디렉토리에 생성해 저장·복원을 검증한다.

   [실행 파일 (.class / .jar / 배포본)]
   - 컴파일된 .class 파일:
     build/classes/java/
     team-api/life-api/build/classes/java/
     team-api/testkit/build/classes/java/
     plugins/*/build/classes/java/
   - 실행 JAR 및 플러그인 JAR:
     build/libs/game-of-life.jar
     build/libs/plugins/*.jar
     build/install/game-of-life/ (실행 스크립트 bin/game-of-life, .bat 포함)

3. report.pdf (프로젝트 문서)
   프로젝트 개요, 유스케이스 다이어그램(확장 기능에 'E' 표기), 기존
   HolubLife 1.02 코드와 개편 구조의 비교, 적용한 설계 패턴(Observer,
   Facade, Strategy, Adapter, Proxy, Memento, Registry)과 검토한 대안의
   선택 근거, JUnit 5 테스트 목적·코드·실행 결과 화면, GitHub 진행 이력과
   팀원별 기여 요약을 담았다.

4. demo.mp4 (설명·시연 영상)
   기존 HolubLife 1.02 대비 변경된 구조와 설계 패턴·대안 선택 설명,
   JUnit 5 테스트 목적과 실행 결과, 기존 기능(셀 편집, Clear, 단일 tick,
   자동 재생·속도 조절·정지, .life 저장·불러오기)과 플러그인 6종의
   동작 시연을 녹화했다.

5. presentation.pdf (최종 발표 자료)
   최종 발표용 슬라이드. 프로젝트 요약, 구조 변경, 패턴 적용과 대안 비교,
   테스트 및 시연 결과를 정리했다.


프로젝트 요약
-------------
HolubLife 1.02의 기본 기능(Conway 규칙, 셀 클릭 편집, Clear, 단일 tick,
4단계 자동 진행·정지, .life 파일 저장·불러오기)을 유지하면서 보드 모델,
세대 계산 엔진, 컨트롤러, Swing UI를 분리했다. 호스트와 추가 기능은
공통 API(com.holub.life.api)를 통해서만 연결된다.

호스트는 플러그인 JAR 없이도 기본 Conway 규칙과 64x64 유한 보드로
독립 실행된다. 추가 기능 6종(obstacle, foodaging, toroidal, view2d,
view3d, codec)은 plugins/ 아래 별도 JAR로 분리돼 있으며, 실행 중 Plugins
메뉴에서 켜고 끌 수 있다.


빌드 및 실행
------------
JDK 25가 필요하다.

  빌드 (컴파일, 테스트, 실행 JAR 및 plugins/ 구성):
    Linux/macOS: ./gradlew build
    Windows:     .\gradlew.bat build

  실행:
    ./gradlew run
    또는
    java -jar build/libs/game-of-life.jar

  배포본 생성:
    ./gradlew installDist   build/install/game-of-life/ 생성
                            bin/game-of-life (Windows는 .bat)로 실행
    ./gradlew distZip       zip 배포본 생성


플러그인 로딩 및 사용
---------------------
실행 JAR(또는 배포본 루트) 옆의 plugins/ 폴더에 플러그인 JAR과 의존
JAR을 두면 시작 시 META-INF/services/com.holub.life.api.LifePlugin으로
제공자를 찾는다. 폴더가 비어 있어도 기본 Conway 게임은 그대로 실행된다.
다른 폴더를 지정하려면 다음 옵션을 사용한다.

  java -Dlife.plugins.dir=/path/to/plugins -jar build/libs/game-of-life.jar

시작 시 설치된 플러그인은 모두 꺼져 있다. 상단 Plugins 메뉴에서 체크하면
현재 보드·세대·재생 상태를 유지한 채 적용되고, 해제하면 꺼진다. JAR을
추가하거나 삭제한 경우에만 재시작한다.

  obstacle   벽을 고려하는 Conway 규칙. 기본 창의 Tools 메뉴에서 벽 도구를 선택.
  foodaging  노화와 먹이 규칙을 적용.
  toroidal   보드 경계를 상하좌우로 연결. 끄면 기본 유한 경계로 복귀.
  view2d     플러그인 셀을 표시하는 보조 2D 창을 연다.
  view3d     보드를 관찰하는 3D 창을 연다. OpenGL 환경과 동봉 라이브러리가 필요.
  codec      Grid > Session files에서 JSON 또는 binary로 전체 세션을 저장·복원.

obstacle과 foodaging은 view2d JAR의 CellPainters 등록을 사용한다.
view2d 창을 꺼 두어도 view2d JAR이 plugins/에 있으면 두 규칙을 기본
창에서 사용할 수 있다.


게임 조작
---------
  셀 클릭                         생존/죽음 전환 (또는 Tools에서 선택한 도구 적용)
  Go > Tick (Single Step)         한 세대 진행
  Go > Agonizing / Slow /
       Medium / Fast              자동 진행 (500 / 150 / 70 / 30 ms)
  Go > Halt                       자동 진행 정지
  Grid > Clear                    보드 초기화
  Grid > Load / Store             기존 .life 패턴 파일 읽기·쓰기
  Grid > Session files            전체 세션 저장·불러오기 (codec 활성 시 표시)
  Grid > Exit                     종료

기존 .life 파일은 살아 있는 셀 좌표만 저장하므로 전체 세션 저장(codec)과는
별개로 동작한다.


테스트
------
  ./gradlew test                    전체 JUnit 5 테스트 (헤드리스 환경에서는
                                    디스플레이가 필요한 Swing 테스트 제외)
  xvfb-run -a ./gradlew clean test  Linux에서 Swing 테스트 포함 전체 실행
  sh team-api/compile.sh            공통 API와 독립 컴파일 예제 확인

배포본 통합 검증 방법은 verification/desktop/README.md를 참고한다.


원본 HolubLife 이력
-------------------
HolubLife.jar Version 1.02 (Released 16 Jul., 2005)

  1.01  Alexey Marinichev: Fixed the "stuck glider" problem in Neighborhood.java.
  1.02  Added a workaround to a Swing bug that caused menus to be overwritten
        by the game. Modified the Clock class to suspend any board updating
        when menu items are displayed.
