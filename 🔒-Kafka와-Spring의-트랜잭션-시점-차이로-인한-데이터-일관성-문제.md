## 문제 상황

Kafka를 통한 결제 요청 및 주문 관련 처리를 수행할 때, 트랜잭션이 완료되기 전에 Kafka 메시지가 전송되어 발생하는 문제로 인해 간헐적으로 `존재하지 않는 주문입니다.` 오류가 발생했습니다.

![image](https://github.com/user-attachments/assets/ecfc541a-2380-4989-9bf5-9feef86ee881)

→ Kafka 메시지로 결제 성공 응답(payment-create-response)이 들어올 때, 아직 주문이 데이터베이스에 커밋되지 않았기 때문에 발생하는 문제였습니다.

```jsx

    @Transactional
    public OrderCreateResponseDto createOrder(OrderCreateRequestDto requestDto, String username) {

        Order order = Order.builder()
                .orderStatus(OrderStatus.PENDING)
                .username(username)
                .build();

        List<OrderDetail> orderDetails = requestDto.getOrderDetails().stream()
                .map(detail -> {
                    Product product = productRepository.findById(detail.getProductId())
                            .orElseThrow(() -> new CustomException(CommerceErrorCode.PRODUCT_NOT_FOUND));

                   
                    StockByProductDto stockDto = stockService.getStockByProductId(product.getProductId());
                    if (stockDto.getStockQuantity() < detail.getOrderQuantity()) {
                        throw new CustomException(CommerceErrorCode.INSUFFICIENT_STOCK);
                    }

                    OrderDetail orderDetail = OrderDetail.builder()
                            .order(order)
                            .product(product)
                            .orderQuantity(detail.getOrderQuantity())
                            .unitPrice(product.getProductPrice())
                            .build();

                    orderDetail.calculateTotalPrice();
                    return orderDetail;
                })
                .collect(Collectors.toList());

        order.addOrderDetails(orderDetails);
        order.calculateTotalAmount();

        orderRepository.save(order); // 해당 트랜잭션이 처리되기 전 메세지가 발행됨

        messagingProducerService.sendPaymentRequest(order.getOrderId(), order.getAmount(), username);

        temporaryStorageService.storeDeliveryInfoWithTTL(order.getOrderId(), requestDto.getDeliveryInfo());

        return OrderCreateResponseDto.fromEntity(order);
    }
```

## 문제 분석

Spring에서 `@Transactional`을 통해 트랜잭션을 관리하는데,
**트랜잭션이 완료되지 않은 상태**에서 **결제 모듈로 Kafka 메시지가 전송**되면 **트랜잭션이 완료되기 전에 결제 완료 이벤트가 처리**되며 `존재하지 않는 주문입니다.` 에러가 발생하는 현상입니다.

## 해결 방안

**1. 트랜잭션이 완료된 후 Kafka 메시지 전송**

트랜잭션이 완료된 후 Kafka 메시지를 전송하기 위해 `TransactionSynchronizationManager`를 사용하여 트랜잭션이 완료된 후 `afterCommit` 메서드에서 결제 요청을 전송하도록 하였습니다.

**2. 트랜잭션 동기화 사용 코드**

```jsx

    @Transactional
    public OrderCreateResponseDto createOrder(OrderCreateRequestDto requestDto, String username) {
    
        Order order = Order.builder()
                .orderStatus(OrderStatus.PENDING)
                .username(username)
                .build();

        List<OrderDetail> orderDetails = requestDto.getOrderDetails().stream()
                .map(detail -> {
                    Product product = productRepository.findById(detail.getProductId())
                            .orElseThrow(() -> new CustomException(CommerceErrorCode.PRODUCT_NOT_FOUND));

                    StockByProductDto stockDto = stockService.getStockByProductId(product.getProductId());
                    if (stockDto.getStockQuantity() < detail.getOrderQuantity()) {
                        throw new CustomException(CommerceErrorCode.INSUFFICIENT_STOCK);
                    }

                    OrderDetail orderDetail = OrderDetail.builder()
                            .order(order)
                            .product(product)
                            .orderQuantity(detail.getOrderQuantity())
                            .unitPrice(product.getProductPrice())
                            .build();

                    orderDetail.calculateTotalPrice();
                    return orderDetail;
                })
                .collect(Collectors.toList());

        order.addOrderDetails(orderDetails);
        order.calculateTotalAmount();

        orderRepository.save(order);

        // 트랜잭션이 완료된 후 결제 요청을 전송
        TransactionSynchronizationManager.registerSynchronization(new TransactionSynchronizationAdapter() {
            @Override
            public void afterCommit() {

                // 결제 요청 (Kafka)
                messagingProducerService.sendPaymentRequest(order.getOrderId(), order.getAmount(), username);

                // 주문 완료 알림 전송 (Kafka)
                messagingProducerService.sendNotificationCreateRequest(
                        username,
                        "System",
                        "주문 완료",
                        "주문이 성공적으로 완료되었습니다. 주문 번호: " + order.getOrderId(),
                        "ORDER"
                );

            }
        });

        temporaryStorageService.storeDeliveryInfoWithTTL(order.getOrderId(), requestDto.getDeliveryInfo());

        return OrderCreateResponseDto.fromEntity(order);
    }
```

참고 자료 https://suhwan.dev/2020/01/16/spring-transaction-common-mistakes/