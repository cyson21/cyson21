# 손찬양 | Java/Spring 백엔드 개발자

2021년부터 백엔드 개발과 운영을 담당해 왔습니다. 이엠캐스트에서 B2B 교육 플랫폼의 API를 개발하고, 데이터 처리와 운영 흐름을 개선하고 있습니다.

[실무 경력](https://cyson21.github.io/experience/) · [이력서 PDF](https://cyson21.github.io/downloads/resume.pdf) · [포트폴리오](https://cyson21.github.io/work/)

## 대표 개인 프로젝트

### [Member Event Consistency](https://github.com/cyson21/member-event-consistency)

동시 요청에서 첫 로그인 보상이 한 번만 지급되고 포인트 잔액이 음수가 되지 않도록 PostgreSQL 제약과 행 잠금을 적용했습니다. Redis 잠금과 RabbitMQ 처리 방식도 구현했습니다.

- [보상 중복 방지 구현](https://github.com/cyson21/member-event-consistency/blob/main/backend/src/main/java/com/example/consistency/reward/SqlRewardIssueRepository.java)
- [보상 동시성 테스트](https://github.com/cyson21/member-event-consistency/blob/main/backend/src/test/java/com/example/consistency/integration/FirstLoginRewardDbConcurrencyIT.java) · [포인트 차감 동시성 테스트](https://github.com/cyson21/member-event-consistency/blob/main/backend/src/test/java/com/example/consistency/integration/PointSpendDbConcurrencyIT.java)
- [실행 및 테스트 방법](https://github.com/cyson21/member-event-consistency#실행)

### [StockRush](https://github.com/cyson21/stockrush)

주문·재고·결제를 분리한 쇼핑몰 백엔드 개인 프로젝트입니다. Saga와 Transactional Outbox를 적용해 취소 뒤 도착한 결제 승인과 이벤트 발행 실패를 처리했습니다. 결제와 출고는 내부 시뮬레이션입니다.

- [주문 상태 전이 구현](https://github.com/cyson21/stockrush/blob/main/services/order-service/src/main/java/com/stockrush/order/application/OrderSagaEventHandler.java)
- [주문 Saga 통합 테스트](https://github.com/cyson21/stockrush/blob/main/services/order-service/src/test/java/com/stockrush/order/application/OrderSagaEventHandlerIntegrationTest.java) · [Outbox 재시도 테스트](https://github.com/cyson21/stockrush/blob/main/services/order-service/src/test/java/com/stockrush/order/infra/outbox/OutboxRelayServiceIntegrationTest.java)
- [실행 방법](https://github.com/cyson21/stockrush#실행) · [로컬 통합 검증 안내](https://github.com/cyson21/stockrush/blob/main/docs/runbooks/local-e2e.md)

### [AI Gateway](https://github.com/cyson21/ai-gateway)

LLM 호출의 인증, 조직별 사용량 제한, 캐시 격리, 모델 선택 및 장애 대응을 한곳에서 처리하는 Spring WebFlux 기반 프로토타입입니다. 기본 모델과 임베딩은 테스트용 구현을 사용합니다.

- [Fallback 구현](https://github.com/cyson21/ai-gateway/blob/main/backend/src/main/java/com/example/gateway/resilience/FallbackChain.java)
- [Fallback 및 재시도 제한 테스트](https://github.com/cyson21/ai-gateway/blob/main/backend/src/test/java/com/example/gateway/resilience/FallbackChainTest.java)
- [실행 및 테스트 방법](https://github.com/cyson21/ai-gateway#실행)

[개인 프로젝트 전체 보기](https://cyson21.github.io/projects/)
