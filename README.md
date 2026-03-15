# Giraffies_WL
Auto WL
HƯỚNG DẪN CHẠY TOOL GIRAFFIES NFT WHITELIST

1. Chuẩn bị hệ trường:
   - Cài đặt Node.js (phiên bản v18 trở lên).
   - Tạo thư mục dự án (ví dụ: D:\Gira) và dán file code p1.js vào.

2. Cài đặt thư viện (Mở CMD tại thư mục tool và chạy):
   npm install axios ethers chalk@4.1.2 fs-extra moment https-proxy-agent@7.0.4

3. Chuẩn bị dữ liệu:
   - Tạo file proxy.txt: Dán danh sách proxy vào (định dạng http://user:pass@ip:port).
   - Tạo file User_agents.txt: Dán danh sách User-Agent (nếu có, không tool sẽ tự dùng mặc định).

4. Chỉnh sửa cấu hình (config.json - Tool tự tạo sau lần chạy đầu):
   - total_accounts: Tổng số ví muốn tạo.
   - concurrency: Số luồng chạy song song (khuyên dùng 2-3 để tránh lỗi 429).
   - delay_min/max: Thời gian nghỉ giữa các ví (nên để 30-60s).

5. Chạy tool:
   - Lệnh: node p1
   - Kết quả: Ví thành công lưu vào EVM.txt, Mail lưu vào mail.txt.

6. Lưu ý lỗi 429:
   - Nếu gặp lỗi 429 (Too Many Requests), tool sẽ tự nghỉ 5 phút. 
   - Khắc phục: Dùng nhiều proxy hơn hoặc tăng thời gian delay trong config.json.
