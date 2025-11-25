# docker-n8n Wiki

Production-ready n8n 배포를 위한 문서입니다.

## 📚 문서 목록

### 아키텍처
- [[Network-Architecture|네트워크 아키텍처]] - DuckDNS, iptime, Nginx, Docker 구성 상세
- [[Multi-Service-Port-Configuration|멀티 서비스 포트 구성]] - 여러 서비스 운영 시 포트 설정 가이드

### 설정
- Docker Compose 설정 (준비 중)
- Nginx 설정 (준비 중)
- 환경 변수 가이드 (준비 중)

### 운영
- 백업 및 복구 (준비 중)
- 업데이트 가이드 (준비 중)
- 트러블슈팅 (준비 중)

---

## 🔗 빠른 링크

| 항목 | 설명 |
|-----|------|
| [n8n 공식 문서](https://docs.n8n.io/) | n8n 공식 문서 |
| [GitHub 리포지토리](https://github.com/krdn/docker-n8n) | 소스 코드 |
| [DuckDNS](https://www.duckdns.org/) | 동적 DNS 서비스 |

---

## 🏗️ 시스템 구성 요약

```
인터넷 → DuckDNS → iptime(NAT) → Nginx(SSL) → Docker n8n
```

- **도메인**: krdn-n8n.duckdns.org
- **SSL**: Let's Encrypt (자동 갱신)
- **아키텍처**: Queue mode (n8n + worker + PostgreSQL + Redis)
