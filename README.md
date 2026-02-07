# 3D Robot Platform Game

헐리우드급 로봇 액션이 살아있는 Three.js 기반 3D 플랫폼 서바이벌 게임입니다.

![Game Preview](https://img.shields.io/badge/Three.js-0.160.0-blue)
![Status](https://img.shields.io/badge/Status-Playable-green)

## 🎮 게임 컨셉

공중에 떠있는 플랫폼 위에서 펼쳐지는 긴박한 로봇 서바이벌 게임입니다.

- **목표**: 10개 플랫폼에서 시작해 1개까지 생존하며 스테이지를 클리어하세요
- **규칙**: 매 라운드마다 주인공 로봇이 랜덤 플랫폼으로 이동하고, 적군 로봇 3대가 드론을 타고 착륙합니다
- **위험**: 같은 플랫폼에 여러 로봇이 착륙하면 무게 때문에 플랫폼이 추락합니다!
- **승리**: 마지막 라운드(N=1)에서는 적군이 1대만 나옵니다. 통과하면 다음 스테이지로!

## 🚀 실행 방법

### 방법 1: 더블클릭 실행 (권장하지 않음)
일부 브라우저에서는 CORS 정책으로 인해 작동하지 않을 수 있습니다.

```bash
# index.html을 더블클릭하여 브라우저에서 열기
```

### 방법 2: 로컬 서버 실행 (권장)

#### Python 3이 설치된 경우:
```bash
python3 -m http.server 8000
```

#### Python 2가 설치된 경우:
```bash
python -m SimpleHTTPServer 8000
```

#### Node.js가 설치된 경우:
```bash
# npx 사용 (Node.js 8.2.0 이상)
npx http-server -p 8000

# 또는 http-server 글로벌 설치
npm install -g http-server
http-server -p 8000
```

#### PHP가 설치된 경우:
```bash
php -S localhost:8000
```

### 브라우저에서 열기
서버를 실행한 후:
```
http://localhost:8000
```

## 🎯 게임 플레이

### 라운드 진행
1. **라운드 시작**: 주인공이 랜덤으로 플랫폼을 선택 (하이라이트 표시)
2. **주인공 이동**: 선택된 플랫폼으로 점프 이동
3. **적군 드론 착륙**: 3대의 적군 로봇이 드론을 타고 상공에서 호버링 후 착륙
4. **충돌 판정**:
   - 같은 플랫폼에 2개 이상의 로봇이 있으면 **플랫폼 추락** → **게임 오버**
   - 충돌이 없으면 **라운드 클리어** → 플랫폼 개수 -1
5. **다음 라운드**: 남은 플랫폼으로 재배치 후 반복

### 특별 규칙
- **마지막 라운드 (N=1)**: 적군 로봇이 1대만 착륙합니다
- **스테이지 클리어**: 모든 라운드를 통과하면 다음 스테이지로 진행
- **난이도 증가**: 스테이지가 올라갈수록 이동/착륙 속도가 10%씩 빨라집니다

## 🎮 조작 및 옵션

### UI 컨트롤 (우측 상단)
- **Auto Mode / Manual Mode**:
  - 현재는 Auto Mode만 구현 (Manual Mode는 향후 업데이트)
  - Auto Mode: 주인공이 자동으로 랜덤 플랫폼 선택

- **Sound ON / OFF**:
  - 모든 사운드 효과 켜기/끄기
  - WebAudio API로 실시간 합성된 SFX

### 게임 오버 시
- **Restart Stage**: 현재 스테이지를 처음부터 다시 시작

### 스테이지 클리어 시
- **Next Stage**: 다음 스테이지로 자동 진행

## 🔊 사운드 시스템

WebAudio API를 사용한 실시간 사운드 합성으로 외부 파일 없이 작동합니다:

- **주인공 이동**: 서보 모터 소리 + 메탈릭 발소리
- **착지**: 둔탁한 충격음
- **드론 호버링**: 지속적인 프로펠러 윙윙 소리 (LFO 변조)
- **드론 착륙**: 감속 슈우웅 + 착지 효과음
- **플랫폼 추락**: 경고음 + 금속 파열 + 하강 사운드
- **라운드 클리어**: 짧은 성공 멜로디
- **스테이지 클리어**: 화려한 클리어 멜로디

모바일에서도 최적화된 볼륨으로 작동합니다.

## 🎨 비주얼 특징

### 3D 모델
- **로봇**: 절차적 지오메트리로 생성 (머리, 몸통, 팔, 다리)
  - 주인공: 녹색 발광 (Green/Cyan)
  - 적군: 빨간색 발광 (Red)
  - 살아있는 듯한 미세 애니메이션

- **드론**: 4개의 프로펠러 암과 회전하는 프로펠러
  - 실시간 호버링 애니메이션 (sin/cos 기반)
  - LED 라이트 점멸 효과
  - 착륙 시 부드러운 감속

- **플랫폼**: 메탈릭 질감의 공중 플랫폼
  - 선택 시 사이안 발광 하이라이트
  - 추락 시 회전하며 낙하

### 조명 및 분위기
- PBR 재질 기반 렌더링
- 실시간 그림자 (Directional Light)
- 안개 효과로 깊이감 표현
- 하단 그리드로 공간감 강조

### 카메라
- 3인칭 탑뷰 시점
- 주인공 이동에 따라 부드럽게 따라가는 스프링 카메라
- 전체 플랫폼을 한눈에 볼 수 있는 최적 각도

## 📊 HUD 정보

화면 좌측 상단에 표시:
- **Stage**: 현재 스테이지 번호
- **Round**: 현재 라운드 / 전체 라운드 (10)
- **Platforms**: 남은 플랫폼 개수

## 🛠️ 기술 스택

- **Three.js 0.160.0**: 3D 렌더링 엔진
- **WebAudio API**: 실시간 사운드 합성
- **Vanilla JavaScript (ES6+)**: 모듈 시스템
- **Import Maps**: CDN 기반 라이브러리 로딩

### 특징
- ✅ 단일 파일 실행 (index.html만 필요)
- ✅ 외부 에셋 의존성 없음 (모든 모델/사운드 절차적 생성)
- ✅ 모바일 최적화 (30fps+ 목표)
- ✅ 반응형 디자인
- ✅ 상태 머신 기반 게임 로직
- ✅ 트윈/이징 애니메이션 시스템

## 🎯 게임 전략 팁

1. **확률 게임**: 모든 선택이 랜덤이므로 운이 중요합니다
2. **수학적 분석**:
   - N개 플랫폼, 적군 3대일 때 충돌 확률 계산 가능
   - N이 작을수록 위험도 증가
3. **마지막 라운드**: N=1에서는 적군 1대이므로 50% 확률
4. **인내심**: 여러 번 도전하면 언젠가는 클리어!

## 🐛 알려진 이슈 및 제한사항

- Manual Mode는 아직 구현되지 않음 (UI는 존재하나 동작 안함)
- iOS Safari에서 첫 사운드 재생 시 사용자 인터랙션 필요
- 매우 오래된 브라우저에서는 WebAudio/Three.js 미지원 가능
- 그림자 렌더링으로 인해 저사양 기기에서 프레임 드롭 가능

## 🚧 향후 개선 아이디어

### 1. Manual Mode 구현
- 사용자가 직접 플랫폼을 클릭하여 선택
- 전략적 사고를 추가하여 게임성 향상
- 적군 착륙 예측 UI 힌트

### 2. 파티클 시스템 추가
- 추락 시 불꽃/파편 효과
- 착지 시 먼지 파티클
- 드론 추진 연기 효과

### 3. 카메라 효과 강화
- 추락 시 화면 쉐이크
- 클리어 시 줌아웃 연출
- 시네마틱 각도 전환

### 4. 난이도 옵션
- Easy/Normal/Hard 모드
- 적군 수 조절 가능
- 플랫폼 시작 개수 커스터마이징

### 5. 통계 및 리플레이
- 최고 스테이지 기록
- 생존 통계 (충돌 확률 분석)
- 리플레이 기능 (재현 가능한 시드 RNG)

## 📝 코드 구조

```
index.html
├── HTML Structure (UI Elements)
├── CSS Styling (Modern UI)
└── JavaScript (ES6 Modules)
    ├── CONFIG (Game Settings)
    ├── SoundManager (WebAudio Synthesis)
    ├── Robot Class (Hero & Enemy Models)
    ├── Drone Class (Hovering Animation)
    ├── Platform Class (Falling Physics)
    ├── GameManager (State Machine & Logic)
    │   ├── GameState.INIT
    │   ├── GameState.ROUND_START
    │   ├── GameState.HERO_MOVE
    │   ├── GameState.ENEMY_DROP
    │   ├── GameState.RESOLVE
    │   ├── GameState.ROUND_END
    │   ├── GameState.GAME_OVER
    │   └── GameState.STAGE_CLEAR
    ├── Three.js Scene Setup
    └── Animation Loop
```

## 🎓 학습 자료

이 게임을 통해 배울 수 있는 것들:

- **Three.js 기초**: Scene, Camera, Renderer, Lights, Materials
- **절차적 모델링**: 코드로 3D 모델 생성
- **애니메이션 시스템**: Tween, Easing, Interpolation
- **상태 머신 패턴**: 게임 로직 구조화
- **WebAudio API**: 실시간 사운드 합성
- **게임 수학**: 확률, 물리, 벡터 연산

## 📜 라이선스

이 프로젝트는 교육 및 포트폴리오 목적으로 제작되었습니다.
Three.js는 MIT 라이선스를 따릅니다.

## 🙏 크레딧

- **Three.js**: https://threejs.org/
- **Game Design**: 3D Robot Platform Survival Concept
- **Sound Design**: Procedural WebAudio Synthesis

---

## 🎮 즐기세요!

행운을 빕니다! 스테이지 10까지 도전해보세요! 🚀🤖
