# Servlet & JSP — 문법 사전

[도서관](../README.md) · [목차](README.md)

아래 코드는 각 문법을 설명하는 독립적인 짧은 조각입니다. 하나의 파일로 합쳐 실행하는 코드가 아니며 필요한 import, 클래스, 변수, DB 테이블 또는 Unity 환경을 준비해야 합니다.

## 1. HTTP · HTTP

요청과 응답 프로토콜

```java
GET /items HTTP/1.1
```

## 2. Servlet · サーブレット

서버 요청 처리 클래스

```java
@WebServlet("/items") public class ItemsServlet extends HttpServlet {}
```

## 3. doGet/doPost · GET・POST処理

조회와 전송 요청 처리

```java
protected void doGet(HttpServletRequest req,HttpServletResponse res) throws IOException {res.getWriter().println("Hi");}
```

## 4. parameter · リクエストパラメータ

폼 또는 쿼리 문자열 값

```java
String name=request.getParameter("name");
```

## 5. attribute · 属性

서버 객체 전달

```java
request.setAttribute("items",items);
```

## 6. forward · フォワード

동일 요청 서버 내부 전달

```java
request.getRequestDispatcher("/WEB-INF/views/list.jsp").forward(request,response);
```

## 7. redirect · リダイレクト

브라우저 새 요청

```java
response.sendRedirect(request.getContextPath()+"/items");
```

## 8. session · セッション

요청 간 로그인 상태 유지

```java
request.getSession().setAttribute("userId",1L);
```

## 9. logout · ログアウト

세션 무효화

```java
request.getSession().invalidate();
```

## 10. cookie · クッキー

브라우저 저장 작은 데이터

```java
response.addCookie(new Cookie("theme","dark"));
```

## 11. JSP · JSP

서버 렌더링 뷰

```java
<h1>Items</h1>
```

## 12. EL · 式言語

속성 접근

```java
<c:out value="${item.name}"/>
```

## 13. JSTL forEach · 繰り返しタグ

목록 반복 출력

```java
<c:forEach var="item" items="${items}"><c:out value="${item.name}"/></c:forEach>
```

## 14. JSTL if · 条件タグ

조건 렌더링

```java
<c:if test="${not empty sessionScope.userId}">Logged in</c:if>
```

## 15. JSTL choose · 条件分岐タグ

여러 조건 분기

```java
<c:choose><c:when test="${empty items}">Empty</c:when><c:otherwise>Items</c:otherwise></c:choose>
```

## 16. filter · フィルター

요청 전후 공통 처리

```java
chain.doFilter(request,response);
```

## 17. encoding · 文字コード

요청/응답 문자 인코딩

```java
request.setCharacterEncoding("UTF-8"); response.setContentType("text/html;charset=UTF-8");
```

## 18. MVC · MVC

모델 뷰 컨트롤러 책임 분리

```java
Controller -> Service/DAO -> JSP
```

## 19. DTO · DTO

계층 간 전달 객체

```java
record ItemDto(long id,String title){}
```

## 20. DAO · DAO

DB 접근 객체

```java
interface ItemDao { List<ItemDto> findAll(); }
```

## 21. PRG · PRG

POST 후 Redirect 후 GET

```java
response.sendRedirect(request.getContextPath()+"/items");
```

## 22. prepared statement · プリペアドステートメント

SQL 값 바인딩

```java
PreparedStatement ps=conn.prepareStatement("SELECT * FROM items WHERE id=?"); ps.setLong(1,id);
```

[이전 장](concepts.md) · [다음 장](examples.md)
