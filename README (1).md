# PHONE_STORE – Quản lý tài khoản nhân viên

## Thiết kế
- Menu **Nhân viên** chỉ hiển thị với OWNER.
- Tên đăng nhập được ánh xạ nội bộ thành `<username>@login.phone-store.invalid`; chủ cửa hàng hiện tại vẫn đăng nhập bằng email như trước.
- Tạo tài khoản bằng Supabase Auth Admin API với `email_confirm: true`: không yêu cầu xác minh email.
- Mật khẩu do Supabase Auth băm và lưu; không lưu mật khẩu dạng rõ trong database.
- Vai trò được chọn lúc tạo để áp dụng phân quyền hiện có.
- Ngưng hoạt động: đặt `ps_employees.employment_status = inactive` và khóa đăng nhập Auth.
- Kích hoạt: mở khóa Auth và đặt trạng thái `active`.
- Xóa: xóa mềm (`employment_status = deleted`) và khóa Auth để giữ lịch sử phiếu sửa chữa, bán hàng, kho và dấu vết kiểm toán. Không xóa vật lý Auth user để tránh phá khóa ngoại/lịch sử.

## Vì sao cần Edge Function
GitHub Pages là frontend tĩnh, không có máy chủ bảo mật. Không được nhúng `service_role`/secret key trong `index.html`. Việc tạo, khóa và thu hồi tài khoản phải chạy qua Supabase Edge Function, xác minh người gọi là OWNER.

## Triển khai
1. Trong GitHub repository `phone-store-web`, thay file gốc `index.html` bằng file `index.html` trong gói này.
2. Trong Supabase Dashboard → Edge Functions → Deploy a new function, tạo function tên `admin-users`.
3. Dán nội dung `supabase/functions/admin-users/index.ts` vào editor và Deploy.
4. Trong Function Secrets (nếu project không tự cấp biến này), cấu hình `SUPABASE_SERVICE_ROLE_KEY` bằng secret/service-role key của project. Chỉ lưu ở Edge Function secrets, tuyệt đối không đưa vào GitHub hay trình duyệt.
5. Đảm bảo `SUPABASE_URL` được cấp cho function. Nếu thiếu, thêm secret `SUPABASE_URL`.
6. Đợi GitHub Pages cập nhật, mở website và Ctrl+F5, đăng nhập OWNER.
7. Chọn menu **Nhân viên**.

## Tài khoản mới
- Tên đăng nhập: 3–32 ký tự, chữ thường, số, dấu chấm, gạch ngang hoặc gạch dưới.
- Mật khẩu: tối thiểu 8 ký tự.
- Vai trò: Kỹ thuật viên / Thu ngân / Thủ kho / Quản lý.
- Không cần email xác minh. Tài khoản được xác nhận nội bộ khi tạo.

## Lưu ý
- Chỉ OWNER mới được gọi Edge Function quản lý tài khoản.
- Chức năng xóa là xóa mềm để bảo toàn dữ liệu nghiệp vụ. Tài khoản bị khóa và không thể đăng nhập.
- Không gửi service-role key hoặc mật khẩu nhân viên qua chat.
