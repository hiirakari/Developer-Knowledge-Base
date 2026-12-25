# Java — 문법 사전

[도서관](../README.md) · [목차](README.md)

아래 코드는 각 문법을 설명하는 독립적인 짧은 조각입니다. 하나의 파일로 합쳐 실행하는 코드가 아니며 필요한 import, 클래스, 변수, DB 테이블 또는 Unity 환경을 준비해야 합니다.

## 1. class/main · クラス・メイン

클래스와 실행 진입점

```java
class Main { public static void main(String[] args){ System.out.println("Hi"); } }
```

## 2. byte/short/int/long · 整数型

8/16/32/64비트 정수

```java
byte b=1; short s=2; int n=3; long l=4L;
```

## 3. float/double · 浮動小数点型

32/64비트 부동소수점

```java
float f=1.5f; double d=3.14;
```

## 4. char/boolean · 文字・真偽値

UTF-16 코드 단위와 참거짓

```java
char c='A'; boolean ok=true;
```

## 5. String · 文字列

불변 참조 타입 문자열

```java
String name="A"; System.out.println(name.length());
```

## 6. final · 定数

변수 재할당 제한

```java
final int MAX=100;
```

## 7. casting · 型変換

타입 변환, 축소 변환 주의

```java
double d=3.9; int n=(int)d;
```

## 8. wrapper · ラッパークラス

기본형을 객체로 표현

```java
Integer n=Integer.valueOf("42");
```

## 9. operator · 演算子

산술 비교 논리 연산

```java
int n=5%2; boolean ok=n==1 && true;
```

## 10. equals · 等価比較

문자열 내용 비교는 equals

```java
boolean same="A".equals(name);
```

## 11. if/else · 条件分岐

조건별 실행

```java
if(score>=60){System.out.println("pass");}else{System.out.println("fail");}
```

## 12. switch · 分岐文

값별 분기

```java
switch(n){case 1: break; default: break;}
```

## 13. for · for文

횟수 반복

```java
for(int i=0;i<10;i++){System.out.println(i);}
```

## 14. while/do while · 反復文

조건 반복, do는 최소 한 번

```java
int i=0; while(i<5){i++;} do{i--;}while(i>0);
```

## 15. break/continue · 中断・継続

반복 종료/건너뛰기

```java
for(int i=0;i<5;i++){if(i==2)continue;if(i==4)break;}
```

## 16. array · 配列

고정 길이 동일 타입 요소

```java
int[] a={1,2,3}; System.out.println(a[0]);
```

## 17. enhanced for · 拡張for文

배열 또는 Iterable 순회

```java
for(int x:a){System.out.println(x);}
```

## 18. method · メソッド

동작 정의, 매개변수와 반환

```java
static int add(int a,int b){return a+b;}
```

## 19. overload · オーバーロード

같은 이름 다른 매개변수

```java
int add(int a,int b){return a+b;} double add(double a,double b){return a+b;}
```

## 20. constructor · コンストラクタ

객체 초기화

```java
class User{String name; User(String name){this.name=name;}}
```

## 21. encapsulation · カプセル化

private 필드와 공개 메서드로 보호

```java
class User{private String name; public String getName(){return name;}}
```

## 22. inheritance · 継承

상위 클래스 확장

```java
class Dog extends Animal {}
```

## 23. override · オーバーライド

상위 메서드 재정의

```java
@Override public String toString(){return "User";}
```

## 24. interface · インターフェース

구현 계약

```java
interface Drawable{void draw();}
```

## 25. abstract · 抽象クラス

직접 인스턴스화 불가한 기반 클래스

```java
abstract class Animal{abstract void speak();}
```

## 26. static · 静的メンバー

클래스에 소속된 멤버

```java
static int count=0;
```

## 27. access modifier · アクセス修飾子

public protected package-private private

```java
private int age;
```

## 28. List · リスト

순서 있는 가변 컬렉션

```java
List<String> list=new ArrayList<>(); list.add("A");
```

## 29. Set · 集合

중복 없는 컬렉션

```java
Set<Integer> set=new HashSet<>(); set.add(1);
```

## 30. Map · マップ

키와 값 매핑

```java
Map<String,Integer> map=new HashMap<>(); map.put("A",1);
```

## 31. generic · ジェネリクス

타입 매개변수

```java
class Box<T>{T value;}
```

## 32. exception · 例外

예외 포착과 정리

```java
try{Integer.parseInt("x");}catch(NumberFormatException e){System.out.println(e.getMessage());}
```

## 33. throw/throws · 例外送出

예외 발생 및 선언

```java
void check(int n){if(n<0)throw new IllegalArgumentException();}
```

## 34. lambda · ラムダ式

함수형 인터페이스 구현

```java
Runnable r=()->System.out.println("Hi");
```

## 35. stream · ストリーム

컬렉션 데이터 처리 파이프라인

```java
list.stream().filter(s->!s.isEmpty()).forEach(System.out::println);
```

## 36. DTO/DAO · データ転送・アクセス

데이터 전달 객체와 DB 접근 책임 분리

```java
record UserDto(long id,String name){}
```

## 37. JDBC · JDBC

Java DB 접근 API, PreparedStatement 사용

```java
PreparedStatement ps=conn.prepareStatement("SELECT * FROM users WHERE id=?"); ps.setLong(1,1);
```

## 38. enum · 列挙型

고정된 상수 집합

```java
enum Status{READY,DONE}
```

## 39. StringBuilder · 文字列ビルダー

가변 문자열 조립

```java
StringBuilder sb=new StringBuilder(); sb.append("A");
```

[이전 장](concepts.md) · [다음 장](examples.md)
