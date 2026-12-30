# 환승인생 — 인생 시뮬레이터 웹 게임 (Backend)

태어날 나라와 선택에 따라 한 사람의 일생이 흘러가는 웹 게임의 서버입니다. 게임 "80억분의 1"에서 영감을 받았습니다.

- **배포 주소**: https://www.nextlife.now
- **배포 중인 코드(상용화 준비 중)**: https://github.com/msjbkim03-svg/nextlife-backend
- **프론트엔드 저장소**: https://github.com/msjbkim03-svg/lifeproject-frontend

> **커밋 작성자 안내** — 이 저장소에서 `재영`으로 표시된 커밋은 모두 제가(김민승) 작성했습니다.

<img src="images/main.jpg" width="720" alt="환승인생 메인 화면">

## 프로젝트 정보

| 항목 | 내용 |
|---|---|
| 기간 | 2026.11.16 ~ 12.09 (한국정보교육원 2차 팀 프로젝트) |
| 인원 | 3명 · 요구사항 43개 중 21개 담당 |
| 백엔드 | Java 21, Spring Boot 4, MyBatis, WebSocket (STOMP), JWT |
| 프론트엔드 | React 19, Vite |
| DB · 배포 | Oracle (AWS), GCP VM · nginx (HTTPS), Firebase Hosting |

## 내가 맡은 부분

- **회원 · 인증**: 가입, 로그인, 아이디 · 비밀번호 찾기, 마이페이지, 구글 로그인, reCAPTCHA, 이메일 인증
- **마을 채팅**: 장소별 실시간 채팅, 구독 권한 검사, 도배 · 금칙어 제한
- **추모관** (지금 이름은 '인생 전시회'): 목록, 전시실, 장면 영상, 방명록
- **코스튬 상점**: 상품 그림 35종 중 28종 디자인, 구매 · 착용
- **관리자**: 회원 관리, 채팅 · 금칙어 관리
- **배포**: 첫 배포 때 GCP VM, nginx, HTTPS(certbot) 설정. 접속자 IP가 모두 같게 보이던 문제 해결

게임 진행(인생 엔진), 이벤트, 메인 · 게임 화면, 배포 자동화는 팀원이 맡았습니다.

## 화면

지금 배포된 버전을 캡처한 화면입니다. 이후 고도화를 거쳐 이 저장소의 코드와 다른 부분이 있을 수 있습니다.

| 마을 채팅 | 코스튬 상점 |
|---|---|
| <img src="images/village.png" width="400" alt="마을 채팅"> | <img src="images/costume.png" width="400" alt="코스튬 상점"> |
| 같은 장소에 있는 사람과 대화 (마을 배경은 팀원) | 모자 · 머리 · 옷 · 탈것 35종 |

| 인생 전시회 | 전시실 |
|---|---|
| <img src="images/exhibition.jpg" width="400" alt="인생 전시회 목록"> | <img src="images/memorial-room.jpg" width="400" alt="전시실"> |
| 끝난 인생이 회고전으로 열림 | 장면 보기, 인생 기록, 방명록 |

| 로그인 | 회원가입 |
|---|---|
| <img src="images/login.png" width="400" alt="로그인"> | <img src="images/join.png" width="400" alt="회원가입"> |
| 5번 틀리면 reCAPTCHA 확인 | 중복 확인, 개인정보 동의, 로봇 확인 |

## 구조

```mermaid
flowchart LR
    B["브라우저<br/>React 19 · Firebase Hosting"]
    subgraph VM["GCP VM · nginx (HTTPS)"]
        S["Spring Boot 4<br/>REST API · STOMP"]
    end
    DB[("Oracle · AWS")]
    X["Google 로그인 · reCAPTCHA · Gmail"]
    B -- "REST + JWT" --> S
    B <-- "WebSocket 채팅" --> S
    S --> DB
    S --> X
```

## 문제와 해결

| 문제 | 해결 |
|---|---|
| 여러 요청이 채팅 접속자 명단을 동시에 수정 | `ConcurrentHashMap`으로 관리하고, `AtomicLong`으로 입장 순번 발급, `compute()`로 3초 도배 검사를 한 번에 처리 |
| 브라우저를 그냥 닫으면 캐릭터가 남음 | 퇴장 메시지 + `SessionDisconnectEvent` + `fetch keepalive` 세 겹으로 제거 |
| 이메일이 같다고 구글 로그인을 연결하면 계정을 빼앗길 수 있음 | 일반 가입 이메일은 409로 거절하고, 구글 토큰의 `aud` · `email_verified`를 검사 |
| nginx 뒤에서는 접속자 IP가 모두 같게 보여 로그인 실패 제한이 어긋남 | `server.forward-headers-strategy` 설정으로 실제 IP 사용 |

## 실행 방법

- 준비: Java 21, Oracle
- `src/main/resources/application-secret.properties` (저장소에 없음)에 아래 값을 넣습니다.
  `DB_PASSWORD`, `JWT_SECRET`, `GEMINI_API_KEY`, `google.client.id`, `recaptcha.secret`, `spring.mail.username`, `spring.mail.password`
- DB 주소와 계정은 `application.properties`에서 설정합니다.
- `./mvnw spring-boot:run`
