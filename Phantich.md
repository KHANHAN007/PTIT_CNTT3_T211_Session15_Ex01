Nguyên nhân khiến tài khoản user vẫn truy cập được /admin/orders là do cấu hình hiện tại chỉ kiểm tra người dùng đã đăng nhập hay chưa, chứ không kiểm tra vai trò (role) của người dùng.

Cấu hình hiện tại:

.authorizeHttpRequests(authorize -> authorize
    .requestMatchers("/").permitAll()
    .anyRequest().authenticated()
)

Luồng xử lý:

Truy cập / → được phép vì permitAll().
Truy cập /admin/orders:
Không khớp với /
Rơi vào anyRequest().authenticated()
Spring Security chỉ kiểm tra:
Đã đăng nhập chưa? → Có
Có role ADMIN không? → Không kiểm tra

⇒ Vì vậy bất kỳ tài khoản nào đã đăng nhập (USER, ADMIN,...) đều truy cập được /admin/orders.

Lỗi gốc rễ: Thiếu rule:

.requestMatchers("/admin/**").hasRole("ADMIN")