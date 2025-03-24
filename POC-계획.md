## Redis Streams를 활용한 이벤트 전달 방안 검증

### 개요
- 1:N의 Publisher : Consumer 관계의 이벤트 전달이 필요하 ㄴ경우 redis streams를 활용해 구현 가능함을 확인한다.

### 검증의 목적
- 아래 이유로 rabbit mq의 message queue 사용 대신 redis의 streams 사용을 고려

#### Queue 대신 Stream 사용
- 관리의 용이성
- Queue는 Subscriber 수 만큼 생성 & 관리가 필요

#### Rabbit MQ 대신 Redis 사용 이유
- 인프라 구성 단순화 -> 관리 포인트 감소 -> 비용 감소, 장애 가능성 감소
- 시스템에서 Redis를 Session 저장소로 이미 사용중
- 전파 이벤트의 유형의 유효기간이 짧고, 휘발성이다.


