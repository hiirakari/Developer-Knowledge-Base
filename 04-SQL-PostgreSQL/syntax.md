# SQL & PostgreSQL — 기본 문법

[Home](../README.md) · [Index](README.md)

```sql
CREATE TABLE member (id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY, name text NOT NULL);
BEGIN;
INSERT INTO member(name) VALUES ('A');
SELECT id, name FROM member ORDER BY id;
COMMIT;
```

코드를 한 줄씩 읽고 입력, 처리, 출력 또는 상태 변화를 구분한다. 실행 환경에 맞게 파일명과 의존성을 설정한다.
