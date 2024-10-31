Pickple 프로젝트를 진행하면서 겪었던 **기술적 의사결정**, **트러블 슈팅**을 소개합니다.

# 💬 기술적 의사결정

* [📨 대규모 트래픽 상황에 알맞는 메세징 시스템 선택 Kafka vs RabbitMQ](https://github.com/pickple-ecommerce/backend/wiki/%F0%9F%93%A8-%EB%8C%80%EA%B7%9C%EB%AA%A8-%ED%8A%B8%EB%9E%98%ED%94%BD-%EC%83%81%ED%99%A9%EC%97%90-%EC%95%8C%EB%A7%9E%EB%8A%94-%EB%A9%94%EC%84%B8%EC%A7%95-%EC%8B%9C%EC%8A%A4%ED%85%9C-%EC%84%A0%ED%83%9D-Kafka-vs-RabbitMQ)

* [🖍️ 재고 감소 동시성 처리에 Redis와 Redisson을 선택한 이유](https://github.com/pickple-ecommerce/backend/wiki/%F0%9F%96%8D%EF%B8%8F-%EC%9E%AC%EA%B3%A0-%EA%B0%90%EC%86%8C-%EB%8F%99%EC%8B%9C%EC%84%B1-%EC%B2%98%EB%A6%AC%EC%97%90-Redis%EC%99%80-Redisson%EC%9D%84-%EC%84%A0%ED%83%9D%ED%95%9C-%EC%9D%B4%EC%9C%A0)

* [📃 QueryDSL 사용 시 응답 JSON 데이터 최적화](https://github.com/pickple-ecommerce/backend/wiki/%F0%9F%93%83-QueryDSL-%EC%82%AC%EC%9A%A9-%EC%8B%9C-%EC%9D%91%EB%8B%B5-JSON-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EC%B5%9C%EC%A0%81%ED%99%94)

* [📁 Grafana 설정 관리 자동화 : 파일 프로비저닝 활용](https://github.com/pickple-ecommerce/backend/wiki/%F0%9F%93%81-Grafana-%EC%84%A4%EC%A0%95-%EA%B4%80%EB%A6%AC-%EC%9E%90%EB%8F%99%ED%99%94-:-%ED%8C%8C%EC%9D%BC-%ED%94%84%EB%A1%9C%EB%B9%84%EC%A0%80%EB%8B%9D-%ED%99%9C%EC%9A%A9)

* [🗂️ Loki를 통한 실시간 로그 분석 및 시각화](https://github.com/pickple-ecommerce/backend/wiki/%F0%9F%97%82%EF%B8%8F-Loki%EB%A5%BC-%ED%86%B5%ED%95%9C-%EC%8B%A4%EC%8B%9C%EA%B0%84-%EB%A1%9C%EA%B7%B8-%EB%B6%84%EC%84%9D-%EB%B0%8F-%EC%8B%9C%EA%B0%81%ED%99%94)

* [ 🎯 배송 데이터 임시 저장소로 Redis를 사용한 이유](https://github.com/pickple-ecommerce/backend/wiki/%F0%9F%8E%AF-%EB%B0%B0%EC%86%A1-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EC%9E%84%EC%8B%9C-%EC%A0%80%EC%9E%A5%EC%86%8C%EB%A1%9C-Redis%EB%A5%BC-%EC%82%AC%EC%9A%A9%ED%95%9C-%EC%9D%B4%EC%9C%A0)

* [🗃️ 배송 도메인에 적합한 DB 선택: RDBMS vs NoSQL](https://github.com/pickple-ecommerce/backend/wiki/%F0%9F%97%83%EF%B8%8F-%EB%B0%B0%EC%86%A1-%EB%8F%84%EB%A9%94%EC%9D%B8%EC%97%90-%EC%A0%81%ED%95%A9%ED%95%9C-DB-%EC%84%A0%ED%83%9D:-RDBMS-vs-NoSQL)

* [🎬 CI/CD 툴, Jenkins? Github Actions?](https://github.com/pickple-ecommerce/backend/wiki/%F0%9F%8E%AC-CI-CD-%ED%88%B4,-Jenkins%3F-Github-Actions%3F)

# 🚧 트러블 슈팅

## Backend

* [📦 재고의 총 갯수보다 주문이 더 생성되는 ‘분산락 갱신 유실’ 문제 해결](https://github.com/pickple-ecommerce/backend/wiki/%F0%9F%93%A6-%EC%9E%AC%EA%B3%A0%EC%9D%98-%EC%B4%9D-%EA%B0%AF%EC%88%98%EB%B3%B4%EB%8B%A4-%EC%A3%BC%EB%AC%B8%EC%9D%B4-%EB%8D%94-%EC%83%9D%EC%84%B1%EB%90%98%EB%8A%94-%E2%80%98%EB%B6%84%EC%82%B0%EB%9D%BD-%EA%B0%B1%EC%8B%A0-%EC%9C%A0%EC%8B%A4%E2%80%99-%EB%AC%B8%EC%A0%9C-%ED%95%B4%EA%B2%B0)

* [🧩 Redis Replication, Sentinel을 통한 분산 처리 및 auto-failover](https://github.com/pickple-ecommerce/backend/wiki/%F0%9F%A7%A9-Redis-Replication,-Sentinel%EC%9D%84-%ED%86%B5%ED%95%9C-%EB%B6%84%EC%82%B0-%EC%B2%98%EB%A6%AC-%EB%B0%8F-auto%E2%80%90failover)

* [🔒 Kafka와 Spring의 트랜잭션 시점 차이로 인한 데이터 일관성 문제](https://github.com/pickple-ecommerce/backend/wiki/%F0%9F%94%92-Kafka%EC%99%80-Spring%EC%9D%98-%ED%8A%B8%EB%9E%9C%EC%9E%AD%EC%85%98-%EC%8B%9C%EC%A0%90-%EC%B0%A8%EC%9D%B4%EB%A1%9C-%EC%9D%B8%ED%95%9C-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EC%9D%BC%EA%B4%80%EC%84%B1-%EB%AC%B8%EC%A0%9C)

* [💼 Resilience4j를 활용한 회복탄력성 향상](https://github.com/pickple-ecommerce/backend/wiki/%F0%9F%92%BC-Resilience4j%EB%A5%BC-%ED%99%9C%EC%9A%A9%ED%95%9C-%ED%9A%8C%EB%B3%B5%ED%83%84%EB%A0%A5%EC%84%B1-%ED%96%A5%EC%83%81)

* [🎁 Kafka 직렬화/역직렬화 오류 해결](https://github.com/pickple-ecommerce/backend/wiki/%F0%9F%8E%81-Kafka-%EC%A7%81%EB%A0%AC%ED%99%94-%EC%97%AD%EC%A7%81%EB%A0%AC%ED%99%94-%EC%98%A4%EB%A5%98-%ED%95%B4%EA%B2%B0)

* [👁️‍🗨️ Apache Cassandra를 사용하면서 겪은 문제와 MongoDB 전환](https://github.com/pickple-ecommerce/backend/wiki/%F0%9F%91%81%EF%B8%8F%E2%80%8D%F0%9F%97%A8%EF%B8%8F-Apache-Cassandra%EB%A5%BC-%EC%82%AC%EC%9A%A9%ED%95%98%EB%A9%B4%EC%84%9C-%EA%B2%AA%EC%9D%80-%EB%AC%B8%EC%A0%9C%EC%99%80-MongoDB-%EC%A0%84%ED%99%98)

## DevOps

* [🚛 **CI:** Github Actions에서 **서비스 컨테이너** 구성](https://github.com/pickple-ecommerce/backend/wiki/%F0%9F%9A%9B-CI:-Github-Actions%EC%97%90%EC%84%9C-%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%BB%A8%ED%85%8C%EC%9D%B4%EB%84%88-%EA%B5%AC%EC%84%B1)

* [ 🎟️ CD: 각 서비스 별 Github Actions CD 워크플로우 분리](https://github.com/pickple-ecommerce/backend/wiki/%F0%9F%8E%9F%EF%B8%8F-CD:-%EA%B0%81-%EC%84%9C%EB%B9%84%EC%8A%A4-%EB%B3%84-Github-Actions-CD-%EC%9B%8C%ED%81%AC%ED%94%8C%EB%A1%9C%EC%9A%B0-%EB%B6%84%EB%A6%AC)

* [💬 INFRA: AWS 기반의 MSA 인프라 구성](https://github.com/pickple-ecommerce/backend/wiki/%F0%9F%92%AC-INFRA:-AWS-%EA%B8%B0%EB%B0%98%EC%9D%98-MSA-%EC%9D%B8%ED%94%84%EB%9D%BC-%EA%B5%AC%EC%84%B1)

* [🪄 CD: 서비스 별 환경 변수 관리 중앙화](https://github.com/pickple-ecommerce/backend/wiki/%F0%9F%AA%84-CD:-%EC%84%9C%EB%B9%84%EC%8A%A4-%EB%B3%84-%ED%99%98%EA%B2%BD-%EB%B3%80%EC%88%98-%EA%B4%80%EB%A6%AC-%EC%A4%91%EC%95%99%ED%99%94)
























