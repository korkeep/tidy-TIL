# Day 16 셀프체크 정답

1. ① **관리체계 수립 및 운영 16개**, **보호대책 요구사항 64개**, **개인정보 처리단계별 요구사항 21개** → 합계 101개 (2023.10 개정 기준, 이전 102개). ② ISMS는 **1영역 + 2영역 = 80개** 적용 (3영역 제외).
2. ① (3개 이상) 전기통신사업법상 ISP로 서울·모든 광역시에서 정보통신망 서비스 제공 / 집적정보통신시설(IDC) 사업자 / 정보통신서비스 부문 전년도 매출 **100억 원 이상** / 직전 3개월 일평균 이용자 **100만 명 이상** / 세입·매출 **1,500억 원 이상**인 상급종합병원·재학생 1만 명 이상 학교. ② 정보통신서비스 부문 매출 **300억 원 미만 중소기업**(또는 300억 이상 중기업 중 주요 정보통신설비를 자체 보유하지 않은 기업)에 축소된 인증기준(ISMS 40~44개, ISMS-P 62~65개) 적용, 2024.7.24 시행. (수치는 최신본 확인 필요)
3. ① **SQL 인젝션**(인증 우회). 공격 입력 예: id에 `admin' --` 또는 pw에 `' OR '1'='1` → WHERE 조건이 항상 참이 되어 로그인 우회.
   ② 수정 코드:
   ```java
   String sql = "SELECT * FROM member WHERE id = ? AND pw = ?";
   PreparedStatement ps = con.prepareStatement(sql);
   ps.setString(1, id);
   ps.setString(2, hash(pw));   // 비밀번호는 평문 비교 대신 솔트+해시 비교
   ResultSet rs = ps.executeQuery();
   ```
   보완: 입력값 화이트리스트 검증, 최소권한 DB 계정, DB 오류 메시지 노출 금지.
4. ① **데이터 필드 / 자동화 지원 / 실무·절차(Practices and Processes)**. ② 공급자명, 컴포넌트명, 버전, 기타 고유 식별자, 의존관계, SBOM 작성자, 타임스탬프 중 5개. ③ **SPDX**(ISO/IEC 5962:2021), **CycloneDX**(OWASP) (+ SWID 태그).
5. ① **A10:2025 Mishandling of Exceptional Conditions**(예외 조건 처리 미흡). ② **A03:2025 Software Supply Chain Failures** — 2021년 **A06 Vulnerable and Outdated Components**(취약하고 오래된 구성요소)를 의존성·빌드·배포 생태계 전체로 확장한 항목.
