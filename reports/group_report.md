# Báo Cáo Nhóm — Lab Day 10: Data Pipeline & Data Observability

**Tên nhóm:** IT Security & Data Team (VinUni AI20k)  
**Thành viên:**
| Tên | Vai trò (Day 10) | Email |
|-----|------------------|-------|
| Nguyễn Thế Phong | Ingestion / Raw Owner | phong.nt@company.internal |
| Nguyễn Thế Phong | Cleaning & Quality Owner | phong.nt@company.internal |
| Nguyễn Thế Phong | Embed & Idempotency Owner | phong.nt@company.internal |
| Nguyễn Thế Phong | Monitoring / Docs Owner | phong.nt@company.internal |

**Ngày nộp:** 2026-07-05  
**Repo:** https://github.com/VinUni-AI20k/Lecture-Day-08-09-10  

---

## 1. Pipeline tổng quan

- **Nguồn raw:** Tệp CSV thô chứa export từ nhiều hệ thống nguồn `data/raw/policy_export_dirty.csv` (gồm 247 bản ghi thô từ các hệ thống: policy, SLA, FAQ, HR, và access control).
- **Chuỗi lệnh chạy end-to-end:**
  ```bash
  # Chạy toàn bộ pipeline (ingest → clean → validate → embed)
  python etl_pipeline.py run --run-id clean-run
  
  # Chạy grading chính thức
  python grading_run.py --out artifacts/eval/grading_run.jsonl
  
  # Chạy kiểm tra nhanh chất lượng grading và manifest
  python instructor_quick_check.py --grading artifacts/eval/grading_run.jsonl
  ```
- **run_id:** ID run được tạo sinh tự động theo định dạng UTC timestamp hoặc được khai báo thủ công thông qua tham số `--run-id` (ví dụ: `clean-run`). Giá trị `run_id` được ghi nhận ở đầu file log `artifacts/logs/run_<run_id>.log` và ghi vào manifest json `artifacts/manifests/manifest_<run_id>.json`.

---

## 2. Cleaning & expectation

Chúng tôi đã bổ sung 4 rule mới trong `transform/cleaning_rules.py` và 3 expectation mới trong `quality/expectations.py`.

### 2a. Bảng metric_impact

| Rule / Expectation mới (tên ngắn) | Trước (số liệu) | Sau / khi inject (số liệu) | Chứng cứ (log / CSV / commit) |
|-----------------------------------|------------------|-----------------------------|-------------------------------|
| **Rule 4: Quarantine Stale HR** | `hr_leave_no_stale_10d_annual` FAIL (2 violations) | PASS. 2 bản ghi bị đẩy sang Quarantine với lý do `stale_hr_policy_text`. | Cột `reason` trong `quarantine_clean-run.csv` chứa `stale_hr_policy_text`. |
| **Rule 5: Access Control SOP allowlist** | 8 bản ghi bị cách ly do `unknown_doc_id` | 7 bản ghi `access_control_sop` được cleaned, 1 bản ghi trống bị quarantine. | `cleaned_clean-run.csv` chứa các dòng `access_control_sop` |
| **Rule 1: Normalize duplicate phrase** | Chứa chuỗi `"làm việc làm việc làm việc"` | Thay thế thành `"làm việc"`. Check `no_duplicate_consecutive_phrase` PASS | `after_fix_eval.csv` preview không còn từ lặp |
| **Rule 2 & 3: Clean Noise/Prefix** | 14 bản ghi chứa `"Nội dung không rõ ràng:"` hoặc `"!!!"` | Loại bỏ hoàn toàn các ký tự thừa. Check `no_noise_prefix` PASS (0 violations) | `after_fix_eval.csv` preview sạch |
| **Expectation: `access_control_has_level4`** | `has_level4=False` (halt) | `has_level4=True` (OK) | Log của task-132 / run log |

### Rule chính (baseline + mở rộng):
1. **Rule 1 (Normalize Phrase):** Sử dụng regex `re.sub(r'\b(làm việc)(?:\s+\1)+\b', r'\1', ...)` để loại bỏ các cụm từ lặp thừa.
2. **Rule 2 & 3 (Noise Punctuation & Prefix Stripping):** Loại bỏ ký tự nhiễu như `!!!`, `###` và chuỗi `Nội dung không rõ ràng:` ở đầu tệp văn bản.
3. **Rule 4 (Quarantine Stale HR Text):** Cách ly toàn bộ các tệp văn bản HR Leave Policy chứa `"10 ngày phép năm"` hoặc `"bản HR 2025"` (quy định nghỉ phép năm 2026 là 12 ngày).
4. **Rule 5 (Access Control SOP Integration):** Thêm `"access_control_sop"` vào allowed list để cho phép tải tài liệu phân cấp quyền truy cập.

---

## 3. Before / after ảnh hưởng retrieval hoặc agent

- **Kịch bản inject (Sprint 3):** Chạy lệnh `python etl_pipeline.py run --no-refund-fix --skip-validate --run-id inject-bad`. Tham số này làm tắt rule thay đổi cửa sổ hoàn tiền từ 14 ngày làm việc thành 7 ngày, đồng thời bypass lỗi để dữ liệu bẩn chui vào Vector DB.
- **Kết quả định lượng (từ CSV / bảng):**
  - **Khi chưa làm sạch (Inject Bad):** Câu hỏi `q_refund_window` trả về chunk chứa thông tin sai: `"Yêu cầu hoàn tiền được chấp nhận trong vòng 14 ngày làm việc kể từ xác nhận đơn"`. Cột `hits_forbidden` trả về `yes` (FAIL).
  - **Khi chạy bản làm sạch (Clean Run):** Câu hỏi `q_refund_window` trả về chunk đúng: `"Yêu cầu được gửi trong vòng 7 ngày làm việc kể từ thời điểm xác nhận đơn hàng"`. Cột `hits_forbidden` trả về `no` (PASS).
  - Đồng thời, đối với `gq_d10_09` (HR) và `gq_d10_10` (Access Control SOP), hệ thống đều trả về câu trả lời chính xác (12 ngày phép năm và CISO + IT Manager phê duyệt) và đạt `top1_doc_matches=true`.

---

## 4. Freshness & monitoring

- **SLA cấu hình:** 24 giờ.
- **PASS:** Trạng thái này hiển thị khi thời gian chênh lệch từ lúc export dữ liệu cuối cùng (`latest_exported_at`) đến thời điểm hiện tại nhỏ hơn 24 giờ.
- **FAIL:** Do tệp mẫu raw chứa `latest_exported_at` là `"2026-04-11T00:00:00"`, lúc chạy thực tế là tháng 07/2026, khoảng cách thời gian vượt quá 2000 giờ, nên freshness check báo FAIL là chính xác. Trong thực tế, hệ thống giám sát sẽ tự động kích hoạt cảnh báo thông qua webhook tới kênh Slack `#data-quality-alerts` để thông báo cho đội Data Engineer tiến hành cập nhật batch export mới.

---

## 5. Liên hệ Day 09

- Tệp ChromaDB được pipeline này ghi đè (upsert) có tên collection là `day10_kb`.
- Dữ liệu này được Agent từ Day 09 tham chiếu trực tiếp.
- Do pipeline này tự động dọn dẹp các ID cũ không còn nằm trong file cleaned (`col.delete(ids=drop)`), Agent của Day 09 sẽ không bị hiện tượng đọc nhầm thông tin rác từ các run trước đó, đảm bảo tính nhất quán (Consistency) của tri thức phục vụ cho CS + IT Helpdesk.

---

## 6. Rủi ro còn lại & việc chưa làm

- Chưa có cơ chế validate schema tự động bằng Pydantic trên tầng dữ liệu cleaned CSV.
- Freshness check chỉ dừng lại ở việc đọc manifest và so sánh thời gian tĩnh, chưa tích hợp monitor động đến API/Database nguồn của 5 hệ thống để kiểm tra độ tươi thực tế của dữ liệu.
