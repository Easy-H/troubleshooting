# SharedArrayBuffer 제약으로 인한 웹 앱 배포 실패

- 프로젝트: cv-val
- 기술: JavaScript, ffmpeg.wasm, MediaBunny, GitHub Pages, SharedArrayBuffer

## 문제 상황

동영상 프레임 추출, 자세 인식, 객체 인식과 분석 기능이 한 흐름에 결합되어 있었다. GitHub Pages 배포 환경에서 `SharedArrayBuffer`를 사용할 수 없어 웹 앱 배포에 실패했다. 웹 환경에서는 동영상 디코딩 속도도 문제였다.

## 원인

브라우저는 교차 출처 격리(cross-origin isolation)가 적용된 페이지에서만 `SharedArrayBuffer`를 허용한다. 격리에는 COOP/COEP 응답 헤더가 필요한데 GitHub Pages에서는 응답 헤더를 지정할 수 없다. 멀티 스레드 ffmpeg.wasm은 `SharedArrayBuffer`가 필요하다.

## 해결

- 프레임 추출과 인식, 인식 결과를 이용한 정보 추출을 모듈로 분리했다.
- `SharedArrayBuffer` 없이 동영상에서 이미지를 추출하는 구현체를 추가했다.
- 기존 구현은 지원하는 배포 환경에서 계속 사용할 수 있도록 유지했다.

처음에는 ffmpeg.wasm의 단일 스레드 코어를 사용했다.

```javascript
const ffmpeg = createFFmpeg({
    mainName: 'main',
    corePath: 'https://unpkg.com/@ffmpeg/core-st@0.11.1/dist/ffmpeg-core.js',
});
```

### MediaBunny로 전환

추출 방식을 모듈로 분리해 둔 상태에서 이후 MediaBunny 구현체로 전환했다. 이 전환으로 `SharedArrayBuffer` 제약과 디코딩 속도 문제가 해결됐다.

### 현재 구성

| 환경 | 영상 처리 |
| --- | --- |
| 웹 | MediaBunny |
| 데스크톱 앱(Electron) | 디코딩은 Rust FFmpeg 서비스(없으면 MediaBunny), 시각화 영상은 MediaBunny |
| CLI | Rust FFmpeg |

## 검증 결과

GitHub Pages 환경에 웹 앱을 배포했다. 디코딩 속도의 전후 측정값은 남기지 않았다.

## 배운 점

배포 환경의 제약에 걸릴 수 있는 기능을 모듈로 분리해 두면 환경에 맞는 구현으로 바꾸거나, 인식 라이브러리와 분석 기능을 추가하기 쉬워진다.
