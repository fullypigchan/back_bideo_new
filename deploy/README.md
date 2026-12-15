# 데모 서버 구성

데모 서버(AWS EC2 1대, 메모리 2GB)에서 실제로 쓰는 파일입니다.

| 파일 | 내용 |
| --- | --- |
| `docker-compose.yml` | PostgreSQL · Redis · Spring Boot 앱 컨테이너 구성 |

- HTTPS 는 같은 서버에서 도는 Caddy 컨테이너가 처리합니다. 앱 컨테이너를 Caddy 가 있는 Docker 네트워크에 함께 붙여 `bideo-app:10010` 으로 연결합니다.
- 실행 설정(`config/application.yaml`)과 비밀값(`bideo.conf`: DB 비밀번호, JWT 서명 키)은 서버에만 두고 레포에는 올리지 않습니다. 실행은 `docker compose --env-file bideo.conf up -d` 입니다.
- 서버에서는 빌드하지 않습니다. [`deploy.yml`](../.github/workflows/deploy.yml) 워크플로가 GitHub 러너에서 jar 를 빌드해 `bideo.jar` 로 전송하고 앱 컨테이너만 재시작합니다.
- 소셜 로그인 · 결제 · 문자 인증 · 파일 업로드는 외부 서비스 키가 필요해 이 데모에서는 꺼 두었습니다.
