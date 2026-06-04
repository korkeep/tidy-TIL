# Day 17 셀프체크 정답

1. | 특성 | ① 의미 | ② 보장 기능 |
   |---|---|---|
   | 원자성 | All or Nothing, 전부 반영 또는 전부 취소 | **회복 관리자**(Undo, Rollback) |
   | 일관성 | 실행 전후 DB가 무결성 제약을 만족 | **무결성 제약**·개발자(트랜잭션 로직) |
   | 고립성 | 동시 실행 결과가 어떤 직렬 실행과 같음, 중간 결과 비노출 | **병행제어**(Lock·MVCC) |
   | 지속성 | 커밋된 결과는 장애 후에도 영구 유지 | **회복 관리자**(Redo, 로그·WAL) |
2. ① 표:
   | 격리수준 | Dirty | Non-Repeatable | Phantom |
   |---|---|---|---|
   | Read Uncommitted | O | O | O |
   | Read Committed | X | O | O |
   | Repeatable Read | X | X | O |
   | Serializable | X | X | X |
   (O=발생, X=방지, ANSI SQL-92 기준)
   ② Oracle = **Read Committed**, MySQL InnoDB = **Repeatable Read** (InnoDB는 Next-Key Lock·MVCC로 팬텀도 상당 부분 방지).
3. 체크포인트 시점 활성: T2, T3. 체크포인트 이후 시작: T4, T5, T6.
   ① **Redo: T3, T5** (장애 전 commit 기록 있음)
   ② **Undo: T2, T4, T6** (commit 기록 없음)
   ③ **조치 없음: T1** (체크포인트 이전에 commit → 이미 디스크 반영)
   검증: 6개 트랜잭션 = Redo 2 + Undo 3 + 무시 1 ✔ / 회복 순서: Undo 먼저(역방향) → Redo(정방향) 또는 ARIES는 Redo 후 Undo.
4. ① **확장 단계**(Lock 획득만, 해제 불가) → **축소 단계**(Unlock만, 새 획득 불가). 보장: **충돌 직렬가능성**. 보장 못함: **교착상태 방지**, (Basic 2PL은) **연쇄 복귀 방지**. ② **Strict 2PL**: 배타 잠금(X-Lock)만 커밋·철회 시까지 보유 → 연쇄 복귀 방지. **Rigorous 2PL**: 공유(S)·배타(X) 모든 잠금을 커밋까지 보유 → 커밋 순서 = 직렬화 순서.
5. | 상황 | Wait-Die | Wound-Wait |
   |---|---|---|
   | ① T1(오래됨)이 T2 잠금 요청 | T1 **대기**(Wait) | T1이 T2를 **철회**시킴(Wound) |
   | ② T2(젊음)가 T1 잠금 요청 | T2 **철회**(Die), 같은 타임스탬프로 재시작 | T2 **대기**(Wait) |
   공통: 철회되는 쪽은 항상 **젊은 트랜잭션** → 기아 방지(원래 타임스탬프 유지로 언젠가 가장 오래된 트랜잭션이 됨).
