# JavaScript — 실전 예제

[Home](../README.md) · [Index](README.md)

## 실습 목표
버튼 클릭으로 목록을 필터링하고 API 실패 메시지를 표시한다.

## 시작 코드
```javascript
async function loadItems() {
  const res = await fetch('/api/items');
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return await res.json();
}
const names = ['A', 'B'].map(name => name.toLowerCase());
```

## 검증
- [ ] 정상 입력 테스트
- [ ] 빈 값 또는 경계 조건 테스트
- [ ] 실행 결과와 배운 점 기록
