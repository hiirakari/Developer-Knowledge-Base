# JavaScript — 문법 사전

[도서관](../README.md) · [목차](README.md)

아래 코드는 각 문법을 설명하는 독립적인 짧은 조각입니다. 하나의 파일로 합쳐 실행하는 코드가 아니며 필요한 import, 클래스, 변수, DB 테이블 또는 Unity 환경을 준비해야 합니다.

## 1. let/const/var · 変数宣言

let 재할당 가능, const 바인딩 재할당 불가, var 함수 스코프

```javascript
let count = 0; const name = "A"; var legacy = 1;
```

## 2. Number · 数値型

정수와 실수는 일반적으로 Number, 별도 int 선언 없음

```javascript
const n = 42; const pi = 3.14;
```

## 3. String · 文字列型

문자열과 템플릿 리터럴

```javascript
const s = "hello"; const msg = `Hi ${s}`;
```

## 4. Boolean · 真偽値

true 또는 false

```javascript
const ok = true;
```

## 5. null/undefined · ヌル・未定義

명시적 빈 값과 미정의 값

```javascript
let x; const y = null;
```

## 6. BigInt · 長整数

큰 정수 정확하게 표현

```javascript
const big = 9007199254740993n;
```

## 7. typeof · 型判定

값의 타입 문자열 확인

```javascript
console.log(typeof 42);
```

## 8. conversion · 型変換

Number String Boolean으로 변환

```javascript
const n = Number("42"); const s = String(n);
```

## 9. operator · 演算子

산술 비교 논리 연산

```javascript
const ok = 3 + 2 === 5 && !false;
```

## 10. if/else · 条件分岐

조건에 따라 실행 분기

```javascript
if (score >= 60) { console.log("pass"); } else { console.log("fail"); }
```

## 11. switch · 分岐文

값별 분기, break로 종료

```javascript
switch (role) { case "admin": break; default: break; }
```

## 12. ternary · 三項演算子

조건에 따른 값 선택

```javascript
const label = ok ? "yes" : "no";
```

## 13. for · for文

초기화 조건 증감 반복

```javascript
for (let i = 0; i < 5; i++) { console.log(i); }
```

## 14. while · while文

조건이 참인 동안 반복

```javascript
let i = 0; while (i < 5) { i++; }
```

## 15. do while · do while文

최소 한 번 실행

```javascript
let i = 0; do { i++; } while (i < 5);
```

## 16. break/continue · 中断・継続

반복 종료 또는 다음 회차

```javascript
for (let i=0;i<5;i++) { if(i===2) continue; if(i===4) break; }
```

## 17. array · 配列

순서 있는 값 모음, 0부터 인덱스

```javascript
const a = [1,2,3]; a.push(4);
```

## 18. for of/in · 反復処理

of는 값, in은 열거 가능한 키

```javascript
for (const n of [1,2]) console.log(n);
```

## 19. map/filter/reduce · 配列メソッド

변환, 선별, 누적

```javascript
const total = [1,2,3].filter(n=>n>1).map(n=>n*2).reduce((a,b)=>a+b,0);
```

## 20. object · オブジェクト

키와 값의 모음

```javascript
const user = {name:"A", age:24}; console.log(user.name);
```

## 21. function · 関数

재사용 가능한 동작과 반환값

```javascript
function add(a,b) { return a+b; }
```

## 22. arrow function · アロー関数

간결한 함수, 자체 this 없음

```javascript
const add = (a,b) => a+b;
```

## 23. scope/closure · スコープ・クロージャ

변수 접근 범위와 외부 렉시컬 환경 유지

```javascript
function counter(){let n=0; return ()=>++n;}
```

## 24. destructuring · 分割代入

배열/객체에서 값 추출

```javascript
const {name} = {name:"A"}; const [first] = [1,2];
```

## 25. spread/rest · スプレッド・レスト

값 펼치기와 나머지 모으기

```javascript
const a = [...[1,2],3]; function sum(...ns){return ns.reduce((a,b)=>a+b,0);}
```

## 26. optional chaining · オプショナルチェーン

nullish 접근 보호

```javascript
const name = user?.profile?.name ?? "unknown";
```

## 27. class · クラス

프로토타입 기반 객체 생성 문법

```javascript
class User { constructor(name){this.name=name;} }
```

## 28. DOM · DOM

HTML 객체 트리 조작

```javascript
document.querySelector("#title").textContent = "Hello";
```

## 29. event · イベント

사용자 동작 처리

```javascript
document.querySelector("button").addEventListener("click",()=>console.log("click"));
```

## 30. JSON · JSON

데이터 교환 문자열 형식

```javascript
const obj = JSON.parse('{"a":1}'); const str = JSON.stringify(obj);
```

## 31. Promise · プロミス

비동기 결과 표현

```javascript
Promise.resolve(42).then(console.log);
```

## 32. async/await · 非同期処理

Promise 완료를 기다리는 문법

```javascript
async function load(){const r=await fetch("/api/items"); if(!r.ok) throw Error(r.status); return r.json();}
```

## 33. try/catch · 例外処理

오류 포착 및 처리

```javascript
try { JSON.parse("bad"); } catch(e) { console.error(e); }
```

## 34. module · モジュール

파일 간 코드 분리

```javascript
export const add = (a,b)=>a+b;
```

## 35. storage · ストレージ

브라우저 문자열 저장

```javascript
localStorage.setItem("theme","dark");
```

## 36. timer · タイマー

지연 실행

```javascript
const id=setTimeout(()=>console.log("done"),1000);
```

[이전 장](concepts.md) · [다음 장](examples.md)
