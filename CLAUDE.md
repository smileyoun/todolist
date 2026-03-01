# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Context

`study02`는 손글씨 숫자(0–9) 인식 프로젝트의 두 번째 학습 이터레이션이다.
`study01`에서 구현된 데스크톱(Python/Tkinter MLP) 및 웹(TensorFlow.js CNN) 버전을 기반으로, 개선·실험·리팩토링을 진행하는 디렉터리다.

참고용 선행 구현체: `../study01/`

## Environment

- **Python**: `C:\Users\smile\AppData\Local\Programs\Python\Python313\python.exe` (Python 3.13)
- **Node.js**: v24.13.1 / npm 11.8.0
- **Platform**: Windows 11

## File Conventions

모든 신규 파일 상단에 생성 날짜/시간을 주석으로 표시한다.
- Python: `# Created: YYYY-MM-DD HH:MM`
- HTML/JS: `<!-- Created: YYYY-MM-DD HH:MM -->`
- Batch: `:: Created: YYYY-MM-DD HH:MM`

## Key Patterns from study01

### Desktop (Python)
- `fetch_openml`의 `parser="liac-arff"` 필수 — pandas 미설치 환경에서 `parser="auto"` 사용 시 crash.
- ttk 스타일명은 `"Custom.Horizontal.TProgressbar"` 형식의 풀네임 사용 — Python 3.13 clam 테마에서 단축명 `TclError` 발생.
- 학습 thread에서 UI 업데이트는 반드시 `root.after(0, ...)` 래퍼 경유.
- MNIST 캐시는 `~/scikit_learn_data/`에 저장되므로 재실행 시 재다운로드 없음.
- Tkinter 캔버스와 PIL 이미지를 항상 동기화(`on_press/on_drag` 양쪽에 동시 드로잉).

### Web (Node.js + TF.js)
- `server.js`는 정적 파일 서빙만 담당; 모델 학습·추론은 전부 브라우저 클라이언트에서 실행.
- `file://` 프로토콜 직접 접근 불가 — MNIST CDN 리소스 로딩 시 CORS 오류 발생.
- `tf.tidy()` 외부에서 생성된 텐서는 `tf.dispose()`로 명시적 해제.
- 드로잉 canvas(280×280) → 오프스크린 28×28 canvas 축소 → `tf.browser.fromPixels(..., 1)` 변환.
- MNIST 스프라이트 URL: `https://storage.googleapis.com/learnjs-data/model-builder/mnist_images.png`
- MNIST 레이블 URL: `https://storage.googleapis.com/learnjs-data/model-builder/mnist_labels_uint8`
