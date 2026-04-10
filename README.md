# 🌌 Interactive Hello World

HTML5 Canvas API와 Glassmorphism(유리 질감) 디자인을 기반으로 제작된 모던하고 프리미엄한 감각의 **"Hello World"** 단일 웹 페이지입니다. 최신 프론트엔드 인터랙션 기술을 활용하여 시각적 즐거움을 극대화하는 데 중점을 두었습니다.

---

## ✨ 주요 기능

* **💥 인터랙티브 파티클 텍스트**
  단순한 글자가 아닌 수천 개의 개별 파티클(입자)로 조립된 텍스트입니다. 마우스나 손가락으로 글자를 클릭(터치)하면 파티클이 화면 밖으로 사방으로 폭발하며 흩어지고, 잠시 후 원래의 "HELLO WORLD" 모양으로 부드럽게 되돌아옵니다.
  
* **🎨 3D Glassmorphism 카드 UI**
  반투명한 유리 패널을 얹은 듯한 시각적 효과와 함께, 마우스 커서의 움직임을 추적하여 카드가 3차원 입체로 부드럽게 기울어지는 마이크로 인터랙션을 구현했습니다.

* **📍 실시간 위젯 (Date, Time, Location)**
  사용자의 컴퓨터 시스템 시간을 읽어오는 시계와, API를 통해 IP 주소 기반의 현재 접속 위치(도시, 국가)를 화면 하단에 플로팅 위젯으로 표시합니다.

* **✨ 앰비언트 라이트 (Ambient Orbs)**
  배경 화면 뒤에서 거대한 다크 그라데이션 빛 무리들이 서서히 교차하며 떠다녀 사이버틱하고 몽환적인 분위기를 자아냅니다.

---

## 🛠 사용된 기술 (Tech Stack)

복잡한 프레임워크나 외부 라이브러리 없이 오직 **웹 표준 기술**만을 사용하여 가볍고 빠르게 동작하도록 설계되었습니다.

* **HTML5**: 구조화 및 `<canvas>` 엘리먼트를 활용한 그래픽 렌더링
* **CSS3**: `backdrop-filter` 기반 글래스모피즘 디자인, CSS3 Animations, 3D Transforms
* **Vanilla JavaScript (ES6)**: 픽셀 데이터 스캔을 통한 파티클 물리 엔진, `requestAnimationFrame` 최적화 루프 애니메이션, 외부 Fetch API 통신
* **External Resources**:
  * [Google Fonts (Outfit)](https://fonts.google.com/specimen/Outfit)
  * [IPinfo API](https://ipinfo.io/) (실시간 위치 식별 API)

---

## 🚀 실행 방법

별도의 서버 설치나 패키지 의존성(npm 등)이 필요하지 않습니다.

1. 저장소 코드를 내려받습니다.
2. 폴더 내의 `index.html` 파일을 Chrome, Safari, Edge 등 **원하는 최신 데스크톱/모바일 브라우저에 드래그 앤 드롭**하거나 더블 클릭하여 실행하면 곧바로 작동합니다.
