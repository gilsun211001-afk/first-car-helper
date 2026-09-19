# 첫차 도우미 배포 체크리스트

## 0. 현재 상태 (2026-09-19)
DESIGN_LOCKED / PRE-DEPLOY VALIDATION. 07-0(서치어드바이저 색인) PASS.
07-4/07-3/07-1/07-2/07-5 미완 — 이 4개 통과 전에는 아래 "실배포" 단계(3~5)로 넘어가지 않는다.
결정적 KILL 하나라도 걸리면 그 즉시 중단(정본: claude 프로젝트 first-car-helper-plan.md).

## 1. 저장소 생성 (완료 대상 — 이 작업)
- [ ] GitHub repo 생성: gilsun211001-afk/first-car-helper (moving-helper와 동일 계정)
- [ ] git init, 최초 커밋 (index.html, robots.txt, sitemap.xml, README.md, DEPLOY.md)
- [ ] origin 등록 후 push

## 2. Netlify 연동 (완료 대상 — 이 작업, 검증 목적의 draft/preview 수준까지만)
- [ ] Netlify에서 새 사이트 생성, GitHub repo 연결 (branch=main, publish directory 미설정=루트)
- [ ] 자동 배포 확인 (Netlify 대시보드 Deploys 탭 Published 확인)
- [ ] 이 시점의 *.netlify.app URL은 내부 QA/미리보기 용도로만 사용. 홍보/제출 금지(3번 게이트 전).

## 3. 검증 게이트 통과 후에만 (사용자/GPT Work 실행 — 코드 작업 아님)
- [ ] 07-4: 5키워드 네이버 모바일 독립 웹문서 노출 확인 (GPT Work, naver.com 세션 차단으로 이 저장소 작업 환경에서는 불가)
- [ ] 07-3: 5키워드 월 검색량 합산 (1만 미만 KILL)
- [ ] 07-1: 자동차용품/가전 요율 + 공식 고지 문구 일치 확인
- [ ] 07-2/07-5: 쿠팡 블랙박스 리뷰 수 확인 + 상위 20위 도구형 재확인
- [ ] 전부 PASS 시에만 07-6 진행

## 4. 07-6: 실배포 값 입력 (게이트 통과 후, 코드 3곳 수정)
- [ ] index.html <head> canonical/og:url의 REPLACE-DOMAIN → 실제 도메인 2곳
- [ ] robots.txt, sitemap.xml의 REPLACE-DOMAIN → 실제 도메인 (총 3곳 + robots/sitemap 내 각 1곳)
- [ ] index.html 스크립트 상단 GA_ID 채우고, <head>의 GA4 gtag.js 스크립트 2개 주석 해제 + G-XXXXXXX 교체
- [ ] AFF 객체 8개 쿠팡파트너스 링크 채우기 (파트너스 채널 URL 사전 등록 필수 — 미등록 시 배포 금지)
- [ ] 커밋 → push → Netlify 재배포 확인

## 5. 07-7: 배포 직후
- [ ] 네이버 서치어드바이저 사이트맵 제출 + 수집 요청
- [ ] 3일 후 첫 관찰, 이후 매주 색인/노출/클릭 기록 (게이트: 21일 후 제휴 클릭 ≥70, organic stage1_complete 비율 ≥40%, 방문 ≥600)
- [ ] 5주 데드라인 고정, 연장 없음

정본: claude.ai 프로젝트 "사업용" — claude/first-car-helper-plan.md, claude/first-car-expansion.md, claude/AGENTS.md
