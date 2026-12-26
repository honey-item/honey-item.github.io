# honey-item.github.io

## 보듬숲 홈페이지 `bodeumsoop/index.html` — 쿠팡 링크 수정 규칙 (2026-12-27)

- '자세히' 버튼의 쿠팡 상품 링크는 파일 `<head>` 안의
  `<script id="shop-links" type="application/json">` **한 곳**에서만 관리한다.
  - `bag`    = 침대 가드 수납 가방(그레이) → 쿠팡 상품 `9857740166` (itemId 29525422862 / vendorItemId 96431973874)
  - `bottle` = 침대 가드 물병 수납 가방(블랙) → 쿠팡 상품 `9857739067` (itemId 29525418803 / vendorItemId 96431970098)
- 페이지를 다시 만들어 통째로 덮어쓸 때는 위 JSON 블록과 각 `a.btn[data-shop]`의 `href`(JS가 막혔을 때의 백업)가
  그대로 남아 있는지 확인한다. 링크가 빠지면 그 자리에서 배포를 멈춘다.
- 쿠팡 검색 URL(`coupang.com/np/search?q=…`)이나 파라미터 없는 `vp/products/<id>` 로 바꾸지 않는다.
  검색 결과에 우리 상품이 안 뜨면 고객은 상품 페이지에 도달하지 못한다. 2026-12-26 23:21 커밋(`e9fc895`)에서
  검색 URL로 바뀌어 있던 것을 12-27에 상품 링크로 되돌렸다.
- 배포 전 확인 (라이브 페이지):

```bash
curl -sL https://honey-item.github.io/bodeumsoop/ | grep -o 'coupang.com/vp/products/' | wc -l
# → 4 (shop-links JSON 2곳 + 버튼 href 2곳). 4가 아니거나
curl -sL https://honey-item.github.io/bodeumsoop/ | grep -c 'href="https://www.coupang.com/np/search'
# → 0 이 아니면 배포 중단·직전 커밋으로 되돌림.
```
