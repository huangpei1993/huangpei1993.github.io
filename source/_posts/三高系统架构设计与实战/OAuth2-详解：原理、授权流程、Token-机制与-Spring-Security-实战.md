---
title: OAuth2 详解：原理、授权流程、Token 机制与 Spring Security 实战
date: 2026-11-12 10:42:33
categories: 高并发系统
tags:
    - OAuth2
    - Spring Security
---

## OAuth2 是什么？

**OAuth2（Open Authorization 2.0）是一套标准化的授权框架，允许应用在不获取用户密码的情况下，获得访问受保护资源的有限权限。**

它主要解决的是**授权（Authorization）**问题，而不是单纯的身份认证（Authentication）问题。

OAuth2 的核心思想是：  
> 用户不需要把自己的用户名和密码交给第三方应用，而是通过授权服务器签发 Access Token，让第三方应用在指定的权限范围内访问用户资源。

### 为什么需要 OAuth2？

在开发一个电商平台时，希望用户能够使用微信账号登录。

传统做法可能要求：
- 用户在电商平台输入微信账号和密码。
- 电商平台保存或使用这些凭证。
- 电商平台使用这些凭证访问微信提供的服务。

这存在明显的安全问题：
- 第三方应用接触到了用户密码。
- 用户无法精细控制第三方应用能访问哪些资源。
- 用户想撤销某个应用的访问权限可能很困难。
- 第三方应用一旦泄露密码，用户整个账号就可能受到影响

OAuth2 的方案是：
![OAuth2-授权流程](OAuth2-详解：原理、授权流程、Token-机制与-Spring-Security-实战/OAuth2-授权流程.png)

在 OAuth2 机制下：
1. 用户在电商平台选择使用微信登录。
2. 电商平台将用户引导至微信的授权页面。
3. 用户在微信侧完成身份验证和授权。
4. 电商平台通过授权流程取得 Access Token。
5. 电商平台利用获得的授权访问相应的微信用户信息。

整个过程中，电商平台不需要获取用户的微信密码。

严格来说，上述登录场景还涉及身份认证协议。标准化的身份认证通常采用建立在 OAuth2 之上的 OpenID Connect（OIDC）。

## OAuth2 的四种核心角色

OAuth2 标准定义了四种角色。

资源服务器（Resource Server）：保存受保护资源，并验证 Token。
授权服务器（Authorization Server）：验证身份、处理授权并签发 Token。
资源所有者（Resource Owner）：拥有受保护资源，通常是用户。
客户端（Client）：希望访问资源的客户端。

以一个微服务电商系统为例：

![OAuth2-角色](OAuth2-详解：原理、授权流程、Token-机制与-Spring-Security-实战/OAuth2-角色.png)

需要特别注意两个概念：

1. Client 不一定是浏览器或前端应用。

OAuth2 中的 Client 指申请 Token 的应用，可以是：
- 浏览器应用。
- 手机 App。
- Spring Boot 后端服务。
- 定时任务或其他机器客户端。

2. 授权服务器和资源服务器可以分开部署。

例如：
- `auth.example.com`：统一身份认证服务。
- `order.example.com`：订单服务。
- `user.example.com`：用户服务。
- `product.example.com`：商品服务。

多个业务微服务可以共用同一个授权服务器，这也是 OAuth2 适合统一鉴权架构的重要原因。

## OAuth2 的授权模式

OAuth2 最核心的内容就是授权模式（Grant Type）。

最初的 RFC 6749 定义了四种主要授权模式，而 Refresh Token 用于后续续期。随着安全实践的发展，并不是所有模式都适合新项目使用。

|授权模式|Grant Type|使用场景|当前建议|
|---|---|---|---|---|
|授权码模式|authorization_code|Web、App、第三方授权|首选，配合 PKCE|
|客户端凭证模式|client_credentials|服务与服务之间调用|推荐|
|密码模式|password|旧系统直接提交用户名密码|不应使用|
|隐式模式|implicit|早期浏览器应用|不建议使用|
|刷新令牌|refresh_token|更新 Access Token|推荐按需使用|

2025 年发布的 OAuth2 安全最佳实践 RFC 9700 已明确要求不再使用密码模式，并建议放弃隐式模式。

### 授权码模式（Authorization Code）

这是目前最推荐的面向用户的授权方案。

典型场景
假设我们有两个业务系统：
- A 系统：商城系统。
- B 系统：会员中心。
它们共用统一认证平台，用户希望从商城跳转到会员中心时不必重新登录。

授权码模式的基本流程：

![授权码模式流程](OAuth2-详解：原理、授权流程、Token-机制与-Spring-Security-实战/OAthu2-授权码流程.png)

#### 第一步：用户发起授权请求

商城将浏览器重定向到授权服务器：

```
GET https://auth.example.com/oauth2/authorize
    ?response_type=code
    &client_id=mall-client
    &redirect_uri=https://mall.example.com/callback
    &scope=openid%20profile
    &state=random-state-value
    &code_challenge=xxxxx
    &code_challenge_method=S256
```

几个重要参数：

|参数|含义|
|---|---|
|response_type=code|表示使用授权码模式|
|client_id|客户端标识，由授权服务器分配|
|redirect_uri|授权完成后的回调地址|
|scope|请求的授权范围|
|state|将授权响应与原始请求关联，防止 CSRF|
|code_challenge|PKCE 中用于绑定授权请求的挑战值|
|code_challenge_method|通常采用 S256|

这里的 openid 表示启用 OIDC 身份认证能力，单纯的 OAuth2 授权并不要求该 scope。

#### 第二步：用户在授权服务器登录

如果用户还未登录，授权服务器展示登录页面。用户完成用户名密码、验证码或其他认证流程。

如果用户已经在授权服务器登录，并且符合授权策略，则可能直接跳过登录，必要时展示授权确认页面。

关键点：用户的身份验证发生在授权服务器，商城应用不需要知道用户的密码。

#### 第三步：授权服务器返回 Authorization Code

用户完成授权后，浏览器被重定向：

```
HTTP/1.1 302 Found
Location: https://mall.example.com/callback
    ?code=abc123
    &state=random-state-value
```

商城的回调接口首先检查 state 是否与之前生成的值一致。

此时商城得到的是 code，而不是 Access Token。

授权码通常具有以下特点：
- 有效时间很短。
- 只能使用一次。
- 与客户端、回调地址和 PKCE 参数等授权上下文绑定。

#### 第四步：客户端通过 Code 换取 Token

商城后端向授权服务器发起请求：

```
POST /oauth2/token HTTP/1.1
Host: auth.example.com
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code
&code=abc123
&redirect_uri=https://mall.example.com/callback
&client_id=mall-client
&code_verifier=original-random-value
```

如果是机密客户端，还需要按照注册的客户端身份验证方式进行认证，例如使用 HTTP Basic 携带 `client_id` 和 `client_secret`，或者使用 `private_key_jwt`。

授权服务器检查：
- 授权码是否存在、有效且未使用。
- 授权码是否属于该客户端。
- redirect_uri 是否符合原授权上下文。
- PKCE 验证是否成功。
- 客户端身份验证是否成功（适用时）。

验证成功后，签发 Token。

示例响应：

```json
{
  "access_token": "eyJhbGciOiJSUzI1NiIs...",
  "refresh_token": "random-refresh-token",
  "id_token": "eyJhbGciOiJSUzI1NiIs...",
  "token_type": "Bearer",
  "expires_in": 900,
  "scope": "openid profile"
}
```

注意：`refresh_token` 不一定会签发，`id_token` 是 OIDC 认证流程中的令牌，普通 OAuth2 流程没有这个要求。

#### 第五步：客户端携带 Access Token 访问资源

```http
GET /api/users/me HTTP/1.1
Host: api.example.com
Authorization: Bearer eyJhbGciOiJSUzI1NiIs...
```

资源服务器检查 Token 的有效性和对应的权限，验证通过后返回资源。

#### 为什么授权码模式更加安全？

因为它将获取授权和获取 Token 分成了两个阶段。

第一阶段，通过浏览器交互获取授权码；第二阶段，由客户端使用授权码向 Token 端点换取 Token。

这样可以减少 Access Token 暴露在浏览器重定向 URL 中的风险。

不过需要注意：授权码模式并不意味着授权码泄露后一定安全。这也是为什么需要引入 PKCE。

#### PKCE 是什么？

PKCE 全称 Proof Key for Code Exchange，主要用于防止授权码被截获后遭到冒用。

可以理解为：
> 即使攻击者拿到了授权码，如果没有客户端在授权开始时生成的随机凭证，也无法利用该授权码换取 Token。

它的核心机制如下：

![PKCE核心机制](OAuth2-详解：原理、授权流程、Token-机制与-Spring-Security-实战/OAthu2-PKCE核心机制.png)

攻击者即使截获 code，也不能仅凭该 code 完成换取 Token 的过程。

目前的最佳实践要求公共客户端使用 PKCE，并推荐机密客户端也使用 PKCE；优先采用 S256。

### 客户端凭证模式（Client Credentials）

这种模式不需要用户参与，主要应用于服务之间的授权访问。

例如：
电商系统有一个报表服务，需要定时调用订单服务统计销售额。
报表服务可以直接通过自己的客户端凭证获取 Access Token。

```
POST /oauth2/token HTTP/1.1
Host: auth.example.com
Authorization: Basic <base64-encoded-client-credentials>
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials
&scope=order.read
```

授权服务器验证客户端身份，签发具有 order.read 权限的 Access Token。
报表服务携带 Token 调用订单服务：
```
GET /api/orders/statistics HTTP/1.1
Authorization: Bearer <access-token>
```
与授权码模式最大的区别是：

|对比|授权码模式|客户端凭证模式|
|---|---|---|
|是否有用户参与|有|无|
|授权代表谁|用户委托给客户端的访问权|客户端自身的访问权|
|是否需要浏览器跳转|通常需要|不需要|
|典型用途|用户登录相关授权、第三方应用|后台服务对服务调用
|是否通常签发|Refresh Token|可以|通常不签发|

客户端凭证模式非常适合微服务后台任务和跨系统 API 访问。

但是，在企业内部微服务架构中，并不意味着每一次服务间调用都必须重新获取 OAuth2 Token。通常会复用有效 Token，或根据调用场景选择服务身份、用户身份传递以及 Token Exchange 等方案。

## OAuth2 中的 Token 机制

理解 Token 机制，是理解 OAuth2 如何实现统一鉴权的关键。

### Access Token 和 Refresh Token 的区别

|对比|Access Token|Refresh Token|
|---|---|---|
|核心作用|访问受保护的业务资源|换取新的 Access Token|
|使用频率|通常每次 API|请求都携带|Access Token 临近过期时使用|
|有效时间|通常较短|通常较长|
|使用对象|资源服务器|授权服务器|
|是否必须采用|JWT|否|否|
|是否需要撤销机制|取决于安全需求|强烈建议支持|

例如，可以设计成：
- Access Token：15 分钟有效。
- Refresh Token：7 天有效。
这里的时间是示例策略，不是 OAuth2 协议规定的固定值。

### Token 过期后如何刷新？

假设用户登录成功，获得了 Access Token 和 Refresh Token。

15 分钟后，Access Token 过期。客户端可以携带 Refresh Token 向授权服务器请求新的 Token：

```
POST /oauth2/token HTTP/1.1
Host: auth.example.com
Content-Type: application/x-www-form-urlencoded

grant_type=refresh_token
&refresh_token=old-refresh-token
```

客户端仍需满足授权服务器对其身份验证的要求。
授权服务器验证 Refresh Token 后，返回新的 Token：

```json
{
  "access_token": "new-access-token",
  "refresh_token": "new-refresh-token",
  "token_type": "Bearer",
  "expires_in": 900
}
```

如果启用了 Refresh Token Rotation（刷新令牌轮换），旧 Refresh Token 使用成功后立即失效，后续只能使用新 Refresh Token。

这样可以提高凭证被盗用时的检测和控制能力。

### Refresh Token 如何撤销？

假设用户点击退出登录，系统需要防止之前颁发的 Refresh Token 继续换取新 Token。

OAuth2 定义了 RFC 7009 Token Revocation 机制。客户端可以向授权服务器的撤销端点发送请求：

```
POST /oauth2/revoke HTTP/1.1
Host: auth.example.com
Content-Type: application/x-www-form-urlencoded

token=some-refresh-token
&token_type_hint=refresh_token
```

具体实现中，可以采用数据库或 Redis 管理 Refresh Token 的状态。

例如：

```
refresh_token:<token_hash>
    userId: 10001
    clientId: mall-client
    status: ACTIVE
    expiresAt: ...
    familyId: ...
```

当用户退出登录时，将对应的 Refresh Token 标记为撤销或删除有效状态记录。
当再次收到刷新请求时，服务端检查状态，如果已撤销则拒绝签发新的 Access Token。

生产环境中，还需要考虑：
- Token 轮换时的原子性与并发控制。
- 已被替换的 Refresh Token 再次出现时，识别重放攻击。
- 必要时撤销整个 Token Family。
- 为多设备登录分别管理 Session 或 Token Family。
- 尽量存储 Token 哈希，而不是明文 Refresh Token。

非常关键的一点：**撤销 Refresh Token 并不必然让已经签发的 JWT Access Token 立即失效。**

如果业务要求用户退出登录后，所有 Access Token 也必须立即失效，就需要额外的撤销检查机制。

## OAuth2 和 JWT 是什么关系？

**OAuth2 是授权框架，而 JWT 是一种 Token 的数据格式。两者不属于同一层面的技术。**

OAuth2 规定的是如何授权、如何获取 Token、如何使用 Token。

JWT 规定的是如何将声明（Claims）编码为一种带有签名或加密保护能力的结构化令牌。

OAuth2 不强制 Access Token 使用 JWT，也可以使用不透明令牌（Opaque Token）。

### JWT 的结构

一个常见的签名 JWT 包含三部分：

```
Header.Payload.Signature
```

Header 示例：

```json
{
  "alg": "RS256",
  "typ": "at+jwt",
  "kid": "key-2026-01"
}
```
Payload 示例：
```json
{
  "iss": "https://auth.example.com",
  "sub": "10001",
  "aud": ["order-service"],
  "client_id": "mall-client",
  "scope": "order.read order.write",
  "iat": 1794477600,
  "exp": 1794478500,
  "jti": "token-unique-id"
}
```
其中：

|字段|	含义|
|---|---|
|iss|Token 签发者|
|sub|Token 对应的主体|
|aud|允许使用 Token 的目标资源|
|client_id|获取 Token 的客户端|
|scope|授权范围|
|iat|签发时间|
|exp|过期时间|
|jti|Token 唯一标识|

签名用于保证内容的完整性和来源可信性。

注意，普通签名 JWT 只是 Base64URL 编码加签名，不是加密。Payload 可以被解码查看，因此不要在其中直接存储密码、密钥等敏感信息。

### JWT 和 Opaque Token 对比

|对比|JWT|	Opaque Token|
|---|---|---|
|格式|结构化令牌|通常是随机字符串|
|资源服务器验证|	可本地验签|	通常查询授权服务器或集中存储|
|性能	|验证时通常无需远程请求	|可能需要额外查询|
|即时撤销|	纯本地验证较困难|	更容易集中控制|
|权限更新	|已签发的声明可能滞后	|可根据服务端最新状态判断|
|典型场景|	分布式微服务|	高撤销要求或集中权限控制|

Opaque Token 可以通过 RFC 7662 定义的 Introspection 接口查询状态。
例如：

```http
POST /oauth2/introspect HTTP/1.1
Content-Type: application/x-www-form-urlencoded

token=opaque-token-value
```

典型响应：
```json
{
  "active": true,
  "sub": "10001",
  "scope": "order.read",
  "client_id": "mall-client",
  "exp": 1794478500
}
```
这样资源服务器就可以根据 `active` 等字段判断 Token 当前是否仍然有效。

### JWT 的优点和问题
JWT 最大的优势，是资源服务器可以通过公钥在本地验证签名，减少对授权服务器的实时依赖。

但它也带来一些挑战。

#### 问题一：Token 很难立即撤销
JWT 一旦签发，在到期之前，只要签名、时间和其他验证条件满足，就可能继续有效。

如果想实现立即撤销，可以引入黑名单、版本号、集中状态检查或者改用 Opaque Token。

#### 问题二：权限修改不能自动同步
例如管理员撤销了用户的某项权限，但该用户持有的 JWT 中仍存在旧的权限声明。

解决方案包括缩短 Token 有效期、重新签发 Token，或者对敏感操作实时查询权限。

#### 问题三：Token 泄露后可能被冒用
常规 Bearer Token 的特点是持有即可使用。攻击者获得有效 Token 后，可能在过期前冒用用户。

可以使用 HTTPS、安全存储、较短过期时间，以及 DPoP、mTLS 等发送方绑定机制降低风险。

## OAuth2 如何实现统一身份认证和单点登录
先区分两个容易混淆的概念：
- 统一身份认证：多个业务系统共用同一个身份认证中心。
- 单点登录（SSO）：用户在一个系统登录后，访问其他受信任系统时通常不需要重新输入账号密码。

OAuth2 可以作为统一授权体系的基础，但实现标准化用户身份认证时，通常会结合 OIDC（OpenID Connect）。

### OAuth2、OIDC 和 SSO 的关系

|技术|核心定位|
|---|---|
|OAuth2|授权框架|
|OIDC|基于 Auth2 的身份认证协议|
|JWT|Token 的一种格式|
|SSO|多系统共享登录体验的架构能力|

OIDC 在 OAuth2 基础上增加了 ID Token 等机制，使客户端能够标准化地确认用户身份。

例如，使用 OAuth2 + OIDC 实现商城系统、订单管理系统和运营平台的统一登录。

### 微服务中的统一鉴权架构
![统一鉴权架构](OAuth2-详解：原理、授权流程、Token-机制与-Spring-Security-实战/OAuth2-统一鉴权架构.png)

假设用户先访问商城系统 A，完成登录后，认证中心建立自己的登录会话，并向 A 提供认证结果。

随后用户打开会员系统 B：
1. B 系统发起 OIDC 授权码流程，将浏览器重定向到同一个认证中心。
2. 浏览器携带认证中心的会话 Cookie。
3. 认证中心发现用户已经完成登录，在满足安全策略时不再要求输入密码。
4. B 系统通过授权码流程取得自己的 Token，并完成登录。

这就是 SSO 的基本原理。

### 网关鉴权和业务服务鉴权如何分工？
建议将权限控制分成三个层次。

|层次|	主要职责|	示例|
|---|---|---|
|认证中心	|身份认证、Token 签发、授权策略	|确认用户是谁|
|API 网关|	Token 基础校验、粗粒度访问控制	|是否允许访问订单 API|
|业务服务|	方法级权限与数据级权限|	是否允许查询这笔订单|

假设用户携带 `order.read` 权限访问：

```
GET /api/orders/10086
Authorization: Bearer <access-token>
```
网关判断 Token 是否有效，以及是否具备基本的订单读取权限。

订单服务还需要判断：
```java
if (!order.getUserId().equals(currentUserId)) {
    throw new AccessDeniedException("无权查看该订单");
}
```

因为用户具有 `order.read` 权限，并不意味着他能读取所有用户的订单。

OAuth2 的 Scope 不能替代业务系统的完整权限模型。

在实际项目中，往往需要结合 RBAC（基于角色的权限控制）以及数据权限机制。

另外，如果业务服务可能绕过网关直接被访问，就不能只依赖网关验签。可以通过网络隔离、防止外部绕过网关，并在资源服务器再次验证 Token，以实现纵深防御。

## Spring Security 如何落地 OAuth2？

结合 Java 后端开发，比较典型的方案是：
- Spring Security Authorization Server：实现认证与授权服务器。
- Spring Security OAuth2 Resource Server：保护业务接口。
- Spring Security OAuth2 Client：完成客户端授权码流程或调用外部授权服务。
- Spring Cloud Gateway：网关路由与入口鉴权。

Spring Security 官方也按照 Authorization Server、Resource Server 和 Client 这三个方向提供 OAuth2 能力。

### 搭建授权服务器
可以使用 Spring Boot 的 Starter：
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>
        spring-boot-starter-oauth2-authorization-server
    </artifactId>
</dependency>
```

一个用于理解流程的开发环境配置：

```yaml
server:
  port: 9000

spring:
  security:
    user:
      name: demo
      password: "{noop}demo123"

    oauth2:
      authorizationserver:
        client:
          mall-client:
            registration:
              client-id: mall-client
              client-secret: "{noop}mall-secret"
              client-authentication-methods:
                - client_secret_basic
              authorization-grant-types:
                - authorization_code
                - refresh_token
              redirect-uris:
                - http://127.0.0.1:8080/login/oauth2/code/mall-client
              scopes:
                - openid
                - profile
                - order.read
```

实际项目通常需要额外实现：
- 用户信息从 MySQL 查询，密码采用安全哈希算法存储。
- 客户端信息持久化。
- 授权记录和 Refresh Token 持久化。
- 多节点部署与共享状态管理。
- 认证日志、风控、验证码、MFA 等能力。

官方授权服务器提供 RegisteredClient、OAuth2AuthorizationService 等核心组件，可以用于客户端配置与授权信息管理。

### 资源服务器接入 OAuth2

例如订单服务使用 Spring Security 保护接口。

添加依赖：

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>
        spring-boot-starter-oauth2-resource-server
    </artifactId>
</dependency>
```
配置 JWT 发行者：

```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: https://auth.example.com
          audiences:
            - order-service
```

这里的 issuer-uri 是授权服务器声明的实际 Issuer 地址，而 audiences 用于限制 Token 的接收对象；具体值必须与授权服务器签发的 JWT 一致。

Spring Security 可以通过授权服务器元数据发现 JWKS 公钥地址，并使用公钥验证 JWT 签名。

### 配置接口权限

以下示例基于 Spring Security 的 Servlet 安全配置：
```java
@Configuration
@EnableWebSecurity
@EnableMethodSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(
            HttpSecurity http) throws Exception {

        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers(
                    HttpMethod.GET,
                    "/api/orders/**"
                ).hasAuthority("SCOPE_order.read")

                .requestMatchers(
                    HttpMethod.POST,
                    "/api/orders/**"
                ).hasAuthority("SCOPE_order.write")

                .anyRequest().authenticated()
            )
            .oauth2ResourceServer(oauth2 ->
                oauth2.jwt(Customizer.withDefaults())
            );

        return http.build();
    }
}
```

这样可以实现基于 Scope 的 API 权限控制。

Spring Security 默认会将 JWT 中的 Scope 映射为带 SCOPE_ 前缀的 Authority，例如：

```
JWT Scope: order.read

Spring Security Authority: SCOPE_order.read
```

对于更细粒度的控制，还可以使用：

```java
@PreAuthorize("hasAuthority('SCOPE_order.read')")
@GetMapping("/{id}")
public Order getOrder(@PathVariable Long id) {
    return orderService.getOrder(id);
}
```

但是这只完成了接口权限验证。订单所有权、租户隔离等数据权限，仍然需要业务代码保证。

### 生产环境如何部署？

对于基于 Spring Cloud 的分布式系统，我更推荐以下设计思路：

|组件|	推荐职责|
|---|---|
|Auth Server 集群|	统一认证、签发 Token、处理授权|
|MySQL	|用户、客户端、持久授权信息|
|Redis|	会话、验证码、短期状态、撤销检查数据等|
|Spring Cloud Gateway|API 统一入口与基础鉴权|
|业务微服务|JWT 验证、接口和数据权限控制|

如果使用 JWT + RS256，认证中心持有签名私钥，业务服务通过 JWKS 获取公钥。

这样业务服务不需要共享签名私钥，也不必在每次请求时调用认证中心。

但需要做好私钥保护、公钥轮换、多节点一致性以及 Token 撤销策略。

## OAuth2 常见安全问题与解决方案

### 用户退出登录，JWT 如何立即失效？

首先明确：JWT 有效期内，单纯的本地验签无法得知服务端是否已经撤销了该 Token。

常见解决方案：
|方案|	实现方式|	特点|
|---|---|---|
|短有效期|	例如 5～15 分钟后自动过期	|简单，但无法立即失效|
|Redis 黑名单	|存储撤销的 Token ID	|可即时检查，增加 Redis 依赖|
|用户 Token 版本号|	Token 携带版本，服务端比对	|可实现用户级统一失效|
|Opaque Token	|服务端集中管理有效状态|	撤销容易，增加状态查询|
|混合方案|	短期 JWT + Refresh Token 轮换|	兼顾性能与常规安全需求|

以 Redis 黑名单为例：

```
revoke:jwt:<jti> -> 1
TTL = Token 剩余有效期
```

资源服务器验签后，再查询 Redis 判断 jti 是否被撤销。

如果发现对应的撤销标记，就拒绝请求。

需要注意，这种方法已经不是完全无状态的 JWT 鉴权。

### Refresh Token 被盗了怎么办？
推荐采用 Refresh Token Rotation。

正常刷新流程：

```
RT1 -> 换取 AT2 + RT2
RT1 -> 作废

RT2 -> 换取 AT3 + RT3
RT2 -> 作废
```

假设攻击者再次提交已经失效的 RT1，授权服务器可以将其识别为疑似重放攻击。

根据风险策略，可以撤销这一 Token Family 下所有剩余有效的 Refresh Token，并要求用户重新认证。

生产环境要保证同一个 Refresh Token 的轮换是原子操作，防止并发刷新同时成功。

RFC 9700 对公共客户端的 Refresh Token 要求使用发送方绑定或轮换机制。

### 前端应该如何存储 Token？
对于浏览器 Web 应用，推荐优先考虑 BFF（Backend for Frontend）架构：

由后端安全保存 Token，浏览器只持有受保护的会话 Cookie。

Cookie 建议使用 HttpOnly、Secure、适当的 SameSite 属性，同时做好 CSRF 防护。

不建议简单地将长期有效的 Refresh Token 存在 localStorage 中，因为 XSS 可能导致它被读取和盗用。

### OAuth2 中的 401 和 403 有什么区别？

|状态码	|含义	|常见情况|
|---|---|---|
|401 Unauthorized|	没有有效的身份凭证|	Token 缺失、过期、签名无效|
|403 Forbidden|	已识别身份，但没有访问权限	|缺少对应 Scope 或角色|

例如用户已经登录，但没有 `order.admin` 权限，访问订单管理接口应该返回 403，而不是 401。

## OAuth2 2.1 有什么变化？

截至 2026 年 11 月，OAuth2.1 仍处于 IETF Internet-Draft 阶段，并非已经正式发布的 RFC。2026 年 10 月更新了 `draft-ietf-oauth-v2-1-17`。

OAuth2.1 的主要方向，是整理 OAuth2.0 及后续安全实践，把更加安全的用法整合到统一规范中。

几个值得关注的变化：
|方面|	OAuth2.0 早期规范|	OAuth2.1 方向|
|---|---|---|
|授权码模式	|支持	|继续保留|
|PKCE|	作为扩展机制	|成为核心安全要求|
|隐式模式	|原规范支持	|移除|
|密码模式|	原规范支持|	移除|
|客户端凭证模式	|支持	|保留|
|Redirect URI|	有匹配要求|	强化精确匹配|

## Q&A

### Q1：OAuth2 和 JWT 有什么区别？

OAuth2 是授权框架，定义客户端如何获得和使用 Access Token；JWT 是一种 Token 格式。OAuth2 可以采用 JWT，也可以采用 Opaque Token。如果采用 JWT，资源服务器通常可以通过公钥独立验签，提高分布式系统的验证效率，但会带来撤销和权限实时更新的问题。

### Q2：为什么授权码模式需要 PKCE？
因为授权码会经过浏览器重定向过程，存在被截获或注入的风险。PKCE 通过 `code_verifier` 和 `code_challenge` 将授权码与发起授权的客户端实例绑定，即使攻击者获取了授权码，也难以单独使用它换取 Token。

### Q3：为什么 Access Token 和 Refresh Token 要分开？

因为它们承担不同的职责。Access Token 经常传输给资源服务器，因此有效期应该较短；Refresh Token 主要用于向授权服务器换取新 Access Token，应受到更严格的保护。两者分离可以降低长期凭证频繁暴露的风险，同时提供可控的会话续期能力。

### Q4：OAuth2 如何实现单点登录？

通常结合 OIDC，通过统一认证中心维护登录会话。用户访问不同业务系统时，系统分别发起授权码流程，认证中心根据已有会话判断是否需要重新认证，从而实现多个系统共享登录体验。

### Q5：为什么微服务鉴权不建议全部依赖认证中心？

如果每个 API 请求都需要远程调用认证中心，会增加网络耗时和中心服务压力。对于 JWT，可以让资源服务器使用公钥本地验证签名、有效期、Issuer 和 Audience，再执行接口权限与数据权限校验。但对于即时撤销等要求，仍然可能需要集中状态检查。

### Q6：OAuth2 是否可以完全取代 Spring Security？

不可以。OAuth2 主要解决授权协议和 Token 获取、使用的问题，而 Spring Security 是 Java 应用的安全框架，还包含请求过滤、身份验证、授权决策、方法级权限和安全上下文等能力。实际开发中两者通常是配合使用的。