# FIELD TRAINER LONG AN – Bộ khởi tạo LMS

Bộ khởi tạo gồm giao diện responsive, đăng nhập, vai trò admin/trainer/student, quản lý khóa học, tạo tài khoản học viên, bài kiểm tra trắc nghiệm và số liệu tổng quan.

## Quan trọng trước khi triển khai
Đây là bộ khởi tạo để triển khai và kiểm thử, chưa phải website đã được xuất bản. Cần tạo tài nguyên Cloudflare và cấu hình bí mật trước khi sử dụng thực tế. Không đưa dữ liệu nhân sự thật vào môi trường thử nghiệm.

## Phần 1 – Tạo tài nguyên Cloudflare
1. Đăng nhập https://dash.cloudflare.com/
2. Vào **Workers & Pages** → **Create** → **D1 database**, đặt tên `field-trainer-long-an`.
3. Mở D1 database → **Console**, dán toàn bộ nội dung `schema.sql` rồi nhấn **Execute**.
4. Vào **R2 Object Storage** → **Create bucket**, đặt tên `field-trainer-long-an-files`.
5. Vào **Workers & Pages** → tạo Worker tên `field-trainer-long-an`.

## Phần 2 – Đưa mã nguồn lên
Cách đơn giản và ổn định nhất cho bộ này là triển khai qua GitHub:
1. Tạo repository GitHub mới và tải toàn bộ thư mục trong ZIP này lên.
2. Trong Cloudflare, mở Worker → **Settings** → **Builds** (hoặc Connect to Git nếu giao diện tài khoản hiển thị mục này) và kết nối repository.
3. Nếu triển khai bằng Wrangler, người hỗ trợ kỹ thuật có thể chạy `npx wrangler deploy` từ thư mục dự án sau khi thay `database_id` trong `wrangler.toml`.
4. Trong cấu hình Worker, thêm binding D1 tên `DB`, database `field-trainer-long-an`; binding R2 tên `FILES`, bucket `field-trainer-long-an-files`; static assets trỏ đến thư mục `public` với binding `ASSETS`.
5. Thêm Worker secret có tên `BOOTSTRAP_KEY` với một chuỗi ngẫu nhiên dài, riêng tư. Không gửi secret này cho học viên.

## Phần 3 – Tạo tài khoản quản trị đầu tiên
Sau khi Worker hoạt động, mở website, chọn **Thiết lập quản trị viên** ở màn hình đăng nhập, nhập mã `BOOTSTRAP_KEY`, họ tên, tên đăng nhập và mật khẩu. Không cần tự viết lệnh API.
`{"setupKey":"GIÁ_TRỊ_BOOTSTRAP_KEY","fullName":"Quản trị Field Trainer","username":"admin","password":"MAT_KHAU_RIENG_DAI_IT_NHAT_10_KY_TU"}`

Đây là thao tác thiết lập một lần. Mã `BOOTSTRAP_KEY` do người triển khai nhập trong phần Secrets của Cloudflare; không chia sẻ mã này với học viên. Sau khi tạo admin, endpoint setup tự khóa vì đã có admin.

## Phần 4 – Kiểm thử
- Đăng nhập admin.
- Tạo khóa học mẫu và xuất bản.
- Tạo tài khoản học viên.
- Đăng xuất, đăng nhập bằng tài khoản học viên và kiểm tra khóa học.

## Lưu ý về phạm vi hiện tại
- Phần quản lý khóa học, người dùng, đăng nhập, vai trò, bài thi và thống kê cơ bản đã có khung API.
- Giao diện nhập câu hỏi trắc nghiệm và đáp án đúng đã có; hiện chưa có chức năng sửa/xóa câu hỏi hoặc nhập hàng loạt từ Excel.
- Tải file lên R2, theo dõi tiến độ theo từng bài, báo cáo chi tiết theo nhân viên/khu vực, reset mật khẩu và quy trình bảo mật vận hành cần hoàn thiện trước khi dùng chính thức.
- Không dùng bộ khởi tạo này để lưu dữ liệu nhạy cảm hoặc dữ liệu nhân sự thật trước khi được rà soát bảo mật, sao lưu và kiểm thử.
