# Even G2 Plugin

Even Realities G2용 Even Hub 플러그인 스타터입니다. 공식 `minimal` 템플릿을 기반으로 하며, G2 화면에 텍스트를 표시합니다. 한 번 탭하면 횟수가 늘어나고 두 번 탭하면 화면을 닫습니다.

## 시작하기

Node.js 24를 사용합니다. `nvm`이 설치되어 있으면 `nvm install`과 `nvm use`로 저장소에 지정된 버전을 선택할 수 있습니다.

```sh
npm ci
npm run dev
```

개발 서버가 5173번 포트에서 실행됩니다. 별도 터미널에서 아래 명령으로 데스크톱 시뮬레이터를 실행합니다. 시뮬레이터 창에서 초기 문구, 한 번 탭했을 때의 카운터, 두 번 탭했을 때의 종료를 확인할 수 있습니다.

```sh
npm run simulate
```

시뮬레이터는 GUI가 필요합니다. Debian 계열 Linux에서는 WebKitGTK 4.1 런타임(`libwebkit2gtk-4.1-0`)이 필요합니다. 브라우저에서 개발 서버를 직접 열면 휴대폰용 WebView의 HTML을 볼 수 있으며, 안경 화면은 Even 앱 또는 시뮬레이터의 SDK 브리지가 연결될 때 렌더링됩니다.

## 실기기 및 패키징

개발 PC와 휴대폰을 같은 Wi-Fi에 연결하고 G2를 휴대폰의 Even 앱과 페어링합니다. 개발 서버를 실행한 상태에서 아래 명령의 `<PC_IP>`를 휴대폰에서 접근 가능한 개발 PC의 주소로 바꾸고, Even 앱에서 QR을 스캔합니다.

```sh
npx evenhub qr --url http://<PC_IP>:5173
```

```sh
npm run build
npm run pack
```

빌드는 TypeScript 검사와 Vite 번들링을 실행합니다. 패키징은 빌드 결과와 매니페스트를 검사하고 `even-g2-plugin.ehpk`를 생성합니다. Even Hub에 등록할 때는 `app.json`의 개발용 `package_id`인 `com.example.eveng2plugin`을 고유한 ID로 교체하세요.

## 수정할 파일

- `src/main.ts`에서 SDK 브리지, 화면 컨테이너와 이벤트를 다룹니다. G2 화면은 576 × 288 픽셀입니다.
- `app.json`에서 앱 ID, 버전, 진입점, 권한을 관리합니다. 이 예제의 권한 목록은 비어 있습니다.
- `index.html`은 Even 앱 WebView의 진입점입니다.
- `vite.config.ts`는 개발 서버와 빌드를 설정합니다.

SDK에서는 한 번 탭을 나타내는 이벤트 값이 0이라 전송 중 생략될 수 있습니다. 이벤트 객체가 있을 때만 누락된 값을 탭으로 처리하고, 두 번 탭은 먼저 확인합니다.

## 공식 자료

- Even Realities의 SDK, UI, 입력 처리, 시뮬레이터 및 배포 가이드. [Everything EvenHub](https://github.com/even-realities/everything-evenhub)
- 이 프로젝트의 기반이 된 MIT 라이선스 예제. [EvenHub minimal 템플릿](https://github.com/even-realities/evenhub-templates/tree/8cb01354f5ee914c5fab97d06e6d13b28eeb5815/minimal)
- 플랫폼과 개발자 포털 안내. [Even Hub 문서](https://hub.evenrealities.com/docs/getting-started/overview)
