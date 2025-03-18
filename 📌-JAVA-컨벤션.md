# JAVA 코딩 컨벤션 &네이밍 규칙

# JAVA 코딩 컨벤션

## 객체 지향 생활 체조 원칙
1. else 예약어를 쓰지 않는다.
2. 모든 엔티티를 작게 유지한다.
3. 게터/세터/프로퍼티를 쓰지 않는다

---
# 네이밍 규칙 

### **1. 패키지명 (소문자, 점(.)으로 구분)**

✅ **규칙:**

- 모든 문자는 **소문자** 사용
- 점(`.`)으로 계층 구조 표현
- 프로젝트 도메인을 기반으로 네이밍

✅ **예제:**

```java
com.companyname.projectname.controller
com.companyname.projectname.service
com.companyname.projectname.repository
```

❌ **지양하는 방식:**

```java
com.CompanyName.ProjectName.Controller  // 대문자 사용 ❌
com.companyname.projectName.Service     // 중간 대문자 사용 ❌
```

---

### **2. 클래스명 (PascalCase)**

✅ **규칙:**

- 첫 글자는 **대문자** 사용
- 각 단어는 **PascalCase** 적용
- 명사 사용 (Manager, Service, Controller 등)

✅ **예제:**

```java
public class UserService { ... }
public class OrderController { ... }
public class JwtTokenUtil { ... }
```

❌ **지양하는 방식:**

```java
public class userService { ... }  // 소문자로 시작 ❌
public class Order_controller { ... }  // 언더스코어 사용 ❌
```

---

### **3. 인터페이스명 (PascalCase, -able / I 접두어 금지)**

✅ **규칙:**

- `PascalCase` 적용
- `able`, `er` 같은 접미사 사용 가능 (하지만 남용 금지)

✅ **예제:**

```java
public interface UserRepository { ... }
public interface Convertible { ... }
```

❌ **지양하는 방식:**

```java
public interface IUserService { ... }  // I 접두어 사용 ❌
public interface user_repository { ... }  // 소문자로 시작 ❌
```

---

### **4. 메서드명 (camelCase)**

✅ **규칙:**

- 동사로 시작
- `camelCase` 적용 (첫 글자는 소문자)
- get/set/is 형태의 네이밍 사용

✅ **예제:**

```java
public String getUserName() { ... }
public void sendEmailNotification() { ... }
public boolean isAvailable() { ... }
```

❌ **지양하는 방식:**

```java
public void SendEmailNotification() { ... }  // 대문자로 시작 ❌
public void send_email_notification() { ... }  // 언더스코어 사용 ❌
```

**Controller**

- 조회 요청 : find~() 쓰기 요청 : create~() 삭제 요청 : delete~() 수정 요청 : update~()

**DTO**

- 요청 DTO : ~Request 응답 DTO : ~Response

**Service**

- 조회 메서드는 맨 아래에 위치한다. 조회 요청 : find~() 쓰기 요청 : create~() 삭제 요청 : delete~() 수정 요청 : update~()

---

### **5. 변수명 (camelCase)**

✅ **규칙:**

- `camelCase` 적용 (첫 글자는 소문자)
- 명확한 의미 전달
- Boolean 변수는 `is` 또는 `has` 접두사 사용

✅ **예제:**

```java
String userName;
int maxRetryCount;
boolean isLoggedIn;
```

❌ **지양하는 방식:**

```java
String UserName;  // 대문자로 시작 ❌
int max_retry_count;  // 언더스코어 사용 ❌
boolean loggedIn;  // is 접두사 없이 사용 ❌
```

---

### **6. 상수명 (UPPER_SNAKE_CASE)**

✅ **규칙:**

- 모든 글자는 **대문자**
- 단어 사이 **언더스코어 (`_`) 사용**
- `static final` 키워드 사용

✅ **예제:**

```java
public static final int MAX_RETRY_COUNT = 5;
public static final String API_KEY = "abcdef";
```

❌ **지양하는 방식:**

```java
public static final int MaxRetryCount = 5;  // PascalCase 사용 ❌
public static final String apikey = "abcdef";  // 소문자로 작성 ❌
```

---

### **7. 열거형 (PascalCase, 상수는 UPPER_SNAKE_CASE)**

✅ **규칙:**

- `enum` 자체는 **PascalCase**
- 상수 값은 **UPPER_SNAKE_CASE**

✅ **예제:**

```java
public enum OrderStatus {
    PENDING,
    SHIPPED,
    DELIVERED,
    CANCELLED;
}
```

❌ **지양하는 방식:**

```java
public enum orderStatus { ... }  // 소문자로 시작 ❌
public enum OrderStatus {
    pending, shipped, delivered  // 소문자로 작성 ❌
}
```

---

### **8. 데이터베이스 엔터티 필드 (snake_case, 소문자)**

✅ **규칙:**

- **소문자 + 언더스코어(`_`) 사용**
- 테이블명: 복수형 (`users`, `orders`)
- 컬럼명: 단수형 (`user_id`, `created_at`)

✅ **예제:**

```sql
REATE TABLE users (
    user_id BIGINT PRIMARY KEY,
    user_name VARCHAR(50) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

❌ **지양하는 방식:**

```sql
REATE TABLE Users ( ... );  -- 대문자 테이블명 ❌
CREATE TABLE user ( ... );  -- 단수형 테이블명 ❌
CREATE TABLE users (
    userId BIGINT PRIMARY KEY,  -- camelCase 사용 ❌
    CreatedAt TIMESTAMP  -- PascalCase 사용 ❌
);
```

---

### **9. DTO, VO, Entity 네이밍 규칙**

✅ **규칙:**

- DTO: `PascalCase + DTO`
- VO: `PascalCase + VO`
- Entity: 단순 명사형 (`User`, `Order`)

✅ **예제:**

```java
public class UserDto { ... }  // DTO
public class OrderVO { ... }  // VO
public class User { ... }  // Entity
```

❌ **지양하는 방식:**

```java
public class UserDTO { ... }  // DTO를 대문자로 표기 ❌
public class userVO { ... }  // 소문자로 시작 ❌
```

## 10. 단위 테스트 컨벤션

**✅ 네이밍 규칙:** 

1. 테스트 메서드명을 한글로 작성한다.
2. 예외케이스에 대한 테스트 메서드 네이밍은 ~ 하면 예외가 발생한다.로을 통일한다.
3. 생성로직에 대한 테스트 메서드 명은 ~ 생성한다.로 통일한다.
4. 테스트 클래스의 빈 주입은 필드 주입을 사용한다.
5. given, when, then 주석을 명시적으로 붙인다. 생략하지 않는다. given, when, then 절을 나누기 곤란한 경우 given, when & then 과 같이 & 으로 합쳐 작성한다.

```jsx
@SpringBootTest
class MemberServiceTest {

    @Autowired
    private MemberService memberService;

    @Test
    void 잘못된_이메일이면_예외가_발생한다() {
        // given
        final String invalidEmail = "invalid-email";
        final String password = "password123";

        // when & then
        assertThatThrownBy(() -> memberService.register(invalidEmail, password))
            .isInstanceOf(InvalidEmailFormatException.class);
    }
}

```
