# 카피바라 던전 — 에셋 출처·라이선스

- **엔진**: three.js r180 — MIT License (로컬 번들 `three.global.js`)
- **폰트**: Galmuri11 by quiple — SIL Open Font License 1.1 (HTML에 base64 내장)
- **효과음**: Kenney (https://kenney.nl) — CC0 1.0 (퍼블릭 도메인)
  - RPG Audio: chop, handleCoins, handleCoins2, bookPlace1, footstep00, metalLatch, cloth2
  - Digital Audio: laser7, lowDown, phaseJump2, powerUp3, pepSound2, lowThreeTone, lowRandom
  - UI Audio: click2
- **3D 모델·배경·이펙트·UI**: 전부 이 프로젝트에서 프로시저럴 코드(three.js 지오메트리·셰이더·캔버스 텍스처)로 직접 제작. 외부 3D 모델·이미지 파일 없음. (v5 카피바라 모델은 사용자 제공 실물 사진 3장을 해부 참고로 새로 제작)

## v6 추가분 (2026-12-21)
- **BGM 3트랙(cozy·battle·boss)**: 외부 음원 없이 Web Audio API 신디사이저(오실레이터·노이즈·필터·딜레이·컴프레서)로 런타임 합성 — 프로젝트 자체 창작.
- **SFX 합성 레이어·확장 효과음**: 위 Kenney CC0 샘플 + Web Audio 합성(hit/crit/combo/orbHit/heal/revive/shield/deny/place/move/remove/purchase/step 등) — 프로젝트 자체 창작.
- **v6 카피바라 모델·털 텍스처·구름/꽃가루/나비·마을 구름 스프라이트**: 전부 캔버스 2D + three.js 절차 생성(외부 이미지·모델 파일 없음).
- **아이콘 1종(i-orbit)**: 프로젝트 자체 제작 SVG.
