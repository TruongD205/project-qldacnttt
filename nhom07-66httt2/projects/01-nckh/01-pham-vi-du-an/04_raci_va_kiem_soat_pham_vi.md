# Ma Trận Trách Nhiệm (RACI) Và Kiểm Soát Phạm Vi

- **Tên đề tài NCKH:** Xây dựng hệ thống truy xuất tri thức ứng dụng AI để hỗ trợ xử lý sự cố trên dây chuyền sản xuất linh kiện ô tô
- **Nhóm thực hiện:** `nhom07-66httt2`
- **Người phụ trách tài liệu:** Lê Quang Duy (MSV: `2451160767` - Thành viên / QA)

---

## 1. Quy Ước Vai Trò Trong Ma Trận RACI

- **R (Responsible — Người thực hiện):** Trực tiếp thực thi công việc và tạo ra sản phẩm đầu ra.
- **A (Accountable — Người chịu trách nhiệm chính / Phê duyệt):** Chịu trách nhiệm cuối cùng về kết quả gói công việc, rà soát và phê duyệt đầu ra *(mỗi gói công việc chỉ có duy nhất 1 người giữ vai trò **A**)*.
- **C (Consulted — Người được tham vấn):** Đóng góp ý kiến chuyên môn, cung cấp thông tin đầu vào hoặc hỗ trợ kỹ thuật (trao đổi hai chiều).
- **I (Informed — Người được thông báo):** Được cập nhật tiến độ, kết quả hoặc thay đổi sau khi gói công việc hoàn thành (một chiều).

### Danh sách nhân sự ánh xạ
| Ký hiệu cột | Họ và Tên | Vai trò trong dự án |
| :---: | :--- | :--- |
| **Trường** | Đặng Nguyên Trường | Nhóm trưởng (PM) |
| **Vy** | Vũ Thị Lê Vy | Thành viên (BA) |
| **Kiên** | Nguyễn Đình Kiên | Thành viên (Planner) |
| **Duy** | Lê Quang Duy | Thành viên (QA) |
| **Thắng** | Bùi Cao Thắng | Thành viên (Change Control) |

---

## 2. Ma Trận Trách Nhiệm RACI Theo Các Gói Công Việc WBS

| Mã WBS | Gói công việc (Work Package) | Trường (PM) | Vy (BA) | Kiên (Planner) | Duy (QA) | Thắng (Change Control) |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: |
| **1.1.1** | Khởi tạo nhóm, xác định đề tài & mục tiêu SMART | **A / R** | C | C | I | I |
| **1.1.2** | Xác định phạm vi dự án (In/Out-of-Scope, Deliverables) | A | **R** | C | C | C |
| **1.1.3** | Lập WBS, tiến độ (Gantt), RACI & kiểm soát thay đổi | A | C | **R** (WBS) | **R** (RACI) | **R** (CR) |
| **1.1.4** | Quản lý rủi ro, họp tiến độ định kỳ & báo cáo tổng kết | **A / R** | C | C | C | C |
| **1.2.1** | Khảo sát quy trình xử lý sự cố & đặc tả SRS | A | **R** | C | C | I |
| **1.2.2** | Thiết kế kiến trúc hệ thống RAG, CSDL quan hệ & Vector DB | A | C | **R** | C | I |
| **1.2.3** | Thiết kế giao diện UI/UX (Tra cứu sự cố & Quản trị tri thức) | I | **A / R** | C | C | I |
| **1.3.1** | Thu thập, chuẩn hóa bộ tài liệu SOP, mã lỗi & nhật ký sự cố mẫu | I | **R** | C | A | C |
| **1.3.2** | Xây dựng pipeline trích xuất, làm sạch, chunking & gắn metadata | A | C | **R** | C | **R** |
| **1.3.3** | Sinh vector embedding & lập chỉ mục vào Vector Database | A | I | **R** | C | **R** |
| **1.4.1** | Xây dựng lõi truy xuất Hybrid Search, Reranking & LLM RAG API | A | C | **R** | C | **R** |
| **1.4.2** | Phát triển Frontend Tra cứu sự cố | I | **R** | C | A | **R** |
| **1.4.3** | Phát triển Frontend Quản trị tri thức & Thống kê phản hồi | I | **R** | C | A | **R** |
| **1.5.1** | Xây dựng Golden Dataset & đánh giá độ chính xác RAG | I | C | C | **A / R** | C |
| **1.5.2** | Kiểm thử chức năng, tích hợp & sửa lỗi hệ thống | I | C | **R** (Fix) | **A / R** | **R** (Fix) |
| **1.5.3** | Đóng gói hướng dẫn cài đặt/demo, hoàn thiện báo cáo & nộp bài | **A / R** | C | C | C | C |

*(Lưu ý: Tại gói **1.1.3**, 3 thành viên cùng tham gia tạo 3 tệp tài liệu độc lập `03`, `04`, `05` dưới sự phê duyệt tổng thể của PM.)*

---

## 3. Cơ Chế Kiểm Soát Phạm Vi (Scope Control)

Để đảm bảo dự án không bị **trượt phạm vi (Scope Creep)** và bám sát đường cơ sở phạm vi (Scope Baseline) đã thống nhất tại `02_tuyen_bo_pham_vi.md`, nhóm áp dụng 4 nguyên tắc kiểm soát sau:

1. **Đối chiếu 100% với WBS:** Mọi công việc thực hiện trong dự án phải ánh xạ được tới một mã WBS trong `03_wbs_phan_ra_cong_viec.md`. Công việc nằm ngoài danh sách WBS và thuộc mục *Out-of-Scope* không được phép tự ý triển khai.
2. **Nghiệm thu theo Acceptance Criteria (QA Gate):** Trước khi đóng bất kỳ gói công việc nào (đặc biệt các gói sản phẩm `1.3.x`, `1.4.x`, `1.5.x`), thành viên QA (**Lê Quang Duy**) chịu trách nhiệm đối chiếu kết quả thực tế với tiêu chí nghiệm thu đã định nghĩa trong `02_tuyen_bo_pham_vi.md`.
3. **Kiểm soát cấu trúc Git theo nhánh nhóm:** Mọi tài liệu và mã nguồn chỉ được commit trên nhánh `nhom07-66httt2` và nằm gọn trong thư mục `nhom07-66httt2/`, tránh phát sinh tệp thừa ngoài phạm vi.
4. **Quy trình xử lý thay đổi phạm vi:** Khi có nhu cầu điều chỉnh tính năng, dữ liệu mẫu hoặc mốc thời gian, mọi đề xuất phải đi qua quy trình **Change Request** được quy định chi tiết tại tệp `05_kiem_soat_thay_doi_pham_vi.md` do **Bùi Cao Thắng** phụ trách điều phối kiểm soát.
