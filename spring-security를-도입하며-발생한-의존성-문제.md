**1) 문제정의**

- **문제**:
    
    /v3/api-docs로 요청이 들어올 때 `OpenApiWebMvcResource#openapiJson → JPA EntityManager` 경로에서 `java.lang.NoSuchMethodError`가 발생하며, 최종적으로 `Handler dispatch failed` 로그가 출력된다. 이로 인해 ExceptionHandler도 정상적으로 동작하지 않아 API 문서를 정상적으로 응답하지 못한다.
    
- **문제라고 생각한 이유**:
    
    Spring Security 의존성을 추가한 후 문제가 발생하기 시작했고, 스프링 웹 관련 라이브러리들이 서로 다른 버전으로 로딩되거나 클래스패스 충돌이 의심되었다. 특히 Spring Boot 3.x 및 Spring Security 6.x 환경에서 `springdoc-openapi` 버전 호환성이 맞지 않을 가능성이 높다고 판단했다.
    

---

**2) 해결과정**

- **의사결정 과정**:
    1. 에러 로그 분석을 통해 구체적으로 어느 메서드가 없는지(`NoSuchMethodError`) 확인.
    2. `springdoc-openapi`와 Spring Boot, Spring Security 간 버전 충돌 가능성 확인.
    3. 기존 구버전(springdoc 2.1.0 등)을 사용하는 대신, 최신 버전(2.8.5 이상)으로 업그레이드해야 한다는 결론 도출.
    4. 다중 모듈 환경에서 버전이 일관되게 적용되도록 rootProject의 `ext`(or `extra`)를 활용해 버전을 통일하기로 결정.
- **고려한 것**:
    - Spring Boot 3.x, Spring Security 6.x와의 호환성을 보장하는 `springdoc-openapi` 버전 확인.
    - 빌드 스크립트(Gradle)에서 전역 설정을 통해 하위 모듈에 동일 버전이 적용되도록 구조 설계.
    - 프로젝트 전체적인 영향을 최소화하고, API 문서 자동화 기능을 안정적으로 유지하는 방안 모색.

---

**3) 결과**

- **AS IS**:
    - `springdoc-openapi` 구버전(2.1.0 등)을 사용 중이었으며, Spring Boot 3.x와 Spring Security 6.x 환경에서 `/v3/api-docs` 요청 시 `NoSuchMethodError`로 인해 API 문서를 응답하지 못했다.
    - 최종적으로 `Handler dispatch failed` 에러가 발생하여 ExceptionHandler도 정상 동작하지 않는 상황이었다.
- **TO BE**:
    - `springdoc-openapi`를 2.8.5 이상으로 업그레이드하고, rootProject에 버전을 통합 관리하도록 설정함으로써 버전 충돌 문제 해결.
    - `/v3/api-docs` 요청 시 더 이상 예외가 발생하지 않으며, Spring Boot 3.x와 Spring Security 6.x 환경에서 API 문서를 정상적으로 확인할 수 있게 됨.
    - 결과적으로 시스템 안정성이 향상되고, API 문서 자동화 기능을 원활히 제공할 수 있게 되었다.