## 문제 상황: CI에서 Gradle Build 테스트만 수행

기존 CI에서는 `./gradlew build -x test` 명령만 수행했습니다. 이는 Gradle의 테스트 작업이 데이터베이스, Kafka, Redis 등 외부 시스템에 의존하기 때문에, 해당 시스템이 실행되지 않으면 테스트가 실패했기 때문입니다.

하지만 서비스가 많아지면서 **로컬에서의 통합 테스트가 점점 어려워졌고**, 그 결과 문제를 인지하지 못한 채 Pull Request가 Merge되는 경우가 발생했습니다.

## 해결 방안: Github Actions의 서비스 컨테이너로 테스트 환경 구성하기

![image](https://github.com/user-attachments/assets/902e9759-8c67-4bc3-9ce4-28a420e00fb6)


GitHub Actions는 **서비스 컨테이너**를 지원하여, CI 파이프라인에서 외부 서비스에 대한 의존성을 해결할 수 있습니다.

이를 활용해 기존에 단순히 `build`만 수행하던 CI 프로세스를 개선했습니다. 

데이터베이스, Kafka, Redis 등의 필요한 서비스 컨테이너를 미리 구성하고, 테스트 환경을 완비한 상태에서 Spring 서버를 직접 구동하여 통합 테스트까지 실행하도록 Task를 추가했습니다. 

이로 인해 CI 단계에서 보다 신뢰성 있는 통합 테스트가 가능해졌습니다.