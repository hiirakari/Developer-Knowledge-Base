# SQL & PostgreSQL — 핵심 개념

[도서관](../README.md) · [목차](README.md)

총 34개 항목. 영어·일본어 용어와 한국어 설명을 함께 정리합니다.

| English | 日本語 | 한국어 설명 |
|---|---|---|
| integer/bigint | 整数型 | 32/64비트 정수 |
| numeric | 数値型 | 정확한 소수 계산 |
| varchar/text | 文字列型 | 문자열, varchar는 길이 제한 가능 |
| boolean/date/timestamp | 真偽値・日時 | 논리값 및 날짜 시간 |
| NULL | ヌル | 값이 없거나 알려지지 않음 |
| CREATE TABLE | テーブル作成 | 테이블 정의 |
| ALTER TABLE | テーブル変更 | 테이블 구조 변경 |
| DROP/TRUNCATE | 削除・切り捨て | 테이블 삭제/전체 행 제거, 주의 |
| INSERT | 挿入 | 행 추가 |
| SELECT | 選択 | 데이터 조회 |
| WHERE | 条件 | 행 필터링 |
| UPDATE | 更新 | 조건에 맞는 행 수정 |
| DELETE | 削除 | 조건에 맞는 행 삭제 |
| ORDER BY/LIMIT | 並び替え・制限 | 정렬 및 조회 개수 제한 |
| DISTINCT | 重複排除 | 중복 결과 제거 |
| LIKE/ILIKE | パターン検索 | 패턴 검색, ILIKE는 대소문자 무시 |
| IN/BETWEEN | 範囲条件 | 목록 포함 및 범위 |
| CASE | 条件式 | 조건에 따라 값 생성 |
| aggregate | 集約関数 | COUNT SUM AVG MIN MAX |
| GROUP BY/HAVING | グループ化 | 그룹별 집계 및 집계 조건 |
| INNER JOIN | 内部結合 | 양쪽 일치 행 |
| LEFT JOIN | 左外部結合 | 왼쪽 전체와 일치 오른쪽 행 |
| subquery | 副問い合わせ | 쿼리 안의 쿼리 |
| CTE | 共通テーブル式 | WITH로 중간 결과 이름 지정 |
| UNION | 和集合 | 결과 결합, ALL은 중복 유지 |
| primary/foreign key | 主キー・外部キー | 고유 식별과 참조 무결성 |
| UNIQUE/CHECK | 制約 | 중복 및 값 조건 제한 |
| index | インデックス | 조회 최적화 구조 |
| transaction | トランザクション | 작업 단위 원자적 처리 |
| rollback | ロールバック | 미커밋 작업 취소 |
| view | ビュー | 저장된 조회 정의 |
| COPY | コピー | CSV 대량 적재, 헤더 및 컬럼 순서 주의 |
| EXPLAIN | 実行計画 | 쿼리 실행 계획 확인 |
| COALESCE | ヌル置換 | 첫 번째 NULL 아닌 값 |

[다음 장: 문법](syntax.md)
