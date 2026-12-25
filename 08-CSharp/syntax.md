# C# — 문법 사전

[도서관](../README.md) · [목차](README.md)

아래 코드는 각 문법을 설명하는 독립적인 짧은 조각입니다. 하나의 파일로 합쳐 실행하는 코드가 아니며 필요한 import, 클래스, 변수, DB 테이블 또는 Unity 환경을 준비해야 합니다.

## 1. int/long · 整数型

32/64비트 정수

```csharp
int n=42; long big=42L;
```

## 2. float/double/decimal · 小数型

부동소수점 및 십진수

```csharp
float f=1.5f; double d=3.14; decimal money=10.5m;
```

## 3. string/char · 文字列・文字

문자열 및 문자

```csharp
string name="A"; char c='A';
```

## 4. bool · 真偽値

참 거짓

```csharp
bool ok=true;
```

## 5. var · 型推論

컴파일러가 지역 변수 타입 추론

```csharp
var n=42;
```

## 6. const/readonly · 定数・読み取り専用

상수 및 필드 재할당 제한

```csharp
const int Max=100;
```

## 7. nullable · Null許容型

값 타입의 null 허용

```csharp
int? score=null;
```

## 8. operator · 演算子

산술 비교 논리

```csharp
bool ok=5%2==1 && true;
```

## 9. if/else · 条件分岐

조건 분기

```csharp
if(score>=60){Console.WriteLine("pass");}else{Console.WriteLine("fail");}
```

## 10. switch · 分岐文

값별 분기

```csharp
switch(n){case 1: break; default: break;}
```

## 11. for · for文

횟수 반복

```csharp
for(int i=0;i<5;i++){Console.WriteLine(i);}
```

## 12. while/do · 反復文

조건 반복

```csharp
int i=0; while(i<5){i++;} do{i--;}while(i>0);
```

## 13. foreach · foreach文

컬렉션 순회

```csharp
foreach(var x in new[]{1,2}) Console.WriteLine(x);
```

## 14. break/continue · 中断・継続

반복 종료/건너뛰기

```csharp
for(int i=0;i<5;i++){if(i==2)continue;if(i==4)break;}
```

## 15. array · 配列

고정 길이 요소

```csharp
int[] a={1,2,3};
```

## 16. List · リスト

가변 목록

```csharp
var list=new List<int>{1,2}; list.Add(3);
```

## 17. Dictionary · 辞書

키 값 매핑

```csharp
var map=new Dictionary<string,int>(); map["A"]=1;
```

## 18. method · メソッド

동작 정의

```csharp
static int Add(int a,int b)=>a+b;
```

## 19. class · クラス

참조 타입 객체 정의

```csharp
class User{public string Name{get;set;}="";}
```

## 20. struct · 構造体

값 타입 정의

```csharp
struct Point{public int X,Y;}
```

## 21. property · プロパティ

접근자 기반 상태 접근

```csharp
public int Age{get;private set;}
```

## 22. constructor · コンストラクタ

객체 초기화

```csharp
class User{public User(string name){Name=name;} public string Name{get;}}
```

## 23. inheritance · 継承

기반 클래스 확장

```csharp
class Dog:Animal{}
```

## 24. interface · インターフェース

구현 계약

```csharp
interface IInteractable{void Interact();}
```

## 25. virtual/override · 仮想・上書き

다형적 메서드 재정의

```csharp
public override string ToString()=> "User";
```

## 26. generic · ジェネリック

타입 매개변수

```csharp
class Box<T>{public T Value;}
```

## 27. delegate/event · デリゲート・イベント

메서드 참조 및 알림

```csharp
public event Action Changed;
```

## 28. lambda · ラムダ式

간결한 함수 표현

```csharp
Func<int,int> twice=x=>x*2;
```

## 29. LINQ · LINQ

컬렉션 질의

```csharp
var result=list.Where(x=>x>1).ToList();
```

## 30. exception · 例外処理

오류 포착

```csharp
try{int.Parse("x");}catch(FormatException e){Console.WriteLine(e.Message);}
```

## 31. async/await · 非同期処理

Task 기반 비동기

```csharp
async Task Wait(){await Task.Delay(100);}
```

## 32. enum · 列挙型

상수 집합

```csharp
enum State{Idle,Run}
```

## 33. namespace/using · 名前空間

이름 그룹 및 가져오기

```csharp
using System;
```

[이전 장](concepts.md) · [다음 장](examples.md)
