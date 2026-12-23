# [chacanks.github.io](http://chacanks.github.io)

바른아이오 회사 소개 사이트. GitHub Pages로 배포하는 정적 사이트입니다(빌드 도구 없음).

- 주소: https://www.bareun.io/ (`bareun.io` 는 `www` 로 301 리다이렉트)
- 저장소: `chacanks/chacanks.github.io`

## 로컬에서 보기

```bash
python3 -m http.server 8000
```

브라우저에서 http://localhost:8000 을 엽니다. 수정한 뒤에는 강력 새로고침(`Cmd + Shift + R`)을 해야 바뀐 CSS·JS가 보입니다.

## 구조

```
index.html              한 페이지 전체(문구는 모두 여기)
404.html                없는 주소 안내
assets/css/style.css    스타일
assets/js/main.js       헤더·메뉴, 스크롤 연출, 인포그래픽, 메일 주소 조합·복사, 문의 폼(모달) 전송
assets/js/rag-demo.js   RAG 체험 데모(관광지 자료 + BM25 검색 + 틀 기반 추천)
assets/img/             파비콘, 로고 모양(mark.svg, 문의 섹션 무늬), 공유 미리보기 이미지(og.png)
CNAME                   커스텀 도메인(www.bareun.io). 지우면 도메인 연결이 끊깁니다.
.nojekyll               GitHub Pages의 Jekyll 처리 끄기
```

## 자주 바꿀 곳

- 문의 메일 주소 표시: `index.html` 의 `data-user` / `data-domain` (두 곳: 문의 섹션, 푸터)
- 참여 이력: `index.html` 의 `clients-list`
- RAG 데모 자료: `assets/js/rag-demo.js` 의 `DOCS`
- 브랜드 색: `assets/css/style.css` 의 `:root` (`--blue: #238FAB` 기준, 버튼·작은 글자는 `--blue-600`)
- 공유 미리보기: `index.html` 의 `og:url`, `og:image` (`https://www.bareun.io/` 기준). 도메인이 바뀌면 함께 바꿉니다.
- 공유 미리보기 이미지: `assets/img/og.png` (1200×630, 첫 화면에서 버튼을 뺀 모습). 첫 화면 디자인이 바뀌면 다시 만듭니다.

## 문의 폼

문의 폼은 외부 폼 전송 서비스 Web3Forms 를 거쳐 회사 메일로 전달됩니다.

- 여는 곳: `data-inquiry` 속성이 붙은 버튼·링크. `SPECODE 시연 문의` 는 SPECODE 사이트로 이동합니다.
- 폼 위치: `index.html` 맨 아래의 `<dialog id="inquiry">`, 전송 코드는 `assets/js/main.js` 의 "문의 폼(모달)".
- access key: `index.html` 의 `<form class="inquiry-form" ... data-access-key="...">`. 공개돼도 되는 값이며, 비어 있으면 전송하지 않고 메일 주소를 안내합니다.
- 메일에 표시되는 항목 이름과 답장 주소(`replyto`)는 `assets/js/main.js` 에서 정합니다.
- 전송은 브라우저에서만 됩니다. 무료 요금제는 월 250건까지입니다.

## 배포

`main` 브랜치에 push 하면 1~2분 뒤 https://www.bareun.io/ 에 반영됩니다. 미리보기 단계가 없으므로 로컬에서 확인한 뒤 올립니다.
(저장소 Settings → Pages → Source: Deploy from a branch, Branch: `main` / `(root)`, Custom domain: `www.bareun.io`)
