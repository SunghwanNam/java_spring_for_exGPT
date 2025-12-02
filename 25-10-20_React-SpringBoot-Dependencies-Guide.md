# React + Spring Boot 의존성 선택 가이드

## 🎯 **시나리오별 Dependencies 선택**

### **시나리오 A: 완전 분리형 (추천)**
**React**: 별도 서버, **Spring Boot**: API 서버만

**Spring Boot Dependencies:**
```
✅ Spring Web                    # REST API
✅ Spring Data JPA              # 데이터베이스
✅ PostgreSQL Driver            # EDB 연결
✅ Validation                   # 입력 검증
✅ Spring Boot DevTools         # 개발 도구
✅ Spring Security              # JWT 인증
✅ Spring Boot Actuator         # 모니터링

❌ Thymeleaf                    # 불필요 (React가 UI 담당)
❌ Spring Boot Starter Web      # 이미 Spring Web에 포함
```

**추가 Maven Dependencies:**
```xml
<!-- JWT 처리 -->
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-api</artifactId>
    <version>0.11.5</version>
</dependency>

<!-- CORS 처리 -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>

<!-- HTTP Client (FastAPI 연동) -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-webflux</artifactId>
</dependency>
```

---

### **시나리오 B: Spring Boot에 React 포함**
**React**: build 파일을 Spring Boot에 배치

**Spring Boot Dependencies:**
```
✅ Spring Web                    # REST API + 정적 파일 서빙
✅ Spring Data JPA              # 데이터베이스
✅ PostgreSQL Driver            # EDB 연결
✅ Validation                   # 입력 검증
✅ Spring Boot DevTools         # 개발 도구
✅ Spring Security              # 인증
✅ Thymeleaf                    # 필요 시 (관리자 페이지 등)

⭕ Spring Boot Actuator         # 선택사항
```

**Maven 설정 추가:**
```xml
<!-- Frontend Maven Plugin -->
<plugin>
    <groupId>com.github.eirslett</groupId>
    <artifactId>frontend-maven-plugin</artifactId>
    <version>1.12.1</version>
    <executions>
        <execution>
            <goals>
                <goal>install-node-and-npm</goal>
                <goal>npm</goal>
            </goals>
        </execution>
    </executions>
</plugin>
```

---

## 🔧 **설정 파일 예시**

### **A. 완전 분리형 - application.yml**
```yaml
server:
  port: 8080
  servlet:
    context-path: /api  # API 전용

spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/AGENAI
    username: ${DB_USERNAME}
    password: ${DB_PASSWORD}
    driver-class-name: org.postgresql.Driver

# CORS 설정 (React 앱용)
cors:
  allowed-origins: 
    - http://localhost:3000    # React 개발 서버
    - https://your-react-domain.com
  allowed-methods: 
    - GET
    - POST
    - PUT
    - DELETE
    - OPTIONS
  allowed-headers: "*"
  allow-credentials: true

# JWT 설정
jwt:
  secret: ${JWT_SECRET}
  expiration: 86400000  # 24시간
```

### **B. Spring Boot 포함형 - application.yml**
```yaml
server:
  port: 8080

spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/AGENAI
    username: ${DB_USERNAME}
    password: ${DB_PASSWORD}
    driver-class-name: org.postgresql.Driver
    
  # 정적 리소스 설정
  web:
    resources:
      static-locations: 
        - classpath:/static/
        - classpath:/public/
        - file:src/main/resources/static/react/  # React 빌드 파일
```

---

## 🚀 **추천 방식: 시나리오 A (완전 분리)**

### **장점:**
- **개발 독립성**: 프론트/백엔드 팀이 독립적으로 개발
- **배포 유연성**: 각각 다른 서버에 배포 가능
- **성능**: React는 CDN, API는 로드밸런서 가능
- **확장성**: 마이크로서비스 아키텍처로 발전 가능

### **개발 프로세스:**
```
1. Spring Boot: API 서버 (포트 8080)
   - REST API 제공
   - JWT 인증
   - 데이터베이스 연동

2. React: 프론트엔드 (포트 3000)
   - UI/UX 담당
   - API 호출
   - 상태 관리

3. 개발 시: 
   - Spring Boot: localhost:8080
   - React: localhost:3000
   - CORS 설정으로 통신

4. 운영 시:
   - Spring Boot: api.yourdomain.com
   - React: yourdomain.com
```

---

## 📋 **프론트엔드 팀 확인 체크리스트**

**질문 목록:**
- [ ] React 앱 배포 방식은? (분리 vs 포함)
- [ ] API 통신 방식은? (REST vs GraphQL)
- [ ] 실시간 통신 필요? (WebSocket vs SSE)
- [ ] 인증 방식은? (JWT vs Session)
- [ ] 파일 업로드 방식은? (FormData vs Base64)
- [ ] 개발 환경 포트는? (React: 3000, API: 8080?)

**확인 후 선택:**
```
완전 분리형 → 시나리오 A Dependencies
Spring Boot 포함 → 시나리오 B Dependencies
```

