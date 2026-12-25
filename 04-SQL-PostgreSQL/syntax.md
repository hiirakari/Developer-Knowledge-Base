# SQL & PostgreSQL — 문법 사전

[도서관](../README.md) · [목차](README.md)

아래 코드는 각 문법을 설명하는 독립적인 짧은 조각입니다. 하나의 파일로 합쳐 실행하는 코드가 아니며 필요한 import, 클래스, 변수, DB 테이블 또는 Unity 환경을 준비해야 합니다.

## 1. integer/bigint · 整数型

32/64비트 정수

```sql
CREATE TABLE t(id bigint);
```

## 2. numeric · 数値型

정확한 소수 계산

```sql
CREATE TABLE price(amount numeric(10,2));
```

## 3. varchar/text · 文字列型

문자열, varchar는 길이 제한 가능

```sql
CREATE TABLE person(name varchar(100), note text);
```

## 4. boolean/date/timestamp · 真偽値・日時

논리값 및 날짜 시간

```sql
CREATE TABLE log(ok boolean, created_at timestamptz DEFAULT now());
```

## 5. NULL · ヌル

값이 없거나 알려지지 않음

```sql
SELECT * FROM person WHERE note IS NULL;
```

## 6. CREATE TABLE · テーブル作成

테이블 정의

```sql
CREATE TABLE users(id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,name text NOT NULL);
```

## 7. ALTER TABLE · テーブル変更

테이블 구조 변경

```sql
ALTER TABLE users ADD COLUMN email text;
```

## 8. DROP/TRUNCATE · 削除・切り捨て

테이블 삭제/전체 행 제거, 주의

```sql
TRUNCATE TABLE users;
```

## 9. INSERT · 挿入

행 추가

```sql
INSERT INTO users(name) VALUES ('A');
```

## 10. SELECT · 選択

데이터 조회

```sql
SELECT id,name FROM users;
```

## 11. WHERE · 条件

행 필터링

```sql
SELECT * FROM users WHERE id=1;
```

## 12. UPDATE · 更新

조건에 맞는 행 수정

```sql
UPDATE users SET name='B' WHERE id=1;
```

## 13. DELETE · 削除

조건에 맞는 행 삭제

```sql
DELETE FROM users WHERE id=1;
```

## 14. ORDER BY/LIMIT · 並び替え・制限

정렬 및 조회 개수 제한

```sql
SELECT * FROM users ORDER BY id DESC LIMIT 10;
```

## 15. DISTINCT · 重複排除

중복 결과 제거

```sql
SELECT DISTINCT name FROM users;
```

## 16. LIKE/ILIKE · パターン検索

패턴 검색, ILIKE는 대소문자 무시

```sql
SELECT * FROM users WHERE name ILIKE 'a%';
```

## 17. IN/BETWEEN · 範囲条件

목록 포함 및 범위

```sql
SELECT * FROM users WHERE id BETWEEN 1 AND 10;
```

## 18. CASE · 条件式

조건에 따라 값 생성

```sql
SELECT CASE WHEN id=1 THEN 'first' ELSE 'other' END FROM users;
```

## 19. aggregate · 集約関数

COUNT SUM AVG MIN MAX

```sql
SELECT COUNT(*) FROM users;
```

## 20. GROUP BY/HAVING · グループ化

그룹별 집계 및 집계 조건

```sql
SELECT name,COUNT(*) FROM users GROUP BY name HAVING COUNT(*)>1;
```

## 21. INNER JOIN · 内部結合

양쪽 일치 행

```sql
SELECT u.name,p.title FROM users u JOIN posts p ON p.user_id=u.id;
```

## 22. LEFT JOIN · 左外部結合

왼쪽 전체와 일치 오른쪽 행

```sql
SELECT u.name,p.title FROM users u LEFT JOIN posts p ON p.user_id=u.id;
```

## 23. subquery · 副問い合わせ

쿼리 안의 쿼리

```sql
SELECT * FROM users WHERE id IN (SELECT user_id FROM posts);
```

## 24. CTE · 共通テーブル式

WITH로 중간 결과 이름 지정

```sql
WITH recent AS (SELECT * FROM users WHERE id>10) SELECT * FROM recent;
```

## 25. UNION · 和集合

결과 결합, ALL은 중복 유지

```sql
SELECT name FROM users UNION SELECT name FROM admins;
```

## 26. primary/foreign key · 主キー・外部キー

고유 식별과 참조 무결성

```sql
CREATE TABLE posts(id bigint PRIMARY KEY,user_id bigint REFERENCES users(id),title text);
```

## 27. UNIQUE/CHECK · 制約

중복 및 값 조건 제한

```sql
ALTER TABLE users ADD CONSTRAINT unique_email UNIQUE(email);
```

## 28. index · インデックス

조회 최적화 구조

```sql
CREATE INDEX idx_users_name ON users(name);
```

## 29. transaction · トランザクション

작업 단위 원자적 처리

```sql
BEGIN; UPDATE users SET name='C' WHERE id=1; COMMIT;
```

## 30. rollback · ロールバック

미커밋 작업 취소

```sql
BEGIN; DELETE FROM users WHERE id=1; ROLLBACK;
```

## 31. view · ビュー

저장된 조회 정의

```sql
CREATE VIEW user_names AS SELECT name FROM users;
```

## 32. COPY · コピー

CSV 대량 적재, 헤더 및 컬럼 순서 주의

```sql
COPY users(name) FROM '/server/users.csv' WITH (FORMAT csv, HEADER true);
```

## 33. EXPLAIN · 実行計画

쿼리 실행 계획 확인

```sql
EXPLAIN SELECT * FROM users WHERE id=1;
```

## 34. COALESCE · ヌル置換

첫 번째 NULL 아닌 값

```sql
SELECT COALESCE(email,'none') FROM users;
```

[이전 장](concepts.md) · [다음 장](examples.md)
