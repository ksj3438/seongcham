# 카피바라 던전 — 에셋 출처·라이선스

- **엔진**: three.js r180 — MIT License (로컬 번들 `three.global.js`)
- **GLB 로더**: GLTFLoader r180 (three.js examples/jsm/loaders/GLTFLoader.js) — MIT License. 브라우저 전역용으로 변환해 `GLTFLoader.global.js`로 번들
- **폰트**: Galmuri11 by quiple — SIL Open Font License 1.1 (HTML에 base64 내장 · 워드마크·큰 제목에만 사용, 본문은 시스템 산세리프)
- **효과음**: Kenney (https://kenney.nl) — CC0 1.0 (퍼블릭 도메인)
  - RPG Audio: chop, handleCoins, handleCoins2, bookPlace1, footstep00, metalLatch, cloth2
  - Digital Audio: laser7, lowDown, phaseJump2, powerUp3, pepSound2, lowThreeTone, lowRandom
  - UI Audio: click2
- **3D 배경·몬스터·이펙트·마을 장식**: 프로젝트 자체 제작(three.js 지오메트리·셰이더·캔버스 텍스처)

## v7 추가분 (2026-12-21)
- **카피바라 3D 모델 `assets/capybara.glb`** (48,000 tris · 24,102 verts · 1.19MB · 정점 컬러 · 노멀)
  - 원본: **TripoSR** (Stability AI · 이미지→3D, MIT License) — Hugging Face 공간 `gdTharusha/3D-Modle-Generator`에서 실행해 생성.
  - 입력: 사용자 제공 아기 카피바라 사진(`attachments/2026-12-21/IMG_2642-….jpg`) 중 앞쪽 아기 1마리를 크롭·배경 제거한 단독 컷.
  - 후처리(이 프로젝트 제작): 라플라시안 스무딩 1회 · pyfqmr 쿼드릭 감면(115,656→48,000면) · 정점 색 유지 · 정점 노멀 재계산.
  - 라이선스 고지: TripoSR 코드·모델 가중치 MIT (© Stability AI). 모델의 베이스 컬러는 입력 사진에서 유도됨.
- **머리 위 귤·그림자·절차 포즈(걷기·대시·앉기·잠수 등)**: 프로젝트 자체 제작.
- **아이콘**: 라인 SVG(1.7 stroke) — 기존 30종 + v7 신규 18종(i-map, i-chev-left/right, i-x, i-check, i-lock, i-medal, i-tools, i-move, i-center, i-lantern, i-fence, i-flower, i-basket, i-tree, i-blossom, i-mushroom, i-hammock, i-duck, i-onsen, i-tent, i-fountain).
- **UI 디자인 참고**: unslop / taste-skill (Damir Sokolovsky, CC BY 4.0) 아이디어를 방향 참고로만 사용, CSS·마크업은 프로젝트 자체 작성.
- **검토**: Google Gemini(gemini-3.5-flash-lite) — UI 방향·밸런스 리뷰 텍스트만 사용(코드/에셋 미포함).

## v8 (2026-12-21)
- **카피바라 3D 모델 `assets/capybara.glb` 교체**: 프로젝트 자체 제작(코드로 만든 SDF 모델, 43,800 tris, 685KB). v7 TripoSR 모델은 더 이상 사용하지 않음.
