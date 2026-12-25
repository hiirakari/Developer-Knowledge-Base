# Java — 실전 예제

[Home](../README.md) · [Index](README.md)

## 실습 목표
DTO 클래스를 만들고 List에 저장한 뒤 검색한다.

## 시작 코드
```java
import java.util.List;
class Main {
  public static void main(String[] args) {
    List<String> names = List.of("A", "B");
    for (String name : names) System.out.println(name);
  }
}
```

## 검증
- [ ] 정상 입력 테스트
- [ ] 빈 값 또는 경계 조건 테스트
- [ ] 실행 결과와 배운 점 기록
