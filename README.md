# 정성헌

BI 엔지니어로 금융·유통 고객사(한국투자증권·신세계백화점·이마트24)의 보고서를 2년 5개월 동안 개발하고 운영했습니다. 숫자가 맞지 않는다는 문의가 오면 SQL로 원천을 대조해 어디서 값이 달라졌는지 찾았습니다. 지금은 같은 방식을 AI 업무 자동화에 씁니다. 모델에는 분류와 제안만 맡기고, 숫자와 판정은 SQL과 규칙으로 다시 검사하고, 확인되지 않은 값은 확정하지 않습니다.

[포트폴리오](https://jungseongheon.org/) · [기술 블로그](https://velog.io/@mason_dev/posts) · [이메일](mailto:masondev1024@gmail.com)

## 대표 프로젝트

### [Agentic Marketing Data Pipeline](https://github.com/masondev1024/agentic-marketing-data-pipeline) · 계약·주문 데이터에 한국어로 묻는 API

계약한 판매자 중 실제 주문이 잡힌 곳을 한국어로 물으면 SQL 집계와 근거를 함께 답합니다. 모델은 질문 유형만 분류하고, 숫자는 허용한 읽기 전용 SQL로만 계산합니다. 계약 842건 중 주문 쪽 명단과 연결되지 않는 462건은 0건이 아니라 '확인 불가'로 분리해, 실적이 낮게 보고되는 오류를 막았습니다. API의 답은 별도 SQL 집계와 일치했습니다.

### [흠집 도감](https://heomjip.jungseongheon.org) · 입주·퇴실 사진을 비교해 확인서로 남기는 서비스

퇴실 때 수리비를 청구받은 세입자가 입주 사진과 대조하도록 돕습니다. 일반 모델은 겹치지 않는 두 사진에도 파손이 생겼다고 답해서, 모델에는 두 사진 조각이 비교 가능한지만 묻고 그 답을 앱 규칙으로 다시 검사합니다. 30쌍 시험에서 모델의 첫 답 30개 중 23개를 규칙이 막았고, 차단 기준을 실제 사진으로 다시 맞추는 것이 다음 과제입니다. 2026 AI 플랫폼 구축 경진대회 본선 2차 발표평가(7팀)에 진출했습니다.

### [청년 법률 상담 AI](https://github.com/masondev1024/youth_law_team_project) · 법령 RAG와 평가

팀 프로젝트에서 금융 질문 분류와 법령 검색(BM25와 임베딩 결합)을 맡았습니다. 검색은 개발용 120문항에서 hit@3 0.975, MRR@3 0.840을 기록했습니다. 답변 지침을 바꿨을 때 근거 충실도는 0.783에서 0.903으로 올랐지만, 필요한 조항이 빠지는 사례가 있어 그 지침은 채택하지 않았습니다.

### [ASK Seoul](https://github.com/masondev1024/seoul-weather-platform) · 서울 기상·교통 데이터 파이프라인

기업 연계 팀 프로젝트에서 기상청 예보와 TOPIS 교통 정보의 수집과 게시 전 검사를 맡았습니다. 예보 적재가 Trino 쿼리 크기 제한으로 20번 실패해 삭제와 추가를 한 번의 커밋으로 묶었고, 5분마다 돌던 변환을 수집과 분리해 dbt 실행을 하루 288회에서 24회로 줄였습니다.

---

AWS 인프라 실습: [Robot Data Platform](https://github.com/masondev1024/robot-data-pipeline) · [GitOps 배포·복구](https://github.com/masondev1024/aws-data-platform-gitops) · [D2C 이벤트 플랫폼](https://github.com/masondev1024/d2c-event-data-platform) (Terraform, EKS, Kinesis, Kafka)

그 밖의 프로젝트: [이어짐](https://github.com/masondev1024/ieojim) · [FinGate](https://github.com/masondev1024/fingate) · [전체 목록](https://jungseongheon.org/portfolio/#other-projects)
