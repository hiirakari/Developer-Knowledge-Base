# JavaScript — 기본 문법

[Home](../README.md) · [Index](README.md)

```javascript
async function loadItems() {
  const res = await fetch('/api/items');
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return await res.json();
}
const names = ['A', 'B'].map(name => name.toLowerCase());
```

코드를 한 줄씩 읽고 입력, 처리, 출력 또는 상태 변화를 구분한다. 실행 환경에 맞게 파일명과 의존성을 설정한다.
