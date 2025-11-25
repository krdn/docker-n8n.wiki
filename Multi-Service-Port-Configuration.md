# 멀티 서비스 포트 구성

서버에서 n8n, web, web2 등 여러 서비스를 운영할 때의 포트 설정 가이드입니다.

## 구성 방식 비교

| 방식 | 장점 | 단점 | 권장도 |
|-----|------|------|-------|
| **서브도메인** | 깔끔, 표준, SSL 각각 | DuckDNS 여러 개 필요 | ⭐⭐⭐ |
| **포트 분리** | 도메인 1개로 가능 | 비표준 포트, 방화벽 이슈 | ⭐⭐ |
| **경로 기반** | 도메인/포트 1개 | 앱 호환성 문제 | ⭐ |

---

## 권장안: 서브도메인 방식

### 아키텍처 다이어그램

```
┌─────────────────────────────────────────────────────────────────┐
│                        인터넷 요청                               │
├─────────────────────────────────────────────────────────────────┤
│  krdn-n8n.duckdns.org   ──┐                                     │
│  krdn-web.duckdns.org   ──┼──► 222.112.46.131:443               │
│  krdn-web2.duckdns.org  ──┘                                     │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  iptime 공유기                                                   │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  포트포워딩: 80, 443 → 192.168.0.50                        │  │
│  └───────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  Nginx (Host 헤더 기반 라우팅)                                    │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  server_name krdn-n8n.duckdns.org  → 127.0.0.1:5678       │  │
│  │  server_name krdn-web.duckdns.org  → 127.0.0.1:3000       │  │
│  │  server_name krdn-web2.duckdns.org → 127.0.0.1:3001       │  │
│  └───────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  Docker 컨테이너들                                               │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐             │
│  │    n8n      │  │    web      │  │    web2     │             │
│  │ :5678       │  │ :3000       │  │ :3001       │             │
│  └─────────────┘  └─────────────┘  └─────────────┘             │
└─────────────────────────────────────────────────────────────────┘
```

### 포트 할당표

| 서비스 | 내부 포트 | 외부 도메인 | 설명 |
|-------|----------|------------|------|
| **n8n** | 127.0.0.1:5678 | krdn-n8n.duckdns.org | 워크플로우 자동화 |
| **web** | 127.0.0.1:3000 | krdn-web.duckdns.org | 첫 번째 웹앱 |
| **web2** | 127.0.0.1:3001 | krdn-web2.duckdns.org | 두 번째 웹앱 |

---

## 설정 단계

### 1단계: DuckDNS 서브도메인 추가

[DuckDNS](https://www.duckdns.org/)에서 도메인 추가 생성:
- `krdn-web.duckdns.org`
- `krdn-web2.duckdns.org`

모두 같은 IP(222.112.46.131)로 설정합니다.

### 2단계: Nginx 설정 파일 생성

#### web 서비스 (`/etc/nginx/sites-available/web`)

```nginx
# web Nginx Configuration

map $http_upgrade $connection_upgrade {
    default upgrade;
    '' close;
}

upstream web_backend {
    server 127.0.0.1:3000;
    keepalive 64;
}

# HTTP to HTTPS redirect
server {
    listen 80;
    listen [::]:80;
    server_name krdn-web.duckdns.org;
    return 301 https://$server_name$request_uri;
}

# HTTPS server
server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name krdn-web.duckdns.org;

    # SSL Configuration
    ssl_certificate /etc/letsencrypt/live/krdn-web.duckdns.org/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/krdn-web.duckdns.org/privkey.pem;

    # SSL Security Settings
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers 'ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384';
    ssl_prefer_server_ciphers off;
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 10m;

    # Security Headers
    add_header Strict-Transport-Security "max-age=63072000; includeSubDomains; preload" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-XSS-Protection "1; mode=block" always;

    # Logs
    access_log /var/log/nginx/web-access.log;
    error_log /var/log/nginx/web-error.log;

    # Client body size
    client_max_body_size 50M;

    # Proxy settings
    location / {
        proxy_pass http://web_backend;
        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header X-Forwarded-Port $server_port;

        # WebSocket support
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;

        # Timeouts
        proxy_connect_timeout 60s;
        proxy_send_timeout 60s;
        proxy_read_timeout 60s;
    }
}
```

#### web2 서비스 (`/etc/nginx/sites-available/web2`)

```nginx
# web2 Nginx Configuration

map $http_upgrade $connection_upgrade_web2 {
    default upgrade;
    '' close;
}

upstream web2_backend {
    server 127.0.0.1:3001;
    keepalive 64;
}

# HTTP to HTTPS redirect
server {
    listen 80;
    listen [::]:80;
    server_name krdn-web2.duckdns.org;
    return 301 https://$server_name$request_uri;
}

# HTTPS server
server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name krdn-web2.duckdns.org;

    # SSL Configuration
    ssl_certificate /etc/letsencrypt/live/krdn-web2.duckdns.org/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/krdn-web2.duckdns.org/privkey.pem;

    # SSL Security Settings
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers 'ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384';
    ssl_prefer_server_ciphers off;
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 10m;

    # Security Headers
    add_header Strict-Transport-Security "max-age=63072000; includeSubDomains; preload" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-XSS-Protection "1; mode=block" always;

    # Logs
    access_log /var/log/nginx/web2-access.log;
    error_log /var/log/nginx/web2-error.log;

    # Client body size
    client_max_body_size 50M;

    # Proxy settings
    location / {
        proxy_pass http://web2_backend;
        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header X-Forwarded-Port $server_port;

        # WebSocket support
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade_web2;

        # Timeouts
        proxy_connect_timeout 60s;
        proxy_send_timeout 60s;
        proxy_read_timeout 60s;
    }
}
```

### 3단계: Nginx 설정 활성화

```bash
# 심볼릭 링크 생성
sudo ln -s /etc/nginx/sites-available/web /etc/nginx/sites-enabled/
sudo ln -s /etc/nginx/sites-available/web2 /etc/nginx/sites-enabled/

# 설정 검증
sudo nginx -t

# Nginx 재시작
sudo systemctl reload nginx
```

### 4단계: SSL 인증서 발급

```bash
# web 도메인 인증서
sudo certbot --nginx -d krdn-web.duckdns.org

# web2 도메인 인증서
sudo certbot --nginx -d krdn-web2.duckdns.org

# 인증서 상태 확인
sudo certbot certificates
```

### 5단계: Docker Compose 포트 설정

```yaml
services:
  web:
    image: your-web-image
    container_name: web
    restart: unless-stopped
    ports:
      - "127.0.0.1:3000:3000"  # 로컬만 바인딩 (보안)
    networks:
      - app-network

  web2:
    image: your-web2-image
    container_name: web2
    restart: unless-stopped
    ports:
      - "127.0.0.1:3001:3000"  # 컨테이너 내부 3000 → 호스트 3001
    networks:
      - app-network

networks:
  app-network:
    driver: bridge
```

---

## 대안: 포트 분리 방식

도메인 1개만 사용하고 싶은 경우:

### 구성

| 서비스 | 외부 URL | iptime 포워딩 |
|-------|---------|--------------|
| n8n | https://krdn-n8n.duckdns.org/ | 443 → 192.168.0.50:443 |
| web | https://krdn-n8n.duckdns.org:8443/ | 8443 → 192.168.0.50:8443 |
| web2 | https://krdn-n8n.duckdns.org:9443/ | 9443 → 192.168.0.50:9443 |

### iptime 포트포워딩 설정

```
관리페이지(192.168.0.1) → 고급설정 → NAT/라우터 관리 → 포트포워드 설정

┌─────────────┬───────────────┬──────────────────┬─────────────┐
│ 규칙이름     │ 외부포트       │ 내부 IP 주소      │ 내부포트     │
├─────────────┼───────────────┼──────────────────┼─────────────┤
│ HTTPS       │ 443           │ 192.168.0.50     │ 443         │
│ HTTP        │ 80            │ 192.168.0.50     │ 80          │
│ web-https   │ 8443          │ 192.168.0.50     │ 8443        │
│ web2-https  │ 9443          │ 192.168.0.50     │ 9443        │
└─────────────┴───────────────┴──────────────────┴─────────────┘
```

### 단점

- 비표준 포트라 일부 네트워크(회사, 공공 와이파이)에서 차단될 수 있음
- URL에 포트 번호를 포함해야 해서 불편함
- 각 포트별로 별도 Nginx server 블록 필요

---

## 핵심 개념

### Virtual Host (가상 호스트)

모든 요청이 같은 IP:443으로 들어와도 Nginx는 HTTP `Host` 헤더를 보고 라우팅합니다.

```
요청: GET / HTTP/1.1
      Host: krdn-web.duckdns.org  ← 이 헤더로 구분

Nginx: krdn-web.duckdns.org → proxy_pass http://127.0.0.1:3000
       krdn-web2.duckdns.org → proxy_pass http://127.0.0.1:3001
```

### SNI (Server Name Indication)

TLS 핸드셰이크 시 클라이언트가 접속하려는 도메인을 알려주어, 서버가 올바른 SSL 인증서를 선택할 수 있게 합니다.

### 127.0.0.1 바인딩의 중요성

```yaml
ports:
  - "127.0.0.1:3000:3000"  # ✅ 안전 - 로컬만 접근
  - "3000:3000"            # ❌ 위험 - 외부 직접 접근 가능
```

로컬 바인딩으로 외부에서 직접 컨테이너 포트에 접근하는 것을 차단합니다.

### 포트 선택 가이드

| 범위 | 용도 |
|-----|------|
| 3000-3999 | 개발/웹앱용 관례적 범위 |
| 8000-8999 | 대체 HTTP 서비스 |
| 8443, 9443 | 대체 HTTPS 서비스 |

---

## 관련 문서

- [[Network-Architecture|네트워크 아키텍처]]
- [[Home|홈]]
