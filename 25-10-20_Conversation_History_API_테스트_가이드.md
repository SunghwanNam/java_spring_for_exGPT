# 📋 Conversation History API 테스트 가이드

## 🎯 **QA 직원을 위한 완전 가이드**

이 가이드는 프로젝트를 처음 접하는 QA 직원이 Swagger UI에서 API를 테스트할 수 있도록 작성되었습니다.

## 🌐 **Swagger UI 접속 방법**

1. **브라우저에서 다음 URL 접속:**
   ```
   http://localhost:8080/swagger-ui.html
   ```

2. **Swagger UI 화면이 로드되면:**
   - 왼쪽 메뉴에서 API 그룹들을 확인할 수 있습니다
   - 각 그룹을 클릭하면 해당 API 목록이 펼쳐집니다

## 🚨 **중요: 올바른 테스트 순서**

**개별 API 테스트로 500 에러**가 발생하는 이유는 **의존성 순서**를 지키지 않았기 때문입니다!

## ✅ **올바른 테스트 순서**

### **1단계: 로그인/인증 (필수!)**

#### **🔍 Swagger UI에서 찾는 방법:**
1. Swagger UI → **"인증 API"** 그룹 클릭
2. **"POST /api/auth/login"** API 찾기
3. API를 클릭하여 펼치기

#### **📝 테스트 단계:**
1. **"Try it out"** 버튼 클릭
2. **Request body** 섹션에 다음 JSON 입력:
```json
{
  "username": "21311729",
  "password": "21311729"
}
```
3. **"Execute"** 버튼 클릭
4. **Response** 섹션에서 결과 확인

#### **✅ 성공 응답 예시:**
```json
{
  "result": "success",
  "message": "로그인 성공",
  "data": {
    "user": "test_user",
    "sessionId": "ABC123...",
    "ipAddr": "192.168.1.100"
  }
}
```

#### **🚨 실패 시 확인사항:**
- Response Code가 200인지 확인
- result가 "success"인지 확인
- sessionId가 생성되었는지 확인

### **2단계: 세션 확인 (선택사항)**

#### **🔍 Swagger UI에서 찾는 방법:**
1. Swagger UI → **"인증 API"** 그룹 클릭
2. **"GET /api/auth/status"** API 찾기
3. API를 클릭하여 펼치기

#### **📝 테스트 단계:**
1. **"Try it out"** 버튼 클릭
2. **"Execute"** 버튼 클릭 (파라미터 없음)
3. Response에서 로그인 상태 확인

---

## 🎯 **3단계: Conversation History API 테스트**

이제 다음 API들을 안전하게 테스트할 수 있습니다:

### **L-041: 이전 대화 이력 조회**

#### **🔍 Swagger UI에서 찾는 방법:**
1. Swagger UI → **"Conversation History API"** 그룹 클릭
2. **"POST /api/chat/history/previous"** API 찾기
3. API를 클릭하여 펼치기

#### **📝 테스트 단계:**
1. **"Try it out"** 버튼 클릭
2. **Request body** 섹션에 다음 JSON 입력:
```json
{
  "cnvsIdtId": "USR_ID_20231026103000123456",
  "cnvsId": 1
}
```
3. **"Execute"** 버튼 클릭
4. **Response** 섹션에서 결과 확인

### **L-027: 대화 목록 조회**

#### **🔍 Swagger UI에서 찾는 방법:**
1. Swagger UI → **"Conversation History API"** 그룹 클릭
2. **"POST /api/chat/history/list"** API 찾기
3. API를 클릭하여 펼치기

#### **📝 테스트 단계:**
1. **"Try it out"** 버튼 클릭
2. **Request body** 섹션에 다음 JSON 입력:
```json
{
  "cnvsIdtId": "TEST_CNVS_001",
  "cnvsId": 1,
  "usrId": "21311729"
}
```
3. **"Execute"** 버튼 클릭
4. **Response** 섹션에서 결과 확인

### **L-028: 사용자 대화 조회**

#### **🔍 Swagger UI에서 찾는 방법:**
1. Swagger UI → **"Conversation History API"** 그룹 클릭
2. **"POST /api/chat/history/conversation"** API 찾기
3. API를 클릭하여 펼치기

#### **📝 테스트 단계:**
1. **"Try it out"** 버튼 클릭
2. **Request body** 섹션에 다음 JSON 입력:
```json
{
  "cnvsIdtId": "USR_ID_20231026103000123456",
  "cnvsId": 1,
  "usrId": "test_user"
}
```
3. **"Execute"** 버튼 클릭
4. **Response** 섹션에서 결과 확인

### **L-029: 참조 문서 조회**

#### **🔍 Swagger UI에서 찾는 방법:**
1. Swagger UI → **"Conversation History API"** 그룹 클릭
2. **"POST /api/chat/history/referenceDocuments"** API 찾기
3. API를 클릭하여 펼치기

#### **📝 테스트 단계:**
1. **"Try it out"** 버튼 클릭
2. **Request body** 섹션에 다음 JSON 입력:
```json
{
  "cnvsIdtId": "USR_ID_20231026103000123456",
  "cnvsId": 1,
  "usrId": "test_user"
}
```
3. **"Execute"** 버튼 클릭
4. **Response** 섹션에서 결과 확인

### **L-030: 추가 질의 조회**

#### **🔍 Swagger UI에서 찾는 방법:**
1. Swagger UI → **"Conversation History API"** 그룹 클릭
2. **"POST /api/chat/history/additionalQuestions"** API 찾기
3. API를 클릭하여 펼치기

#### **📝 테스트 단계:**
1. **"Try it out"** 버튼 클릭
2. **Request body** 섹션에 다음 JSON 입력:
```json
{
  "cnvsIdtId": "USR_ID_20231026103000123456",
  "cnvsId": 1,
  "usrId": "test_user"
}
```
3. **"Execute"** 버튼 클릭
4. **Response** 섹션에서 결과 확인

### **L-031: 업로드 파일 조회**

#### **🔍 Swagger UI에서 찾는 방법:**
1. Swagger UI → **"Conversation History API"** 그룹 클릭
2. **"POST /api/chat/history/uploadFiles"** API 찾기
3. API를 클릭하여 펼치기

#### **📝 테스트 단계:**
1. **"Try it out"** 버튼 클릭
2. **Request body** 섹션에 다음 JSON 입력:
```json
{
  "cnvsIdtId": "USR_ID_20231026103000123456",
  "cnvsId": 1,
  "usrId": "test_user"
}
```
3. **"Execute"** 버튼 클릭
4. **Response** 섹션에서 결과 확인

## 🔧 **수정된 내용**

### **1. page, size 파라미터 제거**
- `ConversationListRequestDto`에서 불필요한 `page`, `size` 필드 제거
- 상급자님이 의아해하신 부분 해결!

### **2. 세션 검증 추가**
- 모든 Conversation History API에 세션 검증 로직 추가
- 로그인하지 않은 상태에서 API 호출 시 **401 Unauthorized** 응답
- 명확한 에러 메시지 제공

### **3. 개선된 로깅**
- 각 API 호출 시 사용자 정보와 요청 내용 로깅
- 성공/실패 상황 명확히 기록

## 🚫 **잘못된 테스트 방법**

❌ **이렇게 하면 안됩니다:**
1. 바로 `/api/chat/history/previous` 호출
2. 세션 없이 API 테스트
3. 개별 API만 테스트

**결과:** 500 에러 또는 "세션이 만료되었습니다" 메시지

## ✅ **올바른 테스트 방법**

✅ **이렇게 해야 합니다:**
1. **먼저 로그인** (`/api/auth/login`)
2. **세션 확인** (선택사항)
3. **Conversation History API 테스트**

**결과:** 정상적인 200 응답

## 🎯 **QA 직원을 위한 추가 팁**

### **📋 테스트 체크리스트**
- [ ] 로그인 성공 (Response Code: 200, result: "success")
- [ ] 세션 확인 (선택사항)
- [ ] 각 Conversation History API 테스트
- [ ] 모든 API에서 200 응답 확인
- [ ] 에러 메시지가 명확한지 확인

### **🔍 API 그룹별 위치**
- **인증 API**: 로그인, 세션 관리
- **Conversation History API**: 대화 이력 관련 모든 API
- **Chat API**: 실시간 채팅 관련 API
- **File API**: 파일 업로드/삭제 관련 API

### **⚠️ 주의사항**
1. **반드시 로그인부터 시작**하세요
2. **세션이 만료되면** 다시 로그인해야 합니다
3. **Request body의 JSON 형식**을 정확히 입력하세요
4. **Execute 버튼을 누른 후** Response를 확인하세요

### **🚨 자주 발생하는 에러**
- **401 Unauthorized**: 로그인을 먼저 해주세요
- **400 Bad Request**: JSON 형식이나 필수 파라미터를 확인하세요
- **500 Internal Server Error**: 서버 로그를 확인하거나 개발자에게 문의하세요

## 💡 **상급자님께 설명드릴 내용**

1. **"500 에러 원인"**: 세션 없이 API를 직접 호출했기 때문
2. **"해결 방법"**: 로그인 → 세션 생성 → API 호출 순서로 테스트
3. **"page, size 제거"**: 불필요한 파라미터라서 제거했습니다
4. **"세션 검증 추가"**: 이제 로그인하지 않으면 명확한 에러 메시지 제공

이제 QA 직원이든 상급자님이든 올바른 순서로 테스트하시면 모든 API가 정상 작동할 것입니다! 🚀
