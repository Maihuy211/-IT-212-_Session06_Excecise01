# BÀI 1: THỰC HÀNH TỐI ƯU HÓA LƯU TRỮ GIỎ HÀNG (WHAT-IF SCENARIO & MULTIPLE OPTIONS)

## 1. Phân tích bối cảnh và lý do cần thiết kế prompt đa chiều cho bài toán này
- **Bối cảnh:** Giỏ hàng tạm thời (Shopping Cart) của khách hàng trên SpeedyCart có đặc tính: tần suất đọc/ghi cực kỳ cao. Mỗi khi khách hàng thêm sản phẩm mới, xóa sản phẩm hoặc thay đổi số lượng, hệ thống đều phải thực hiện thao tác cập nhật dữ liệu. Việc ghi trực tiếp vào cơ sở dữ liệu quan hệ (RDBMS SQL) truyền thống qua các câu lệnh SQL INSERT/UPDATE gây áp lực lớn cho I/O đĩa và làm cạn kiệt Connection Pool, tăng độ trễ trang web và làm nghẽn toàn bộ hệ thống khi có lượng truy cập lớn. Do đó, việc tìm kiếm và thiết kế một giải pháp lưu trữ tối ưu hơn (ví dụ: dùng caching, lưu trữ phân tán, hoặc lưu ở client) là cực kỳ cấp thiết.
- **Lý do cần thiết kế prompt đa chiều:**
  1. **Đa dạng hóa phương án (Multiple Options):** Giúp tránh được cái nhìn phiến diện, không bị phụ thuộc vào một công nghệ cố định nào mà nhìn thấy bức tranh tổng quan từ lưu trữ phía máy chủ (Redis, DB) đến lưu trữ phía khách hàng (Cookie, Session).
  2. **Đánh giá sự đánh đổi (Trade-offs):** Mỗi giải pháp đều có ưu và nhược điểm riêng. Việc yêu cầu AI lập bảng so sánh chi tiết dựa trên các tiêu chí cụ thể (Tốc độ đọc/ghi, Tính đồng nhất dữ liệu, Khả năng chịu lỗi, Độ phức tạp) giúp kiến trúc sư dễ dàng chọn lựa giải pháp tối ưu nhất cho từng giai đoạn phát triển của dự án.
  3. **Kịch bản giả định (What-if Scenario):** Dự đoán trước các rủi ro hệ thống (như sập nguồn máy chủ Redis) và thiết kế giải pháp khắc phục (cơ chế Persistence kết hợp fallback ghi tạm xuống SQL) giúp hệ thống bền bỉ (resilient) và không làm mất giỏ hàng của khách hàng.
  4. **Triển khai thực tế (Implementation):** Giúp chuyển đổi thiết kế kiến trúc thành mã nguồn cụ thể (Spring Boot Java), đảm bảo an toàn kết nối, tối ưu hóa Serialization để tránh lỗi runtime.

---

## 2. Nội dung Prompt tối ưu thiết kế gửi cho AI
Dưới đây là prompt được thiết kế chi tiết chứa đầy đủ các thành phần (Role, Context/Task, Constraints, What-if Scenario, Output Format):

```text
[Role]
Bạn là một System Architect và Senior Java Developer chuyên nghiệp, có nhiều kinh nghiệm trong việc tối ưu hóa hiệu năng hệ thống e-commerce quy mô lớn.

[Context & Task]
Hệ thống SpeedyCart của chúng tôi hiện đang bị nghẽn cổ chai và tăng độ trễ trang web do giỏ hàng tạm thời (Shopping Cart) của người dùng được ghi trực tiếp vào cơ sở dữ liệu quan hệ (SQL Database) với tần suất đọc/ghi cực kỳ lớn. Hãy phân tích và đề xuất giải pháp lưu trữ tối ưu hơn cho giỏ hàng tạm thời.

[Constraints & Requirements]
1. (Multiple Options): Đề xuất ít nhất 3 phương án công nghệ để lưu trữ giỏ hàng tạm thời (ví dụ: SQL Database truyền thống, In-memory Redis Cache, Client-side Cookie/Session...).
2. (Trade-offs): Lập bảng so sánh chi tiết giữa các phương án dựa trên các tiêu chí: Tốc độ đọc/ghi, Tính đồng nhất dữ liệu (Consistency), Khả năng chịu lỗi/mất mát dữ liệu (Durability), và Độ phức tạp triển khai.
3. (What-if Scenario): Giải quyết kịch bản giả định sau: "Chuyện gì xảy ra nếu cụm máy chủ Redis đột ngột bị crash hoặc mất nguồn điện? Làm thế nào để đảm bảo giỏ hàng của khách hàng không bị biến mất hoàn toàn?" Hãy hướng dẫn cách cấu hình cơ chế Persistence RDB/AOF của Redis kết hợp với cơ chế fallback ghi tạm xuống SQL Database ở tầng ứng dụng Java Spring Boot khi Redis không khả dụng.
4. (Implementation): Cung cấp mã nguồn cấu hình kết nối Redis (sử dụng RedisTemplate) bằng Java Spring Boot an toàn. Yêu cầu cấu hình Connection Pool (Lettuce hoặc Jedis), cấu hình serializer tránh dùng JdkSerializationRedisSerializer mặc định để lưu trữ JSON trực quan và dễ debug.

[Output Format]
Vui lòng trình bày rõ ràng theo cấu trúc:
- Phần 1: Các phương án công nghệ đề xuất và Bảng so sánh chi tiết.
- Phần 2: Giải pháp cho kịch bản What-if (Cấu hình Persistence của Redis & Cơ chế fallback tại tầng ứng dụng).
- Phần 3: Mã nguồn Java Spring Boot cấu hình RedisTemplate hoàn chỉnh và giải thích chi tiết.
```

---

## 3. Minh chứng chạy thực tế (Text log phản hồi của AI)

### PHẦN 1: ĐỀ XUẤT CÁC PHƯƠNG ÁN CÔNG NGHỆ VÀ BẢNG SO SÁNH CHI TIẾT

Để tối ưu hóa việc lưu trữ giỏ hàng tạm thời cho SpeedyCart, tôi đề xuất 3 phương án công nghệ chính sau:
1. **Phương án 1: SQL Database truyền thống (Ghi trực tiếp)**
2. **Phương án 2: In-memory Redis Cache (Caching Layer)**
3. **Phương án 3: Client-side Storage (Cookie / LocalStorage)**

#### Bảng so sánh chi tiết các tiêu chí:

| Tiêu chí | SQL Database (Ghi trực tiếp) | In-memory Redis Cache | Client-side Cookie / LocalStorage |
| :--- | :--- | :--- | :--- |
| **Tốc độ đọc/ghi** | Thấp (Bị giới hạn bởi I/O đĩa cứng và khóa dòng ghi) | Cực kỳ cao (~sub-millisecond, dữ liệu lưu hoàn toàn trên RAM) | Rất cao (Xử lý trực tiếp tại Client, không tốn tài nguyên mạng và CPU Server) |
| **Tính đồng nhất dữ liệu** | Tuyệt đối (Tuân thủ chuẩn ACID hoàn chỉnh) | Khá cao (Nếu đồng bộ tốt) hoặc Yếu (Nếu chỉ lưu Cache mà không đồng bộ DB) | Thấp (Dễ bị lệch trạng thái giữa các tab trình duyệt hoặc khi đổi thiết bị) |
| **Khả năng chịu lỗi/mất mát** | Tuyệt vời (Dữ liệu an toàn trên đĩa cứng trừ phi thảm họa vật lý) | Trung bình-Cao (Tùy thuộc cấu hình RDB/AOF) | Kém (Dữ liệu mất sạch nếu người dùng xóa cookie/cache hoặc đổi trình duyệt) |
| **Độ phức tạp triển khai** | Rất thấp (Đã có sẵn hệ thống DB) | Trung bình (Cần dựng cụm Redis Cluster và quản lý vòng đời dữ liệu) | Thấp (Chỉ cần viết JavaScript/Cookie APIs ở Client) |
| **Khối lượng dữ liệu lưu trữ** | Không giới hạn (Tùy thuộc dung lượng ổ cứng) | Giới hạn bởi dung lượng RAM của cụm Redis | Cực kỳ hạn chế (Cookie tối đa 4KB, LocalStorage tối đa 5MB) |

---

### PHẦN 2: GIẢI PHÁP CHO KỊCH BẢN WHAT-IF (REDIS CRASH)

Để đảm bảo giỏ hàng tạm thời không bị biến mất hoàn toàn khi cụm Redis đột ngột bị sập nguồn hoặc crash, chúng ta sẽ phối hợp hai giải pháp: **Cấu hình Persistence của Redis** và **Thiết kế cơ chế dự phòng (Fallback) tại tầng ứng dụng Spring Boot**.

#### 1. Cấu hình cơ chế Persistence của Redis (RDB & AOF)
Cần bật đồng thời cả RDB (Redis Database Backup) và AOF (Append Only File) trong file cấu hình `redis.conf`:
- **RDB (Snapshotting):** Lưu ảnh chụp dữ liệu xuống đĩa cứng sau mỗi khoảng thời gian định sẵn. Giúp khởi động lại và khôi phục nhanh cụm dữ liệu lớn.
- **AOF (Append Only File):** Ghi log mọi lệnh ghi (write commands) vào file log. Ta sử dụng chế độ `appendfsync everysec` để đồng bộ log xuống đĩa mỗi giây một lần. Khi gặp sự cố sập nguồn đột ngột, tối đa ta chỉ mất dữ liệu trong vòng 1 giây cuối cùng.
- **Cấu hình khuyên dùng trong `redis.conf`:**
  ```text
  appendonly yes
  appendfsync everysec
  no-appendfsync-on-rewrite yes
  auto-aof-rewrite-percentage 100
  auto-aof-rewrite-min-size 64mb
  save 900 1
  save 300 10
  ```

#### 2. Cơ chế Fallback tại tầng ứng dụng Spring Boot
Khi Redis bị sập, thư viện kết nối (Lettuce) sẽ ném ra ngoại lệ `RedisConnectionFailureException`. Chúng ta sẽ bắt ngoại lệ này và thực hiện cơ chế fallback ghi tạm xuống SQL Database (hoặc LocalStorage của Client):
- **Cơ chế Đọc (Read Fallback):**
  - Khi ứng dụng gọi đến Redis để lấy giỏ hàng mà gặp lỗi kết nối, ứng dụng sẽ bắt exception và chuyển hướng truy vấn xuống SQL Database để tìm kiếm giỏ hàng (giỏ hàng này có thể cũ hơn giỏ hàng trên Redis một chút nhưng không bị mất hoàn toàn).
- **Cơ chế Ghi (Write Fallback):**
  - Khi cập nhật giỏ hàng mà Redis không khả dụng, ứng dụng sẽ thực hiện ghi trực tiếp xuống bảng `temporary_cart` trong SQL Database làm phương án dự phòng.
  - Đồng thời, đánh dấu một cờ (flag) trên Session hoặc Cookie báo hiệu ứng dụng đang chạy ở chế độ Fallback. Khi cụm Redis hoạt động bình thường trở lại, một Background Job (Scheduled Task) sẽ tự động chạy để quét bảng `temporary_cart` ở SQL Database, đẩy ngược dữ liệu mới nhất vào Redis và xóa dữ liệu tạm trong SQL Database để giải phóng tài nguyên.

---

### PHẦN 3: MÃ NGUỒN CẤU HÌNH SPRING BOOT REDIS CONFIGURATION

Dưới đây là mã nguồn Java Spring Boot cấu hình kết nối Redis an toàn, tối ưu hóa Connection Pool và Serializer.

#### 1. Thêm các dependencies cần thiết trong `pom.xml`
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>
<dependency>
    <groupId>org.apache.commons</groupId>
    <artifactId>commons-pool2</artifactId>
</dependency>
```

#### 2. Cấu hình file `application.yml`
```yaml
spring:
  redis:
    host: localhost
    port: 6379
    password: strongpassword
    timeout: 3000ms
    lettuce:
      pool:
        max-active: 100 # Số kết nối tối đa hoạt động cùng lúc
        max-idle: 20    # Số kết nối rảnh rỗi tối đa
        min-idle: 5     # Số kết nối rảnh rỗi tối thiểu duy trì
        max-wait: 2000ms # Thời gian chờ kết nối tối đa trước khi ném lỗi
```

#### 3. Class cấu hình Java `RedisConfig.java`
```java
package com.speedycart.config;

import com.fasterxml.jackson.annotation.JsonAutoDetect;
import com.fasterxml.jackson.annotation.PropertyAccessor;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.fasterxml.jackson.databind.jsontype.impl.LaissezFaireSubTypeValidator;
import lombok.extern.slf4j.Slf4j;
import org.apache.commons.pool2.impl.GenericObjectPoolConfig;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.cache.annotation.CachingConfigurerSupport;
import org.springframework.cache.annotation.EnableCaching;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.redis.connection.RedisConnectionFactory;
import org.springframework.data.redis.connection.RedisStandaloneConfiguration;
import org.springframework.data.redis.connection.lettuce.LettuceConnectionFactory;
import org.springframework.data.redis.connection.lettuce.LettucePoolingClientConfiguration;
import org.springframework.data.redis.core.RedisTemplate;
import org.springframework.data.redis.serializer.Jackson2JsonRedisSerializer;
import org.springframework.data.redis.serializer.StringRedisSerializer;

import java.time.Duration;

@Configuration
@EnableCaching
@Slf4j
public class RedisConfig extends CachingConfigurerSupport {

    @Value("${spring.redis.host}")
    private String redisHost;

    @Value("${spring.redis.port}")
    private int redisPort;

    @Value("${spring.redis.password}")
    private String redisPassword;

    @Value("${spring.redis.timeout}")
    private Duration redisTimeout;

    @Value("${spring.redis.lettuce.pool.max-active}")
    private int maxActive;

    @Value("${spring.redis.lettuce.pool.max-idle}")
    private int maxIdle;

    @Value("${spring.redis.lettuce.pool.min-idle}")
    private int minIdle;

    @Value("${spring.redis.lettuce.pool.max-wait}")
    private Duration maxWait;

    @Bean
    public RedisConnectionFactory redisConnectionFactory() {
        // Cấu hình thông tin máy chủ Redis Standalone
        RedisStandaloneConfiguration redisStandaloneConfiguration = new RedisStandaloneConfiguration();
        redisStandaloneConfiguration.setHostName(redisHost);
        redisStandaloneConfiguration.setPort(redisPort);
        if (redisPassword != null && !redisPassword.isEmpty()) {
            redisStandaloneConfiguration.setPassword(redisPassword);
        }

        // Cấu hình Connection Pool sử dụng Commons Pool 2 thông qua thư viện kết nối Lettuce
        GenericObjectPoolConfig<?> poolConfig = new GenericObjectPoolConfig<>();
        poolConfig.setMaxTotal(maxActive);
        poolConfig.setMaxIdle(maxIdle);
        poolConfig.setMinIdle(minIdle);
        poolConfig.setMaxWait(maxWait);

        LettucePoolingClientConfiguration lettucePoolingClientConfiguration = LettucePoolingClientConfiguration.builder()
                .commandTimeout(redisTimeout)
                .shutdownTimeout(Duration.ofMillis(100))
                .poolConfig(poolConfig)
                .build();

        return new LettuceConnectionFactory(redisStandaloneConfiguration, lettucePoolingClientConfiguration);
    }

    @Bean
    public RedisTemplate<String, Object> redisTemplate(RedisConnectionFactory connectionFactory) {
        RedisTemplate<String, Object> template = new RedisTemplate<>();
        template.setConnectionFactory(connectionFactory);

        // Sử dụng StringRedisSerializer để chuyển đổi Key (tránh các ký tự nhị phân thừa)
        StringRedisSerializer stringRedisSerializer = new StringRedisSerializer();
        template.setKeySerializer(stringRedisSerializer);
        template.setHashKeySerializer(stringRedisSerializer);

        // Cấu hình Jackson2JsonRedisSerializer để lưu trữ giá trị Object dưới dạng JSON trực quan
        ObjectMapper objectMapper = new ObjectMapper();
        objectMapper.setVisibility(PropertyAccessor.ALL, JsonAutoDetect.Visibility.ANY);
        objectMapper.activateDefaultTyping(
                LaissezFaireSubTypeValidator.instance,
                ObjectMapper.DefaultTyping.NON_FINAL
        );

        Jackson2JsonRedisSerializer<Object> jackson2JsonRedisSerializer = new Jackson2JsonRedisSerializer<>(Object.class);
        jackson2JsonRedisSerializer.setObjectMapper(objectMapper);

        template.setValueSerializer(jackson2JsonRedisSerializer);
        template.setHashValueSerializer(jackson2JsonRedisSerializer);

        template.afterPropertiesSet();
        log.info("RedisTemplate initialized successfully with StringKeySerializer and Jackson2JsonValueSerializer.");
        return template;
    }
}
```
