# Postapad 서버

직접 Postapad 서버를 운영해 여럿이 같은 노트를 함께 편집하세요. 이 키트는 Docker로 HTTPS까지 갖춘 서버를 띄우며, 15분 정도 걸립니다. [English](README.md)

> **아직 실제 배포 환경에서 확인하지 않았습니다.** 서버 0.2.0은 자동 테스트를 통과했지만, 이 키트를 실제 서버에서 Caddy나 Tailscale로 처음부터 끝까지 돌려 본 사람은 아직 없습니다. 아래 단계에 빠진 부분이 있을 수 있습니다. 잘 안 되면 [이슈로 알려 주세요](https://github.com/postapad/postapad/issues).

노트는 서버의 폴더에 일반 Markdown 파일로 저장됩니다. 기기는 비밀번호 없이 자기 키로 접속하고, 사람마다 보관함별 역할(소유자, 편집자, 보기 전용)을 받습니다.

## 준비물

- Docker와 Docker Compose가 있는 컴퓨터 (작은 VPS나 집 서버면 충분합니다).
- 아래 중 하나:
  - **공개 HTTPS (Caddy):** 이 컴퓨터를 가리키는 도메인, 열려 있는 80·443 포트.
  - **비공개 (Tailscale):** MagicDNS와 HTTPS 인증서를 켠 Tailscale 계정, 인증 키.

## 도메인으로 설치 (Caddy)

1. 키트를 받고 도메인을 설정합니다.

   ```sh
   git clone https://github.com/postapad/postapad-server.git
   cd postapad-server
   cp .env.example .env
   ```

   `.env`의 `POSTAPAD_DOMAIN`을 도메인(예: `postapad.example.com`)으로 고칩니다.

2. 데이터 볼륨을 초기화합니다. 서버 키와 `server.toml`이 만들어집니다. 같은 도메인을 쓰세요.

   ```sh
   docker compose run --rm server serve init --bind 0.0.0.0:8787 --public-url https://postapad.example.com --trusted-proxy 172.29.80.0/24
   ```

   `--trusted-proxy`는 Caddy의 주소 범위(`compose.yaml`에 고정해 둔 서브넷)입니다. 이렇게 하면 서버가 모두를 Caddy 하나로 보지 않고 사람마다 각자의 주소로 구분합니다. 빼면 기기 하나가 말썽을 부릴 때 모두가 막힐 수 있어요. `compose.yaml`의 서브넷을 바꾸면 여기도 같이 바꾸세요.

   서버 **지문**이 출력됩니다. 기기가 처음 접속할 때 확인하므로 적어 두세요.

3. 서버를 시작합니다.

   ```sh
   docker compose up -d
   ```

4. 확인합니다. 2단계의 지문과 같은 `fingerprint`가 든 JSON이 나와야 합니다.

   ```sh
   curl https://postapad.example.com/v1/info
   ```

## Tailscale로 설치

1. 키트를 받고 `cp .env.example .env` 한 뒤 `TS_AUTHKEY`(원하면 `TS_HOSTNAME`도)를 설정합니다.
2. tailnet 주소(`https://postapad.<tailnet 이름>.ts.net` 형태)로 초기화합니다.

   ```sh
   docker compose -f compose.tailscale.yaml run --rm server serve init --public-url https://postapad.your-tailnet.ts.net --trusted-proxy 127.0.0.1
   ```

   서버가 Tailscale 컨테이너와 같은 네트워크를 쓰고 그 루프백 주소에는 Tailscale만 닿으므로 여기서는 `--trusted-proxy 127.0.0.1`이 맞습니다. 같은 컴퓨터의 다른 프로그램이 서버에 접속할 수 있는 환경에서는 따라 쓰지 마세요.

3. 시작합니다: `docker compose -f compose.tailscale.yaml up -d`
4. tailnet에 속한 기기에서 `https://postapad.your-tailnet.ts.net/v1/info`를 열어 봅니다.

tailnet 안의 기기만 서버에 접속할 수 있습니다.

## 사람 초대하기

보관함의 초대 코드를 만듭니다. 새 보관함의 첫 초대는 보관함을 만들며 소유자용이므로, 첫 번째는 본인이 쓰세요.

```sh
docker compose run --rm server serve invite --vault team-notes
```

(Tailscale이면 `compose` 뒤에 `-f compose.tailscale.yaml`을 붙입니다.)

`K7M2Q-9XH4T` 같은 코드가 서버 주소·지문과 함께 **한 번만** 출력됩니다. 셋을 모두 참여할 사람에게 전하세요. 그 사람은 Postapad에서 서버 연결을 선택해 주소를 입력하고, 지문이 같은지 확인한 뒤 코드를 입력합니다.

- 코드는 한 번만 쓸 수 있고 10분 뒤 만료됩니다. 더 길게 하려면 `--ttl-minutes 60`을 붙입니다 (최대 7일).
- 이후 초대는 기본이 편집자입니다. `--role owner`, `--role editor`, `--role viewer`로 바꿀 수 있습니다.
- 소유자는 앱 안에서도 초대를 만들고 구성원을 관리할 수 있습니다.

## 어떤 웹사이트가 접속할 수 있나

서버는 Postapad 앱(데스크톱 앱과 호스팅된 웹 앱 `https://postapad.isaack.dev`)의 웹 페이지에만 응답합니다. 다른 웹사이트는 `/v1/info`를 읽거나 연결을 열 수 없어서 서버를 몰래 살펴볼 수 없습니다. Postapad를 쓰는 휴대폰과 컴퓨터에는 영향이 없습니다. 웹 앱을 직접 호스팅한다면 `server.toml`의 `allowed_origins`에 그 주소를 추가하세요(`server.example.toml` 참고). 직접 적은 목록이 기본 목록을 대신합니다.

## 데이터와 백업

모든 것이 `data` 볼륨에 있습니다: `vaults/`(일반 Markdown 폴더로 된 노트), `keys/`(서버의 비공개 키), `members.json`, `invites.json`, `server.toml`. 볼륨 전체를 백업하세요. 예를 들어 서버를 멈춘 상태에서:

```sh
docker compose stop server
docker run --rm -v postapad-server_data:/data -v "$PWD":/backup alpine tar czf /backup/postapad-data.tar.gz -C /data .
docker compose start server
```

(볼륨 이름은 키트 폴더 이름으로 시작합니다. `docker volume ls`로 확인하세요.) 백업에는 서버 키가 들어 있으니 비공개로 보관하세요.

## 메신저 받은 편지함 (선택)

서버에서 텔레그램 봇도 함께 실행할 수 있어서, 휴대폰에서 노트로 글을 보낼 수 있습니다. `server.toml`에 `[bot]` 표를 추가하세요(`server.example.toml` 참고). @BotFather에서 받은 봇 토큰과, 사용을 허용할 텔레그램 사용자 id(`allowed_users`)가 필요합니다. 메시지는 기기용으로 암호화되어 저장되지만, 도착하는 순간 봇은 평문을 보게 되므로 글이 내 서버와 텔레그램을 거쳐 갑니다. 설정을 바꾼 뒤 서버를 다시 시작하세요. 봇만 따로 실행하려면 독립 실행 키트를 쓰세요: https://github.com/postapad/postapad-telegram

## 업데이트

```sh
docker compose pull
docker compose up -d
```

## 문제 해결

- **`/v1/info`가 응답하지 않거나 인증서가 올바르지 않음 (Caddy):** 도메인이 이 컴퓨터를 가리키는지, 80·443 포트가 열려 있는지, `docker compose logs caddy`에 오류가 없는지 확인하세요.
- **"set POSTAPAD_DOMAIN in .env":** `.env.example`을 `.env`로 복사해 채우세요.
- **기기에서 지문이 다르다고 함:** 다른 서버와 통신 중이거나 데이터 볼륨이 바뀐 것입니다. 계속하지 말고 `serve init`의 지문과 비교하세요.
- **"invite rejected":** 코드가 틀렸거나 만료됐거나 이미 사용됐습니다. 새로 만드세요.
- **시도 횟수 초과 (HTTP 429 / `rate-limited`):** 한 시간 기다리거나 `server.toml`의 `limits.invite_attempts_per_hour`를 올리세요.
- **모두 함께 "시도 횟수 초과"가 나올 때:** 서버가 모든 기기를 한 주소로 보고 있습니다. `server.toml`의 `trusted_proxies`가 사용 중인 방식의 2단계처럼 설정되어 있는지 확인하고(`docker compose run --rm server cat /data/server.toml`로 볼 수 있어요) 서버를 다시 시작하세요.
- **`server.toml`을 고쳤을 때:** `docker compose restart server`를 실행하세요. 철자가 틀린 키가 있으면 그 키를 알려 주며 서버가 멈춥니다.
- **Tailscale 변형이 올라오지 않음:** `docker compose -f compose.tailscale.yaml logs tailscale`을 확인하세요. tailnet에서 HTTPS 인증서가 켜져 있어야 하고 인증 키가 만료되지 않아야 합니다.
- **`/data` 권한 오류:** 서버는 비루트 사용자(65532)로 실행됩니다. 안내대로 이름 있는 볼륨을 쓰거나, 폴더를 직접 마운트했다면 `chown 65532:65532`를 하세요.

서버는 노트 내용, 키, 초대 코드, 클라이언트 주소를 기록하지 않습니다.
