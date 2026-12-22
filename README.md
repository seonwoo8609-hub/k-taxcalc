# 머니1초 · 세금·환급 1초 계산기 (money1sec.com)

2026년 공개 기준의 세금·급여·금융 계산기 8종(연말정산 환급·월급 실수령액·퇴직금·실업급여·대출 이자·전세 vs 월세·예금·적금 세후 이자·주휴수당·알바 실수령)과 가이드 5편을 제공하는 무료 정적 웹사이트입니다.
문의: seonwoo8609@gmail.com (실명·회사명·지역명은 노출하지 않습니다)
모든 계산은 방문자의 브라우저 안에서만 처리되며 입력값은 서버로 전송되지 않습니다.

## 구성

| 파일 | 설명 |
| --- | --- |
| `index.html` | 계산기 본체 (8종: 연말정산 환급 · 퇴직금 · 실업급여 · 월급 실수령액 · 대출 이자 · 전세 vs 월세 · 예금·적금 세후 이자 · 주휴수당·알바) + 빠른 찾기(검색·카테고리 필터·4×2 그리드) + 계산 기준·활용 팁·FAQ 아코디언 |
| `guide.html` | 가이드 허브 (5편 목록) |
| `guide-yearend.html` | 연말정산 환급 가이드 |
| `guide-severance.html` | 퇴직금·퇴직소득세 가이드 |
| `guide-unemployment.html` | 실업급여 조건·모의계산 가이드 |
| `guide-salary.html` | 월급 실수령액·4대보험 가이드 |
| `guide-loan.html` | 대출 상환방식 가이드 |
| `about.html` | 서비스 소개 |
| `privacy.html` | 개인정보처리방침 |
| `terms.html` | 이용약관·면책 |
| `404.html` | 페이지 없음 안내 |
| `assets/site.css` | 가이드·안내 페이지 스타일 |
| `favicon.svg`, `og-image.png` | 아이콘·공유 미리보기 이미지 |
| `robots.txt`, `sitemap.xml`, `ads.txt` | 검색엔진·광고 설정 |
| `.nojekyll` | GitHub Pages Jekyll 처리 비활성화 |

## 배포

- GitHub Pages (`gh-pages` 브랜치 `/`) — 주소: `https://money1sec.com/` (커스텀 도메인 연결 완료, 2026-12-21)
- 커스텀 도메인 구성:
  - 저장소 루트 `CNAME` 파일: `money1sec.com`
  - DNS(호스팅케이알): `A` `@` → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153` / `CNAME` `www` → `seonwoo8609-hub.github.io` (TTL 180)
  - `robots.txt`·`sitemap.xml`·모든 HTML의 `canonical`, `og:url`, `og:image`, `twitter:image`가 `https://money1sec.com/` 기준
  - GitHub Pages 설정: Custom domain `money1sec.com` · Enforce HTTPS
- 남은 후속 작업: Google Search Console에 `money1sec.com` 속성을 추가하고 새 sitemap(`https://money1sec.com/sitemap.xml`)을 제출합니다.

## 애드센스

- 애드센스 게시자 ID: `pub-6403948039754363` (2026-12-22 계정 생성·사이트 연결, 심사 요청)
- `ads.txt`: `google.com, pub-6403948039754363, DIRECT, f08c47fec0942fa0`
- 애드센스 스크립트(`<script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-6403948039754363" crossorigin="anonymous"></script>`)를 각 HTML `<head>`에 추가했습니다. 심사 승인 후 광고 슬롯을 배치합니다.
- `privacy.html`의 쿠키·제3자 광고 안내는 광고 게재 시점에 맞춰 최신 내용으로 확인합니다.

## 기준일

세법·요율은 2026년 12월 21일 기준입니다. 계산 결과는 참고용 추정치이며 세무·법률·노무·금융 자문이 아닙니다.
