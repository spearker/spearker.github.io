# spearker.github.io

조준희(Junhee Cho)의 프리랜서 웹 개발 포트폴리오 페이지.
https://spearker.github.io

## 구조

- `index.html` — 전체 페이지 (HTML + CSS 한 파일, 외부 의존성 없음)
- `404.html` — 404 페이지
- `sitemap.xml`, `robots.txt`
- `.nojekyll` — Jekyll 빌드를 거치지 않고 정적 파일을 그대로 서빙

## 수정 방법

`index.html`만 고치면 됩니다. 색·타이포는 파일 위쪽 `:root` CSS 변수에서 한 번에 바꿀 수 있고,
라이트/다크 모드는 `prefers-color-scheme`로 자동 전환됩니다. 외부 CDN·폰트·이미지 링크가 없어
링크가 죽거나 빌드가 깨질 일이 없습니다.

2020년 Jekyll 블로그(clean-blog 테마)는 커밋 `72343ef` 이력에 남아 있습니다.
