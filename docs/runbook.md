# Runbook — Lab Day 10 (Incident Response & Mitigation)

Tài liệu hướng dẫn xử lý sự cố chất lượng dữ liệu và đồng bộ hóa tầng Vector Database phục vụ cho CS + IT Helpdesk RAG Agent.

---

## Symptom

- **Đối với người dùng/Agent:** RAG Agent trả lời sai hoặc dẫn chứng thông tin lỗi thời từ các phiên bản chính sách cũ. Ví dụ:
  - Trả lời thời gian hoàn tiền là **14 ngày làm việc** thay vì **7 ngày** (lỗi do chunk stale v4).
  - Trả lời nhân viên dưới 3 năm chỉ có **10 ngày phép năm** thay vì **12 ngày** (lỗi do xung đột phiên bản HR 2025 vs 2026).
  - Agent không thể trả lời quy trình duyệt Level 4 Admin Access (lỗi do thiếu nguồn `access_control_sop`).
- **Đối với hệ thống:** Ingestion pipeline tự động dừng ở bước Validation và trả về mã lỗi Exit Code khác 0.

---

## Detection

- **Chỉ số Quality Alert:** Expectation suite của pipeline báo lỗi `FAIL (halt)` đối với các check như `refund_no_stale_14d_window` hoặc `hr_leave_no_stale_10d_annual`.
- **Chỉ số Retrieval Evaluation:** Cột `hits_forbidden` trong file `before_after_eval.csv` hiển thị giá trị `yes` ở các câu hỏi kiểm tra.
- **Chỉ số Freshness SLA:** Lệnh `python etl_pipeline.py freshness --manifest <path>` trả về trạng thái `FAIL` kèm cảnh báo `freshness_sla_exceeded`.

---

## Diagnosis

| Bước | Việc làm | Kết quả mong đợi |
|------|----------|------------------|
| **1** | Kiểm tra `artifacts/manifests/*.json` | Xác định `run_timestamp`, `raw_records`, `cleaned_records` và ngày xuất dữ liệu thực tế (`latest_exported_at`) để xem dữ liệu có bị cũ không. |
| **2** | Mở `artifacts/quarantine/*.csv` | Lọc theo cột `reason` để tìm nguyên nhân dữ liệu bị đẩy vào khu cách ly (ví dụ: `unknown_doc_id`, `stale_hr_policy_text`, `invalid_effective_date_format`). |
| **3** | Chạy `python eval_retrieval.py` | Tạo báo cáo `artifacts/eval/before_after_eval.csv`, kiểm tra cột `contains_expected` và `top1_doc_expected` để phát hiện chunk lỗi thời nào đang chiếm vị trí Rank 1. |

---

## Mitigation

1. **Khắc phục lỗi dữ liệu tạm thời (Hotfix):**
   - Nếu lỗi do file raw bẩn (ví dụ: xuất hiện ký tự nhiễu `!!!` hoặc prefix `Nội dung không rõ ràng:`): Chạy lại pipeline chuẩn `python etl_pipeline.py run` để các cleaning rules mới làm sạch và update vào ChromaDB.
   - Nếu có chunk stale xuất hiện trong vector database: Quá trình upsert và prune của pipeline sẽ tự động xóa các ID vector thừa khi chạy lại bản clean chuẩn (`python etl_pipeline.py run`).
2. **Khôi phục phiên bản vector (Rollback):**
   - Khôi phục thư mục `chroma_db` từ backup gần nhất trước thời điểm xảy ra sự cố.

---

## Prevention

- **Đồng bộ hóa Data Contract:** Rà soát và cập nhật `contracts/data_contract.yaml` khi có nguồn tài liệu mới. Đồng bộ hóa allowed list giữa Ingestion Pipeline và Vector Store.
- **Tự động hóa cảnh báo:** Thiết lập kênh Slack `#data-quality-alerts` để nhận thông tin ngay khi pipeline halt ở bước chạy định kỳ.
- **Tích hợp Guardrails:** Sử dụng các expectation ngặt nghèo trên schema để chặn đứng dữ liệu lỗi trước khi nó tiếp cận và cập nhật vào ChromaDB.
