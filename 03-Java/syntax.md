# Java — 기본 문법

[Home](../README.md) · [Index](README.md)

```java
import java.util.List;
class Main {
  public static void main(String[] args) {
    List<String> names = List.of("A", "B");
    for (String name : names) System.out.println(name);
  }
}
```

코드를 한 줄씩 읽고 입력, 처리, 출력 또는 상태 변화를 구분한다. 실행 환경에 맞게 파일명과 의존성을 설정한다.
