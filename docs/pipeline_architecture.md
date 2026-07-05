# Kiến trúc pipeline — Lab Day 10

**Nhóm:** IT Security & Data Team (VinUni AI20k)  
**Cập nhật:** 2026-07-05

---

## 1. Sơ đồ luồng

```mermaid
graph TD
    A[Raw Export: policy_export_dirty.csv] --> B(Ingest: load_raw_csv)
    B --> C{Transform: clean_rows}
    C -- Stale / Invalid --> D[Quarantine: quarantine_*.csv]
    C -- Cleaned & Fixed --> E[Cleaned: cleaned_*.csv]
    E --> F{Validate: run_expectations}
    F -- Halt (Fail) --> G[Pipeline Halt & Stop]
    F -- Pass --> H[Embed: cmd_embed_internal]
    H --> I[(ChromaDB: day10_kb)]
    I --> J[Serving: Day 08/09 RAG Agent]
    
    %% Monitoring and metadata points
    E -.-> K(manifest_*.json)
    K --> L[Freshness Monitoring: check_manifest_freshness]
    L -.-> M[SLA Alert: #data-quality-alerts]
    
    style A fill:#f9f,stroke:#333,stroke-width:2px
    style D fill:#f99,stroke:#333,stroke-width:2px
    style G fill:#f66,stroke:#333,stroke-width:2px
    style I fill:#9f9,stroke:#333,stroke-width:2px
```

---

## 2. Ranh giới trách nhiệm

| Thành phần | Input | Output | Owner nhóm |
|------------|-------|--------|--------------|
| **Ingest** | `policy_export_dirty.csv` | List of Raw Rows in Python Dicts | Ingestion Owner (Phong) |
| **Transform** | List of Raw Rows, Regex configs | Cleaned CSV, Quarantine CSV, `raw_records` counts | Cleaning Owner (Phong) |
| **Quality** | Cleaned Rows | Expectation Results, Halt Flag, Quality Check Logs | Quality Owner (Phong) |
| **Embed** | Cleaned CSV, Embedding Model configs | Vector Collection, Pruning Logs | Embed Owner (Phong) |
| **Monitor** | Manifest file, SLA configs | SLA Status (PASS/WARN/FAIL), Alert triggers | Monitoring Owner (Phong) |

---

## 3. Idempotency & rerun

- **Strategy:** Chức năng embedding sử dụng phương thức `upsert` của ChromaDB theo `chunk_id` làm khóa chính. `chunk_id` được tạo sinh bằng hash ổn định (`doc_id + seq + sha256_hash(text)`).
- **Tránh phình tài nguyên:** Khi rerun cùng một tập dữ liệu, ChromaDB sẽ ghi đè (update) các bản ghi có cùng `chunk_id` thay vì chèn mới.
- **Index Snapshotting:** Trước khi thực hiện `upsert`, pipeline sẽ lấy danh sách tất cả `chunk_id` hiện tại trong collection, so sánh với danh sách các `chunk_id` của run hiện tại, và xóa tất cả các `chunk_id` thừa (stale chunks không xuất hiện trong file cleaned mới) bằng `col.delete()`. Điều này đảm bảo vector store luôn khớp hoàn hảo với cleaned CSV.

---

## 4. Liên hệ Day 09

- Pipeline này đóng vai trò là tầng chuẩn bị dữ liệu (Data Preparation Layer).
- Dữ liệu thô sau khi được làm sạch và validate sẽ được embed trực tiếp vào cùng ChromaDB collection (`day10_kb`) mà RAG Agent trong Day 09 sử dụng.
- Nhờ vậy, Agent luôn truy vấn dữ liệu mới nhất (ví dụ: nghỉ phép 12 ngày phép năm cho bản 2026, hoàn tiền 7 ngày thay vì 14 ngày làm việc), không bị nhầm lẫn bởi các bản ghi cũ hay tài liệu lỗi thời.

---

## 5. Rủi ro đã biết

- **Lỗi mạng tải model:** Trong lần đầu tiên chạy, model `all-MiniLM-L6-v2` (~90MB) cần được tải về từ HuggingFace Hub, có thể bị lỗi timeout nếu mạng yếu.
- **Khác biệt Encoding:** Trên môi trường Windows, nếu log in ra console chứa ký tự đặc biệt tiếng Việt hoặc unicode (như mũi tên `→`) có thể làm pipeline crash do encoding cp1252 mặc định của Powershell. Đã được khắc phục bằng cách reconfigure stdout/stderr sang UTF-8.
- **Dữ liệu thô không có ngày hiệu lực:** Nếu export thô thiếu `effective_date`, dòng đó sẽ bị quarantine. Nếu tỉ lệ này quá cao, pipeline sẽ dừng hẳn (halt) do vi phạm số lượng dòng tối thiểu.
