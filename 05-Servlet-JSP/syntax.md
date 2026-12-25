# Servlet & JSP — 기본 문법

[Home](../README.md) · [Index](README.md)

```java
// HttpServlet#doGet 내부 예시
request.setAttribute("message", "Hello");
request.getRequestDispatcher("/WEB-INF/views/home.jsp").forward(request, response);
// JSP에서는 JSTL c:out으로 출력 이스케이프
```

코드를 한 줄씩 읽고 입력, 처리, 출력 또는 상태 변화를 구분한다. 실행 환경에 맞게 파일명과 의존성을 설정한다.
