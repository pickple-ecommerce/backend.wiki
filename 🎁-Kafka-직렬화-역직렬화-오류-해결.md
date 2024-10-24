## 문제 상황

Kafka 사용하여 메세지를 주고 받을 시 역직렬화 오류가 발생했습니다.

```bash
java.lang.IllegalStateException: This error handler cannot process 'SerializationException's directly; please consider configuring an 'ErrorHandlingDeserializer' in the value and/or key deserializer at org.springframework.kafka.listener.DefaultErrorHandler.handleOtherException(DefaultErrorHandler.java:192) ~[spring-kafka-3.2.4.jar:3.2.4]
```

## 원인 파악

Producer가 메세지를 발행 할 때 클래스의 정보를 함께 넣어 카프카로 보내게 되는데 consumer가 그 클래스 정보를 기준으로 역직렬화를 할 때 발송 모듈이 사용한 dto와 수신 모듈이 사용한 dto의 클래스 정보가 달라서 타입을 찾을 수 없었습니다.

## 해결 방법

❌ Kafka 이벤트 전용 공통 dto 만들기

→ 공통 dto를 사용할 시 각 마이크로 서비스들의 의존성이 높아지고 각 토픽 별로 사용하는 인스턴스의 종류가 다양해 사용하지 않는 인스턴스의 null 처리를 해줘야 하며 consumer가 원하는 정보만 추출하기 어렵습니다.

⭕️ **String 형식으로 데이터 주고받기**

→ 카프카 토픽 별로 소량의 단순한 데이터를 주고 받기 때문에 String 형태로 직렬화/역직렬화 하는 것이 효율적이라고 판단했습니다.

```yaml
  kafka:
    bootstrap-servers: localhost:9092
    consumer:
      group-id: payment-group
      auto-offset-reset: earliest
      key-deserializer: org.apache.kafka.common.serialization.StringDeserializer
      value-deserializer: org.apache.kafka.common.serialization.StringDeserializer
      properties:
        spring.json.trusted.packages: '*'
    producer:
      key-serializer: org.apache.kafka.common.serialization.StringSerializer
      value-serializer: org.apache.kafka.common.serialization.StringSerializer
```

Key, value serializer를 모두 StringDeserializer로 변경해서 String 형태로 메세지를 발송하고 String 형태의 메세지를 수신 할 수 있도록 합니다.

```java
public class EventSerializer {

    public static final ObjectMapper objectMapper = new ObjectMapper();

    public static <T> String serialize(T object) {
        try {
            return objectMapper.writeValueAsString(object);
        } catch (JsonProcessingException e) {
            throw new RuntimeException("Serialization error", e);
        }
    }

    public static <T> T deserialize(String json, Class<T> clazz) {
        try {
            return objectMapper.readValue(json, clazz);
        } catch (JsonProcessingException e) {
            throw new RuntimeException("Deserialization error", e);
        }
    }
}
```

각 서비스에서 event를 consume 할 때 알맞은 dto로 매핑하도록 했습니다.
(Object Mapper가 사용된 EventSerializer 구현 후 활용) 

```java
public class PaymentEventConsumer {

    private final PaymentService paymentService;

    @KafkaListener(topics="payment-create-request", groupId="payment-group")
    public void handleCreateRequest(String message) {
        PaymentCreateRequestEvent event = EventSerializer.deserialize(message, PaymentCreateRequestEvent.class);
        paymentService.createPayment(event.getOrderId(), event.getUsername(), event.getAmount());
    }

    @KafkaListener(topics="payment-cancel-request", groupId="payment-group")
    public void handleCancelRequest(String message) {
        PaymentCancelRequestEvent event = EventSerializer.deserialize(message, PaymentCancelRequestEvent.class);
        paymentService.cancelPayment(event.getOrderId());
    }
}
```

실제 PaymentEventConsumer에서 EventSerializer를 사용해서 역직렬화 하는 부분.