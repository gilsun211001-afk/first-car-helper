# CLAUDE_CODE_TASK — 첫차 도우미 GitHub + Netlify 연동

## 배경
이 저장소(C:\Users\LIM\source\repos\first-car-helper)는 Cowork 세션이 로컬 git으로 초기 커밋까지 만들어뒀다.
이 브리지 셸은 gh CLI가 없고 api.netlify.com 접근도 막혀 있어, GitHub 저장소 생성/push와 Netlify 연동은
로컬 환경(이 Claude Code 세션)에서 진행한다. moving-helper와 완전히 동일한 패턴이다.

## 이미 완료됨 (건드리지 말 것)
- index.html, robots.txt, sitemap.xml, README.md, DEPLOY.md 작성 및 최초 커밋(9f42589) 완료
- 도메인(REPLACE-DOMAIN 3곳), GA_ID, AFF 8개는 의도적으로 비워둠 — 07-6 단계(검증 게이트 통과 후)까지 채우지 말 것

## 할 일
1. `git status` 확인. 혹시 `.git/HEAD.lock`, `.git/index.lock` 잔여 파일이 있어 git 명령이 막히면 삭제(브리지 세션의 삭제 권한 제약으로 남은 것, 로컬에서는 그냥 지우면 됨) 후 재시도.
2. GitHub CLI(`gh repo create`) 또는 웹에서 새 저장소 생성: `gilsun211001-afk/first-car-helper` (moving-helper와 동일 계정, public).
3. `git remote add origin https://github.com/gilsun211001-afk/first-car-helper.git`
4. `git branch -M main` (필요 시) → `git push -u origin main`
5. Netlify에서 새 사이트 생성 → 이 GitHub repo 연결 (branch=main, publish directory 미설정=루트, moving-helper 설정과 동일).
6. 자동 배포 확인(Deploys 탭 Published), 나온 *.netlify.app URL을 기록.
7. 완료 후 이 파일 대신 커밋 메시지나 별도 메모로 결과(저장소 URL, netlify URL, 배포 상태)만 남기고, 코드 내용(REPLACE-DOMAIN/GA_ID/AFF)은 수정하지 말 것.

## 금지
- REPLACE-DOMAIN, GA_ID, AFF 값 채우기 (07-6 단계 전 금지 — claude/first-car-helper-plan.md 참고)
- 네이버 서치어드바이저/서치콘솔 제출 (07-7, 배포 게이트 통과 후)
- index.html 기능/디자인 변경 (DESIGN_LOCKED 상태)

완료되면 claude.ai "사업용" 프로젝트의 work-queue 갱신을 위해 결과(저장소 URL / Netlify URL / 배포 상태)를 알려줄 것.
