# 송쌤과학 보이스랩

> 옛 이름: 송쌤과학 AI 보이스 스튜디오 · 자료 만들기 묶음 「송쌤과학 랩스테이션」의 목소리 도구

글(대본)을 넣으면 **브라우저 안에서** AI 목소리 음원을 만들어 바로 저장하는 교사 도구예요. 글과 소리는 이 기기 밖으로 나가지 않아요.

## 여는 방법
- 맥: `AI 보이스 스튜디오 실행.command` 를 두 번 누르기 → 브라우저에 `http://127.0.0.1:8874/` 이 열려요.
- 윈도우: `AI 보이스 스튜디오 실행 (윈도우).bat` (파이썬 3 필요).
- `index.html` 을 바로 두 번 눌러 열면 동작하지 않아요(음성 엔진이 웹 워커 · WASM 이라 http:// 로 열어야 해요).

## 목소리
| 묶음 | 개수 | 조건 |
|---|---|---|
| **송쌤과학 목소리** (남 11 · 여 12, 「준서(남) · 또렷한 과학 유튜버」처럼 이름(성별) · 성향) | 23 | 직접 학습한 가상 목소리 · **상업 수업 · 유료 연수에도 사용 가능** · 지금 학습 중 — 학습이 나아질 때마다 새 판을 올리고, 목록에 「학습 중 · ○번째 바퀴」로 표시해요 |
| **Supertonic 3** (남 6 · 여 6, 「도현(남) · 낮고 차분한」처럼) | 12 | Supertone OpenRAIL-M · 처음 쓸 때 사용 조건 동의 · AI 음성 고지 필수 |

- 처음 한 번 모델을 받아요: 송쌤과학 약 80 MB(이 폴더 `models/`), Supertonic 3 약 260 MB(Hugging Face). 받은 뒤에는 인터넷 없이도 돼요.
- 숫자 · 단위 · 로마자(25℃, 1.5 V, DNA)는 한글 읽기로 바꿔 읽어요(송쌤과학 목소리 = 모아컷 `kog2p.ts`).

## 쓰는 법
1. 왼쪽 레일에서 목소리 묶음(숫자 1~8), 설정 칸에서 목소리(▶ 미리 듣기).
2. 무대에 대본 — 줄마다 한 사람. 줄을 누른 뒤 목소리를 고르면 그 줄 목소리가 바뀌어요. 여러 줄 글을 붙여 넣으면 문단마다 줄이 나뉘어요.
   - 순서 바꾸기: 줄 왼쪽 번호를 끌거나 ▲▼ 단추 · Alt+↑↓ (Ctrl+Z로 되돌리기).
3. **만들고 저장**(Ctrl+S · Ctrl+Enter) → 두 줄 이상이면 **하나로 합치기**(파일 1개) / **줄마다 따로**(줄마다 MP3 하나씩 · `이름_01_첫 글자.mp3` …)를 고르는 창이 떠요. 따로 만들 때는 ZIP 하나로 묶어 받을 수도 있어요. 자막(SRT)을 고르면 ZIP으로 받아요.
4. 아래 **완료 목록**에서 파일마다 듣기 · 내려받기 · X(목록에서 지우기 — 내려받은 파일은 그대로)를 할 수 있어요.

## v2.0.0 (2026-12-26)에서 바뀐 것
- 이름을 「송쌤과학 보이스랩」으로 바꾸고 묶음 공통 디자인(페이퍼로지 · 자주색)으로 새로 짰어요. 빠르기 · 쉼 · 형식 · 파일 이름은 목소리 목록을 넘기지 않아도 늘 보여요.
- **보내기**: 만든 목소리를 비디오랩 소리 줄에(자막도 함께) 놓거나 사운드랩에서 다듬어요. 만든 것이 없거나 대본을 바꿨으면 먼저 만들어요.
- **읽는 말**: `NaCl → 염화 나트륨`처럼 정해 두면 모든 대본에 쓰여요. 뒤 조사(은 · 는, 을 · 를 …)도 맞추고, 화면 글과 자막은 쓴 그대로예요.
- **말하는 사람별 목소리**: 「선생님: …」 「학생: …」 꼴의 글을 붙여 넣거나 열면 이름을 떼고 사람마다 목소리를 나눠요.
- 자막 파일(.srt)도 대본으로 열고, 메모장 옛 저장 방식(EUC-KR) 글도 깨지지 않아요.
- 글꼴 · 아이콘을 이 사이트 안에 담아, 바깥에서 받는 것은 Supertonic 3 모델뿐이에요.
- `?embed=1`: 랩스테이션 안에서 열 때 쓰는 화면(브랜드 · 화면 모드 단추를 숨김).

## 만든 방식(고칠 사람용)
- 작업 폴더 `~/Projects/voice-studio`(Vite + TypeScript, 화면은 순수 DOM). 이 OneDrive 폴더는 `tools/sync-to-onedrive.sh` 로 덮어쓰는 사본이에요 — 여기서 고치지 마세요.
- 목소리 엔진은 **모아컷 소스를 그대로 가져다 써요**(`vite.config.ts` 의 `@moacut` = 기본 `~/Projects/moacut/src`): `app/ttsEngine`(Supertonic 3) · `app/vitsEngine` + `engine/tts/vitsWorker`(송쌤과학 목소리) · `engine/tts/kog2p.ts`(발음 변환기) · `engine/tts/songsam.ts`(목소리 표). 그래서 빌드에는 모아컷 폴더가 필요해요. 타입 검사는 `npm run build` 가 `tsc` 대신 `node tools/tsc.mjs` 로 해요(모아컷 경로를 맞춘 tsconfig 를 `node_modules/.cache/` 에 만들어 검사 — git 에 안 들어감).
- 화면: 자료 만들기 묶음 디자인 V2.0. `public/songsam-ui.css` · `songsam-ui.js`는 공통 파일을 가져온 것이라 고치지 않아요(글꼴 주소만 `./fonts/`). `src/shell.css`가 옛 class 이름을 공통 토큰에 맞추고, `src/style.css`는 전용 부품이에요. 아이콘은 `src/icons.ts`, 묶음 연결은 `src/suite.ts`, 읽는 말은 `src/say.ts`, 말하는 사람 나누기는 `src/cast.ts`.
- 송쌤과학 모델 넣기: `~/Projects/moacut-voice-lab` 에서 `venv/bin/python -I lab/v4_finalize.py <ckpt> --rev <판> --install` → 스튜디오 · 모아컷 `public/models`(songsam_ko.onnx · .json) · `public/voices/ss-*.mp3` + 모델 목록 `~/Projects/moacut/src/engine/tts/songsamModel.json`(두 앱이 함께 읽음, 비면 「준비 중」).
- 모아컷을 다른 곳에서 고치는 중이면 마지막 커밋 사본을 만들어 `MOACUT_DIR=<사본> npm run build`로 빌드해요(고치는 중인 코드가 섞이지 않게).
- 빌드: `npm run build` → `dist/`(GitHub Pages) → `sh tools/sync-to-onedrive.sh`. `public/models/` · `public/voices/ss-*.mp3`(송쌤과학 목소리)는 git 에 없으니 빌드한 곳에 있어야 해요.
  - UI 를 고치면 `npm run build` 와 `npm run build:hq` 를 둘 다 돌린다.
- 개발 서버: 상위 `.claude/launch.json` 의 `voice-studio`(8890) · `voice-studio-dist`(8891).

## 라이선스 · 출처
- 송쌤과학 목소리: 자체 학습 모델. 바탕 체크포인트 Piper `libritts_r/medium`(LibriTTS-R, CC BY 4.0, Koizumi et al. 2023) · 학습 재료 목소리 Qwen3-TTS(Alibaba Qwen, Apache-2.0) · 읽힌 문장은 직접 지은 글.
- Supertonic 3: Supertone Inc.(모델 BigScience OpenRAIL-M · 코드 MIT).
- onnxruntime-web(MIT) · fflate(MIT) · lamejs(@breezystack/lamejs, LGPL-3.0 — `dist/assets/lamejs-*.js` 따로 떨어진 파일) · 페이퍼로지 Paperlogy(SIL OFL 1.1, `fonts/OFL.txt`) · Lucide(ISC).
- © 2026 송쌤과학
