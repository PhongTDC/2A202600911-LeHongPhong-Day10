# Quality report — Lab Day 10 (Nhóm IT Security & Data)

**run_id:** clean-run  
**Ngày:** 2026-07-05

---

## 1. Tóm tắt số liệu

| Chỉ số | Trước (Inject Bad / Baseline) | Sau (Clean Run / Fix) | Ghi chú |
|--------|------------------------------|----------------------|---------|
| **raw_records** | 247 | 247 | Tổng số dòng dữ liệu xuất thô. |
| **cleaned_records** | 35 | 35 | Số dòng được đưa vào embed sau làm sạch. |
| **quarantine_records** | 212 | 212 | Số dòng bị cách ly do lỗi định dạng/stale/trùng. |
| **Expectation halt?** | Có (bị halt nhưng --skip-validate để bypass) | Không (mọi test PASS, exit 0) | Đo chất lượng tự động. |

*Lưu ý: Số record cleaned và quarantine giống nhau vì ở bản `inject-bad` chúng ta chỉ tắt rule fix chu kỳ refund (14->7 ngày), do đó số lượng dòng không đổi nhưng chất lượng nội dung chunk bị hỏng dẫn đến expectation `refund_no_stale_14d_window` bị FAIL.*

---

## 2. Before / after retrieval (bắt buộc)

Dẫn link tới:
- [after_inject_bad.csv](file:///C:/Users/UTASB/.gemini/antigravity-ide/scratch/Lecture-Day-08-09-10/day10/lab/artifacts/eval/after_inject_bad.csv)
- [after_fix_eval.csv](file:///C:/Users/UTASB/.gemini/antigravity-ide/scratch/Lecture-Day-08-09-10/day10/lab/artifacts/eval/after_fix_eval.csv)

### Câu hỏi then chốt: refund window (`q_refund_window`)
- **Trước (Inject Bad):**
  - Top-1 Doc ID: `policy_refund_v4`
  - Preview: `Yêu cầu hoàn tiền được chấp nhận trong vòng 14 ngày làm việc kể từ xác nhận đơn`
  - Contains Expected: `yes` | Hits Forbidden: `yes` (Bị dính chunk stale 14 ngày làm việc)
- **Sau (Clean Run):**
  - Top-1 Doc ID: `policy_refund_v4`
  - Preview: `Yêu cầu được gửi trong vòng 7 ngày làm việc kể từ thời điểm xác nhận đơn hàng`
  - Contains Expected: `yes` | Hits Forbidden: `no` (Không còn dính chunk stale 14 ngày)

### Phép năm HR (`q_hr_annual_leave_under3`)
- **Trước (Inject Bad / Baseline ban đầu):**
  - Top-1 Doc ID: `hr_leave_policy`
  - Preview: `Nhân viên dưới 3 năm kinh nghiệm được 12 ngày phép năm theo chính sách 2026`
  - Contains Expected: `yes` | Hits Forbidden: `no` (Đúng vì chúng ta đã sửa quy tắc quarantine stale HR text chứa "10 ngày phép năm")
- **Sau (Clean Run):**
  - Top-1 Doc ID: `hr_leave_policy`
  - Preview: `Nhân viên dưới 3 năm kinh nghiệm được 12 ngày phép năm theo chính sách 2026`
  - Contains Expected: `yes` | Hits Forbidden: `no`

---

## 3. Freshness & monitor

- **Kết quả `freshness_check`:** `FAIL`
- **Chi tiết:** `{"latest_exported_at": "2026-04-11T00:00:00", "age_hours": 2044.537, "sla_hours": 24.0, "reason": "freshness_sla_exceeded"}`
- **Giải thích SLA:** SLA được cấu hình là 24 giờ kể từ thời điểm export dữ liệu cuối cùng (`latest_exported_at`). Do dữ liệu thô mẫu được tạo xuất từ tháng 04/2026, hiện tại thời gian hệ thống là tháng 07/2026 (> 2000 giờ), nên kết quả check báo FAIL là chính xác và phản ánh đúng thực tế. Trong sản xuất, nếu quá 24h không có batch export mới, SLA alert sẽ kích hoạt kênh `#data-quality-alerts`.

---

## 4. Corruption inject (Sprint 3)

- **Cách thức làm hỏng:** Chúng ta chạy pipeline với tham số `--no-refund-fix`. Điều này tắt rule chuyển đổi `14 ngày làm việc` thành `7 ngày làm việc` đối với tài liệu `policy_refund_v4`.
- **Cách phát hiện:** 
  1. Expectation `refund_no_stale_14d_window` phát hiện có 1 violation và phát tín hiệu dừng (`FAIL (halt)`).
  2. Khi bypass validation (`--skip-validate`), dữ liệu bẩn chui vào Vector DB. Chạy `eval_retrieval.py` phát hiện `hits_forbidden` chuyển sang `yes` cho câu hỏi hoàn tiền.

---

## 5. Hạn chế & việc chưa làm

- Cần tích hợp sâu hơn thư viện Great Expectations (GE) thay vì sử dụng bộ suite custom.
- Freshness check hiện tại mới chỉ kiểm tra ở mức manifest (Publish boundary), chưa so sánh chênh lệch giữa Ingest boundary và Source DB checkpoint.
