# HTML & CSS — 문법 사전

[도서관](../README.md) · [목차](README.md)

아래 코드는 각 문법을 설명하는 독립적인 짧은 조각입니다. 하나의 파일로 합쳐 실행하는 코드가 아니며 필요한 import, 클래스, 변수, DB 테이블 또는 Unity 환경을 준비해야 합니다.

## 1. DOCTYPE · 文書型宣言

HTML5 문서임을 선언

```html
<!DOCTYPE html>
```

## 2. html/head/body · 文書構造

문서 루트, 메타데이터, 표시 콘텐츠

```html
<html lang="ko"><head><title>Page</title></head><body>Hi</body></html>
```

## 3. heading · 見出し

h1~h6 제목 계층

```html
<h1>Title</h1>
```

## 4. paragraph · 段落

문단

```html
<p>Text</p>
```

## 5. anchor · リンク

다른 주소로 이동

```html
<a href="/home">Home</a>
```

## 6. image · 画像

이미지와 대체 텍스트

```html
<img src="a.png" alt="설명">
```

## 7. list · リスト

순서/비순서 목록

```html
<ul><li>Item</li></ul>
```

## 8. table · 表

표 데이터

```html
<table><tr><th>Name</th></tr><tr><td>A</td></tr></table>
```

## 9. form · フォーム

입력 전송

```html
<form method="post" action="/save"><input name="title" required><button>Save</button></form>
```

## 10. label · ラベル

입력 필드 설명

```html
<label for="email">Email</label><input id="email" type="email">
```

## 11. semantic · 意味論的HTML

header, nav, main, article, footer로 의미 표현

```html
<main><article>News</article></main>
```

## 12. class/id · クラス・ID

class는 재사용, id는 문서 내 고유 식별

```html
<div class="card" id="first"></div>
```

## 13. selector · セレクター

CSS 적용 대상

```html
.card { color: navy; }
```

## 14. cascade · カスケード

출처, 중요도, 레이어, 명시도, 순서로 결정

```html
.card { color: red; }
```

## 15. box model · ボックスモデル

content padding border margin

```html
.card { box-sizing: border-box; padding: 16px; margin: 8px; }
```

## 16. display · 表示形式

block inline flex grid none

```html
.card { display: block; }
```

## 17. position · 位置指定

relative absolute fixed sticky

```html
.badge { position: absolute; top: 0; right: 0; }
```

## 18. flex · フレックス

한 축 배치

```html
.row { display: flex; justify-content: space-between; align-items: center; }
```

## 19. grid · グリッド

두 축 배치

```html
.grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 1rem; }
```

## 20. unit · 単位

px rem em % vw vh

```html
.title { font-size: 2rem; }
```

## 21. media query · メディアクエリ

화면 조건에 따른 스타일

```html
@media (max-width: 600px) { .grid { grid-template-columns: 1fr; } }
```

## 22. pseudo-class · 擬似クラス

상태 선택

```html
button:hover { opacity: .8; }
```

## 23. pseudo-element · 擬似要素

요소 일부 또는 가상 콘텐츠

```html
.tag::before { content: "#"; }
```

## 24. transition · トランジション

속성 변화 애니메이션

```html
button { transition: opacity .2s; }
```

## 25. animation · アニメーション

키프레임 기반 움직임

```html
@keyframes fade { from { opacity: 0; } to { opacity: 1; } }
```

## 26. CSS variable · CSS変数

재사용 가능한 사용자 정의 속성

```html
:root { --accent: navy; } a { color: var(--accent); }
```

[이전 장](concepts.md) · [다음 장](examples.md)
