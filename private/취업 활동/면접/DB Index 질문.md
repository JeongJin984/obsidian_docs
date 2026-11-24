# 🔥 핵심 개념 기반 질문

## 1. 인덱스 기본 개념

- 인덱스가 무엇이며, 왜 필요한가?
- 인덱스가 없을 때 쿼리는 어떻게 수행되는가?
- Primary Key, Unique Index, Non-Unique Index의 차이는?

## 2. B-Tree 인덱스

- 대부분의 RDB가 기본 인덱스로 B-Tree를 쓰는 이유는?
- B-Tree 인덱스 구조에서 “리프 노드”는 어떤 역할을 하는가?
- 인덱스 깊이(Height)가 커지면 어떤 문제가 발생하나?
- 정렬된 컬럼이 왜 B-Tree 검색을 빠르게 만드는가?

## 3. 인덱스가 동작하는 방식

- 인덱스는 항상 빠른가? 인덱스를 걸어도 Full Table Scan이 발생하는 케이스는?
- 인덱스를 타는 조건과 타지 못하는 조건은?
- 범위 조건(`BETWEEN`, `<`, `>`)은 인덱스에서 어떻게 처리되나?

---

# 🔥 실무 최적화 질문

## 4. Composite Index(복합 인덱스)

- `(A, B)` 복합 인덱스를 만들었을 때 커버되는 조건과 커버되지 않는 조건의 차이는?
- 인덱스 순서(A, B vs B, A)는 어떻게 결정해야 하나?
- 정산/주문 테이블에서 인덱스 순서를 어떻게 정해야 실효성이 높은가?

## 5. Index Selectivity(선택도)

- 인덱스 선택도가 무엇인지 설명해라.
- 선택도가 낮은 컬럼(예: `status='ACTIVE'`)에 인덱스를 걸면 왜 의미가 없는가?
- 선택도 계산하는 방법은?

## 6. Covering Index

- “Covering Index”란 무엇이고 어떤 상황에서 유리한가?
- 인덱스만으로 쿼리를 해결할 수 있는 경우 어떤 최적화가 일어나나?

---

# 🔥 성능 및 비용 관련 질문

## 7. 인덱스의 비용

- 인덱스가 많아지면 생기는 실제 문제는?
- Insert/Update 시 인덱스가 많은 테이블은 어떤 오버헤드를 가지나?
- Write 성능과 Read 성능의 Trade-off를 설명해라.

## 8. Cardinality(카디널리티)

- 카디널리티가 높을수록 인덱스 효율이 높은 이유는?
- 카디널리티가 매우 낮은 컬럼의 인덱스는 언제 의미를 가지는가?

---

# 🔥 실행 계획 기반 질문

## 9. 인덱스를 탄 쿼리와 안 탄 쿼리 비교

- 실행 계획(EXPLAIN)에서 인덱스를 타고 있는지 어떻게 판단하나?
- `Using Index`, `Using Index Condition`, `Using Where` 각각 의미는?
- 인덱스를 못타는 쿼리를 어떻게 조정해 타게 만들 수 있나?

## 10. 인덱스 스킵

- LIKE 검색에서 `LIKE '%abc'`가 인덱스를 타지 못하는 이유는?
- 앞부분 wildcard를 피하기 위한 전략은?
- MySQL 8.x 인덱스 스킵 스캔(Index Skip Scan) 개념 아는가?

---

# 🔥 고급 질문 (Senior 수준)

## 11. Hash Index vs B-Tree Index

- Hash Index를 제공하는 DB를 말하고, 언제 Hash가 유리한가?
- Hash Index의 근본적인 한계(Between 불가, 정렬 불가 등)는?

## 12. Clustered Index / Non-Clustered Index

- InnoDB의 Primary Key 인덱스가 Clustered Index인 이유는?
- PK 선택이 잘못되면 왜 치명적인가?
- Secondary Index가 PK를 포함하는 이유는?

## 13. 인덱스 힌트(Index Hint)

- `USE INDEX`, `FORCE INDEX`, `IGNORE INDEX`는 언제 사용하는가?
- 힌트 사용이 권장되지 않는 이유는?

## 14. Partial Index / Filtered Index

- 특정 조건을 만족하는 Row만 인덱싱하는 전략이 존재하는가?
- 어떤 상황에서 효과적인가? (예: status='ACTIVE'만 인덱싱)

---

# 🔥 실제 시나리오 기반 질문 (정산·PG 시스템 관점)

## 15. 날짜 기반 파티셔닝 + 인덱스 전략

- 거래/정산 테이블에서 `txn_date`, `merchant_id`, `pg_status` 기준 인덱스를 어떻게 설계하겠는가?
- 대량 배치 조회에서 인덱스를 설계할 때 가장 우선 고려해야 할 점은?

## 16. 중복 인덱스

- 다음 인덱스 둘 중 하나가 불필요한 이유를 설명해라:
    - `(merchant_id, status)`
    - `(merchant_id)`

## 17. 정렬 + 인덱스

- `ORDER BY created_at DESC LIMIT 50` 쿼리를 인덱스로 최적화하려면?

## 18. JOIN 최적화

- JOIN 시 FK 인덱스를 걸지 않을 경우 어떤 일이 발생하나?
- JOIN 컬럼 선택도가 낮다면 어떤 전략으로 커버하겠는가?