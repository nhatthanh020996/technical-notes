# Khóa học Backend Security cơ bản

Stack: **Python · PostgreSQL · Kong · Kafka · Redis · Docker · Nginx**

Đối tượng: backend developer đã viết được API bằng Python (FastAPI/Django/Flask), biết dùng Docker Compose, chưa học bài bản về security.

Mục tiêu sau khóa học:

- Nhìn một hệ thống là chỉ ra được chỗ nào bị tấn công (attack surface) và tấn công kiểu gì.
- Viết code Python không dính các lỗi phổ biến (injection, broken auth, lộ secret...).
- Cấu hình an toàn ở mức "production tối thiểu" cho từng thành phần trong stack.
- Có checklist để tự review trước khi deploy → xem [Best-Practices.md](Best-Practices.md).

---

## Kiến trúc dùng xuyên suốt khóa học

Mọi bài lab đều dựa trên một hệ thống mẫu "Order Service":

```
Internet
   │  HTTPS :443
   ▼
┌────────┐   ┌────────┐   ┌──────────────┐   ┌────────────┐
│ Nginx  │──▶│  Kong  │──▶│ orders-api   │──▶│ PostgreSQL │
│ (TLS)  │   │ (auth, │   │ (FastAPI)    │   └────────────┘
└────────┘   │  rate  │   │              │──▶ Redis (cache, session)
             │  limit)│   └──────┬───────┘
             └────────┘          │ produce
                                 ▼
                           ┌──────────┐    consume   ┌──────────────┐
                           │  Kafka   │─────────────▶│ email-worker │
                           └──────────┘              └──────────────┘
```

- Chỉ **Nginx** mở port ra Internet. Mọi thứ còn lại nằm trong Docker network nội bộ.
- **Kong** là cửa duy nhất vào các service: xác thực JWT, rate limit, giới hạn body size.
- **orders-api** không bao giờ được gọi trực tiếp từ ngoài.

Phần lớn lỗi security thực tế ở stack này **không nằm trong code** mà nằm ở cấu hình: Redis không password, Postgres mở port 5432 ra ngoài, Kong Admin API public, container chạy root.

---

## Lộ trình (8 module, ~6 tuần)

| # | Module | Thời lượng | Thành phần chính |
|---|--------|-----------|------------------|
| 0 | Tư duy security & Threat modeling | 0.5 tuần | Toàn hệ thống |
| 1 | Secure coding Python | 1 tuần | Python |
| 2 | Authentication & Authorization | 1 tuần | Python, Kong, Redis |
| 3 | Database security | 0.5 tuần | PostgreSQL |
| 4 | Edge: Nginx & Kong | 1 tuần | Nginx, Kong |
| 5 | Redis & Kafka security | 0.5 tuần | Redis, Kafka |
| 6 | Container security | 0.5 tuần | Docker |
| 7 | Secrets, Logging, Supply chain | 0.5 tuần | Toàn hệ thống |
| 8 | Final project | 0.5 tuần | Toàn hệ thống |

---

### Module 0 — Tư duy security & Threat modeling

**Nội dung**
- CIA triad: Confidentiality, Integrity, Availability.
- Defense in depth: không tin một lớp duy nhất (Kong check JWT rồi thì service vẫn phải check quyền).
- Least privilege: mỗi thành phần chỉ có đúng quyền cần thiết.
- Threat modeling bằng **STRIDE** (Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege).
- Đọc lướt **OWASP Top 10** và **OWASP API Security Top 10 (2023)** — dùng làm "bản đồ" cho các module sau.

**Lab**
- Vẽ data flow diagram của Order Service, đánh dấu trust boundary (Internet ↔ Nginx, Kong ↔ service, service ↔ DB).
- Với mỗi mũi tên, liệt kê ít nhất 1 threat theo STRIDE. Ví dụ: `orders-api → Redis` — Spoofing: container khác trong cùng network kết nối Redis không cần password.

---

### Module 1 — Secure coding Python

**Nội dung**
- Input validation với Pydantic: whitelist kiểu dữ liệu, độ dài, range.
- Injection: SQL injection, command injection (`subprocess` với `shell=True`), path traversal.
- Deserialization nguy hiểm: `pickle.loads`, `yaml.load`, `eval`.
- SSRF: API nhận URL từ user rồi `requests.get(url)` → gọi được vào `http://redis:6379` hoặc metadata cloud `169.254.169.254`.
- Mass assignment: nhận nguyên JSON rồi update vào model → user tự set `is_admin=true`.
- Error handling: không trả stack trace / câu SQL ra response.
- Dùng `secrets` thay vì `random` cho token.

**Lab**
- Cho sẵn một FastAPI app có 6 lỗi (SQLi, command injection, pickle, SSRF, mass assignment, debug mode). Học viên khai thác từng lỗi bằng `curl`, sau đó sửa.
- Chạy `bandit -r app/` và giải thích từng cảnh báo.

---

### Module 2 — Authentication & Authorization

**Nội dung**
- Lưu password: Argon2id / bcrypt, tại sao không dùng MD5/SHA256.
- Session (cookie + Redis) vs JWT: ưu nhược điểm, khi nào dùng cái nào.
- JWT pitfalls: `alg: none`, không check `exp`/`aud`/`iss`, secret yếu, nhét dữ liệu nhạy cảm vào payload (payload chỉ là base64).
- Access token ngắn hạn + refresh token, revoke token bằng Redis denylist.
- Cookie flags: `HttpOnly`, `Secure`, `SameSite` (liên hệ [CSRF.md](../Computer%20Network/CSRF.md), [CORS.md](../Computer%20Network/CORS.md)).
- Authorization: **BOLA/IDOR** — lỗi số 1 của API. `GET /orders/1002` trả đơn của người khác.
- Chia việc: Kong lo **authentication** (token hợp lệ không), service lo **authorization** (user này có quyền với resource này không).
- Brute-force & credential stuffing: rate limit login, lockout tạm thời bằng Redis.

**Lab**
- Implement login với Argon2 + JWT RS256.
- Khai thác IDOR trên `GET /orders/{id}` rồi sửa bằng check `order.user_id == current_user.id`.
- Viết rate limit login 5 lần/phút/IP bằng Redis `INCR` + `EXPIRE`.

---

### Module 3 — Database security (PostgreSQL)

**Nội dung**
- Parameterized query với psycopg / SQLAlchemy. Những chỗ không parameterize được (tên cột trong `ORDER BY`) → whitelist.
- Role & privilege: app user không phải superuser, không owner của schema; tách role `migrator` và `app_rw`, `app_ro`.
- `pg_hba.conf`: `scram-sha-256`, `hostssl`, giới hạn subnet.
- TLS giữa app ↔ Postgres (`sslmode=verify-full`).
- `statement_timeout` để chống query treo DB.
- Row-Level Security (giới thiệu) cho multi-tenant.
- Backup có mã hóa, test restore.

**Lab**
- Tạo 3 role, chứng minh `app_rw` không `DROP TABLE` được.
- Bật `log_statement = 'ddl'` và quan sát log khi có ai đó thay đổi schema.

---

### Module 4 — Edge: Nginx & Kong

**Nội dung**
- TLS: chỉ TLS 1.2/1.3, HSTS, redirect HTTP → HTTPS, Let's Encrypt.
- Security headers: `X-Content-Type-Options`, `X-Frame-Options`, `Content-Security-Policy`, `Referrer-Policy`.
- Ẩn version (`server_tokens off`), giới hạn `client_max_body_size`, timeout.
- `X-Forwarded-For` spoofing: chỉ tin header từ proxy đã biết (`set_real_ip_from`), nếu không rate limit theo IP sẽ bị bypass.
- Kong: plugin `jwt` / `key-auth`, `rate-limiting`, `request-size-limiting`, `ip-restriction`, `cors`.
- **Kong Admin API (8001) tuyệt đối không public** — ai vào được Admin API là tự tạo route/consumer được.
- Upstream service phải từ chối traffic không đi qua Kong (network isolation).

**Lab**
- Cấu hình Nginx đạt điểm A trên SSL Labs (hoặc `testssl.sh` ở local).
- Cấu hình Kong declarative (`kong.yml`): JWT + rate limit 60 req/phút. Dùng `hey`/`ab` bắn tải và quan sát HTTP 429.
- Thử gọi thẳng `orders-api:8000` từ ngoài → phải fail.

---

### Module 5 — Redis & Kafka security

**Nội dung — Redis**
- Redis mặc định không có auth → bật ACL, mỗi service một user, giới hạn key pattern và command.
- Chặn lệnh nguy hiểm: `FLUSHALL`, `CONFIG`, `KEYS`, `DEBUG`.
- Không bind `0.0.0.0` ra ngoài, bật `protected-mode`.
- Không lưu object bằng `pickle` vào Redis (ai ghi được vào Redis = RCE trên app).

**Nội dung — Kafka**
- Mặc định Kafka `PLAINTEXT`, không auth → ai vào được network là đọc/ghi mọi topic.
- `SASL_SSL` + `SCRAM-SHA-512`, ACL theo topic và consumer group.
- `allow.everyone.if.no.acl.found=false`.
- Consumer phải coi message là **untrusted input**: validate schema, không deserialize bằng pickle.
- Không đẩy PII/secret thô vào topic (topic retention lâu, nhiều consumer đọc).

**Lab**
- Kết nối Redis không password từ một container lạ → đọc được session. Sau đó bật ACL và lặp lại.
- Cấu hình Kafka SASL/SCRAM, tạo ACL: `orders-api` chỉ được Write topic `orders`, `email-worker` chỉ được Read.

---

### Module 6 — Container security (Docker)

**Nội dung**
- Base image nhỏ (`python:3.12-slim`), multi-stage build, pin version.
- Chạy non-root (`USER app`).
- Không bake secret vào image (`ENV`, `COPY .env`) — `docker history` sẽ lộ hết.
- `.dockerignore` loại `.git`, `.env`.
- Runtime hardening: `read_only`, `cap_drop: [ALL]`, `no-new-privileges`, giới hạn CPU/RAM.
- Network: tách network, chỉ publish port của Nginx; **không** `ports: "5432:5432"` cho DB.
- Không mount `/var/run/docker.sock` vào container (= root trên host).
- Scan image: `trivy image`.

**Lab**
- Lấy Dockerfile "xấu" (root, secret trong ENV, image 1GB), dùng `docker history` lộ secret, rồi refactor.
- `trivy image orders-api:latest` và xử lý CVE mức HIGH/CRITICAL.

---

### Module 7 — Secrets, Logging, Supply chain

**Nội dung**
- Secrets: env var qua Docker secrets / Vault / cloud secret manager; rotate định kỳ; không commit `.env` (dùng `gitleaks` để quét).
- Logging: log security event (login fail, 403, đổi quyền); **không** log password, token, số thẻ; dùng structured log (JSON) kèm `request_id`.
- Monitoring cơ bản: cảnh báo khi số 401/403/429 tăng đột biến.
- Supply chain: pin dependency (`requirements.txt` có hash hoặc `uv.lock`/`poetry.lock`), `pip-audit`, Dependabot/Renovate.

**Lab**
- Chạy `gitleaks detect` trên repo mẫu có secret bị commit trong history; dọn và rotate.
- Thêm middleware log JSON có `request_id`, mask field `password`/`token`.
- `pip-audit` và nâng version các package có CVE.

---

### Module 8 — Final project

Nhận một bản Order Service "chạy được nhưng không an toàn" (docker-compose đầy đủ 7 thành phần). Yêu cầu:

1. Viết threat model (STRIDE) ngắn gọn, 1 trang.
2. Tìm và khai thác ít nhất 8 lỗi (code + config).
3. Sửa toàn bộ, mỗi lỗi một commit, message ghi rõ lỗi và cách sửa.
4. Thêm CI chạy `bandit`, `pip-audit`, `trivy`, `gitleaks`.
5. Tự review bằng [Best-Practices.md](Best-Practices.md), đánh dấu từng mục.

**Tiêu chí đạt**: không còn port nào ngoài 443/80 public; không còn service nào chạy không auth (Postgres, Redis, Kafka, Kong Admin); pass hết tool scan ở mức HIGH.

---

## Tài liệu tham khảo

- OWASP Top 10 — https://owasp.org/www-project-top-ten/
- OWASP API Security Top 10 (2023) — https://owasp.org/API-Security/
- OWASP Cheat Sheet Series — https://cheatsheetseries.owasp.org/
- CIS Docker Benchmark, CIS PostgreSQL Benchmark
- Tài liệu chính thức: Kong (security plugins), Redis ACL, Kafka Security, PostgreSQL `pg_hba.conf`
