# Virtual Memory

**발표 정보**
- 발표자: 초록(@2Jaeheon)
- 스터디: JD 스터디
- 카테고리: OS
- 자료 최종 수정일: 2026-07-03 (실제 발표일은 확인 필요)

[Virtual Memory 발표자료 (PDF, 19쪽)](./slides.pdf)

# 발표 내용
1. 메인 메모리(RAM)는 비싸고 휘발성이다
2. 프로세스마다 독립된 Logical Address Space가 필요하다
3. 프로세스가 보는 주소 ≠ 실제 주소, MMU가 변환한다
4. 메모리 관리 방식: Contiguous Allocation, Segmentation, Paging, Demand Paging
5. Virtual Memory: 램과 디스크를 합쳐 각 프로세스에 연속적이고 독립적인 메모리가 있는 것처럼 보이게 한다

> 원본: `JD-study/virtual memory.pdf`
