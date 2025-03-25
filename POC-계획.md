## Redis Streams를 활용한 이벤트 전달 방안 검증

### 개요

- 1:N의 Publisher : Consumer 관계의 이벤트 전달이 필요한 경우 redis streams를 활용해 구현 가능함을 확인한다.

### 검증의 목적

- 아래 이유로 rabbit mq의 message queue 사용 대신 redis의 streams 사용 고려

#### 1. Queue 대신 Stream 사용

- 관리의 용이성
- Queue는 Subscriber 수 만큼 생성 & 관리가 필요

#### 2. Rabbit MQ 대신 Redis 사용

- 인프라 구성 단순화 -> 관리 포인트 감소 -> 비용 감소, 장애 가능성 감소
- 시스템에서 Redis를 Session 저장소로 이미 사용중
- 전파하는 이벤트의 유효기간이 짧고, 처리 누락을 허용

![image.png](assets/as-is-to-be.png)

### 고려사항
- Redis Streams의 용량 제한
  - Redis 서버의 메모리 사용량 제한
- 이벤트의 TTL 제한
  - Consumer 가 너무 오래전 이벤트 처리 불필요
- 중복 이벤트 처리 방지
  - 이중화된 container들은 이벤트를 한번만 처리
  - Consumer 시스템 재시작 시 이미 처리한 이벤트 무시

### 검증항목
#### 1. Redis Stream을 이용해 이벤트 전파가 가능하다.

#### 2. 이중화된 Consumer Container는 이벤트를 중복 처리하지 않아야 한다.

#### 3. Spring Boot를 이용해 Publisher/Consumer 구현이 가능해야 한다.

#### 4. Spring Boot로 Consumer 구현 시 이중화된 서버는 이벤트를 중복 처리하지 않아야 한다.

#### 5. Publisher가 이벤트 발생 시 TTL 적용이 가능해야 한다.

#### 6. Redis Streams에 용량 제한이 가능해야 한다.

#### 6. Consumer 서버가 재시작 시 마지막 처리했던 이벤트 이후 이벤트 부터 처리 가능해야 한다.
