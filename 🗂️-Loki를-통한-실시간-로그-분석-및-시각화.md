- 🗂️ **Loki**를 통한 실시간 로그 분석 및 시각화
    
    ## 문제 상황
    
    문제 발생 시 원인 규명 및 시스템 모니터링을 위해 IDE의 콘솔창이 아닌 배포 후에 개발자가 로그를 확인 할 수 있는 방법을 마련해야 했습니다.
    
    ## 기술 선택지
    
    1. **Loki**
        
        <aside>
        
        **장점:**
        
        - 높은 확장성과 유연성
        - 강력한 쿼리 기능
        - Grafana와의 원활한 연동
        - 저렴한 운영 비용
        
        **단점:**
        
        - 아직 상대적으로 새로운 기술이라 커뮤니티가 작을 수 있음
        - 복잡한 환경에서는 설정이 어려울 수 있음
        </aside>
        
    2. **Elasticksearch (ELK Stack)**
        
        <aside>
        
        **장점:**
        
        - 오랜 기간 사용되어 안정적이고, 많은 커뮤니티 지원
        - 다양한 기능과 플러그인 제공
        - 복잡한 분석 및 검색 기능 지원
        
        **단점:**
        
        - 하드웨어 자원 소모가 크고, 운영 및 관리가 복잡함
        - 비용이 비쌀 수 있음
        </aside>
        
    3. **Fluentd**
        
        <aside>
        
        **장점:**
        
        - 유연한 플러그인 시스템
        - 다양한 출력 형식 지원
        - 커뮤니티 지원이 활발함
        
        **단점:**
        
        - 복잡한 설정이 필요할 수 있음
        - 단독으로 사용하기보다는 다른 시스템과 연동하여 사용하는 경우가 많음
        </aside>
        
    4. **Splunk**
        
        <aside>
        
        **장점:**
        
        - 강력한 분석 기능
        - 높은 보안 수준
        - 다양한 산업 분야에서 사용되는 검증된 솔루션
        
        **단점:**
        
        - 고가의 라이선스 비용
        - 복잡한 시스템 환경에 적합하며, 소규모 환경에서는 과도할 수 있음
        </aside>
        
    5. **Sumo Logic**
        
        <aside>
        
        **장점:**
        
        - 클라우드 기반으로 빠른 설치 및 사용 가능
        - 다양한 통합 기능 제공
        
        **단점:**
        
        - 비용이 비쌀 수 있음
        - 클라우드 환경에 종속적임
        </aside>
        
    
    ## 선택한 기술 및 과정
    
    이미 프로메테우스와 그라파나를 사용하여 모니터링 시스템을 구축해둔 상태이며 프로메테우스가 메트릭은 수집하지만 로그는 수집하지 않는 부분만 보완해주면 됨. 또한 그라파나와 연동되어 시각화를 할 수 있어야 함.
    
    **→ Loki 사용**
    
    loki-config.yml 작성 후 settings/grafana/loki 하위에 위치시킴.
    
    ```yaml
    auth_enabled: false
    
    server:
      http_listen_port: 3100
      grpc_listen_port: 9096
    
    common:
      instance_addr: 127.0.0.1
      path_prefix: /tmp/loki
      storage:
        filesystem:
          chunks_directory: /tmp/loki/chunks
          rules_directory: /tmp/loki/rules
      replication_factor: 1
      ring:
        kvstore:
          store: inmemory
    
    query_range:
      results_cache:
        cache:
          embedded_cache:
            enabled: true
            max_size_mb: 100
    
    schema_config:
      configs:
        - from: 2020-10-24
          store: tsdb
          object_store: filesystem
          schema: v13
          index:
            prefix: index_
            period: 24h
    ```
    
    docker-compose 파일 안에 볼륨 마운트 경로 지정
    
    ```yaml
    loki:
        image: grafana/loki:latest
        container_name: loki
        ports:
          - "${LOKI_PORT}:3100"
        volumes:
          - ../settings/grafana/loki/loki-config.yml:/etc/loki/local-config.yml
        command: -config.file=/etc/loki/local-config.yml
        restart: always
    ```
    
    Java가 Logback을 사용하기 때문에 loki-logback-appender 라이브러리를 사용하여 로그를 Loki로 직접 전송.
    
    ```xml
    <configuration>
        <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
            <encoder>
                <pattern>%d{yyyy-MM-dd'T'HH:mm:ss.SSSXXX} %level %thread --- [%X{instanceId}] %logger{36} : %msg%n</pattern>
            </encoder>
        </appender>
        <appender name="LOKI" class="com.github.loki4j.logback.Loki4jAppender">
            <http>
                <url>http://localhost:3100/loki/api/v1/push</url>
            </http>
            <format>
                <label>
                    <pattern>service=payment-service</pattern>
                </label>
                <message class="com.github.loki4j.logback.JsonLayout" />
            </format>
        </appender>
    
        <root level="INFO">
            <appender-ref ref="CONSOLE"/>
            <appender-ref ref="LOKI" />
        </root>
    </configuration>
    ```
    
    각 마이크로 서비스에 logback.xml을 생성해준다.
    
    Loki와 연결하고나면 모든 로그가 Loki로 전송되기 때문에 개발 시 매번 그라파나 UI에 접속해서 확인해야 하는 번거로움이 존재했습니다. 따라서 로그를 Loki에 전송하는 것과 콘솔 창에 출력하는 것 2가지로 나누어 동시에 확인 할 수 있도록 했습니다.