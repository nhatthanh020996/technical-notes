# Backend Security Best Practices

Stack: **Python · PostgreSQL · Kong · Kafka · Redis · Docker · Nginx**

Checklist dùng để self-review trước khi deploy. Mỗi mục có ví dụ ❌ sai / ✅ đúng. Đi kèm khóa học ở [README.md](README.md).

### Mục lục

1. [Nguyên tắc chung](#1-nguyên-tắc-chung)
2. [Python](#2-python)
3. [Authentication & Authorization](#3-authentication--authorization)
4. [PostgreSQL](#4-postgresql)
5. [Nginx](#5-nginx)
6. [Kong](#6-kong)
7. [Redis](#7-redis)
8. [Kafka](#8-kafka)
9. [Docker](#9-docker)
10. [Secrets, Logging, Dependencies](#10-secrets-logging-dependencies)
11. [Checklist tổng hợp](#11-checklist-tổng-hợp)

---

## 1. Nguyên tắc chung

- **Least privilege** — mỗi service, mỗi DB user, mỗi container chỉ có quyền tối thiểu.
- **Defense in depth** — Kong đã check token thì service vẫn check quyền; Docker network đã cô lập thì Redis vẫn phải có password.
- **Deny by default** — cái gì không cho phép rõ ràng thì chặn (ACL Kafka, CORS, firewall).
- **Không tin input** — từ user, từ header, từ message Kafka, từ Redis, từ service nội bộ khác.
- **Secure by default** — Postgres/Redis/Kafka khi cài mặc định đều không đủ an toàn cho production.

---

## 2. Python

### 2.1 Validate input bằng Pydantic

```python
# ❌ Nhận dict tùy ý
@app.post("/orders")
def create_order(body: dict): ...

# ✅ Schema chặt: kiểu, độ dài, range; extra field bị từ chối
from pydantic import BaseModel, ConfigDict, Field

class OrderCreate(BaseModel):
    model_config = ConfigDict(extra="forbid")
    product_id: int = Field(gt=0)
    quantity: int = Field(gt=0, le=100)
    note: str | None = Field(default=None, max_length=500)
```

`extra="forbid"` đồng thời chặn **mass assignment** (user gửi thêm `"is_admin": true` hoặc `"price": 0`).

### 2.2 Không ghép chuỗi vào SQL

```python
# ❌ SQL injection: order_id = "1 OR 1=1"
cur.execute(f"SELECT * FROM orders WHERE id = {order_id}")

# ✅ psycopg: parameter
cur.execute("SELECT * FROM orders WHERE id = %s", (order_id,))

# ✅ SQLAlchemy
from sqlalchemy import text
db.execute(text("SELECT * FROM orders WHERE id = :id"), {"id": order_id})
```

Tên cột/bảng không truyền parameter được → whitelist:

```python
ALLOWED_SORT = {"created_at", "total", "id"}
sort = sort if sort in ALLOWED_SORT else "created_at"
```

### 2.3 Command injection & path traversal

```python
# ❌ filename = "a.pdf; rm -rf /"
subprocess.run(f"convert {filename} out.png", shell=True)

# ✅ list args, không shell
subprocess.run(["convert", filename, "out.png"], check=True, timeout=30)
```

```python
# ❌ filename = "../../etc/passwd"
open(f"/data/uploads/{filename}")

# ✅ resolve rồi kiểm tra vẫn nằm trong thư mục gốc
from pathlib import Path
BASE = Path("/data/uploads").resolve()
path = (BASE / filename).resolve()
if not path.is_relative_to(BASE):
    raise HTTPException(400)
```

### 2.4 Không deserialize dữ liệu không tin cậy

| ❌ Nguy hiểm | ✅ Thay bằng |
|---|---|
| `pickle.loads(data)` | `json.loads(data)` + Pydantic |
| `yaml.load(s)` | `yaml.safe_load(s)` |
| `eval(expr)` | parser riêng / `ast.literal_eval` cho literal |

`pickle.loads` trên dữ liệu attacker kiểm soát = **Remote Code Execution**. Đặc biệt chú ý khi lấy dữ liệu từ Redis và Kafka.

### 2.5 SSRF

```python
# ❌ User gửi url = "http://redis:6379" hoặc "http://169.254.169.254/latest/meta-data/"
requests.get(body.webhook_url)

# ✅ Whitelist domain + chặn IP nội bộ + timeout + không follow redirect
import ipaddress, socket
from urllib.parse import urlparse

ALLOWED_HOSTS = {"hooks.partner.com"}

def safe_get(url: str):
    u = urlparse(url)
    if u.scheme != "https" or u.hostname not in ALLOWED_HOSTS:
        raise ValueError("host not allowed")
    ip = ipaddress.ip_address(socket.gethostbyname(u.hostname))
    if ip.is_private or ip.is_loopback or ip.is_link_local:
        raise ValueError("internal address")
    return requests.get(url, timeout=5, allow_redirects=False)
```

### 2.6 Random & so sánh secret

```python
# ❌ random không dành cho security
token = "".join(random.choices(string.ascii_letters, k=32))

# ✅
import secrets, hmac
token = secrets.token_urlsafe(32)
hmac.compare_digest(received_sig, expected_sig)   # chống timing attack
```

### 2.7 Error handling & debug

- Production: `DEBUG=False` (Django), không `uvicorn --reload`, tắt `/docs` nếu API không public (`FastAPI(docs_url=None, redoc_url=None)`).
- Không trả exception ra client:

```python
@app.exception_handler(Exception)
async def unhandled(request, exc):
    logger.exception("unhandled error", extra={"path": request.url.path})
    return JSONResponse({"error": "internal_error"}, status_code=500)
```

### 2.8 Mọi call ra ngoài đều có timeout

`requests.get(url)` không timeout → một upstream chậm làm cạn worker → DoS. Luôn `timeout=...` cho HTTP, Postgres (`statement_timeout`), Redis (`socket_timeout`).

---

## 3. Authentication & Authorization

### 3.1 Hash password

```python
# ❌ hashlib.sha256(pw).hexdigest()  — quá nhanh, brute-force bằng GPU dễ dàng
# ✅ Argon2id
from argon2 import PasswordHasher
ph = PasswordHasher()
hashed = ph.hash(password)
ph.verify(hashed, password)   # raise VerifyMismatchError nếu sai
```

### 3.2 JWT

```python
import jwt   # PyJWT

# ❌ không chỉ định algorithms → có thể bị "alg confusion"
jwt.decode(token, key, options={"verify_signature": False})

# ✅
payload = jwt.decode(
    token,
    PUBLIC_KEY,
    algorithms=["RS256"],          # whitelist thuật toán
    audience="orders-api",
    issuer="https://auth.example.com",
)  # exp được check mặc định
```

- Access token ngắn (5–15 phút), refresh token dài hơn và lưu được để revoke.
- Payload JWT chỉ là base64 → **không** nhét email, số điện thoại, quyền chi tiết nhạy cảm.
- Logout / khóa tài khoản → đưa `jti` vào Redis denylist với TTL = thời gian còn lại của token.

### 3.3 Cookie (nếu dùng session/cookie)

```python
response.set_cookie(
    "session_id", sid,
    httponly=True,      # JS không đọc được → giảm thiệt hại XSS
    secure=True,        # chỉ gửi qua HTTPS
    samesite="lax",     # giảm CSRF, xem ../Computer Network/CSRF.md
    max_age=3600,
)
```

### 3.4 Authorization — chặn IDOR/BOLA

```python
# ❌ ai có token cũng xem được đơn của người khác
@app.get("/orders/{order_id}")
def get_order(order_id: int, user=Depends(current_user)):
    return repo.get(order_id)

# ✅ luôn ràng buộc theo owner ngay trong query
@app.get("/orders/{order_id}")
def get_order(order_id: int, user=Depends(current_user)):
    order = repo.get_by_owner(order_id, owner_id=user.id)
    if order is None:
        raise HTTPException(404)   # 404 thay vì 403 để không lộ resource tồn tại
    return order
```

- Kiểm tra quyền **ở server cho mọi endpoint**, kể cả endpoint "admin ẩn".
- Kong lo authentication; **service lo authorization**. Không chỉ dựa vào header `X-Consumer-Username` do Kong gắn nếu service có thể bị gọi trực tiếp không qua Kong.

### 3.5 Chống brute-force login

```python
def check_login_rate(r: redis.Redis, ip: str, username: str):
    key = f"login_fail:{ip}:{username}"
    n = r.incr(key)
    if n == 1:
        r.expire(key, 900)          # cửa sổ 15 phút
    if n > 5:
        raise HTTPException(429, "too many attempts")
```

Thông báo lỗi chung chung: "Sai username hoặc password" — không nói "username không tồn tại".

---

## 4. PostgreSQL

### 4.1 Tách role theo quyền

```sql
-- Role chạy migration (owner schema)
CREATE ROLE migrator LOGIN PASSWORD '...';
-- Role app dùng lúc runtime: chỉ CRUD dữ liệu, không DDL
CREATE ROLE app_rw LOGIN PASSWORD '...';
-- Role cho báo cáo
CREATE ROLE app_ro LOGIN PASSWORD '...';

REVOKE ALL ON SCHEMA public FROM PUBLIC;
GRANT USAGE ON SCHEMA public TO app_rw, app_ro;
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO app_rw;
GRANT USAGE ON ALL SEQUENCES IN SCHEMA public TO app_rw;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO app_ro;

-- Bảng tạo sau này cũng tự có quyền
ALTER DEFAULT PRIVILEGES FOR ROLE migrator IN SCHEMA public
  GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO app_rw;
```

App **không bao giờ** connect bằng `postgres` (superuser). Nếu dính SQL injection, attacker chỉ có quyền của `app_rw` — không `DROP TABLE`, không `COPY ... TO PROGRAM`.

### 4.2 `pg_hba.conf`

```
# TYPE    DATABASE  USER     ADDRESS          METHOD
local     all       postgres                  peer
hostssl   orders    app_rw   172.20.0.0/16    scram-sha-256
hostssl   orders    app_ro   172.20.0.0/16    scram-sha-256
host      all       all      0.0.0.0/0        reject
```

`postgresql.conf`:

```
listen_addresses = '*'               # trong Docker network; KHÔNG publish 5432 ra host
password_encryption = scram-sha-256
ssl = on
statement_timeout = '30s'            # hoặc đặt theo role: ALTER ROLE app_rw SET statement_timeout = '10s';
log_connections = on
log_statement = 'ddl'
```

### 4.3 Kết nối từ Python

```python
DSN = "postgresql://app_rw:${PW}@postgres:5432/orders?sslmode=verify-full&sslrootcert=/run/secrets/pg_ca.crt"
```

### 4.4 Khác

- Dữ liệu cực nhạy cảm (CCCD, số tài khoản) → mã hóa ở tầng app trước khi lưu, hoặc `pgcrypto`.
- Backup mã hóa, lưu tách biệt, **test restore định kỳ**.
- Multi-tenant → cân nhắc Row-Level Security (`ALTER TABLE orders ENABLE ROW LEVEL SECURITY`).

---

## 5. Nginx

```nginx
server {
    listen 80;
    server_name api.example.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    http2 on;
    server_name api.example.com;

    ssl_certificate     /etc/letsencrypt/live/api.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.example.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_prefer_server_ciphers off;

    server_tokens off;                       # ẩn version Nginx
    client_max_body_size 1m;                 # chống upload body khổng lồ
    client_body_timeout 10s;
    client_header_timeout 10s;

    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-Frame-Options "DENY" always;
    add_header Referrer-Policy "no-referrer" always;
    add_header Content-Security-Policy "default-src 'none'; frame-ancestors 'none'" always;  # cho JSON API

    # Chặn file nhạy cảm
    location ~ /\.(git|env|svn) { deny all; }

    location / {
        proxy_pass http://kong:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $remote_addr;   # ghi đè, không append header client gửi lên
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Lưu ý `X-Forwarded-For`: nếu dùng `$proxy_add_x_forwarded_for` ở lớp ngoài cùng thì client tự gửi `X-Forwarded-For: 1.2.3.4` là giả được IP → bypass rate limit theo IP. Lớp edge nên **ghi đè**. Các lớp phía sau (Kong) chỉ tin `X-Forwarded-For` từ IP của Nginx (`trusted_ips` trong Kong).

Rate limit thô ở Nginx (chống flood trước khi tới Kong):

```nginx
limit_req_zone $binary_remote_addr zone=perip:10m rate=20r/s;
# trong location:
limit_req zone=perip burst=40 nodelay;
```

---

## 6. Kong

### 6.1 Admin API không bao giờ public

`kong.conf` / env:

```
admin_listen = 127.0.0.1:8001          # hoặc tắt hẳn khi dùng DB-less + kong.yml
trusted_ips = 172.20.0.0/16            # chỉ tin X-Forwarded-For từ Nginx
real_ip_header = X-Forwarded-For
```

Ai vào được Admin API là tạo được route trỏ tới bất kỳ service nội bộ nào, xóa plugin auth, tạo consumer mới → coi như mất toàn bộ hệ thống.

### 6.2 Declarative config mẫu (DB-less)

```yaml
_format_version: "3.0"

services:
  - name: orders
    url: http://orders-api:8000
    connect_timeout: 5000
    read_timeout: 15000
    routes:
      - name: orders-route
        paths: ["/api/orders"]
        protocols: ["http"]           # TLS đã terminate ở Nginx
        strip_path: false
    plugins:
      - name: jwt                     # authentication
      - name: rate-limiting
        config:
          minute: 60
          policy: redis               # đếm chung giữa nhiều node Kong
          redis:
            host: redis
            port: 6379
            username: kong
            password: "{vault://env/kong-redis-password}"
      - name: request-size-limiting
        config:
          allowed_payload_size: 1     # MB
      - name: cors
        config:
          origins: ["https://app.example.com"]   # không dùng "*" khi có credentials
          credentials: true
          methods: ["GET", "POST", "PATCH", "DELETE"]
```

### 6.3 Nguyên tắc

- Mọi route đều có plugin auth, trừ một danh sách public rõ ràng (`/health`, `/auth/login`).
- Route `/auth/login` có rate limit **chặt hơn** route thường.
- Kong gắn header `X-Consumer-*` cho upstream → upstream chỉ tin header này khi **chắc chắn** request đến từ Kong (service không publish port, nằm trong network chỉ Kong vào được).
- Xóa các header client tự gửi có tên trùng (`X-Consumer-ID`, `X-User-Id`) — dùng plugin `request-transformer` với `remove.headers` nếu service đọc các header đó.

---

## 7. Redis

### 7.1 ACL thay vì một password chung

`users.acl`:

```
user default off
user orders-api on >STRONG_PW_1 ~orders:* ~session:* +@read +@write -@dangerous
user kong       on >STRONG_PW_2 ~ratelimit:* +@read +@write -@dangerous
user admin      on >STRONG_PW_3 ~* +@all
```

`redis.conf`:

```
aclfile /etc/redis/users.acl
protected-mode yes
bind 0.0.0.0                 # chỉ trong Docker network, KHÔNG publish 6379 ra host
port 6379
# Redis 6+ có thể bật TLS: tls-port, tls-cert-file, tls-key-file
```

`-@dangerous` chặn `FLUSHALL`, `CONFIG`, `DEBUG`, `KEYS`, ... cho user của app.

### 7.2 Từ Python

```python
import redis
r = redis.Redis(
    host="redis", port=6379,
    username="orders-api", password=os.environ["REDIS_PASSWORD"],
    socket_timeout=2, decode_responses=True,
)
# ✅ lưu JSON
r.set("session:abc", json.dumps({"user_id": 42}), ex=3600)
# ❌ r.set("session:abc", pickle.dumps(obj)) — ai ghi được Redis là RCE được app
```

### 7.3 Khác

- Mọi key cache/session có TTL.
- Không lưu password, token gốc trong Redis; session chỉ chứa id, quyền tra lại DB hoặc cache có TTL ngắn.
- Không dùng `KEYS *` trong code (block Redis) → dùng `SCAN`.

---

## 8. Kafka

### 8.1 Broker: SASL_SSL + ACL

`server.properties` (rút gọn):

```
listeners=SASL_SSL://0.0.0.0:9093
advertised.listeners=SASL_SSL://kafka:9093
security.inter.broker.protocol=SASL_SSL
sasl.enabled.mechanisms=SCRAM-SHA-512
sasl.mechanism.inter.broker.protocol=SCRAM-SHA-512

ssl.keystore.location=/etc/kafka/secrets/kafka.keystore.jks
ssl.truststore.location=/etc/kafka/secrets/kafka.truststore.jks

# KRaft: StandardAuthorizer; ZooKeeper mode: kafka.security.authorizer.AclAuthorizer
authorizer.class.name=org.apache.kafka.metadata.authorizer.StandardAuthorizer
allow.everyone.if.no.acl.found=false
super.users=User:admin
```

ACL theo nguyên tắc least privilege:

```bash
# orders-api chỉ được ghi topic orders
kafka-acls.sh --bootstrap-server kafka:9093 --command-config admin.properties \
  --add --allow-principal User:orders-api --operation Write --topic orders

# email-worker chỉ được đọc topic orders, trong group email-worker
kafka-acls.sh --bootstrap-server kafka:9093 --command-config admin.properties \
  --add --allow-principal User:email-worker --operation Read --topic orders --group email-worker
```

### 8.2 Client Python (confluent-kafka)

```python
from confluent_kafka import Producer

producer = Producer({
    "bootstrap.servers": "kafka:9093",
    "security.protocol": "SASL_SSL",
    "sasl.mechanisms": "SCRAM-SHA-512",
    "sasl.username": "orders-api",
    "sasl.password": os.environ["KAFKA_PASSWORD"],
    "ssl.ca.location": "/run/secrets/kafka_ca.pem",
})
```

### 8.3 Consumer coi message là untrusted

```python
class OrderCreatedEvent(BaseModel):
    model_config = ConfigDict(extra="forbid")
    order_id: int
    user_id: int
    email: EmailStr

def handle(msg):
    try:
        event = OrderCreatedEvent.model_validate_json(msg.value())
    except ValidationError:
        logger.warning("invalid event", extra={"offset": msg.offset()})
        send_to_dlq(msg)          # dead-letter topic, không crash consumer
        return
    send_email(event)
```

- Không đưa password, token, số thẻ vào message. PII hạn chế tối đa (gửi `user_id`, consumer tự tra).
- Topic chứa dữ liệu nhạy cảm đặt `retention.ms` hợp lý.

---

## 9. Docker

### 9.1 Dockerfile

```dockerfile
# ❌
FROM python:latest
ENV DB_PASSWORD=supersecret          # lộ qua `docker history` / `docker inspect`
COPY . .
RUN pip install -r requirements.txt
CMD ["python", "main.py"]            # chạy bằng root

# ✅
FROM python:3.12-slim AS builder
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir --prefix=/install -r requirements.txt

FROM python:3.12-slim
RUN useradd --create-home --uid 10001 app
WORKDIR /app
COPY --from=builder /install /usr/local
COPY --chown=app:app app/ ./app/
USER app
EXPOSE 8000
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

`.dockerignore`:

```
.git
.env
*.pem
__pycache__
tests/
```

### 9.2 docker-compose

```yaml
services:
  nginx:
    image: nginx:1.27-alpine
    ports: ["80:80", "443:443"]        # DUY NHẤT service publish port
    networks: [edge]

  kong:
    image: kong:3.9
    networks: [edge, backend, data]    # data: để Kong dùng Redis cho rate-limiting
    # KHÔNG publish 8001 (Admin API)

  orders-api:
    image: orders-api:1.4.2
    networks: [backend, data]
    read_only: true
    tmpfs: [/tmp]
    cap_drop: [ALL]
    security_opt: ["no-new-privileges:true"]
    secrets: [db_password, redis_password, kafka_password]
    deploy:
      resources:
        limits: {cpus: "1", memory: 512M}

  postgres:
    image: postgres:17
    networks: [data]                   # KHÔNG có `ports:`
    secrets: [db_password]
    environment:
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password

  redis:
    image: redis:7.4
    networks: [data]
  kafka:
    image: apache/kafka:3.9.0
    networks: [data]

networks:
  edge:
  backend:
    internal: true                     # không ra Internet
  data:
    internal: true

secrets:
  db_password:
    file: ./secrets/db_password.txt   # file này nằm trong .gitignore
  redis_password:
    file: ./secrets/redis_password.txt
  kafka_password:
    file: ./secrets/kafka_password.txt
```

Kết quả: Nginx không tới được Postgres/Redis/Kafka trực tiếp; từ Internet chỉ thấy port 80/443.

### 9.3 Không được làm

- `privileged: true`
- Mount `/var/run/docker.sock` vào container ứng dụng (= quyền root trên host).
- `network_mode: host` cho service ứng dụng.
- Tag `latest` trong production — pin version hoặc digest.

Scan: `trivy image orders-api:1.4.2 --severity HIGH,CRITICAL`.

---

## 10. Secrets, Logging, Dependencies

### 10.1 Secrets

- Không hard-code, không commit `.env` (thêm vào `.gitignore`), không bake vào image.
- Đọc từ Docker secrets (`/run/secrets/...`) hoặc secret manager (Vault, AWS Secrets Manager...).
- Mỗi service một credential riêng → lộ một cái không lan ra cả hệ thống, và rotate được độc lập.
- Quét: `gitleaks detect` trong CI. Secret đã lỡ commit → **rotate ngay**, xóa khỏi history là chưa đủ.

### 10.2 Logging

```python
SENSITIVE = {"password", "token", "access_token", "refresh_token", "authorization", "card_number"}

def mask(d: dict) -> dict:
    return {k: ("***" if k.lower() in SENSITIVE else v) for k, v in d.items()}
```

Nên log (dạng JSON, có `request_id`, `user_id`, `ip`):

- Login thành công / thất bại, đổi password, đổi quyền.
- 401, 403, 429 — tăng đột biến là dấu hiệu bị tấn công.
- Lỗi validate message Kafka, message vào DLQ.

Không log: password, token, cookie, header `Authorization`, toàn bộ request body.

### 10.3 Dependencies

- Lock version: `uv.lock` / `poetry.lock` / `pip-compile --generate-hashes`.
- CI chạy: `pip-audit`, `bandit -r app/`, `trivy image`, `gitleaks`.
- Bật Dependabot/Renovate để nhận PR update.

---

## 11. Checklist tổng hợp

**Python**
- [ ] Mọi input qua Pydantic schema, `extra="forbid"`
- [ ] Không f-string/`+` trong SQL; cột động dùng whitelist
- [ ] Không `pickle`/`yaml.load`/`eval` trên dữ liệu ngoài
- [ ] Không `shell=True`; path được resolve và kiểm tra
- [ ] URL từ user: whitelist + chặn IP nội bộ
- [ ] Mọi network call có timeout
- [ ] Production không debug, không trả stack trace

**Auth**
- [ ] Password hash bằng Argon2id/bcrypt
- [ ] JWT: whitelist `algorithms`, check `exp`/`aud`/`iss`, TTL ngắn
- [ ] Mọi endpoint check quyền theo owner (chống IDOR)
- [ ] Rate limit login
- [ ] Cookie `HttpOnly`, `Secure`, `SameSite`

**PostgreSQL**
- [ ] App không dùng superuser; tách `migrator` / `app_rw` / `app_ro`
- [ ] `scram-sha-256`, `hostssl`, `reject` mặc định trong `pg_hba.conf`
- [ ] Không publish 5432
- [ ] `statement_timeout`
- [ ] Backup mã hóa + đã test restore

**Nginx**
- [ ] Chỉ TLS 1.2/1.3, HSTS, redirect 80 → 443
- [ ] `server_tokens off`, `client_max_body_size`, timeout
- [ ] Security headers
- [ ] `X-Forwarded-For` bị ghi đè ở edge

**Kong**
- [ ] Admin API không public
- [ ] Mọi route có auth (trừ whitelist public)
- [ ] Rate limit, request size limit
- [ ] CORS không dùng `*` khi có credentials
- [ ] `trusted_ips` chỉ chứa IP Nginx

**Redis**
- [ ] `user default off`, ACL theo service, `-@dangerous`
- [ ] Không publish 6379
- [ ] Không lưu pickle; mọi key có TTL

**Kafka**
- [ ] `SASL_SSL`, không còn listener `PLAINTEXT` ra ngoài
- [ ] `allow.everyone.if.no.acl.found=false`, ACL theo topic/group
- [ ] Consumer validate schema, có DLQ
- [ ] Không có secret/PII thừa trong message

**Docker**
- [ ] Image slim, pin version, multi-stage
- [ ] `USER` non-root
- [ ] Không secret trong image/`ENV`
- [ ] `read_only`, `cap_drop: ALL`, `no-new-privileges`, resource limit
- [ ] Chỉ Nginx publish port; network `internal: true` cho data
- [ ] Không mount `docker.sock`, không `privileged`

**Vận hành**
- [ ] Secret qua Docker secrets / secret manager, mỗi service một credential
- [ ] Log security event dạng JSON, đã mask dữ liệu nhạy cảm
- [ ] CI: `bandit`, `pip-audit`, `trivy`, `gitleaks`
