# Refresh Token 동시성 문제 해결 트러블 슈팅

JWT 토큰을 활용하여 인증/인가 구조를 설계하고, 토큰 탈취 위험을 방지하기 위해 Access Token을 짧은 TTL로 설정하고 Redis에 저장한 Refresh Token으로 회전하는 구조에서 동시성 문제를 해결하는 과정을 기록한 문서입니다.

---

### 인증과 인가의 차이점은 무엇인가?

> 인증과 인가는 함께 등장하지만 확인하는 대상이 다르다.

인증(Authentication)은 요청을 보낸 사용자가 누구인지 확인하는 과정이다. 로그인으로 사용자를 확인한 뒤 서비스용 토큰을 발급한다.
이후 요청에서는 Access Token을 검증하고, 회원 정보를 조회해 인증 정보를 구성한다.

인가(Authorization)는 확인된 사용자가 해당 작업을 수행할 수 있는지 판단하는 과정이다. 로그인한 회원이어도 관리자 기능에 접근하거나 다른 사람의 게시글을 삭제할 권한이 자동으로 생기지 않는다.

예를들어, 게시글 삭제 요청에서는 다음 두 질문을 나눠 봐야 한다.
1. 이 요청을 보낸 회원은 누구인가?
2. 이 회원에게 해당 게시글을 삭제할 권한이 있는가?

`JwtAuthenticationFilter`는 토큰을 검증하고 회원의 존재 여부와 탈퇴 상태를 확인해 인증 정보를 구성한다.
URL별 역할 제한은 Spring Security Config에서, 작성자 여부처럼 개별 데이터에 대한 권한은 해당 기능의 로직에서 판단한다.

따라서 JWT가 유효하다는 사실만으로 모든 API 호출을 허용하지 않는다.

---

### JWT Token은 무엇인가?

JWT(JSON Web Token)는 사용자 식별자나 만료 시각 같은 정보를 클레임이라는 `Key-Value` 형식으로 구성된 토큰 형식이다.
아래와 같이 점으로 구분되는 세 부분을 가진 서명된 JWT를 사용한다.
``` text
Header.Payload.Signature
```

`Header`에는 서명 알고리즘 정보, `Payload`에는 클레임이 들어간다. `Signature`는 토큰이 변조됐는지 검증하는데 사용된다.
JWTService는 HS256으로 서명하며 토큰 종류에 따라 아래 정보를 넣는다.

클레임 | Access Token | Refresh Token |
| --- | --- | --- |
| `sub` | 회원 ID | 회원 ID |
| `iat`, `exp` | 발급, 만료 시각 | 발급, 만료 시각 |
| `role` | 역할 정보 | X |
| `deviceId` | X | 세션을 구분하는 식별자 |
| `jti` | X | 발급마다 생성하는 UUID|

여기서 서명과 암호화를 구분해야한다. 서비스가 사용하는 서명된 JWT의 Payload는 암호문이 아니어서 내용을 읽을 수 있다. 비밀번호나 외부 서비스의 비밀 키처럼 노출되면 안되는 정보는 담으면 안된다. 

Refresh Token에 넣는 `jti`도 회전에 필요하다. 같은 회원, 기기에 대해 짧은 간격으로 토큰을 발급하더라도, 발급마다 다른 값을 갖게하기 위함이다.

또한 JWT를 사용한다고 서버의 상태 조회가 모두 사라지는 것은 아니다. 현재 서비스는 Access Token 인증 과정에서 회원을 DB로 조회하고, Refresh Token 재발급 과정에서는 Redis의 현재 토큰과 비교한다. 토큰의 서명, 만료 검증과 회원, 세션 상태 확인을 함께 사용하는 구조이다.

---

### Token을 Access Token과 Refresh Token으로 나눈 이유

로그인 유지에 토큰 하나만 사용하면 유효기간을 정하는데 어려움이 있었다. 짧으면 로그인이 자주 풀리고, 길면 유출된 토큰으로 API를 호출할 수 있는 시간이 늘어나기 때문이다.

그래서 두 토큰을 나누는 구조를 선택했다. 
Access Token과 Refresh Token으로 나누면 API 접근과 로그인 유지에 서로 다른 수명을 적용할 수 있다.

구분 | Access Token | Refresh Token |
| --- | --- | --- |
| 용도 | 일반 API 접근 | 새 토큰 발급 요청 |
| 유효기간 설계 | 상대적으로 짧게 | 상대적으로 길게 |
| 서버의 관리 방식 | JWT 검증 후 회원 상태 확인 | JWT 검증 후 Redis의 저장값 확인 |
| 유출 시 주요 영향 | 만료 전까지 API 접근 가능 | 새 Access Token을 계속 발급받을 위험 |

Access Token을 짧게 유지하면서 Refresh Token으로 로그인 상태를 이어가는 방식은 Access Token 유출의 영향을 줄일 수 있다.
대신 Refresh Token은 새 접근 권한을 얻을 수 있는 자격이므로 더욱 신중하게 관리해야 했다.

유효기간은 JWT_EXPIRATION, JWT_REFRESH_EXPIRATION 환경 변수로 주입하는 구조로 선택했다.
환경에 따라 만료 시간을 다르게 하여, 팀의 개발 편의성을 높일 수 있었다.

짧은 TTL이나 토큰 회전은 탈취 자체를 막는 장치가 아니다. 유출됐을 때 해커가 사용할 수 있는 시간을 줄이고, 이미 소비된 토큰이 다시 등장하는 상황을 대응하기 위한 장치다.

---

### Access Token과 Refresh Token 저장 방식 설계와 그 이유

저장 방식을 설명할 때는 `클라이언트가 보관하는 토큰`과 `서버가 유효성을 판단하기 위해 저장하는 상태`를 나눠야한다.
Refresh Token을 Redis에 저장하더라도, 클라이언트 역시 재발급 요청에 사용할 토큰을 가지고 있어야한다.

클라이언트에는 웹과 앱에 맞는 방식으로 전달한다.

서비스에 토큰 전달 방식은 아래와 같다.

대상 | Access Token | Refresh Token |
| --- | --- | --- |
| 웹 | 응답 본문(Body)으로 전달 | `refreshToken`이라는 HttpOnly 쿠키로 전달 |
| 앱 | 응답 본문(Body)으로 전달 | 응답 본문(Body)으로 전달, 재발급 시 `X-Refresh-Token` 헤더로 수신 |

일반 API 요청의 Access Token은 Authorization: `Bearer <token>` 헤더로 받는다.
웹의 Refresh Token은 프론트엔드 JavaScript가 직접 읽는 대신 브라우저의 쿠키 전송으로 전달한다.

HttpOnly는 JavaScript를 통한 쿠키 값 접근을 제한해 토큰의 직접적인 유출 경로를 줄일 수 있다.
다만 악성 스크립트의 요청 실행까지 차단하지는 않으므로 XSS 공격 전체를 막을 수 있다고 볼 수는 없다.
`Secure`와 `SameSite`도 전송 환경에 맞게 적절히 설정해줘야 한다.

서비스의 쿠키 설정은 프로필(Profile)로 구분했다.
- dev `Secure=true`, `SameSite=None`
- test `Secure=false`, `SameSite=Lax`
- 그 외 `Secure=true`, `SameSite=Lax`

쿠키를 사용하는 재발급 API의 CSRF 실제 배포 환경과 함께 검토해야 한다.

Access Token을 브라우저 메모리, 스토리지 중 어디에 보관하는지. 앱이 어떤 보안 저장소를 사용하는지는 클라이언트 구현에서 결정된다.

서버에는 Redis에 디바이스별 현재 Refresh Token을 저장한다.

``` text
key = refresh:<memberId>:<deviceId>
value = 현재 Refresh Token
TTL = JWT 만료 시각 - 저장 시점의 현재 시각
```

회원 ID에 deviceId를 더해 웹과 앱처럼 서로 다른 세션의 토큰을 구분한다. 웹의 식별자는 브라우저 쿠키에서, 앱의 식별자는 로그인 요청 헤더에서 받는다. 따라서 여기서 디바이스는 물리적 하드웨어를 증명하는 개념보다 세션을 나누는 식별자에 가깝다.

재발급 시 서명과 만료 시각을 검증한 뒤, 요청 토큰이 Redis에 저장된 현재 값인지 확인한다. 서명이 유효해도 이미 교체됐거나 로그아웃으로 삭제된 토큰이면 재발급을 제한할 수 있다.

이 구조에서 Redis는 단순한 조회 캐시가 아니다. 현재 **어떤 Refresh Token을 받아들일지 결정하는 세션 상태 저장소**다.
TTL로 수명을 맞추고 기기별로 삭제할 수 있다. 다만 재발급 경로가 Redis의 가용성에 의존하고 토큰 원문도 저장되는 비용이 있다.

> 여기서 세션 상태 저장소를 Redis를 선택한 이유?

---

### Refresh Token도 재발급할 때마다 바꾼다

Refresh Token을 탈취한 공격자도 그 기간 동안 새 Access Token을 요청할 수 있다.
그래서 토큰 재발급 시, 재발급에 사용한 토큰을 소비하고 새 Refresh Token으로 교체한다.
예를 들어 T0으로 재발급한 뒤에는 T1을 다음 요청에 사용하도록 한다.

``` text
로그인 > T0 발급
T0로 재발급 > T0 소비, T1 발급
T1로 재발급 > T1 소비, T2 발급
```

이때 이미 소비된 토큰이 다시 들어오면 재사용을 의심한다. `RFC 9700 4.14.2 절` 참고하면, 회전과 토큰 간 관계 보존을 통한 재사용 탐지를 설명한다.

서비스에서는 현재 토큰과 일치하지 않은 요청을 받으면 재사용으로 판단하고, 해당 회원의 모든 디바이스에 대해 Refresh Token 상태 삭제를 시도한다.

### 토큰을 확인한 순간과 소비하는 순간의 간격의 문제

초기 구현은 `rotate()`는 Redis 조회, Java에서 비교, Redis 삭제를 나눠 실행했다.
아래는 예외 처리 및 구체적인 로직을 축약한 의사 코드이다.

``` java
String stored = redisTemplate.opsForValue().get(key);

if (stored == null) {
    throw tokenNotFound();
}
if (!refreshToken.equals(stored)) {
    invalidateAll(memberId);
    throw tokenReuseDetected();
}

redisTemplate.delete(key);
String newRefresh = jwtService.createRefreshToken(memberId, deviceId);
save(newRefresh);
```

한 요청씩 실행하면 자연스럽다. 하지만 조회한 값이 삭제할 때까지 그대로 유지된다는 보장이 없다.

<img width="456" height="458" alt="image" src="https://github.com/user-attachments/assets/2d8e18be-256b-47ff-8bb8-70d728a2509b" />

<img width="456" height="458" alt="image" src="https://github.com/user-attachments/assets/0859a574-10d7-47d7-95b8-642355e17602" />

<img width="912" height="918" alt="image" src="https://github.com/user-attachments/assets/987b09f5-ddcc-42b3-8c14-d8950df51b25" />


---
