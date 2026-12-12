# 손찬양 | Java/Spring 백엔드 개발자

2021년부터 백엔드 개발과 운영을 담당해 왔습니다. B2B 교육 플랫폼의 API 개발과 데이터 처리·운영 개선을 경험했습니다.

[포트폴리오](https://backend-work-7m4q9x2p.chanyang-son.chatgpt.site/) · [경력](https://backend-work-7m4q9x2p.chanyang-son.chatgpt.site/experience/) · [이력서 PDF](https://backend-work-7m4q9x2p.chanyang-son.chatgpt.site/downloads/resume.pdf) · [실무 사례](https://backend-work-7m4q9x2p.chanyang-son.chatgpt.site/work/) · [개인 프로젝트](https://backend-work-7m4q9x2p.chanyang-son.chatgpt.site/projects/)

## 대표 개인 프로젝트

### [Member Event Consistency](https://github.com/cyson21/member-event-consistency)

첫 로그인 보상과 포인트 차감 기능을 만들고, 여러 요청이 동시에 들어오는 상황을 다뤘습니다. 보상은 PostgreSQL의 유니크 제약으로 회원당 한 번만 지급되도록 했습니다. 포인트를 차감할 때는 행 잠금을 걸고, 잔액이 0 미만이 되지 않도록 CHECK 제약을 적용했습니다.

- [보상 중복 지급 방지 코드](https://github.com/cyson21/member-event-consistency/blob/main/backend/src/main/java/com/example/consistency/reward/SqlRewardIssueRepository.java)
- [보상 중복 지급 방지 테스트](https://github.com/cyson21/member-event-consistency/blob/main/backend/src/test/java/com/example/consistency/integration/FirstLoginRewardDbConcurrencyIT.java) · [동시 포인트 차감 테스트](https://github.com/cyson21/member-event-consistency/blob/main/backend/src/test/java/com/example/consistency/integration/PointSpendDbConcurrencyIT.java)
- [실행 방법](https://github.com/cyson21/member-event-consistency#로컬에서-실행하기)

### [StockRush](https://github.com/cyson21/stockrush)

주문, 재고, 결제를 별도 서비스로 나눈 쇼핑몰 백엔드입니다. 재고 예약과 결제 결과에 따라 주문 상태를 바꾸는 Saga를 구현했습니다. 취소한 주문에 결제 승인 이벤트가 뒤늦게 도착해도 취소 상태를 유지합니다. 주문 상태를 바꿀 때 후속 이벤트가 있으면 같은 트랜잭션에서 Outbox 테이블에 먼저 저장합니다. 발행에 실패하면 다시 시도하고, 재시도 한도에 도달하면 실패 상태로 남깁니다. 실제 결제나 물류 시스템과는 연동하지 않았습니다.

- [주문 상태 변경 코드](https://github.com/cyson21/stockrush/blob/main/services/order-service/src/main/java/com/stockrush/order/application/OrderSagaEventHandler.java)
- [취소된 주문에 결제 승인이 도착하는 테스트](https://github.com/cyson21/stockrush/blob/main/services/order-service/src/test/java/com/stockrush/order/application/OrderSagaEventHandlerIntegrationTest.java) · [Outbox 재시도 테스트](https://github.com/cyson21/stockrush/blob/main/services/order-service/src/test/java/com/stockrush/order/infra/outbox/OutboxRelayServiceIntegrationTest.java)
- [실행 방법](https://github.com/cyson21/stockrush#실행) · [로컬 통합 테스트 가이드](https://github.com/cyson21/stockrush/blob/main/docs/runbooks/local-e2e.md) · [로컬 Kafka 중단·복구 기록](https://github.com/cyson21/stockrush/blob/main/docs/runbooks/local-e2e.md#kafka-outage-recovery)

### [AI Gateway](https://github.com/cyson21/ai-gateway)

여러 서비스가 대규모 언어 모델(LLM)을 호출할 때 인증과 사용량 제한을 한곳에서 처리하도록 Spring WebFlux로 게이트웨이를 만들었습니다. 조직별로 사용량 한도를 두고, 다른 조직의 캐시는 재사용하지 않도록 했습니다. 모델 호출에 실패하면 허용된 후보와 재시도 한도 안에서 다른 모델을 시도합니다. 실제 LLM은 연동하지 않았고, 모델 응답과 임베딩은 테스트용 코드로 생성합니다.

- [대체 모델 호출 코드](https://github.com/cyson21/ai-gateway/blob/main/backend/src/main/java/com/example/gateway/resilience/FallbackChain.java)
- [대체 모델 호출 및 재시도 한도 테스트](https://github.com/cyson21/ai-gateway/blob/main/backend/src/test/java/com/example/gateway/resilience/FallbackChainTest.java)
- [실행 방법](https://github.com/cyson21/ai-gateway#실행)
