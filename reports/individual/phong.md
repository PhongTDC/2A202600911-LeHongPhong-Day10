# Báo Cáo Cá Nhân — Lab Day 10: Data Pipeline & Observability

**Họ và tên:** Nguyễn Thế Phong  
**Vai trò:** Ingestion / Cleaning / Embed / Monitoring Owner (Đảm nhiệm toàn luồng)  
**Ngày nộp:** 2026-07-05  

---

## 1. Tôi phụ trách phần nào?

**File / module:**
- `transform/cleaning_rules.py`: Triển khai allowlist cho `access_control_sop` và 4 cleaning rules làm sạch nhiễu, lặp từ, cách ly chính sách cũ của HR.
- `quality/expectations.py`: Thiết lập 3 expectation mới (`no_noise_prefix`, `no_duplicate_consecutive_phrase`, `access_control_has_level4`) để chặn dữ liệu bẩn.
- `contracts/data_contract.yaml`: Cập nhật cấu hình owner, allowed_doc_ids và canonical_sources.
- `grading_run.py` & `etl_pipeline.py`: Tối ưu hóa tham số `top_k` và sửa lỗi encoding cp1252 khi chạy trên Windows.

**Kết nối với thành viên khác:**
Do là người phụ trách chính và duy nhất của toàn bộ luồng, tôi trực tiếp kết nối thiết kế logic từ khâu ingest dữ liệu thô (Ingestion), viết regex làm sạch (Cleaning & Quality), nạp dữ liệu ổn định vào ChromaDB (Embed) và đọc tệp manifest để kiểm tra SLA cảnh báo (Monitoring).

**Bằng chứng:**
Các comment ghi chú rõ ràng từ `Rule 1` đến `Rule 4` trong hàm `clean_rows` tại `transform/cleaning_rules.py` và các block khai báo `New Expectation 1` đến `3` tại `quality/expectations.py`.

---

## 2. Một quyết định kỹ thuật

Tôi quyết định chọn mức độ nghiêm trọng (severity) là `halt` cho lỗi `no_noise_prefix` và `access_control_has_level4`. 
- Đối với `no_noise_prefix`, việc chứa các ký tự nhiễu như `!!!` hay `Nội dung không rõ ràng:` sẽ trực tiếp gây suy giảm chất lượng biểu diễn ngữ nghĩa của embedding model, do đó cần phải dừng pipeline ngay lập tức để nhà phát triển sửa đổi rule.
- Đối với `access_control_has_level4`, việc thiếu cấu hình phân cấp quản trị tối cao Level 4 là một rủi ro bảo mật nghiêm trọng trong IT Helpdesk, nên cần dừng pipeline để tránh việc Agent trả lời sai hoặc không tìm thấy thông tin duyệt quyền.

---

## 3. Một lỗi hoặc anomaly đã xử lý

- **Triệu chứng:** Khi chạy pipeline lần đầu tiên, tệp bị dừng đột ngột (HALT) ở expectation `hr_leave_no_stale_10d_annual` do phát hiện 2 bản ghi HR Leave Policy chứa điều khoản lỗi thời năm 2025 "10 ngày phép năm" dù ngày hiệu lực ghi nhận là 2026. Lỗi này nếu chui vào DB sẽ làm RAG Agent trả lời sai số ngày phép.
- **Xử lý:** Tôi đã xử lý lỗi này bằng cách thiết lập thêm Rule 4 trong `cleaning_rules.py`: kiểm tra nếu tệp văn bản là `hr_leave_policy` và chứa `"10 ngày phép năm"` hoặc `"bản HR 2025"` thì đẩy vào `quarantine` với lý do `stale_hr_policy_text`. 
- **Kết quả:** Sau khi fix, 2 tệp bẩn bị cách ly (số lượng record quarantine tăng từ 210 lên 212), tệp sạch 12 ngày được nhúng thành công và vượt qua kiểm thử chất lượng. Đồng thời, tôi xử lý lỗi Encoding cp1252 trên Windows bằng cách cấu hình lại `sys.stdout` và `sys.stderr` thành UTF-8.

---

## 4. Bằng chứng trước / sau

Với `run_id` là `clean-run` (sau fix) và `inject-bad` (trước fix):

- **Trước (after_inject_bad.csv - dính tệp 14 ngày):**
  `q_refund_window,Khách hàng có bao nhiêu ngày để yêu cầu hoàn tiền...,policy_refund_v4,Yêu cầu hoàn tiền được chấp nhận trong vòng 14 ngày làm việc kể từ xác nhận đơn,yes,yes,yes`

- **Sau (after_fix_eval.csv - sạch hoàn toàn):**
  `q_refund_window,Khách hàng có bao nhiêu ngày để yêu cầu hoàn tiền...,policy_refund_v4,Yêu cầu được gửi trong vòng 7 ngày làm việc kể từ thời điểm xác nhận đơn hàng,yes,no,yes`

---

## 5. Cải tiến tiếp theo

Nếu có thêm 2 giờ, tôi sẽ viết thêm các bộ test tự động sử dụng thư viện `pytest` để kiểm thử độc lập cho từng hàm cleaning rule trong `transform/cleaning_rules.py` với nhiều ca kiểm thử biên (edge cases) của ngày tháng hiệu lực và văn bản nhiễu, giúp ngăn ngừa lỗi hồi quy khi cập nhật luật làm sạch dữ liệu sau này.
