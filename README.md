# 손찬양 | Java/Spring 백엔드 개발자

2021년부터 백엔드 개발과 운영을 담당해 왔습니다. 이엠캐스트에서 B2B 교육 플랫폼의 API를 개발하고, 데이터 처리와 운영 흐름을 개선하고 있습니다.

[실무 경력](https://cyson21.github.io/experience/) · [이력서 PDF](https://cyson21.github.io/downloads/resume.pdf) · [포트폴리오](https://cyson21.github.io/portfolio/)

## 대표 개인 프로젝트

- [StockRush](https://github.com/cyson21/stockrush) — 주문·재고·결제를 분리하고, 취소 뒤 도착한 결제 승인과 이벤트 발행 실패를 처리했습니다. [주문 Saga 통합 테스트](https://github.com/cyson21/stockrush/blob/9ad892377a54ea47172665bab023fdf305ff2094/services/order-service/src/test/java/com/stockrush/order/application/OrderSagaEventHandlerIntegrationTest.java) · [로컬 Kafka 복구 기록](https://github.com/cyson21/stockrush/blob/9ad892377a54ea47172665bab023fdf305ff2094/docs/runbooks/local-e2e.md#kafka-outage-recovery)
- [Member Event Consistency](https://github.com/cyson21/member-event-consistency) — 동시 요청에서 첫 로그인 보상이 한 번만 지급되고 포인트 잔액이 음수가 되지 않도록 PostgreSQL 제약과 행 잠금을 적용했습니다. [보상 동시성 테스트](https://github.com/cyson21/member-event-consistency/blob/889e9c25ec4fadaacf685569b8e971fe1fd880b2/backend/src/test/java/com/example/consistency/integration/FirstLoginRewardDbConcurrencyIT.java) · [포인트 차감 동시성 테스트](https://github.com/cyson21/member-event-consistency/blob/889e9c25ec4fadaacf685569b8e971fe1fd880b2/backend/src/test/java/com/example/consistency/integration/PointSpendDbConcurrencyIT.java) · [실행 방법](https://github.com/cyson21/member-event-consistency#실행)

[개인 프로젝트 전체 보기](https://cyson21.github.io/projects/)
