# Proxy와 NGINX

**발표 정보**
- 발표자: 초록(@2Jaeheon)
- 스터디: JD 스터디
- 카테고리: Network
- 자료 최종 수정일: 2026-08-10 (실제 발표일은 확인 필요)

[Proxy와 NGINX 발표자료 (PDF, 45쪽)](./slides.pdf)

# 발표 내용
1. 브라우저 → DNS → TCP → HTTP 요청/응답 흐름 복습
2. 서버가 여러 개일 때 입구를 하나로 모으는 중간 서버 = Proxy
3. Forward Proxy: 클라이언트를 대신 (회사 출구 통제, 인증·정책·로그)
4. Reverse Proxy: 서버를 대신 (경로별 라우팅, 로드밸런싱)
5. Proxy는 역할, NGINX는 그 역할을 하는 프로그램
6. HTTPS에서는? TLS Pass-through vs TLS Termination

> 원본: `JD-study/proxy-deep-review.key → PDF로 내보냄`
