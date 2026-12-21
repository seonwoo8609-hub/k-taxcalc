# 머니1초 · 세금·환급 1초 계산기 (money1sec.com)

2026년 공개 기준의 세금·환급 계산기 5종과 가이드 5편을 제공하는 무료 정적 웹사이트입니다.
모든 계산은 방문자의 브라우저 안에서만 처리되며 입력값은 서버로 전송되지 않습니다.

## 구성

| 파일 | 설명 |
| --- | --- |
| `index.html` | 계산기 본체 (연말정산 환급 · 퇴직금 · 실업급여 · 월급 실수령액 · 대출 이자) |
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

- GitHub Pages (`main` 브랜치 `/`) — 기본 주소: `https://seonwoo8609-hub.github.io/k-taxcalc/`
- 커스텀 도메인 `money1sec.com` 연결 시:
  1. 저장소 루트에 `CNAME` 파일을 만들고 `money1sec.com` 한 줄을 넣습니다.
  2. `robots.txt`의 `Sitemap:` 주소와 `sitemap.xml`의 모든 `<loc>`를 `https://money1sec.com/...`로 바꿉니다.
  3. 모든 HTML의 `canonical`, `og:url`, `og:image`, `twitter:image` URL 호스트를 `https://money1sec.com/`로 바꿉니다.
  4. 도메인 DNS에서 GitHub Pages 연결(A/AAAA 또는 CNAME)과 HTTPS를 설정합니다.
  5. Google Search Console에 `money1sec.com` 속성을 추가하고 새 sitemap을 제출합니다.

## 애드센스

- 심사 승인 후 `ads.txt`에 발급받은 게시자 ID 한 줄을 넣습니다.
- 애드센스 스크립트(`<script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-..."></script>`)를 각 HTML `<head>`에 추가하고 광고 슬롯을 배치합니다.
- `privacy.html`의 쿠키·제3자 광고 안내는 광고 게재 시점에 맞춰 최신 내용으로 확인합니다.

## 기준일

세법·요율은 2026년 12월 21일 기준입니다. 계산 결과는 참고용 추정치이며 세무·법률·노무·금융 자문이 아닙니다.
