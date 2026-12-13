# 🎬 Bideo — Back-End

창작자의 작품을 전시하고 경매와 콘테스트로 거래하는 **아트 플랫폼** Bideo의 Spring Boot 서버입니다.

> 팀 레포 [new-bideo/gb_back](https://github.com/new-bideo/gb_back)의 fork입니다.

| | |
| --- | --- |
| **유형** | 팀 프로젝트 · 백엔드 |
| **담당** | 관리자(Admin) 도메인 |

## 📊 내 기여

- 관리자(Admin) 도메인 담당 · 병합 PR 3개
- 대표 PR: [#22 admin update](https://github.com/new-bideo/gb_back/pull/22) · [#44 admin finish](https://github.com/new-bideo/gb_back/pull/44) · [#45 admin](https://github.com/new-bideo/gb_back/pull/45)
- 전체 목록: [내가 올린 PR](https://github.com/new-bideo/gb_back/pulls?q=is%3Apr+author%3Afullypigchan+is%3Amerged) · [내 커밋](https://github.com/new-bideo/gb_back/commits?author=fullypigchan)

## 🛠️ Tech Stack

Java 17 · Spring Boot 3.5 · Spring Security(JWT) · OAuth2 · MyBatis · PostgreSQL · Redis · WebSocket · springdoc(OpenAPI)

## ⚙️ 담당 구현 — 관리자

| 기능 | 내용 |
| --- | --- |
| 회원 관리 | 회원 목록 · 상세 조회, 상태 관리 |
| 작품 · 경매 관리 | 작품 · 경매 목록 / 상세 |
| 결제 · 출금 관리 | 결제 내역, 출금 요청 목록 / 상세 |
| 신고 · 문의 관리 | 신고 · 문의 처리 |
| API 명세 | 컨트롤러별 `*ControllerDocs` 인터페이스로 Swagger(OpenAPI) 문서화 |

관리자 화면(`templates/admin`)과 API(`controller/admin`, `service/admin`)를 함께 구현했습니다.

## 🔗 Related

- 프론트: [front_bideo](https://github.com/fullypigchan/front_bideo)
