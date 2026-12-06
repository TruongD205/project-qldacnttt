# Quy Trình Kiểm Soát Thay Đổi Phạm Vi (Scope Change Control)

- **Tên đề tài NCKH:** Xây dựng hệ thống truy xuất tri thức ứng dụng AI để hỗ trợ xử lý sự cố trên dây chuyền sản xuất linh kiện ô tô
- **Nhóm thực hiện:** `nhom07-66httt2`
- **Người phụ trách tài liệu:** Bùi Cao Thắng (MSV: `2451160827` - Thành viên / Change Control)

---

## 1. Mục Đích Và Phạm Vi Áp Dụng

Tài liệu này quy định quy trình tiếp nhận, phân tích tác động, phê duyệt và cập nhật đối với mọi **Yêu cầu thay đổi (Change Request - CR)** phát sinh sau khi đường cơ sở phạm vi (Scope Baseline: `02_tuyen_bo_pham_vi.md` và `03_wbs_phan_ra_cong_viec.md`) đã được nhóm thống nhất.

Các thay đổi điển hình có thể phát sinh trong dự án AI RAG hỗ trợ xử lý sự cố dây chuyền linh kiện ô tô bao gồm:
- Thay đổi định dạng tài liệu đầu vào (ví dụ: bổ sung xử lý file ảnh sơ đồ mạch điện hoặc loại bỏ định dạng ít dùng).
- Điều chỉnh kiến trúc kỹ thuật (ví dụ: chuyển đổi mô hình LLM/Embedding API sang mô hình chạy cục bộ do hết hạn mức Free-tier).
- Thêm/bớt tính năng trên giao diện Web hoặc điều chỉnh chỉ tiêu đánh giá trong bộ Golden Dataset.
- Điều chỉnh phạm vi công đoạn sản xuất mô phỏng hoặc mốc thời gian bàn giao.

---

## 2. Phân Loại Mức Độ Thay Đổi & Thẩm Quyền Phê Duyệt

| Mức độ thay đổi | Đặc điểm nhận diện | Tác động dự kiến | Thẩm quyền phê duyệt |
| :--- | :--- | :--- | :--- |
| **Mức 1 — Nhỏ (Minor)** | Thay đổi chi tiết kỹ thuật nội bộ, chỉnh sửa câu chữ tài liệu, tối ưu prompt/UI nhỏ; không đổi Deliverables và không trễ mốc nộp bài. | Ảnh hưởng < 1 ngày công, không đổi WBS cấp 2–3. | Nhóm trưởng (**Đặng Nguyên Trường**) + Người phụ trách gói WBS liên quan. |
| **Mức 2 — Trung bình (Moderate)** | Thay đổi công nghệ lõi (Vector DB, LLM provider), thêm/bớt một tính năng phụ hoặc điều chỉnh số lượng dữ liệu mẫu/test case. | Ảnh hưởng 2–4 ngày công, có thể cần điều chỉnh lịch trình nội bộ giữa các thành viên. | Biểu quyết thông qua bởi **đa số thành viên nhóm (≥ 4/5 người)** sau khi PM & Change Control đánh giá tác động. |
| **Mức 3 — Lớn (Major)** | Thay đổi tên đề tài, mục tiêu SMART cốt lõi, cắt giảm sản phẩm bàn giao chính (Deliverables) hoặc thay đổi hạn nộp học phần. | Ảnh hưởng trực tiếp tới mục tiêu đề tài và kết quả nghiệm thu môn học. | Toàn bộ nhóm thống nhất **VÀ** phải được **Giảng viên hướng dẫn (TS. Đỗ Oanh Cường)** chấp thuận. |

---

## 3. Quy Trình Xử Lý Yêu Cầu Thay Đổi (5 Bước)

```text
[1. Đề xuất CR] → [2. Tiếp nhận & Ghi nhận] → [3. Đánh giá tác động] → [4. Phê duyệt / Từ chối] → [5. Cập nhật Baseline & Triển khai]
```

1. **Bước 1 — Đề xuất thay đổi (Submit CR):**
   - Bất kỳ thành viên nào phát hiện nhu cầu thay đổi đều điền thông tin vào **Phiếu Yêu Cầu Thay Đổi** (Mục 4) và gửi cho phụ trách Change Control (**Bùi Cao Thắng**) và Nhóm trưởng (**Đặng Nguyên Trường**).
2. **Bước 2 — Tiếp nhận & Kiểm tra tính hợp lệ:**
   - Phụ trách Change Control ghi nhận CR vào **Nhật ký thay đổi (Change Log)**, gán mã `CR-xx`, kiểm tra xem đề xuất có vi phạm mục *Ngoài phạm vi (Out-of-Scope)* hay không.
3. **Bước 3 — Đánh giá tác động (Impact Analysis):**
   - Change Control phối hợp cùng BA (**Vũ Thị Lê Vy**), Planner (**Nguyễn Đình Kiên**) và QA (**Lê Quang Duy**) đánh giá tác động trên 4 khía cạnh:
     - **Phạm vi:** Có ảnh hưởng đến Deliverables hoặc Acceptance Criteria không?
     - **Tiến độ:** Có làm trễ đường găng (Critical Path) hoặc mốc nộp bài của học phần không?
     - **Nhân lực & Chi phí:** Cần thêm bao nhiêu giờ công, có phát sinh chi phí API/hạ tầng không?
     - **Rủi ro & Chất lượng:** Có phát sinh rủi ro mới (ví dụ: suy giảm Recall@5, lỗi bảo mật/an toàn thông tin) không?
4. **Bước 4 — Xem xét & Phê duyệt (Approve / Reject):**
   - Căn cứ vào mức độ thay đổi ở Mục 2, cấp có thẩm quyền ra quyết định: **Chấp thuận (Approved)**, **Chấp thuận có điều kiện**, hoặc **Từ chối (Rejected)** kèm lý do rõ ràng.
5. **Bước 5 — Cập nhật Baseline & Triển khai:**
   - Nếu CR được duyệt: cập nhật lại phiên bản mới cho `02_tuyen_bo_pham_vi.md`, `03_wbs_phan_ra_cong_viec.md`, `04_raci_va_kiem_soat_pham_vi.md` (nếu có thay đổi phân công), thông báo tới toàn bộ nhóm và commit lên nhánh `nhom07-66httt2`.

---

## 4. Biểu Mẫu Phiếu Yêu Cầu Thay Đổi (Change Request Form)

```markdown
- **Mã CR:** CR-01
- **Ngày đề xuất:** DD/MM/YYYY
- **Người đề xuất:** [Họ và Tên]
- **Hạng mục / Mã WBS liên quan:** [Ví dụ: 1.4.1 - Lõi truy xuất RAG API]
- **Mức độ thay đổi:** [Nhỏ / Trung bình / Lớn]

1. **Mô tả hiện trạng:** ...
2. **Nội dung đề xuất thay đổi:** ...
3. **Lý do / Sự cần thiết:** ...
4. **Đánh giá tác động:**
   - Tác động phạm vi & Deliverables: ...
   - Tác động tiến độ (số ngày dự kiến): ...
   - Tác động nhân lực / công cụ: ...
   - Rủi ro đi kèm & phương án giảm thiểu: ...
5. **Quyết định phê duyệt:** [Approved / Rejected] — Người duyệt: ... — Ngày: ...
```

---

## 5. Nhật Ký Theo Dõi Thay Đổi (Change Log)

| Mã CR | Ngày đề xuất | Người đề xuất | Nội dung tóm tắt | Mức độ | Trạng thái | Ngày cập nhật |
| :---: | :---: | :--- | :--- | :---: | :---: | :---: |
| **CR-00** | 05/12/2026 | Nhóm `nhom07-66httt2` | Thiết lập đường cơ sở phạm vi (Scope Baseline v1.0) cho đề tài NCKH ứng dụng AI xử lý sự cố dây chuyền sản xuất linh kiện ô tô. | Baseline | **Approved** | 05/12/2026 |
