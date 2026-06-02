# Phần 1 - Phân tích logic

## Vì sao JWT không hợp lệ?

JWT không hợp lệ vì chương trình **tạo token bằng một Secret Key**, nhưng lại **xác minh token bằng một Secret Key khác**.

Trong mã nguồn ban đầu, token được ký bằng key sau:

```java
Key key = Keys.secretKeyFor(SignatureAlgorithm.HS256);
```

Key này được dùng ở bước tạo JWT:

```java
.signWith(key, SignatureAlgorithm.HS256)
```

Tuy nhiên, khi kiểm tra và giải mã token, chương trình lại tạo ra một key mới:

```java
Key differentKey = Keys.secretKeyFor(SignatureAlgorithm.HS256);
```

Sau đó chương trình dùng `differentKey` để xác minh JWT:

```java
.setSigningKey(differentKey)
```

Đây chính là nguyên nhân gây lỗi. Với thuật toán `HS256`, JWT được ký và xác minh bằng **cùng một Secret Key**. Nếu key dùng để xác minh khác với key dùng để ký, chữ ký của token sẽ không khớp.

Vì vậy, thư viện JJWT sẽ coi token là không hợp lệ và ném ra lỗi, khiến chương trình in ra thông báo:

```text
Invalid JWT
```

## Liên hệ với quy trình tạo và xác minh JWT

Quy trình JWT gồm hai bước chính:

### 1. Tạo JWT

Khi người dùng đăng nhập thành công, hệ thống tạo JWT chứa các thông tin như:

- `userId`
- `roles`
- `subject`
- thời gian phát hành
- thời gian hết hạn

Sau đó JWT được ký bằng Secret Key để đảm bảo token không bị chỉnh sửa trái phép.

### 2. Xác minh JWT

Khi người dùng gửi JWT trong các request tiếp theo, hệ thống cần dùng **đúng Secret Key đã ký token** để kiểm tra chữ ký.

Nếu chữ ký hợp lệ, hệ thống có thể tin tưởng token và trích xuất thông tin người dùng từ payload.

Nếu dùng sai Secret Key, hệ thống không thể xác minh chữ ký. Khi đó JWT bị coi là không hợp lệ, dù nội dung token vẫn có thể nhìn giống như đúng.

## Kết luận

Lỗi trong chương trình là lỗi logic do sử dụng `differentKey` để xác minh JWT thay vì dùng lại `key` ban đầu.

Để sửa lỗi, cần dùng cùng một Secret Key cho cả hai quá trình:

- ký JWT
- xác minh JWT

Khi đó hệ thống mới có thể giải mã token thành công và lấy được các thông tin như `userId`, `roles` và `subject`.
