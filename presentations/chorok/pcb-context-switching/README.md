# PCB와 Context Switching

**발표 정보**
- 발표자: 초록(@2Jaeheon)
- 스터디: JD 스터디
- 카테고리: OS
- 자료 최종 수정일: 2026-08-31 (실제 발표일은 확인 필요)

[PCB와 Context Switching 발표자료 (PDF, 40쪽)](./slides.pdf)

# 발표 내용
1. 왜 필요한가: CPU 코어보다 실행할 프로세스가 많다
2. 멈춘 순간 기억해야 할 것: PC, 레지스터, SP 등 실행 상태(Context)
3. PCB: 운영체제가 프로세스를 관리하는 자료 구조 (커널 메모리에서 보호)
4. Context Switching: 타이머 인터럽트 → 저장 → 스케줄러가 선택 → 복원
5. 프로세스 5가지 상태, 전환 비용, 멀티코어와 스레드

> 원본: `JD-study/OS - PCB와 Context Switching 30분 수업_완성본.pptx → PDF로 내보냄`
