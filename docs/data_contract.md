# Data contract — Lab Day 10

Tài liệu này định nghĩa chi tiết hợp đồng dữ liệu cho RAG Knowledge Base của IT & CS Helpdesk, được xây dựng dựa trên `contracts/data_contract.yaml`.

---

## 1. Nguồn dữ liệu (source map)

| Nguồn | Phương thức ingest | Failure mode chính | Metric / alert |
|-------|-------------------|-------------------|----------------|
| **policy_refund_v4** | CSV Batch Export | Chunk chứa thông tin cũ 14 ngày làm việc, chứa prefix lỗi "Nội dung không rõ ràng" hoặc "!!!" | Số lượng record bị replace, expectation `refund_no_stale_14d_window` |
| **sla_p1_2026** | CSV Batch Export | Ngày hiệu lực sai định dạng (DD/MM/YYYY), thiếu ngày | Số lượng record bị quarantine với lý do `invalid_effective_date_format` |
| **it_helpdesk_faq** | CSV Batch Export | Trùng lặp nội dung, thiếu trường | Số lượng record bị quarantine do `duplicate_chunk_text` |
| **hr_leave_policy** | CSV Batch Export | Bản ghi cũ có ngày hiệu lực trước 2026, hoặc bản ghi mới nhưng nội dung chứa điều khoản cũ của 2025 (10 ngày phép năm) | Số lượng record bị quarantine do `stale_hr_policy_text`, expectation `hr_leave_no_stale_10d_annual` |
| **access_control_sop** | CSV Batch Export | doc_id chưa đăng ký trong allowlist dẫn đến bị quarantine nhầm | Số lượng record bị quarantine do `unknown_doc_id`, expectation `access_control_has_level4` |

---

## 2. Schema cleaned

| Cột | Kiểu | Bắt buộc | Ghi chú |
|-----|------|----------|---------|
| **chunk_id** | string | Có | Khóa chính duy nhất, định dạng `{doc_id}_{seq}_{sha256}` để đảm bảo idempotency. |
| **doc_id** | string | Có | Mã định danh tài liệu nguồn, phải nằm trong allowlist của `data_contract.yaml`. |
| **chunk_text** | string | Có | Nội dung văn bản của chunk, độ dài tối thiểu 8 ký tự, đã làm sạch nhiễu và chuẩn hóa. |
| **effective_date** | date | Có | Ngày hiệu lực của chính sách, định dạng chuẩn ISO YYYY-MM-DD. |
| **exported_at** | datetime | Có | Thời điểm dữ liệu được export từ hệ thống nguồn. |

---

## 3. Quy tắc quarantine vs drop

- **Quarantine:** Mọi bản ghi lỗi (thiếu trường, sai format ngày, doc_id không nằm trong allowlist, trùng lặp nội dung, hoặc chứa phiên bản điều khoản cũ) đều được chuyển vào thư mục `artifacts/quarantine/` dưới định dạng file `quarantine_*.csv` kèm cột `reason` chỉ rõ nguyên nhân.
- **Drop:** Pipeline không tự ý "drop" (xóa bỏ không dấu vết) bất kỳ bản ghi nào để đảm bảo tính Audit và Lineage toàn vẹn của dữ liệu.
- **Quy trình tái xử lý:** Data QA Owner sẽ giám sát tệp quarantine. Khi hệ thống nguồn sửa đổi dữ liệu xuất, tệp mới sẽ được tái chạy qua pipeline.

---

## 4. Phiên bản & canonical

- **Policy Refund:** Source of truth là `data/docs/policy_refund_v4.txt` (Effective Date: 2026-01-01). Quy định chính thức là **7 ngày làm việc** để yêu cầu hoàn tiền.
- **HR Leave Policy:** Source of truth là `data/docs/hr_leave_policy.txt` (Effective Date: 2026-01-01). Quy định nghỉ phép năm là **12 ngày** cho người dưới 3 năm kinh nghiệm (10 ngày là nghỉ ốm).
- **Access Control:** Source of truth là `data/docs/access_control_sop.txt` (Effective Date: 2026-01-01). Quy định phê duyệt Admin Access Level 4 yêu cầu duyệt từ **IT Manager và CISO**.
