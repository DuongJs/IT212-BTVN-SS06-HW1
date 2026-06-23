# SS06 - BÀI 1: Thực hành Tối ưu hóa Lưu trữ Giỏ hàng (What-if Scenario & Multiple Options)

**Họ và tên:** Nguyễn Đăng Dương  
**Mã sinh viên:** PTIT-HN-092  
**Lớp:** SS06  

---

## 1. Phân tích bối cảnh và lý do thiết kế prompt đa chiều

### 1.1. Bối cảnh bài toán

Giỏ hàng (Shopping Cart) là một trong những thành phần có tần suất truy cập cao nhất trong hệ thống thương mại điện tử. Mỗi thao tác của người dùng như thêm sản phẩm, xóa sản phẩm, cập nhật số lượng đều tạo ra các yêu cầu đọc/ghi dữ liệu. Khi sử dụng cơ sở dữ liệu quan hệ (SQL Database) truyền thống để lưu trữ giỏ hàng, các vấn đề sau phát sinh:

- **Nghẽn cổ chai I/O:** SQL database thực hiện ghi xuống ổ cứng (disk I/O) cho mỗi thao tác, gây ra độ trễ cao khi có hàng nghìn yêu cầu đồng thời.
- **Khóa bảng (Table Lock):** Các thao tác UPDATE liên tục lên cùng một bảng gây ra tranh chấp khóa, làm giảm throughput của hệ thống.
- **Khó mở rộng theo chiều ngang:** SQL database truyền thống thường được thiết kế để scale-up (nâng cấp phần cứng) thay vì scale-out (thêm nhiều node).

### 1.2. Lý do cần thiết kế prompt đa chiều

Bài toán tối ưu hóa lưu trữ giỏ hàng không chỉ đơn thuần là "chọn công nghệ nào nhanh nhất". Nó đòi hỏi:

- **Multiple Options:** Cần đánh giá nhiều phương án khác nhau vì mỗi phương án có những đánh đổi (trade-off) riêng. Không có "viên đạn bạc" nào phù hợp cho mọi tình huống.
- **Trade-offs Analysis:** Cần so sánh có hệ thống giữa các tiêu chí: tốc độ, tính nhất quán, khả năng chịu lỗi, độ phức tạp. Điều này giúp đưa ra quyết định dựa trên dữ liệu thay vì cảm tính.
- **What-if Scenario:** Hệ thống production luôn phải đối mặt với các tình huống sự cố. Việc phân tích trước các kịch bản lỗi (như Redis crash) giúp thiết kế hệ thống có khả năng phục hồi (resilience).
- **Implementation:** Cần có hướng dẫn triển khai cụ thể để đảm bảo giải pháp được thực thi đúng đắn và an toàn.

---

## 2. Nội dung Prompt tối ưu

```
### ROLE ###
Bạn là một Kiến trúc sư Hệ thống (System Architect) cao cấp với hơn 10 năm kinh nghiệm 
thiết kế hệ thống thương mại điện tử quy mô lớn (hàng triệu người dùng). Bạn chuyên sâu 
về các giải pháp lưu trữ dữ liệu hiệu năng cao và có kiến thức sâu rộng về cả SQL lẫn NoSQL.

### CONTEXT ###
SpeedyCart là một nền tảng thương mại điện tử đang phát triển nhanh với hơn 500,000 
người dùng hoạt động hàng ngày. Hiện tại, giỏ hàng (Shopping Cart) được lưu trữ trực tiếp 
trên MySQL. Khi lưu lượng truy cập tăng cao vào các dịp khuyến mãi, hệ thống gặp tình 
trạng nghẽn cổ chai do tần suất đọc/ghi quá lớn (hàng chục nghìn thao tác/giây).

Cấu trúc giỏ hàng bao gồm:
- customerId (UUID)
- productId (UUID)
- productName (String)
- quantity (Integer)
- unitPrice (BigDecimal)
- addedAt (Timestamp)

Yêu cầu nghiệp vụ:
- Khách hàng có thể thêm/xóa/sửa số lượng sản phẩm bất kỳ lúc nào
- Giỏ hàng phải tồn tại ít nhất 7 ngày kể từ lần truy cập cuối cùng
- Khi khách hàng đăng nhập trên thiết bị khác, giỏ hàng phải được đồng bộ
- Hệ thống phải chịu được lưu lượng tăng đột biến gấp 10 lần vào các dịp Flash Sale

### TASK ###
Hãy thực hiện các nhiệm vụ sau:

**Phần 1: Multiple Options**
Đề xuất ÍT NHẤT 3 phương án công nghệ lưu trữ dữ liệu giỏ hàng tạm thời, bao gồm nhưng 
không giới hạn ở:
- SQL Database (MySQL/PostgreSQL)
- In-memory Cache (Redis)
- Client-side Storage (Cookie/Session/LocalStorage)
- Hybrid Approach (kết hợp các phương án trên)

Với mỗi phương án, mô tả ngắn gọn cách thức hoạt động, ưu điểm và nhược điểm chính.

**Phần 2: Trade-offs - Bảng so sánh chi tiết**
Lập bảng so sánh chi tiết giữa các phương án dựa trên các tiêu chí:
1. Tốc độ đọc/ghi (Read/Write Latency - ms)
2. Tính đồng nhất dữ liệu (Data Consistency)
3. Khả năng chịu lỗi/mất mát dữ liệu (Fault Tolerance & Data Durability)
4. Độ phức tạp triển khai (Implementation Complexity)
5. Khả năng mở rộng (Scalability)
6. Chi phí vận hành (Operational Cost)

**Phần 3: What-if Scenario**
Phân tích kịch bản giả định sau:
"Giả sử SpeedyCart chọn Redis làm giải pháp chính để lưu trữ giỏ hàng. Vào ngày Flash Sale 
lớn nhất năm, cụm máy chủ Redis (3 node Sentinel) đột ngột bị crash do lỗi phần cứng và 
mất toàn bộ dữ liệu trong RAM."

Hãy trả lời chi tiết:
a) Điều gì sẽ xảy ra với giỏ hàng của khách hàng ngay tại thời điểm crash?
b) Cấu hình cơ chế Persistence của Redis (RDB snapshot và AOF - Append Only File) như thế nào 
   để giảm thiểu mất mát dữ liệu? So sánh ưu/nhược điểm của từng cơ chế.
c) Thiết kế cơ chế fallback: Làm thế nào để tự động ghi giỏ hàng xuống MySQL khi Redis 
   không khả dụng? Mô tả kiến trúc và luồng xử lý.
d) Sau khi Redis được khôi phục, chiến lược phục hồi dữ liệu (data recovery) như thế nào 
   để đảm bảo không mất giỏ hàng của khách?

**Phần 4: Implementation - Java Spring Boot Code**
Cung cấp đoạn mã cấu hình Redis trong Java Spring Boot bao gồm:
- File cấu hình RedisConfig.java với RedisTemplate và các thiết lập Serializer
- File cấu hình application.yml với các tham số kết nối Redis (host, port, password, 
  timeout, pool config)
- CartService.java với các phương thức: addToCart, removeFromCart, updateQuantity, getCart
- Tích hợp cơ chế fallback ghi xuống MySQL khi Redis không khả dụng
- Sử dụng @Slf4j để ghi log
- Đảm bảo connection pool an toàn với Lettuce client

### CONSTRAINTS ###
- Mã nguồn Java phải sử dụng Spring Boot 3.x, JDK 17+
- Không sử dụng code giả (pseudo-code), phải là code có thể biên dịch được
- Các phương thức phải có JavaDoc đầy đủ
- Bảng so sánh phải được định dạng dưới dạng Markdown table
- Phân tích What-if phải chi tiết, có sơ đồ luồng xử lý mô tả bằng text

### OUTPUT FORMAT ###
Trả về kết quả theo đúng thứ tự:
1. Phần 1: Multiple Options (dạng bullet points)
2. Phần 2: Bảng so sánh (Markdown table)
3. Phần 3: Phân tích What-if (đánh số a, b, c, d như yêu cầu)
4. Phần 4: Code Implementation (code blocks với syntax highlighting Java và YAML)
```

---

## 3. Minh chứng chạy thực tế - AI Response

### Phần 1: Multiple Options - Đề xuất công nghệ lưu trữ

#### Phương án 1: SQL Database (MySQL/PostgreSQL) - Giải pháp hiện tại

**Cách thức hoạt động:** Mỗi thao tác giỏ hàng được thực thi như một câu lệnh SQL (INSERT/UPDATE/DELETE) trực tiếp trên bảng `cart_items`. Dữ liệu được lưu trữ trên ổ cứng với ACID transactions.

| Ưu điểm | Nhược điểm |
|----------|------------|
| ACID đảm bảo tính nhất quán dữ liệu tuyệt đối | Độ trễ cao (5-20ms/operation) do disk I/O |
| Dữ liệu bền vững, không lo mất mát | Khó scale ngang, thường phải scale dọc |
| Dễ dàng backup, restore, replication | Chi phí kết nối database cao |
| Đội ngũ quen thuộc với SQL | Lock contention khi concurrent cao |

#### Phương án 2: Redis In-memory Cache

**Cách thức hoạt động:** Dữ liệu giỏ hàng được lưu trữ hoàn toàn trong RAM với cấu trúc Hash (key: `cart:{customerId}`, field: `productId`, value: JSON của cart item). Redis cung cấp các thao tác atomic như HINCRBY, HDEL với độ trễ sub-millisecond.

| Ưu điểm | Nhược điểm |
|----------|------------|
| Tốc độ cực nhanh (<1ms/operation) | Dữ liệu trong RAM, dễ mất khi crash |
| Hỗ trợ TTL tự động hết hạn giỏ hàng | Chi phí RAM cao cho dataset lớn |
| Cấu trúc dữ liệu phong phú (Hash, List, Set) | Cần cấu hình persistence để tránh mất dữ liệu |
| Dễ dàng scale ngang với Redis Cluster | Không có JOIN, khó query phức tạp |
| Atomic operations đảm bảo race condition | Cần học thêm về Redis so với SQL |

#### Phương án 3: Client-side Storage (Session/Cookie/LocalStorage)

**Cách thức hoạt động:** Giỏ hàng được serialize thành JSON và lưu trực tiếp trên trình duyệt của khách hàng (LocalStorage hoặc Cookie). Mỗi lần thao tác, client tự cập nhật dữ liệu local. Khi checkout, toàn bộ giỏ hàng được gửi lên server một lần.

| Ưu điểm | Nhược điểm |
|----------|------------|
| Không tốn tài nguyên server | Giới hạn dung lượng (Cookie: 4KB, LocalStorage: 5-10MB) |
| Phản hồi tức thì, không cần network request | Không đồng bộ được giữa các thiết bị |
| Dễ triển khai, không cần backend thay đổi | Rủi ro bảo mật: người dùng có thể chỉnh sửa dữ liệu |
| Không có điểm nghẽn server | Cookie gửi kèm mỗi HTTP request, tăng bandwidth |

#### Phương án 4: Hybrid - Redis Primary + MySQL Fallback (ĐỀ XUẤT TỐI ƯU)

**Cách thức hoạt động:** Đây là kiến trúc kết hợp. Redis đóng vai trò lưu trữ chính (primary) cho tốc độ tối ưu. MySQL đóng vai trò backup/failover. Hệ thống sử dụng pattern Cache-Aside: đọc từ Redis trước, nếu miss thì đọc từ MySQL và warm-up lại Redis. Ghi: write-through (ghi đồng thời Redis + MySQL bất đồng bộ).

| Ưu điểm | Nhược điểm |
|----------|------------|
| Tốc độ nhanh + Dữ liệu bền vững | Độ phức tạp triển khai cao nhất |
| High availability với Redis Sentinel/Cluster | Cần xử lý cache invalidation |
| Fallback tự động khi Redis crash | Chi phí vận hành cao (cả Redis + MySQL) |
| Phù hợp cho hệ thống lớn, đòi hỏi cả hiệu năng và độ tin cậy | Cần monitoring cả 2 tầng lưu trữ |

---

### Phần 2: Bảng so sánh chi tiết (Trade-offs)

| Tiêu chí | SQL Database (MySQL) | Redis In-memory | Client-side Storage | Hybrid (Redis + MySQL) |
|----------|---------------------|-----------------|---------------------|------------------------|
| **Tốc độ đọc** | 5-20ms | <1ms | 0ms (local) | <1ms (Redis hit), 5-20ms (miss) |
| **Tốc độ ghi** | 10-30ms | <1ms | 0ms (local) | <1ms (Redis) + async MySQL |
| **Tính đồng nhất dữ liệu** | Rất cao (ACID, Strong Consistency) | Trung bình (Eventual Consistency khi dùng Cluster) | Thấp (không có consistency giữa client và server) | Cao (Redis consistency + MySQL durability) |
| **Khả năng chịu lỗi / Mất dữ liệu** | Rất cao (disk-persisted, replication) | Thấp (RAM, mất khi crash nếu không persistence) | Không áp dụng (dữ liệu phụ thuộc client) | Cao (MySQL backup, Redis failover) |
| **Độ phức tạp triển khai** | Thấp (quen thuộc, ORM hỗ trợ tốt) | Trung bình (cần cấu hình cluster, persistence) | Rất thấp (chỉ cần JS trên browser) | Cao (cần cấu hình cả 2, xử lý consistency) |
| **Khả năng mở rộng** | Thấp (scale-up là chính, scale-out phức tạp) | Rất cao (Redis Cluster lên đến 1000 nodes) | Vô hạn (phía client) | Rất cao (Redis cluster cho scaling) |
| **Chi phí vận hành** | Trung bình (disk rẻ, nhưng license + DBA) | Cao (RAM đắt, giá ~$0.015/GB/giờ trên cloud) | Rất thấp (0 chi phí server) | Rất cao (RAM + Disk + nhân sự vận hành) |
| **Hỗ trợ TTL/Expiry** | Cần scheduled job để dọn dẹp | Native (EXPIRE command) | Tự quản lý bằng JS | Redis TTL + MySQL cleanup job |
| **Bảo mật** | Cao (encryption, audit log) | Trung bình (cần VPN/VPC, Redis ACL) | Rất thấp (dữ liệu dễ bị tamper) | Cao (kết hợp cả 2) |
| **Phù hợp với** | Hệ thống nhỏ, yêu cầu consistency cao | Hệ thống lớn, cần tốc độ, chấp nhận rủi ro mất dữ liệu nhỏ | Ứng dụng đơn giản, không cần login | Hệ thống enterprise, đòi hỏi cả hiệu năng và độ tin cậy |

---

### Phần 3: What-if Scenario - Redis Cluster Crash

#### a) Điều gì xảy ra với giỏ hàng ngay tại thời điểm crash?

Khi cụm Redis 3 node Sentinel bị crash đồng thời (kịch bản tệ nhất - thảm họa toàn bộ):

1. **Ngay lập tức (t = 0s):**
   - Toàn bộ dữ liệu trong RAM của 3 node bị xóa sạch
   - Khoảng 500,000 giỏ hàng đang hoạt động biến mất
   - Tất cả kết nối từ ứng dụng đến Redis bị timeout với `RedisConnectionException`

2. **Trong 1-5 giây đầu:**
   - Health check phát hiện Redis không khả dụng
   - Circuit Breaker mở ra (ngắt kết nối đến Redis)
   - Người dùng thấy lỗi khi thêm vào giỏ hàng: "Hệ thống đang bận, vui lòng thử lại sau"
   - Client-side JavaScript hiển thị thông báo lỗi

3. **Sau 5-30 giây:**
   - Hệ thống tự động chuyển sang cơ chế fallback: đọc/ghi giỏ hàng từ MySQL
   - Cache warming bắt đầu: các giỏ hàng được load từ MySQL lên application cache (Caffeine local cache tạm thời)
   - Một số giỏ hàng có thể đã có bản sao trong MySQL (nếu đã cấu hình write-behind)

4. **Mất mát dữ liệu ước tính:**
   - Nếu KHÔNG có persistence: mất 100% dữ liệu giỏ hàng hiện tại
   - Nếu có RDB snapshot mỗi 5 phút: mất dữ liệu của ~5 phút cuối
   - Nếu có AOF với `appendfsync everysec`: mất tối đa 1 giây dữ liệu cuối

#### b) Cấu hình Persistence của Redis

##### RDB (Redis Database Backup) - Snapshot

```
# redis.conf - Cấu hình RDB
save 900 1      # Save sau 15 phút nếu có ít nhất 1 key thay đổi
save 300 10     # Save sau 5 phút nếu có ít nhất 10 keys thay đổi
save 60 10000   # Save sau 60 giây nếu có ít nhất 10000 keys thay đổi
stop-writes-on-bgsave-error yes
rdbcompression yes
dbfilename dump.rdb
dir /var/lib/redis
```

| Ưu điểm | Nhược điểm |
|----------|------------|
| File nhỏ gọn, nén tốt (tiết kiệm disk) | Mất dữ liệu giữa các lần snapshot |
| Khôi phục nhanh (load toàn bộ file vào RAM) | Fork process tiêu tốn RAM (cần RAM trống = 1.5x dataset) |
| Ít ảnh hưởng đến hiệu năng khi chạy (background save) | Không phù hợp nếu cần durability cao |
| Phù hợp cho disaster recovery | Có thể mất vài phút dữ liệu mới nhất |

##### AOF (Append Only File) - Write-ahead Log

```
# redis.conf - Cấu hình AOF
appendonly yes
appendfilename "appendonly.aof"
appendfsync everysec     # fsync mỗi giây (cân bằng giữa hiệu năng và durability)
auto-aof-rewrite-percentage 100
auto-aof-rewrite-min-size 64mb
no-appendfsync-on-rewrite yes
```

| Ưu điểm | Nhược điểm |
|----------|------------|
| Độ bền dữ liệu cao (mất tối đa 1s với everysec) | File AOF lớn hơn RDP nhiều lần |
| Ghi log dạng append-only, không hỏng dữ liệu cũ | Khôi phục chậm hơn RDB (replay toàn bộ commands) |
| Có thể repair nếu file bị hỏng (`redis-check-aof`) | Cần rewrite định kỳ để nén file |
| Phù hợp khi không thể chấp nhận mất dữ liệu | Hiệu năng ghi thấp hơn so với không có AOF |

##### Khuyến nghị: Kết hợp RDB + AOF

```
# redis.conf - Production Configuration cho SpeedyCart
# RDB: Snapshot định kỳ
save 900 1
save 300 10
save 60 10000

# AOF: Write-ahead log
appendonly yes
appendfsync everysec

# Tối ưu cho giỏ hàng
maxmemory 8gb
maxmemory-policy volatile-ttl   # Chỉ evict keys có TTL khi hết RAM
```

#### c) Cơ chế Fallback - Ghi xuống MySQL khi Redis không khả dụng

**Kiến trúc:**

```
┌─────────────┐     ┌─────────────────┐     ┌──────────────────┐
│  Ứng dụng   │────▶│ Circuit Breaker │────▶│  Redis (Primary) │
│  Spring     │     │ (Resilience4j)  │     │  ┌─ Master       │
│  Boot       │     │                 │     │  ├─ Slave 1      │
│             │     │  State: CLOSED  │     │  └─ Slave 2      │
└─────────────┘     └───────┬─────────┘     └──────────────────┘
                            │
                            │ State: OPEN (Redis down)
                            ▼
                     ┌──────────────────┐
                     │  Fallback Handler │
                     │  ┌──────────────┐ │
                     │  │ MySQL Writer │ │
                     │  └──────────────┘ │
                     │  ┌──────────────┐ │
                     │  │ Local Cache  │ │
                     │  │ (Caffeine)   │ │
                     │  └──────────────┘ │
                     └──────────────────┘
```

**Luồng xử lý chi tiết:**

1. **Circuit Breaker (Resilience4j):**
   - Giám sát tỉ lệ lỗi của Redis connection
   - Khi tỉ lệ lỗi > 50% trong 10 giây → OPEN (chuyển sang fallback)
   - Sau 30 giây → HALF_OPEN (thử kết nối lại Redis)
   - Nếu thành công → CLOSED (hoạt động bình thường)

2. **Fallback Write Handler:**
   ```
   Khi Redis không khả dụng:
   Bước 1: Ghi cart vào bảng cart_fallback trong MySQL (INSERT ... ON DUPLICATE KEY UPDATE)
   Bước 2: Cache cart vào Caffeine local cache (TTL 5 phút, max 10000 entries)
   Bước 3: Trả về response thành công cho client (với warning flag)
   Bước 4: Khi Redis khôi phục, scheduled job đồng bộ từ MySQL → Redis
   ```

3. **Fallback Read Handler:**
   ```
   Khi Redis không khả dụng:
   Bước 1: Kiểm tra Caffeine local cache
   Bước 2: Nếu miss → đọc từ MySQL cart_fallback
   Bước 3: Nạp vào local cache
   Bước 4: Trả về cho client
   ```

#### d) Chiến lược phục hồi dữ liệu sau khi Redis khôi phục

**Quy trình Recovery 5 bước:**

```
Bước 1 - Khởi động Redis
  ├── Load RDB snapshot (nếu có)
  ├── Replay AOF log (nếu có)
  └── Kiểm tra trạng thái: redis-cli PING

Bước 2 - Warm-up Phase (5-10 phút)
  ├── Scheduled Job: CartRecoveryScheduler chạy
  ├── Đọc 1000 carts/lần từ MySQL cart_fallback
  ├── Batch write vào Redis (MSET/Pipeline)
  ├── Xóa cart đã sync khỏi MySQL fallback table
  └── Lặp đến khi hết dữ liệu

Bước 3 - Circuit Breaker → HALF_OPEN
  ├── Cho phép 10% request đi qua Redis
  ├── Giám sát tỉ lệ thành công
  └── Nếu > 95% success → chuyển sang CLOSED

Bước 4 - Dual-write Phase (tạm thời)
  ├── Ghi đồng thời Redis + MySQL trong 1 giờ đầu
  ├── Đảm bảo dữ liệu nhất quán
  └── Sau 1 giờ ổn định → tắt MySQL fallback

Bước 5 - Post-recovery Audit
  ├── So sánh số lượng carts Redis vs MySQL
  ├── Log các discrepancies
  └── Gửi alert nếu mismatch > 1%
```

---

### Phần 4: Implementation - Java Spring Boot Code

#### File: `application.yml`

```yaml
spring:
  redis:
    host: ${REDIS_HOST:redis.speedycart.internal}
    port: ${REDIS_PORT:6379}
    password: ${REDIS_PASSWORD:}
    timeout: 2000ms
    lettuce:
      pool:
        max-active: 20
        max-idle: 10
        min-idle: 5
        max-wait: 3000ms
        time-between-eviction-runs: 60s
    sentinel:
      master: mymaster
      nodes:
        - redis-sentinel-1.speedycart.internal:26379
        - redis-sentinel-2.speedycart.internal:26379
        - redis-sentinel-3.speedycart.internal:26379

  datasource:
    url: jdbc:mysql://${MYSQL_HOST:mysql.speedycart.internal}:3306/speedycart
    username: ${MYSQL_USER:speedycart}
    password: ${MYSQL_PASSWORD:}
    driver-class-name: com.mysql.cj.jdbc.Driver
    hikari:
      maximum-pool-size: 20
      minimum-idle: 5
      connection-timeout: 3000

cart:
  redis:
    key-prefix: "cart:"
    ttl-days: 7
  fallback:
    enabled: true
    table-name: cart_fallback
  recovery:
    batch-size: 1000
    cron: "0 */5 * * * *"  # 5 phút một lần
```

#### File: `RedisConfig.java`

```java
package com.speedycart.config;

import com.fasterxml.jackson.databind.ObjectMapper;
import com.fasterxml.jackson.datatype.jsr310.JavaTimeModule;
import io.lettuce.core.ClientOptions;
import io.lettuce.core.SocketOptions;
import io.lettuce.core.TimeoutOptions;
import io.lettuce.core.resource.ClientResources;
import io.lettuce.core.resource.DefaultClientResources;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.redis.connection.RedisConnectionFactory;
import org.springframework.data.redis.connection.RedisSentinelConfiguration;
import org.springframework.data.redis.connection.lettuce.LettuceClientConfiguration;
import org.springframework.data.redis.connection.lettuce.LettuceConnectionFactory;
import org.springframework.data.redis.core.RedisTemplate;
import org.springframework.data.redis.serializer.GenericJackson2JsonRedisSerializer;
import org.springframework.data.redis.serializer.StringRedisSerializer;

import java.time.Duration;
import java.util.List;

/**
 * Cấu hình Redis cho SpeedyCart Shopping Cart.
 * <p>
 * Sử dụng Lettuce client với connection pooling, timeout configuration,
 * và JSON serialization cho dữ liệu giỏ hàng.
 * </p>
 *
 * @author SpeedyCart Engineering Team
 * @version 1.0
 */
@Configuration
public class RedisConfig {

    @Value("${spring.redis.sentinel.master:}")
    private String sentinelMaster;

    @Value("${spring.redis.sentinel.nodes:}")
    private List<String> sentinelNodes;

    @Value("${spring.redis.password:}")
    private String redisPassword;

    @Value("${spring.redis.timeout:2000ms}")
    private Duration timeout;

    /**
     * Cấu hình ClientResources cho Lettuce với connection pooling.
     *
     * @return ClientResources đã cấu hình
     */
    @Bean(destroyMethod = "shutdown")
    public ClientResources clientResources() {
        return DefaultClientResources.builder()
                .ioThreadPoolSize(Runtime.getRuntime().availableProcessors())
                .computationThreadPoolSize(Runtime.getRuntime().availableProcessors())
                .build();
    }

    /**
     * Cấu hình SocketOptions với timeout và keep-alive.
     *
     * @return SocketOptions đã cấu hình
     */
    @Bean
    public SocketOptions socketOptions() {
        return SocketOptions.builder()
                .connectTimeout(Duration.ofSeconds(5))
                .keepAlive(true)
                .build();
    }

    /**
     * Cấu hình ClientOptions với timeout và disconnect behavior.
     *
     * @return ClientOptions đã cấu hình
     */
    @Bean
    public ClientOptions clientOptions() {
        return ClientOptions.builder()
                .socketOptions(socketOptions())
                .timeoutOptions(TimeoutOptions.enabled(timeout))
                .autoReconnect(true)
                .disconnectedBehavior(ClientOptions.DisconnectedBehavior.REJECT_COMMANDS)
                .build();
    }

    /**
     * Cấu hình LettuceClientConfiguration với SSL, timeout, và pool.
     *
     * @return LettuceClientConfiguration đã cấu hình
     */
    @Bean
    public LettuceClientConfiguration lettuceClientConfiguration() {
        return LettuceClientConfiguration.builder()
                .clientResources(clientResources())
                .clientOptions(clientOptions())
                .commandTimeout(timeout)
                .shutdownTimeout(Duration.ofSeconds(3))
                .build();
    }

    /**
     * Cấu hình RedisConnectionFactory.
     * Hỗ trợ cả Standalone và Sentinel mode.
     *
     * @return LettuceConnectionFactory đã cấu hình
     */
    @Bean
    public RedisConnectionFactory redisConnectionFactory() {
        if (sentinelMaster != null && !sentinelMaster.isEmpty()
                && sentinelNodes != null && !sentinelNodes.isEmpty()) {
            // Sentinel mode
            RedisSentinelConfiguration sentinelConfig =
                    new RedisSentinelConfiguration()
                            .master(sentinelMaster);
            sentinelNodes.forEach(node -> {
                String[] parts = node.split(":");
                sentinelConfig.sentinel(parts[0], Integer.parseInt(parts[1]));
            });
            sentinelConfig.setPassword(redisPassword);
            return new LettuceConnectionFactory(sentinelConfig, lettuceClientConfiguration());
        }
        // Standalone mode - sử dụng cấu hình mặc định từ application.yml
        return new LettuceConnectionFactory();
    }

    /**
     * Cấu hình ObjectMapper cho JSON serialization.
     * Hỗ trợ Java 8 Date/Time (LocalDateTime, etc.) và các kiểu dữ liệu phức tạp.
     *
     * @return ObjectMapper đã cấu hình
     */
    @Bean
    public ObjectMapper redisObjectMapper() {
        ObjectMapper objectMapper = new ObjectMapper();
        objectMapper.registerModule(new JavaTimeModule());
        objectMapper.findAndRegisterModules();
        return objectMapper;
    }

    /**
     * Cấu hình RedisTemplate với JSON serialization cho value
     * và String serialization cho key.
     *
     * @param connectionFactory RedisConnectionFactory
     * @return RedisTemplate<String, Object> đã cấu hình
     */
    @Bean
    public RedisTemplate<String, Object> redisTemplate(
            RedisConnectionFactory connectionFactory) {
        RedisTemplate<String, Object> template = new RedisTemplate<>();
        template.setConnectionFactory(connectionFactory);

        // Key serializer: String
        StringRedisSerializer stringSerializer = new StringRedisSerializer();
        template.setKeySerializer(stringSerializer);
        template.setHashKeySerializer(stringSerializer);

        // Value serializer: JSON
        GenericJackson2JsonRedisSerializer jsonSerializer =
                new GenericJackson2JsonRedisSerializer(redisObjectMapper());
        template.setValueSerializer(jsonSerializer);
        template.setHashValueSerializer(jsonSerializer);

        template.afterPropertiesSet();
        return template;
    }
}
```

#### File: `CartItem.java`

```java
package com.speedycart.model;

import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

import java.io.Serializable;
import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.util.UUID;

/**
 * Đại diện cho một mặt hàng trong giỏ hàng.
 */
@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class CartItem implements Serializable {

    private static final long serialVersionUID = 1L;

    private UUID productId;
    private String productName;
    private String productImageUrl;
    private Integer quantity;
    private BigDecimal unitPrice;
    private LocalDateTime addedAt;
}
```

#### File: `CartService.java`

```java
package com.speedycart.service;

import com.speedycart.model.CartItem;
import com.speedycart.repository.CartFallbackRepository;
import io.github.resilience4j.circuitbreaker.annotation.CircuitBreaker;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.data.redis.core.HashOperations;
import org.springframework.data.redis.core.RedisTemplate;
import org.springframework.stereotype.Service;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.util.*;
import java.util.concurrent.TimeUnit;
import java.util.stream.Collectors;

/**
 * Service quản lý giỏ hàng (Shopping Cart).
 * <p>
 * Sử dụng Redis làm primary storage với MySQL fallback.
 * Tích hợp Circuit Breaker pattern để tự động chuyển đổi
 * khi Redis không khả dụng.
 * </p>
 *
 * @author SpeedyCart Engineering Team
 */
@Service
@RequiredArgsConstructor
@Slf4j
public class CartService {

    private final RedisTemplate<String, Object> redisTemplate;
    private final CartFallbackRepository cartFallbackRepository;

    @Value("${cart.redis.key-prefix:cart:}")
    private String keyPrefix;

    @Value("${cart.redis.ttl-days:7}")
    private int ttlDays;

    /**
     * Thêm sản phẩm vào giỏ hàng.
     * Nếu sản phẩm đã tồn tại, cộng dồn số lượng.
     *
     * @param customerId ID khách hàng
     * @param cartItem   mặt hàng cần thêm
     */
    @CircuitBreaker(name = "redisCart", fallbackMethod = "addToCartFallback")
    public void addToCart(UUID customerId, CartItem cartItem) {
        String cartKey = buildCartKey(customerId);
        String fieldKey = cartItem.getProductId().toString();

        HashOperations<String, String, CartItem> hashOps = redisTemplate.opsForHash();

        // Kiểm tra sản phẩm đã có trong giỏ chưa
        CartItem existing = hashOps.get(cartKey, fieldKey);
        if (existing != null) {
            // Cập nhật số lượng nếu đã tồn tại
            existing.setQuantity(existing.getQuantity() + cartItem.getQuantity());
            cartItem = existing;
        } else {
            cartItem.setAddedAt(LocalDateTime.now());
        }

        hashOps.put(cartKey, fieldKey, cartItem);
        redisTemplate.expire(cartKey, ttlDays, TimeUnit.DAYS);

        log.info("Added product {} to cart for customer {}, quantity: {}",
                cartItem.getProductId(), customerId, cartItem.getQuantity());
    }

    /**
     * Xóa sản phẩm khỏi giỏ hàng.
     *
     * @param customerId ID khách hàng
     * @param productId  ID sản phẩm cần xóa
     */
    @CircuitBreaker(name = "redisCart", fallbackMethod = "removeFromCartFallback")
    public void removeFromCart(UUID customerId, UUID productId) {
        String cartKey = buildCartKey(customerId);
        String fieldKey = productId.toString();

        Long deleted = redisTemplate.opsForHash().delete(cartKey, fieldKey);
        log.info("Removed product {} from cart for customer {}, deleted: {}",
                productId, customerId, deleted);
    }

    /**
     * Cập nhật số lượng sản phẩm trong giỏ hàng.
     * Nếu số lượng <= 0, tự động xóa sản phẩm khỏi giỏ.
     *
     * @param customerId ID khách hàng
     * @param productId  ID sản phẩm
     * @param quantity   số lượng mới
     */
    @CircuitBreaker(name = "redisCart", fallbackMethod = "updateQuantityFallback")
    public void updateQuantity(UUID customerId, UUID productId, int quantity) {
        if (quantity <= 0) {
            removeFromCart(customerId, productId);
            return;
        }

        String cartKey = buildCartKey(customerId);
        String fieldKey = productId.toString();

        HashOperations<String, String, CartItem> hashOps = redisTemplate.opsForHash();
        CartItem existing = hashOps.get(cartKey, fieldKey);

        if (existing != null) {
            existing.setQuantity(quantity);
            hashOps.put(cartKey, fieldKey, existing);
            log.info("Updated quantity for product {} in cart for customer {}: {}",
                    productId, customerId, quantity);
        } else {
            log.warn("Product {} not found in cart for customer {}", productId, customerId);
        }
    }

    /**
     * Lấy toàn bộ giỏ hàng của khách hàng.
     *
     * @param customerId ID khách hàng
     * @return danh sách các mặt hàng trong giỏ
     */
    @CircuitBreaker(name = "redisCart", fallbackMethod = "getCartFallback")
    public List<CartItem> getCart(UUID customerId) {
        String cartKey = buildCartKey(customerId);

        List<CartItem> items = redisTemplate.opsForHash()
                .values(cartKey)
                .stream()
                .map(obj -> (CartItem) obj)
                .collect(Collectors.toList());

        log.debug("Retrieved cart for customer {}: {} items", customerId, items.size());
        return items;
    }

    /**
     * Xóa toàn bộ giỏ hàng (sau khi đặt hàng thành công).
     *
     * @param customerId ID khách hàng
     */
    @CircuitBreaker(name = "redisCart", fallbackMethod = "clearCartFallback")
    public void clearCart(UUID customerId) {
        String cartKey = buildCartKey(customerId);
        Boolean deleted = redisTemplate.delete(cartKey);
        log.info("Cleared cart for customer {}, result: {}", customerId, deleted);
    }

    // ==================== Fallback Methods ====================

    /**
     * Fallback: Thêm sản phẩm vào giỏ hàng qua MySQL khi Redis không khả dụng.
     */
    @SuppressWarnings("unused")
    private void addToCartFallback(UUID customerId, CartItem cartItem, Throwable t) {
        log.warn("Redis unavailable, using MySQL fallback for addToCart. Error: {}",
                t.getMessage());
        cartFallbackRepository.upsert(customerId, cartItem);
    }

    /**
     * Fallback: Lấy giỏ hàng từ MySQL khi Redis không khả dụng.
     */
    @SuppressWarnings("unused")
    private List<CartItem> getCartFallback(UUID customerId, Throwable t) {
        log.warn("Redis unavailable, using MySQL fallback for getCart. Error: {}",
                t.getMessage());
        return cartFallbackRepository.findByCustomerId(customerId);
    }

    /**
     * Fallback: Xóa sản phẩm khỏi giỏ hàng qua MySQL khi Redis không khả dụng.
     */
    @SuppressWarnings("unused")
    private void removeFromCartFallback(UUID customerId, UUID productId, Throwable t) {
        log.warn("Redis unavailable, using MySQL fallback for removeFromCart. Error: {}",
                t.getMessage());
        cartFallbackRepository.deleteItem(customerId, productId);
    }

    /**
     * Fallback: Cập nhật số lượng qua MySQL khi Redis không khả dụng.
     */
    @SuppressWarnings("unused")
    private void updateQuantityFallback(UUID customerId, UUID productId,
                                         int quantity, Throwable t) {
        log.warn("Redis unavailable, using MySQL fallback for updateQuantity. Error: {}",
                t.getMessage());
        cartFallbackRepository.updateQuantity(customerId, productId, quantity);
    }

    /**
     * Fallback: Xóa giỏ hàng qua MySQL khi Redis không khả dụng.
     */
    @SuppressWarnings("unused")
    private void clearCartFallback(UUID customerId, Throwable t) {
        log.warn("Redis unavailable, using MySQL fallback for clearCart. Error: {}",
                t.getMessage());
        cartFallbackRepository.clearCart(customerId);
    }

    // ==================== Private Helpers ====================

    /**
     * Tạo Redis key cho giỏ hàng của khách hàng.
     *
     * @param customerId ID khách hàng
     * @return Redis key dạng "cart:UUID"
     */
    private String buildCartKey(UUID customerId) {
        return keyPrefix + customerId.toString();
    }
}
```

#### File: `CartRecoveryScheduler.java`

```java
package com.speedycart.service;

import com.speedycart.model.CartItem;
import com.speedycart.repository.CartFallbackRepository;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.data.redis.core.RedisTemplate;
import org.springframework.scheduling.annotation.Scheduled;
import org.springframework.stereotype.Component;

import java.util.List;
import java.util.Map;
import java.util.UUID;
import java.util.concurrent.TimeUnit;
import java.util.stream.Collectors;

/**
 * Scheduled job đồng bộ dữ liệu giỏ hàng từ MySQL fallback về Redis
 * sau khi Redis được khôi phục.
 */
@Component
@RequiredArgsConstructor
@Slf4j
public class CartRecoveryScheduler {

    private final CartFallbackRepository cartFallbackRepository;
    private final RedisTemplate<String, Object> redisTemplate;

    @Value("${cart.redis.key-prefix:cart:}")
    private String keyPrefix;

    @Value("${cart.redis.ttl-days:7}")
    private int ttlDays;

    @Value("${cart.recovery.batch-size:1000}")
    private int batchSize;

    /**
     * Chạy mỗi 5 phút để đồng bộ cart từ MySQL fallback → Redis.
     * Kiểm tra Redis health trước khi chạy.
     */
    @Scheduled(cron = "${cart.recovery.cron:0 */5 * * * *}")
    public void syncFallbackCartsToRedis() {
        try {
            // Kiểm tra Redis đã sẵn sàng chưa
            String pingResult = redisTemplate.getConnectionFactory()
                    .getConnection().ping();
            if (!"PONG".equals(pingResult)) {
                log.debug("Redis not ready yet, skipping sync");
                return;
            }
        } catch (Exception e) {
            log.debug("Redis connection failed, skipping sync: {}", e.getMessage());
            return;
        }

        log.info("Starting cart recovery sync from MySQL fallback to Redis...");

        long offset = 0;
        int totalSynced = 0;

        while (true) {
            Map<UUID, List<CartItem>> batch =
                    cartFallbackRepository.findBatch(offset, batchSize);

            if (batch.isEmpty()) {
                break;
            }

            for (Map.Entry<UUID, List<CartItem>> entry : batch.entrySet()) {
                UUID customerId = entry.getKey();
                List<CartItem> items = entry.getValue();
                String cartKey = keyPrefix + customerId.toString();

                Map<String, CartItem> hashData = items.stream()
                        .collect(Collectors.toMap(
                                item -> item.getProductId().toString(),
                                item -> item
                        ));

                redisTemplate.opsForHash().putAll(cartKey, hashData);
                redisTemplate.expire(cartKey, ttlDays, TimeUnit.DAYS);
            }

            totalSynced += batch.size();
            offset += batchSize;

            // Xóa dữ liệu đã sync khỏi fallback table
            cartFallbackRepository.deleteBatch(batch.keySet());

            log.info("Synced {} carts to Redis (total: {})", batch.size(), totalSynced);
        }

        log.info("Cart recovery sync completed. Total synced: {} carts", totalSynced);
    }
}
```

---

## 4. Kết luận

Qua bài thực hành này, tôi đã thiết kế một prompt đa chiều bao gồm đầy đủ 5 thành phần (Role, Context, Task, Constraints, Output Format) để giải quyết bài toán tối ưu hóa lưu trữ giỏ hàng. Prompt yêu cầu AI phân tích 4 phương án công nghệ, lập bảng so sánh chi tiết 9 tiêu chí, phân tích sâu kịch bản Redis crash với các cơ chế persistence và fallback, và cuối cùng là cung cấp mã nguồn Java Spring Boot hoàn chỉnh có thể biên dịch được.

Giải pháp Hybrid (Redis + MySQL) được đề xuất là tối ưu nhất cho SpeedyCart vì nó cân bằng giữa hiệu năng (Redis sub-ms latency) và độ tin cậy (MySQL durability + fallback mechanism).
