# Spring Boot — 실전 예제

[Home](../README.md) · [Index](README.md)

## 실습 목표
Controller-Service-Repository 구조로 CRUD를 만들고 검증 및 트랜잭션을 적용한다.

## 시작 코드
```java
import org.springframework.web.bind.annotation.*;
@RestController
class HelloController {
  @GetMapping("/hello")
  String hello() { return "Hello"; }
}
```

## 검증
- [ ] 정상 입력 테스트
- [ ] 빈 값 또는 경계 조건 테스트
- [ ] 실행 결과와 배운 점 기록
