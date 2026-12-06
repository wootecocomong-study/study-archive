# DriverManager VS DataSource

**발표 정보**
- 발표자: 초록(@2Jaeheon)
- 스터디: 테크 살롱
- 카테고리: Database
- 자료 최종 수정일: 2026-05-28 (실제 발표일은 확인 필요)

[DriverManager VS DataSource 발표자료 (PDF, 17쪽)](./slides.pdf)

# 발표 내용
1. DriverManager: 등록된 JDBC Driver를 돌며 URL에 맞는 Driver에게 연결을 맡긴다 (H2 Driver 예시)
2. DriverManager의 한계: 호출하는 코드가 DB 접속 정보와 연결 방식에 묶인다
3. DataSource: "연결을 달라"는 메시지만 보내는 Connection Factory 인터페이스
4. DataSource ≠ Connection Pool: Basic / Pooling / Distributed 구현
5. HikariCP 내부 동작: 미리 만든 Connection을 빌려 쓰고 close()로 반납

> 원본: `tech-salon/drivermanager vs datasource/DriverManager VS Datasource.pdf`
