## 이슈 상황

spring 3.3.4, QueryDSL로 상품 검색 API를 만들다가 처음 보는 **WARN** 로그를 발견했습니다.

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/83c75a39-3aba-4ba4-a792-7aefe4b07895/ac75716d-84e5-4f62-9489-b5a6dff6c535/image.png)

```java
2024-10-06T20:38:53.327+09:00  WARN 36852 --- [user-service] [io-19093-exec-1] ration$PageModule$WarningLoggingModifier : Serializing PageImpl instances as-is is not supported, meaning that there is no guarantee about the stability of the resulting JSON structure!
	For a stable JSON structure, please use Spring Data's PagedModel (globally via @EnableSpringDataWebSupport(pageSerializationMode = VIA_DTO))
	or Spring HATEOAS and Spring Data's PagedResourcesAssembler as documented in https://docs.spring.io/spring-data/commons/reference/repositories/core-extensions.html#core.web.pageables.

```

## 원인 분석

구글링해보니 Spring Data 직렬화 경고 로그였습니다.

- 이 로그 메시지는 Spring Data의 `PageImpl` 인스턴스를 직접 JSON으로 직렬화할 때 불안정한 JSON 구조가 생성될 수 있음을 나타내는 로그입니다.
- 더 파보니 Page 인터페이스의 직렬화 문제 때문에 새로 들어온 스펙이라고 합니다.
    - (일관된 결과를 위해 `PagedModel`을 사용하는 것이 권장된다는 내용)
- **로그 주요 내용**
    - 경고 유형: 이 경고는 애플리케이션이 `PageImpl` 객체를 직접 JSON으로 직렬화하려 할 때 생성됩니다.
    - 안정성 문제: `PageImpl` 직렬화의 결과로 생성된 JSON 구조는 안정성이 보장되지 않으며, 기본 코드의 변경이 API 소비자에게 영향을 미칠 수 있습니다.

당장 기능이 돌아가는 것에는 문제는 없으나, 권장사항을 따라보고 어떻게 JSON 구조가 바뀌는지 궁금하여 리팩토링을 진행했습니다.

## 기술 선택지

1. **`PagedModel` 사용**
    - `Page` 인스턴스를 `PagedModel`로 감싸서 안정적인 JSON 구조를 보장하는 방법
        
        ```java
        // 예시 코드
        @GetMapping("/page")
        PagedModel<?> page(Pageable pageable) {
            return new PagedModel<>(repository.findAll(pageable));
        }
        ```
        
2. **전역 페이지 직렬화 활성화**
    - 설정 구성 클래스에 아래 코드를 추가:
        
        ```java
        @EnableSpringDataWebSupport(pageSerializationMode = VIA_DTO)
        class QueryDslConfig{
            // 구성 코드
        }
        ```
        
    

## 선택한 기술 및 결과

더 알아보니 1번은 이것저것 추가해줘야 할 것들이 있어 비교적 더 간단한 2번으로 결정했습니다.

```java
@Component
@EnableSpringDataWebSupport(pageSerializationMode = EnableSpringDataWebSupport.PageSerializationMode.VIA_DTO)
public class QueryDslConfig {
    @Bean
    JPAQueryFactory jpaQueryFactory(EntityManager em){
        return new JPAQueryFactory(em);
    }
}
```

**주의사항**

- `VIA_DTO`는 `EnableSpringDataWebSupport.PageSerializationMode`의 상수이므로, 이를 사용하기 위해 `EnableSpringDataWebSupport` 클래스를 import 할 때, `VIA_DTO`를 명시적으로 사용해야 함
- `VIA_DTO`를 사용하기 위해서는 Spring Data의 버전이 지원하는지 확인. (최신 버전에서 지원됨)

### 적용 전/후 비교

(똑같은 검색 조건으로 검색)

- 적용 전
    
    ```java
    {
        "status": "OK",
        "message": "유저 검색 성공",
        "data": {
            "content": [
                {
                    "userId": null,
                    "username": "user1111",
                    "nickname": "jinzza",
                    "email": "jzza@naver.com",
                    "role": "USER"
                },
                {
                    "userId": null,
                    "username": "user2222",
                    "nickname": "jinzzay",
                    "email": "jzzaa@naver.com",
                    "role": "USER"
                }
            ],
            "pageable": {
                "pageNumber": 0,
                "pageSize": 10,
                "sort": [],
                "offset": 0,
                "paged": true,
                "unpaged": false
            },
            "last": true,
            "totalElements": 2,
            "totalPages": 1,
            "size": 10,
            "number": 0,
            "sort": [],
            "first": true,
            "numberOfElements": 2,
            "empty": false
        }
    }
    ```
    
- 적용 후
    
    ```java
    {
        "status": "OK",
        "message": "유저 검색 성공",
        "data": {
            "content": [
                {
                    "userId": null,
                    "username": "user1111",
                    "nickname": "jinzza",
                    "email": "jzza@naver.com",
                    "role": "USER"
                },
                {
                    "userId": null,
                    "username": "user2222",
                    "nickname": "jinzzay",
                    "email": "jzzaa@naver.com",
                    "role": "USER"
                }
            ],
            "page": {
                "size": 10,
                "number": 0,
                "totalElements": 2,
                "totalPages": 1
            }
        }
    }
    ```
    
- json 응답 형식이 변경됐음을 알 수 있었습니다.

### **어떻게 달라졌나?**

1. `pageable` -> `page`:
    - 이전에는 페이지 정보를 `pageable` 키 아래에 포함시켰다면, 이제는 `page`라는 키로 변환되어 더 명확하게 페이지 정보를 나타낸다. 이는 가독성을 높여 주며, 페이지 정보를 더 직관적으로 이해할 수 있게 만들었습니다.
2. 불필요한 속성 제거:
    - 이전 JSON에서는 `pageable` 객체 안에 여러 속성이 포함되어 있었습니다. 예를 들어,  `pageNumber`,  `offset`,  `paged`,  `unpaged`,  `last`,  `first`,  `numberOfElements`, `empty` 등이 포함되어 있었는데, 이는 사실 페이지 정보를 이해하는 데는 필요하지 않았습니다.
    - 이후 JSON에서는 필수적인 정보만 남겨두어, 페이지 관련 정보가 비교적 간결해졌습니다. `size`, `number`, `totalElements`, `totalPages`만 포함되어 있어 한눈에 필요한 정보만 확인할 수 있습니다.
3. 가독성 향상:
    - 무엇보다 전체적으로 JSON 구조가 간단해져서 가독성이 좋아졌습니다. 페이지 정보가 `page` 객체로 그룹화되어 있어서, 필요한 정보를 쉽게 찾을 수 있게 됐습니다.

## 결론

이렇게 변경함으로써 API 응답의 가독성을 높이고, 클라이언트 쪽에서 페이지 정보를 처리할 때 더 용이하게 만들게 되어서 구현 방법이 간단하기도 하고 결과 차이도 만족스러웠기 때문에 시도할 가치가 있었던 의사 결정이었습니다.