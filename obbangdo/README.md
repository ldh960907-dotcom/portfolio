# 오빵도 (OBBangDo)

지방 빵집의 빵을 KTX로 당일 서울역까지 배송하는 회차제 주문 웹사이트입니다.
가상의 빵집과 테스트 결제를 쓴 학습용 팀 프로젝트이고, 실제 주문과 배송은 없습니다.

- 기간: 2026.11.27 ~ 12.20 (발표 12.21)
- 팀: 4명 (팀장 이동현 / 상품·회차, 조백 / 회원·포인트, 이홍직 / 주문·결제, 이수인 / 주문상태·QR 픽업)
- 기술: React, Java 17, Spring Boot, JPA, MySQL, 토스페이먼츠(테스트)

## 핵심 아이디어

하루 3회차(11:00, 14:00, 17:00)로 주문을 받고, 마감 시각에 수량이 기준 이상이면 회차를 확정합니다. 미달이면 전액 환불합니다. 주문은 주문접수, 회차 확정, 빵집 준비완료, 서울 출발, 픽업 대기, 수령완료의 6단계로 진행되고, 서울역에서 QR로 수령합니다.

## 폴더 구성

- `src/main/java` : Spring Boot 서버 (Controller, Service, Repository)
- `frontend` : React 화면 (Vite)
- `build.gradle` : 서버 빌드 설정. React 빌드 결과를 jar에 넣습니다.

## 실행 방법

비밀번호와 키는 코드에 없고 환경 변수로 받습니다.

| 환경 변수 | 설명 |
|---|---|
| DB_PASSWORD | MySQL 비밀번호 |
| DB_USERNAME, DB_URL | 선택 (기본값 root, localhost) |
| TOSS_SECRET_KEY | 토스페이먼츠 테스트 시크릿 키 |
| ADMIN_PASSWORD | 관리자 계정 비밀번호 |

```
# 1. MySQL에 OBBangDo 데이터베이스를 만듭니다.
# 2. 환경 변수를 설정한 뒤 서버를 실행합니다.
./gradlew bootRun
```

화면만 따로 개발할 때는 `frontend`에서 `npm install` 후 `npm run dev`를 실행합니다.
프런트엔드의 `.env.example`을 `.env.local`로 복사해 사용하세요.
