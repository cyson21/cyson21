# 손찬양 | Java/Spring 백엔드 개발자

2021년부터 백엔드 개발과 운영을 담당해 왔습니다. 이엠캐스트에서 B2B 교육 플랫폼의 API를 개발하고, 데이터 처리와 운영 흐름을 개선하고 있습니다.

[실무 경력](https://cyson21.github.io/experience/) · [이력서 PDF](https://cyson21.github.io/downloads/resume.pdf) · [포트폴리오](https://cyson21.github.io/work/)

## 대표 개인 프로젝트

### [Member Event Consistency](https://github.com/cyson21/member-event-consistency)

여러 요청이 동시에 들어와도 첫 로그인 보상이 중복 지급되지 않고 포인트 잔액이 마이너스가 되지 않도록 만들었습니다. 보상 중복은 PostgreSQL의 유니크 제약으로 막고, 포인트 차감에는 행 잠금과 잔액 제약을 적용했습니다.

- [보상 중복 지급 방지 코드](https://github.com/cyson21/member-event-consistency/blob/main/backend/src/main/java/com/example/consistency/reward/SqlRewardIssueRepository.java)
- [보상 동시 지급 테스트](https://github.com/cyson21/member-event-consistency/blob/main/backend/src/test/java/com/example/consistency/integration/FirstLoginRewardDbConcurrencyIT.java) · [동시 포인트 차감 테스트](https://github.com/cyson21/member-event-consistency/blob/main/backend/src/test/java/com/example/consistency/integration/PointSpendDbConcurrencyIT.java)
- [실행 방법](https://github.com/cyson21/member-event-consistency#실행)

### [StockRush](https://github.com/cyson21/stockrush)

주문, 재고, 결제를 각각 별도 서비스로 나눈 쇼핑몰 백엔드입니다. Saga로 주문 상태를 관리하고, 취소된 주문은 결제 승인이 늦게 도착해도 상태가 바뀌지 않도록 했습니다. 이벤트는 Outbox에 저장하고 발행에 실패하면 다시 시도합니다. 실제 결제나 물류 시스템과는 연동하지 않았습니다.

- [주문 상태 변경 코드](https://github.com/cyson21/stockrush/blob/main/services/order-service/src/main/java/com/stockrush/order/application/OrderSagaEventHandler.java)
- [취소 주문의 결제 승인 테스트](https://github.com/cyson21/stockrush/blob/main/services/order-service/src/test/java/com/stockrush/order/application/OrderSagaEventHandlerIntegrationTest.java) · [Outbox 재시도 테스트](https://github.com/cyson21/stockrush/blob/main/services/order-service/src/test/java/com/stockrush/order/infra/outbox/OutboxRelayServiceIntegrationTest.java)
- [실행 방법](https://github.com/cyson21/stockrush#실행) · [로컬 통합 테스트 가이드](https://github.com/cyson21/stockrush/blob/main/docs/runbooks/local-e2e.md) · [Kafka 복구 기록](https://github.com/cyson21/stockrush/blob/main/docs/runbooks/local-e2e.md#kafka-outage-recovery)

### [AI Gateway](https://github.com/cyson21/ai-gateway)

여러 서비스에서 LLM을 호출할 때 인증이나 사용량 제한을 각각 구현하지 않아도 되도록 Spring WebFlux로 게이트웨이를 만들었습니다. 조직마다 사용량과 캐시를 따로 관리하고, 모델 호출에 실패하면 정해진 횟수 안에서 다른 모델로 넘어갑니다. 실제 LLM 대신 테스트용 모델과 임베딩을 사용합니다.

- [모델 전환 코드](https://github.com/cyson21/ai-gateway/blob/main/backend/src/main/java/com/example/gateway/resilience/FallbackChain.java)
- [모델 전환·재시도 테스트](https://github.com/cyson21/ai-gateway/blob/main/backend/src/test/java/com/example/gateway/resilience/FallbackChainTest.java)
- [실행 방법](https://github.com/cyson21/ai-gateway#실행)

[개인 프로젝트 전체 보기](https://cyson21.github.io/projects/)
