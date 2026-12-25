# HTML & CSS — 실전 예제

[Home](../README.md) · [Index](README.md)

## 실습 목표
반응형 카드 목록을 만들고 키보드로 버튼을 조작한다.

## 시작 코드
```html
<main><h1>Title</h1><button class="action">Save</button></main>
<style>
* { box-sizing: border-box; }
main { display: grid; gap: 1rem; }
@media (max-width: 600px) { main { padding: 1rem; } }
</style>
```

## 검증
- [ ] 정상 입력 테스트
- [ ] 빈 값 또는 경계 조건 테스트
- [ ] 실행 결과와 배운 점 기록
