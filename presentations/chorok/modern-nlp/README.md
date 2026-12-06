# 현대 자연어 처리는 어떻게? (AI 현대)

**발표 정보**
- 발표자: 초록(@2Jaeheon)
- 스터디: JD 스터디
- 카테고리: ETC
- 자료 최종 수정일: 2026-08-11 (실제 발표일은 확인 필요)

[현대 자연어 처리는 어떻게? (AI 현대) 발표자료 (PDF, 59쪽)](./slides.pdf)

# 발표 내용
1. Word2Vec의 한계: 문맥이 달라도 같은 벡터, 단어 순서를 모름
2. RNN: 문장을 순서대로 읽기, 그리고 긴 문장에서의 기억 손실 → LSTM / GRU
3. Encoder-Decoder 번역과 하나의 벡터에 문장을 담는 Bottleneck
4. Attention: 필요한 입력을 그때그때 다시 보기 (비교 → 조절 → 비율 → 정보 혼합)
5. Self-Attention: Q, K, V로 같은 단어("배")가 문맥에 따라 달라진다
6. BERT(양쪽 문맥, Encoder-only) vs GPT(이전 토큰, Decoder-only)

> 원본: `JD-study/AI 현대.key → PDF로 내보냄`
