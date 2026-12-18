# daily-finds — Daily Finds Lab 제품 비교 페이지

YouTube 채널 **Daily Finds Lab** (`@illuwafinds`) 쇼츠에서 소개한 아마존 상품을 한곳에 모아 보여 주는 정적 페이지입니다.

- 공개 URL: https://illuwa.github.io/daily-finds/
- 호스팅: GitHub Pages (branch `main`, root `/`, 정적 HTML)
- Amazon Associates 태그: `illuwa-20`
- 무료 리소스 배너: `#free-liveaboard-checklist` — Gumroad 무료 리브어보드 체크리스트(`https://illuwa.gumroad.com/l/liveaboard-checklist`, 이미지 `liveaboard-checklist.png`)

## 새 쇼츠를 올린 뒤 페이지에 상품 추가하기

`index.html`의 `<div class="grid">` 안에 아래 카드 블록을 복사해 하나 더 넣고 커밋·푸시하면 끝입니다. (빌드 과정 없음)

```html
<!-- {제품명} · ASIN {ASIN} -->
<article class="card" id="{slug}">
  <span class="tag">{카테고리}</span>
  <h2>{제품명}</h2>
  <ul class="features">
    <li>{핵심 특징 1}</li>
    <li>{핵심 특징 2}</li>
    <li>{핵심 특징 3}</li>
  </ul>
  <div class="card-actions">
    <a class="btn-primary" href="https://www.amazon.com/dp/{ASIN}?tag=illuwa-20" target="_blank" rel="noopener sponsored">Check Current Price on Amazon</a>
    <small class="affiliate-caption">Paid Amazon Affiliate Link</small>
    <a class="btn-secondary" href="https://youtube.com/shorts/{SHORT_ID}" target="_blank" rel="noopener">▶ Watch Short</a>
  </div>
</article>
```

### 지킬 규칙

- **가격·할인율·"30% off" 같은 변동 문구를 절대 넣지 않는다.** 항상 `Check Current Price on Amazon` 버튼으로 통일.
- 제휴 링크에는 `tag=illuwa-20`이 들어가야 하고 `target="_blank" rel="noopener sponsored"`를 유지한다.
- 버튼 아래 `Paid Amazon Affiliate Link` 표시, 페이지 최상단·하단의 `Disclosure: As an Amazon Associate, I earn from qualifying purchases.` 고지를 지우지 않는다.
- 제품 외관·스펙은 공식 정보 기준으로 정확하게 적는다.
- 새 상품을 추가하면 `scheduled-actions/💰-아마존-베스트셀러-수익화-제작/notes.md`에도 ASIN·쇼츠 URL을 기록한다.
