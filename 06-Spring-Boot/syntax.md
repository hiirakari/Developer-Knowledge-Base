# Spring Boot — 문법 사전

[도서관](../README.md) · [목차](README.md)

아래 코드는 각 문법을 설명하는 독립적인 짧은 조각입니다. 하나의 파일로 합쳐 실행하는 코드가 아니며 필요한 import, 클래스, 변수, DB 테이블 또는 Unity 환경을 준비해야 합니다.

## 1. SpringBootApplication · 起動クラス

자동 설정과 컴포넌트 탐색 시작

```java
@SpringBootApplication class App{public static void main(String[] args){SpringApplication.run(App.class,args);}}
```

## 2. Controller · コントローラー

HTTP 요청과 뷰 처리

```java
@Controller class HomeController{@GetMapping("/") String home(){return "home";}}
```

## 3. RestController · RESTコントローラー

응답 본문 반환

```java
@RestController class Api{@GetMapping("/api/hello") String hello(){return "Hello";}}
```

## 4. GetMapping/PostMapping · HTTPマッピング

HTTP 메서드별 경로 연결

```java
@PostMapping("/items") String save(){return "redirect:/items";}
```

## 5. PathVariable · パス変数

URL 경로 값 바인딩

```java
@GetMapping("/items/{id}") String item(@PathVariable Long id){return id.toString();}
```

## 6. RequestParam · リクエストパラメータ

쿼리/폼 값 바인딩

```java
String search(@RequestParam(defaultValue="") String q){return q;}
```

## 7. RequestBody · リクエストボディ

JSON 요청을 객체로 변환

```java
@PostMapping("/api/items") ItemDto create(@RequestBody ItemDto dto){return dto;}
```

## 8. Model · モデル

뷰에 데이터 전달

```java
model.addAttribute("items",items);
```

## 9. Service · サービス

업무 로직 계층

```java
@Service class ItemService{}
```

## 10. Repository · リポジトリ

데이터 접근 계층

```java
interface ItemRepository extends JpaRepository<Item,Long>{}
```

## 11. Entity · エンティティ

JPA 영속 객체

```java
@Entity class Item{@Id @GeneratedValue Long id; protected Item(){}}
```

## 12. DTO · DTO

입출력 데이터 계약

```java
record ItemDto(Long id,String name){}
```

## 13. DI · 依存性注入

생성자 등을 통한 의존성 제공

```java
ItemService(ItemRepository repo){this.repo=repo;}
```

## 14. Bean · ビーン

Spring 컨테이너 관리 객체

```java
@Bean Clock clock(){return Clock.systemUTC();}
```

## 15. Transactional · トランザクション

트랜잭션 경계 선언

```java
@Transactional public void save(Item item){repo.save(item);}
```

## 16. JPA query · クエリメソッド

메서드 이름 기반 조회

```java
List<Item> findByNameContaining(String name);
```

## 17. Validation · 入力検証

입력 제약과 검증

```java
record Input(@NotBlank String name){}
```

## 18. ExceptionHandler · 例外ハンドラー

예외를 HTTP 응답으로 변환

```java
@ExceptionHandler(IllegalArgumentException.class) ResponseEntity<String> bad(){return ResponseEntity.badRequest().body("bad");}
```

## 19. Thymeleaf · テンプレート

서버 HTML 렌더링

```java
<span th:text="${item.name}"></span>
```

## 20. fragment · フラグメント

공통 템플릿 재사용

```java
<header th:replace="~{common/header :: header}"></header>
```

## 21. configuration · 設定

환경별 설정 외부화

```java
server.port=7080
```

## 22. profile · プロファイル

환경별 설정 선택

```java
spring.profiles.active=local
```

## 23. security · セキュリティ

인증 인가 및 CSRF 보호

```java
http.authorizeHttpRequests(a->a.anyRequest().authenticated());
```

## 24. test · テスト

JUnit 기반 검증

```java
@Test void adds(){assertEquals(3,1+2);}
```

## 25. Gradle · ビルドツール

의존성과 빌드 관리

```java
./gradlew bootRun
```

[이전 장](concepts.md) · [다음 장](examples.md)
