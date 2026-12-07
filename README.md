# QuickBite – Docker Compose với mạng ngoài (external network)

```
 quickbite-db/ (chạy độc lập)            quickbite-project/ (4 backend)
 ┌───────────────────────┐               ┌──────────────────────────────────┐
 │ quickbite-db (PG 15)  │◄── quickbite-net (external: true) ──► quickbite-user         :8081
 │ tạo mạng quickbite-net│               │ quickbite-restaurant  :8082      │
 └───────────────────────┘               │ quickbite-order       :8083      │
                                         │ quickbite-notification:8084      │
                                         └──────────────────────────────────┘
```

## Cấu trúc

```
.
├── quickbite-db/                 # stack DB độc lập (Session 4) – tạo mạng quickbite-net
│   ├── docker-compose.yml
│   └── init-db.sql               # 4 database + 4 user (database-per-service)
├── quickbite-project/
│   ├── docker-compose.yml        # ← file nộp bài: 4 service, mạng ngoài quickbite-net
│   ├── user-service/ restaurant-service/ order-service/ notification-service/
└── homework/session_05/exercise_02/compose_up.png
```

## Chạy

```bash
# 1. Database chạy độc lập, tạo mạng quickbite-net
cd quickbite-db && docker compose up -d

# 2. Build JAR cho 4 service (Dockerfile chỉ copy JAR có sẵn)
cd ../quickbite-project
for s in user restaurant order notification; do (cd $s-service && ./gradlew bootJar); done

# 3. Khởi chạy 4 backend
docker compose up -d --build
docker compose ps
```

## Điểm chính trong `quickbite-project/docker-compose.yml`

- **4 service**: `quickbite-user`, `quickbite-restaurant`, `quickbite-order`, `quickbite-notification`.
- **Mạng ngoài**:

  ```yaml
  networks:
    quickbite-net:
      external: true
  ```

  Compose **không tạo** mạng này mà dùng lại mạng `quickbite-net` do stack `quickbite-db` tạo ra.
  Nếu mạng chưa tồn tại, `docker compose up` báo lỗi
  `network quickbite-net declared as external, but could not be found` → phải chạy DB trước.
- **Port mapping**: `8081:8081`, `8082:8082`, `8083:8083`, `8084:8084`.
- **Biến môi trường DB** khai báo trực tiếp cho từng service, host là tên container `quickbite-db`
  (cùng mạng nên DNS nội bộ phân giải được):

  ```yaml
  SPRING_DATASOURCE_URL: jdbc:postgresql://quickbite-db:5432/quickbite_user_db
  SPRING_DATASOURCE_USERNAME: quickbite_user
  SPRING_DATASOURCE_PASSWORD: quickbite_user
  ```

- `order-service` gọi các service khác qua tên service: `http://quickbite-user:8081`, ...

## Kết quả

![compose ps](homework/session_05/exercise_02/compose_up.png)

`curl http://localhost:808{1..4}/actuator/health` → cả 4 trả về `"status":"UP"` với `db: PostgreSQL UP`.
