# SSO 운영 배포 가이드

## 목차
1. [현재 개발 환경 (로컬)](#1-현재-개발-환경-로컬)
2. [운영 배포 시 변경 사항](#2-운영-배포-시-변경-사항)
3. [배포 체크리스트](#3-배포-체크리스트)
4. [문제 해결](#4-문제-해결)

---

## 1. 현재 개발 환경 (로컬)

### 현재 상태
- SSO 비활성화 (`ds.ssoUse: false`)
- 기존 로그인 방식 사용
- MagicSSOFilter는 작동하지 않음 (통과만 함)

### 설정 파일
```yaml
# src/main/resources/application.yml
ds:
  ssoUse: false  # 개발 환경: SSO 비활성화
```

### 동작 방식
```
1. 사용자 접속 → http://localhost:20000/exGenBotDS/ai
2. 로그인 화면 표시
3. 아이디/비밀번호 입력
4. AuthController.login() 처리
5. 정상 작동 ✅
```

---

## 2. 운영 배포 시 변경 사항

### 변경할 파일: 딱 1개!

#### application.yml (또는 application-prd.yml)

**변경 전 (현재):**
```yaml
ds:
  ssoUse: false
```

**변경 후 (운영):**
```yaml
ds:
  ssoUse: true
```

**그게 끝입니다!**

---

## 3. 배포 체크리스트

### Step 1: 한국도로공사 담당자 확인 사항

운영 서버 배포 **전에** 한국도로공사 담당자에게 확인:

- [ ] Magic SSO Agent 설치 완료됨?
- [ ] Tomcat에 MagicSSOValve 설정됨?
- [ ] Request Attribute 이름 확인:
  - `SSO_ID` 맞는지?
  - `EMPNO` 맞는지?
  - `NAME` 맞는지?
  - `DEPT_CODE` 맞는지?

### Step 2: 배포 전 코드 변경

#### 2-1. application.yml 수정
```yaml
ds:
  ssoUse: true  # false → true 변경
```

#### 2-2. (선택) 프로파일별 설정

만약 프로파일 사용 중이라면:

**application-dev.yml (개발):**
```yaml
ds:
  ssoUse: false  # 개발: 기존 로그인
```

**application-prd.yml (운영):**
```yaml
ds:
  ssoUse: true   # 운영: SSO 사용
```

**실행 시:**
```bash
# 개발 환경
java -jar app.jar --spring.profiles.active=dev

# 운영 환경
java -jar app.jar --spring.profiles.active=prd
```

### Step 3: 빌드 및 배포

```bash
# 1. 빌드
./mvnw clean package

# 2. WAR 파일 확인
ls -lh target/*.war

# 3. 배포
# (한국도로공사 서버에 WAR 파일 배포)
```

### Step 4: 배포 후 확인

#### 4-1. 로그 확인

서버 로그에서 다음 메시지 확인:

**성공 시:**
```
[Magic SSO Filter] 초기화 완료 - ssoUse: true
[Magic SSO Filter] SSO 활성화 상태 - Magic SSO Agent 연동 대기
...
[Magic SSO Filter] SSO 인증 완료 - 사번: 21311729, 이름: 홍길동, 부서: D001, 세션ID: xxx
```

**실패 시:**
```
[Magic SSO Filter] SSO 처리 중 오류 발생: ...
```

#### 4-2. 기능 테스트

1. 한국도로공사 포털 로그인
2. 우리 시스템 링크 클릭
3. 로그인 화면 없이 바로 메인 화면 나오는지 확인
4. 사용자 정보 정상 표시되는지 확인

---

## 4. 문제 해결

### 문제 1: SSO 로그인 안 됨

**증상:**
- 한국도로공사 포털에서 링크 클릭해도 로그인 화면 나옴

**원인:**
- Magic SSO Agent 미설치
- Request Attribute 이름 불일치

**해결:**
1. 로그 확인:
   ```
   [Magic SSO Filter] SSO 인증 완료 - ...
   ```
   이 로그 없으면 Magic SSO Agent 문제

2. Request Attribute 확인:
   `MagicSSOFilter.java`에 디버그 로그 추가:
   ```java
   log.info("SSO_ID: {}", request.getAttribute("SSO_ID"));
   log.info("EMPNO: {}", request.getAttribute("EMPNO"));
   log.info("NAME: {}", request.getAttribute("NAME"));
   ```

3. 한국도로공사 담당자에게 연락

### 문제 2: Request Attribute 이름이 다름

**증상:**
- Magic SSO Agent는 설치됨
- 하지만 SSO 로그인 안 됨

**원인:**
- Request Attribute 이름이 문서와 다를 수 있음
- 예: `SSO_ID` 대신 `USER_ID` 사용

**해결:**
1. 실제 Attribute 이름 확인 (한국도로공사 담당자)
2. `MagicSSOFilter.java` 수정:
   ```java
   // 수정 전
   Object ssoIdAttr = request.getAttribute("SSO_ID");

   // 수정 후 (예시)
   Object ssoIdAttr = request.getAttribute("USER_ID");
   ```

### 문제 3: 토큰 형식 불일치

**증상:**
- SSO 로그인은 되는데 사용자 정보 조회 실패

**원인:**
- SSOToken 파싱 시 필드명 불일치

**해결:**
1. `SSOService.java` 확인:
   ```java
   String empCode = token.getProperty("EMPCODE");
   ```
2. 실제 토큰 필드명 확인
3. 필드명 수정

---

## 5. 롤백 방법 (긴급 시)

운영 배포 후 문제 발생 시 즉시 롤백:

### 방법 1: 설정 파일만 변경 (가장 빠름)

```yaml
# application.yml
ds:
  ssoUse: false  # true → false 변경
```

서버 재시작 → 기존 로그인 방식으로 복구

### 방법 2: 이전 버전으로 롤백

이전 WAR 파일로 교체 후 재시작

---

## 6. 요약

### 개발 환경 (지금)
```yaml
ds.ssoUse: false
→ 기존 로그인 사용
→ MagicSSOFilter 작동 안 함
```

### 운영 환경 (배포 시)
```yaml
ds.ssoUse: true
→ SSO 자동 로그인
→ MagicSSOFilter 작동
```

### 변경 파일
- **application.yml 단 1줄만 변경!**
- 코드 수정 없음!

---

## 7. 담당자 연락처

배포 시 문제 발생하면 연락:

- 한국도로공사 SSO 담당자: (확인 필요)
- 우리 팀: (본인 연락처)

---

**작성일**: 2025-11-07
**작성자**: DataStreams
