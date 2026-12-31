# 참조문헌

경제 레이어를 설계할 때 근거나 비교 대상으로 삼는 공개 문헌이다. 원문은 저장소에 올리지 않고 링크만 둔다. 문헌마다 우리에게 필요한 점과 확인한 범위를 적는다.

## ETRI 재정·경제 디지털트윈

「AI·데이터 기반 재정·경제 디지털트윈 플랫폼 개발」(과제번호 2022-0-00857)은 과학기술정보통신부와 정보통신기획평가원 지원으로 2022년에 시작했다. 거시경제를 디지털트윈으로 다루는 국내 사례라 먼저 비교할 대상이다.

### 핵심 문헌

**이연희 외 (2025). 공공정책의 신뢰도 제고를 위한 AI·디지털트윈 기술 동향. 전자통신동향분석, 40(6), 15-23.** [소개 페이지](https://ettrends.etri.re.kr/ettrends/217/0905217016/) · DOI 10.22648/ETRI.2025.J.400602 · 전문 확인

과제 수행팀이 2025년 12월 시점의 진행 상황을 직접 정리한 글이다(21쪽).

| 구성 | 논문에 적힌 상태 |
| --- | --- |
| GDP 실시간 추정(nowcasting) | 개발함. 분기 지표를 주 단위로 갱신 |
| 기업 영업이익 예측 LLM 에이전트 | 구축함. 예측 오차를 "유의하게" 줄였다고 하나 이 글에 수치는 없음 |
| 정책 업무 보조 에이전트 | 개발 중 |
| 거시 행위자모형(Macro-ABM) 기반 재정 디지털트윈 | 구축하고 있음. 검증 결과는 이 글에 없음 |

우리에게 필요한 점:

- 예측 모듈과 디지털트윈 본체의 진행 상태가 다르다. 둘을 묶어 "디지털트윈의 성과"로 인용하지 않는다.
- LLM을 행위자로 쓰는 방식은 행태 설명력이 높지만 검증과 재현성이 과제로 남아 있다고 적는다(20쪽). 가상 인물을 추정이 아니라 예시로만 쓰는 근거로 참고한다.
- 국가 단위 재정정책이 대상이다. 읍면동 소비나 지역 간 생산 연결은 이 글에서 다루지 않는다.

### 이어서 볼 문헌

- Kim, Y.-M., & Lee, Y. (2025). Economic growth nowcasting through deep learning: A hybrid model of variational autoencoders and transformers. *ETRI Journal*, 48(1), 87-106. https://doi.org/10.4218/etrij.2024-0429 — GDP 실시간 추정의 근거 논문. 초록 확인
- You, T. W., et al. (2024). Preliminary development on expanding digital twin technology to socioeconomic domains: A case study of optimal social distancing policy on COVID-19. *ICTC 2024*, 2141-2146. https://doi.org/10.1109/ICTC62082.2024.10827471 — 도시 트윈을 사회경제 분야로 넓힌 사례. 서지만 확인
- Kim, T. H., et al. (2024). Design and implementation of scalable data collection framework for SDMX. *ICTC 2024*, 1532-1537. https://doi.org/10.1109/ICTC62082.2024.10827543 — 통계자료 수집 체계. 서지만 확인
- You, T., et al. (2025). Towards macroeconomic policy analysis with LLM-agent simulations. *FinAI Workshop, CIKM 2025*. — 핵심 문헌의 참고문헌 22번. 원문을 아직 찾지 못함

### 표준과 경과

- ITU-T (2026). [Recommendation Q.5036: Data management interfaces for a public decision-making framework on intelligent edge computing](https://www.itu.int/rec/T-REC-Q.5036/en). 2026년 3월 승인. 데이터 관리 인터페이스 표준이며, 경제모형의 타당성을 검증한 것은 아니다. 공개 요약 확인
- 인공지능신문 (2024.7.1). [ETRI와 IIASA의 정책지능 기술 협력](https://www.aitimes.kr/news/articleView.html?idxno=31530). 거시 행위자모형 고도화 협력. 기사 확인
- 쿠키뉴스 (2026.5.6). [공공 의사결정 AI 표준 확정](https://www.kukinews.com/article/view/kuk202605060042). 위 표준을 이 과제의 성과로 소개. 기사 확인

**아직 확인하지 못한 것:** 과제 종료 시점, 최종 성과, 부처의 실제 사용 여부.

## ETRI 도시행정 디지털트윈

- 한국전자통신연구원 (2023). [과학적 정책 수립을 위한 도시 행정 디지털 트윈 핵심 기술 개발 (최종)](https://ksp.etri.re.kr/ksp/report/read?id=35060). 재정·경제 과제와는 다른 과제이고, 지자체 실증을 목표에 포함한다. 소개 페이지만 확인
