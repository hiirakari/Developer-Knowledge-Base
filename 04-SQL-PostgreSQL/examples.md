# SQL & PostgreSQL — 실전 예제

[Home](../README.md) · [Index](README.md)

## 실습 목표
회원과 게시글 테이블을 만들고 JOIN 및 ROLLBACK을 실습한다.

## 시작 코드
```sql
CREATE TABLE member (id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY, name text NOT NULL);
BEGIN;
INSERT INTO member(name) VALUES ('A');
SELECT id, name FROM member ORDER BY id;
COMMIT;
```

## 검증
- [ ] 정상 입력 테스트
- [ ] 빈 값 또는 경계 조건 테스트
- [ ] 실행 결과와 배운 점 기록
