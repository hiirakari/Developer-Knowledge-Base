# Servlet & JSP — 실전 예제

[Home](../README.md) · [Index](README.md)

## 실습 목표
게시판 조회와 등록을 분리하고 POST 후 redirect를 적용한다.

## 시작 코드
```java
// HttpServlet#doGet 내부 예시
request.setAttribute("message", "Hello");
request.getRequestDispatcher("/WEB-INF/views/home.jsp").forward(request, response);
// JSP에서는 JSTL c:out으로 출력 이스케이프
```

## 검증
- [ ] 정상 입력 테스트
- [ ] 빈 값 또는 경계 조건 테스트
- [ ] 실행 결과와 배운 점 기록
