# BÀI 1: Thực hành Tối ưu hóa Lưu trữ Giỏ hàng (What-if Scenario & Multiple Options)

---

# 1. Phân tích bối cảnh và lý do cần thiết kế Prompt đa chiều

Trong hệ thống thương mại điện tử SpeedyCart, giỏ hàng là dữ liệu có tần suất truy cập rất cao.

Các thao tác:

- Thêm sản phẩm.
- Xóa sản phẩm.
- Thay đổi số lượng.
- Cập nhật giá tạm tính.

xảy ra liên tục trong quá trình người dùng mua hàng.

Nếu lưu trực tiếp vào SQL Database:

- Mỗi thao tác phải truy cập database.
- Tạo nhiều truy vấn đọc/ghi.
- Tăng tải CPU, I/O.
- Làm tăng độ trễ website.

Vì vậy cần thiết kế Prompt có nhiều góc nhìn thay vì chỉ yêu cầu AI viết code.

Prompt cần kết hợp:

- Multiple Options:
  Để AI đưa ra nhiều giải pháp.

- Trade-offs:
  Để đánh giá ưu nhược điểm từng lựa chọn.

- What-if Scenario:
  Để kiểm tra khả năng chịu lỗi khi hệ thống gặp sự cố.

- Implementation:
  Để chuyển thiết kế thành code thực tế.

---

# 2. Nội dung Prompt tối ưu

```text
Role (Vai trò):

Bạn hãy đóng vai trò là một System Architect chuyên thiết kế
hệ thống thương mại điện tử có khả năng mở rộng cao.

Goal (Mục tiêu):

Hãy thiết kế giải pháp tối ưu lưu trữ Shopping Cart
cho hệ thống SpeedyCart có lượng đọc/ghi rất lớn.

Context (Ngữ cảnh):

Hiện tại hệ thống đang lưu giỏ hàng trực tiếp vào SQL Database.
Điều này gây tăng độ trễ và nghẽn hệ thống khi người dùng thao tác liên tục.

Constraint (Ràng buộc):

Hãy đề xuất ít nhất 3 phương án lưu trữ:

1. SQL Database.
2. Redis In-memory Cache.
3. Client-side Session/Cookie.


Hãy phân tích dựa trên:

- Tốc độ đọc/ghi.
- Tính đồng nhất dữ liệu.
- Khả năng chịu lỗi và mất dữ liệu.
- Độ phức tạp triển khai.


What-if Scenario:

Nếu Redis Cluster bị crash hoặc mất điện,
hãy phân tích:

- Điều gì xảy ra với giỏ hàng đang lưu?
- Làm thế nào tránh mất dữ liệu?

Đề xuất sử dụng:

- Redis Persistence RDB/AOF.
- Fallback ghi dữ liệu tạm xuống SQL.


Implementation:

Sau khi phân tích,
hãy cung cấp cấu hình RedisTemplate bằng Java Spring Boot
an toàn, có chú thích giải thích.
```

---

# 3. Minh chứng chạy thực tế - Log phản hồi AI

## AI Response

---

# Multiple Options - Các phương án lưu trữ Shopping Cart

Có 3 phương án chính:

---

# Phương án 1: SQL Database

Ví dụ:

- MySQL.
- PostgreSQL.


## Cách hoạt động

Cart được lưu trong bảng:

```
Cart
 |
 +-- user_id
 +-- product_id
 +-- quantity
```

---

## Đánh giá

| Tiêu chí | Đánh giá |
|---|---|
| Tốc độ đọc/ghi | Trung bình |
| Đồng nhất dữ liệu | Rất cao |
| Chịu lỗi | Cao |
| Độ phức tạp | Thấp |

---

## Ưu điểm

- Dữ liệu bền vững.
- Không mất khi server restart.
- Transaction rõ ràng.

---

## Nhược điểm

- Nhiều thao tác I/O.
- Không phù hợp lượng request cực lớn.

---

# Phương án 2: Redis In-memory Cache


## Cách hoạt động

Cart được lưu trong RAM:

Ví dụ:

```
cart:user123

{
 productId:1,
 quantity:2
}
```

---

## Đánh giá

| Tiêu chí | Đánh giá |
|---|---|
| Tốc độ đọc/ghi | Rất nhanh |
| Đồng nhất dữ liệu | Trung bình |
| Chịu lỗi | Cần cấu hình |
| Độ phức tạp | Trung bình |

---

## Ưu điểm

- Độ trễ thấp.
- Phù hợp dữ liệu tạm thời.
- Giảm tải database.


---

## Nhược điểm

- RAM bị giới hạn.
- Nếu không persistence có thể mất dữ liệu.

---

# Phương án 3: Client-side Session/Cookie


## Cách hoạt động

Lưu cart trong trình duyệt người dùng.

---

## Đánh giá

| Tiêu chí | Đánh giá |
|---|---|
| Tốc độ đọc/ghi | Nhanh |
| Đồng nhất dữ liệu | Thấp |
| Chịu lỗi | Cao |
| Độ phức tạp | Thấp |

---

## Nhược điểm

- Giới hạn kích thước cookie.
- Không phù hợp nhiều sản phẩm.
- Khó kiểm soát bảo mật.

---

# Trade-offs Comparison

| Giải pháp | Tốc độ | Đồng nhất | Chịu lỗi | Triển khai |
|-|-|-|-|-|
| SQL | Trung bình | Cao | Cao | Dễ |
| Redis | Rất nhanh | Trung bình | Cao nếu cấu hình | Trung bình |
| Cookie | Nhanh | Thấp | Cao | Dễ |

---

# What-if Scenario

## Nếu Redis Cluster bị crash?

Nếu Redis không bật persistence:

```
RAM mất dữ liệu
=
Cart biến mất
```

Người dùng có thể mất giỏ hàng.

---

# Giải pháp 1: Redis RDB

Redis tạo snapshot dữ liệu.

Ví dụ:

```
5 phút/lần
```

Ưu điểm:

- Phục hồi nhanh.

Nhược:

- Có thể mất dữ liệu sau snapshot cuối.

---

# Giải pháp 2: Redis AOF

Redis ghi lại từng thao tác.

Ví dụ:

```
SET cart:user1 product1
```

Ưu điểm:

- Ít mất dữ liệu hơn.

Nhược:

- Tốn I/O hơn.

---

# Giải pháp 3: Fallback SQL

Luồng:

```
User

 |
 v

Redis

 |
 lỗi

 v

SQL Backup
```

Nếu Redis lỗi:

- Lưu tạm xuống SQL.
- Khi Redis hoạt động lại đồng bộ dữ liệu.

---

# Kiến trúc đề xuất

```
             User

              |

              v

       Shopping Cart API

              |

        ----------------

        |              |

        v              v

      Redis          SQL

     Primary        Backup

```

---

# RedisTemplate Spring Boot Implementation

```java
package com.speedycart.config;


import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import org.springframework.data.redis.connection.RedisConnectionFactory;
import org.springframework.data.redis.core.RedisTemplate;

import org.springframework.data.redis.serializer.StringRedisSerializer;



@Configuration
public class RedisConfig {



    @Bean
    public RedisTemplate<String, Object>
    redisTemplate(
        RedisConnectionFactory factory
    ){


        RedisTemplate<String,Object>
                template =
                new RedisTemplate<>();


        template.setConnectionFactory(
                factory
        );


        /*
          Serializer giúp dữ liệu
          lưu vào Redis đúng định dạng
        */


        template.setKeySerializer(
                new StringRedisSerializer()
        );


        template.setHashKeySerializer(
                new StringRedisSerializer()
        );


        template.afterPropertiesSet();



        return template;

    }


}
```

---

# Cart Service sử dụng Redis

```java
@Service
public class CartService {


    private final RedisTemplate<String,Object>
            redisTemplate;



    public CartService(
            RedisTemplate<String,Object>
            redisTemplate
    ){

        this.redisTemplate =
                redisTemplate;

    }



    public void saveCart(
            String userId,
            Object cart
    ){

        redisTemplate.opsForValue()
                .set(
                    "cart:" + userId,
                    cart
                );

    }


}
```

---

# Kết luận

Giải pháp phù hợp nhất cho SpeedyCart:

```
Redis + SQL Fallback
```

Lý do:

- Redis xử lý tốc độ cao.
- SQL đảm bảo dữ liệu không mất.
- Có khả năng mở rộng.
- Phù hợp hệ thống thương mại điện tử lớn.

Prompt đa chiều giúp AI không chỉ viết code mà còn phân tích kiến trúc, rủi ro và khả năng vận hành thực tế.