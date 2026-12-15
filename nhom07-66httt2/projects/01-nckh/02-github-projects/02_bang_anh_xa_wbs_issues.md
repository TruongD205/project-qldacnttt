# Bảng Ánh Xạ WBS — GitHub Issues (Traceability Matrix)

- **Đề tài NCKH:** Xây dựng hệ thống truy xuất tri thức ứng dụng AI để hỗ trợ xử lý sự cố trên dây chuyền sản xuất linh kiện ô tô
- **Nhóm thực hiện:** `nhom07-66httt2`
- **Người khởi tạo bảng:** Nguyễn Đình Kiên (`kinnguyen186` - Planner)
- **GitHub Project (Public):** https://github.com/users/TruongD205/projects/4
- **Danh sách Issues:** https://github.com/TruongD205/project-qldacnttt/issues

---

## 1. Bảng Truy Vết 16 Gói WBS Cấp 3 (In-Scope)

|  Mã WBS   | Tên gói công việc                                                     | Mã & Link Issue                                                  | Milestone                                           | GitHub Username (`R`)                        | Estimate (h) | Start Date | Target Date | `Depends on` | Trạng thái |
| :-------: | :-------------------------------------------------------------------- | :--------------------------------------------------------------- | :-------------------------------------------------- | :------------------------------------------- | :----------: | :--------: | :---------: | :----------: | :--------: |
| **1.1.1** | Khởi tạo nhóm, xác định đề tài & mục tiêu SMART                       | [#1](https://github.com/TruongD205/project-qldacnttt/issues/1)   | 1.1 Khởi tạo & Quản lý dự án                        | `TruongD205`                                 |      8       | 2026-12-05 | 2026-12-07  |   Không có   |    Done    |
| **1.1.2** | Xác định phạm vi dự án (In/Out-of-Scope, Deliverables)                | [#3](https://github.com/TruongD205/project-qldacnttt/issues/3)   | 1.1 Khởi tạo & Quản lý dự án                        | `vyvu2006`                                   |      8       | 2026-12-08 | 2026-12-10  |      #1      |    Done    |
| **1.1.3** | Lập WBS, tiến độ (Gantt), phân công RACI & kiểm soát thay đổi         | [#4](https://github.com/TruongD205/project-qldacnttt/issues/4)   | 1.1 Khởi tạo & Quản lý dự án                        | `kinnguyen186`, `froggie11`, `buicaothang06` |      12      | 2026-12-10 | 2026-12-14  |      #3      |    Done    |
| **1.1.4** | Quản lý rủi ro, họp tiến độ định kỳ & báo cáo tổng kết                | [#5](https://github.com/TruongD205/project-qldacnttt/issues/5)   | 1.1 Khởi tạo & Quản lý dự án                        | `TruongD205`                                 |      10      | 2026-12-11 | 2026-12-15  |      #4      |    Done    |
| **1.2.1** | Khảo sát quy trình xử lý sự cố dây chuyền linh kiện ô tô & đặc tả SRS | [#6](https://github.com/TruongD205/project-qldacnttt/issues/6)   | 1.2 Phân tích nghiệp vụ & Thiết kế hệ thống         | `vyvu2006`                                   |      12      | 2026-12-15 | 2026-12-18  |      #3      |    Done    |
| **1.2.2** | Thiết kế kiến trúc hệ thống RAG, CSDL quan hệ & Vector DB             | [#7](https://github.com/TruongD205/project-qldacnttt/issues/7)   | 1.2 Phân tích nghiệp vụ & Thiết kế hệ thống         | `kinnguyen186`                               |      16      | 2026-12-16 | 2026-12-23  |      #6      |    Todo    |
| **1.2.3** | Thiết kế giao diện UI/UX (Tra cứu sự cố & Quản trị tri thức)          | [#8](https://github.com/TruongD205/project-qldacnttt/issues/8)   | 1.2 Phân tích nghiệp vụ & Thiết kế hệ thống         | `vyvu2006`                                   |      12      | 2026-12-19 | 2026-12-24  |      #6      |    Todo    |
| **1.3.1** | Thu thập, chuẩn hóa bộ tài liệu SOP, mã lỗi & nhật ký sự cố mẫu       | [#9](https://github.com/TruongD205/project-qldacnttt/issues/9)   | 1.3 Xây dựng Kho tri thức & Data Ingestion Pipeline | `vyvu2006`                                   |      14      | 2026-12-26 | 2026-12-30  |      #6      |    Todo    |
| **1.3.2** | Xây dựng pipeline trích xuất, làm sạch, chunking & gắn metadata       | [#10](https://github.com/TruongD205/project-qldacnttt/issues/10) | 1.3 Xây dựng Kho tri thức & Data Ingestion Pipeline | `kinnguyen186`, `buicaothang06`              |      16      | 2026-12-26 | 2027-01-02  |      #9      |    Todo    |
| **1.3.3** | Sinh vector embedding & lập chỉ mục vào Vector Database               | [#11](https://github.com/TruongD205/project-qldacnttt/issues/11) | 1.3 Xây dựng Kho tri thức & Data Ingestion Pipeline | `kinnguyen186`, `buicaothang06`              |      12      | 2027-01-03 | 2027-01-06  |     #10      |    Todo    |
| **1.4.1** | Xây dựng lõi truy xuất Hybrid Search, Reranking & LLM RAG API         | [#12](https://github.com/TruongD205/project-qldacnttt/issues/12) | 1.4 Phát triển Hệ thống AI RAG & Ứng dụng Web       | `kinnguyen186`, `buicaothang06`              |      20      | 2027-01-07 | 2027-01-14  |     #11      |    Todo    |
| **1.4.2** | Phát triển Frontend Tra cứu sự cố                                     | [#13](https://github.com/TruongD205/project-qldacnttt/issues/13) | 1.4 Phát triển Hệ thống AI RAG & Ứng dụng Web       | `vyvu2006`, `buicaothang06`                  |      16      | 2027-01-10 | 2027-01-16  |   #8, #12    |    Todo    |
| **1.4.3** | Phát triển Frontend Quản trị tri thức & Thống kê phản hồi             | [#14](https://github.com/TruongD205/project-qldacnttt/issues/14) | 1.4 Phát triển Hệ thống AI RAG & Ứng dụng Web       | `vyvu2006`, `buicaothang06`                  |      14      | 2027-01-12 | 2027-01-18  |   #8, #12    |    Todo    |
| **1.5.1** | Xây dựng Golden Dataset & đánh giá độ chính xác RAG                   | [#15](https://github.com/TruongD205/project-qldacnttt/issues/15) | 1.5 Kiểm thử, Đánh giá & Bàn giao                   | `froggie11`                                  |      16      | 2027-01-21 | 2027-01-26  |     #12      |    Todo    |
| **1.5.2** | Kiểm thử chức năng, tích hợp & sửa lỗi hệ thống                       | [#16](https://github.com/TruongD205/project-qldacnttt/issues/16) | 1.5 Kiểm thử, Đánh giá & Bàn giao                   | `kinnguyen186`, `froggie11`, `buicaothang06` |      16      | 2027-01-21 | 2027-01-27  |     #12      |    Todo    |
| **1.5.3** | Đóng gói hướng dẫn cài đặt/demo, hoàn thiện báo cáo & nộp bài         | [#17](https://github.com/TruongD205/project-qldacnttt/issues/17) | 1.5 Kiểm thử, Đánh giá & Bàn giao                   | `TruongD205`                                 |      10      | 2027-01-28 | 2027-01-31  |   #15, #16   |    Todo    |

---

## 2. Issue Kiểm Soát Thay Đổi Phạm Vi (Change Request)

|   Mã CR   | Tên yêu cầu thay đổi                               | Mã & Link Issue                                                  | Nhãn kiểm soát                        | Người đề xuất   |          Trạng thái          | Quyết định                               |
| :-------: | :------------------------------------------------- | :--------------------------------------------------------------- | :------------------------------------ | :-------------- | :--------------------------: | :--------------------------------------- |
| **CR-01** | Bổ sung kết nối cảm biến PLC/camera thời gian thực | [#18](https://github.com/TruongD205/project-qldacnttt/issues/18) | `type:change-request`, `out-of-scope` | `buicaothang06` | Done (Closed as not planned) | Từ chối — vi phạm Out-of-Scope (Mục 2.2) |

---

## 3. Xác Nhận Rà Soát Thành Viên

- **Vũ Thị Lê Vy (`vyvu2006`):** Đã đối chiếu và xác nhận đầy đủ 6 gói công việc WBS phụ trách (`1.1.2` / `#3`, `1.2.1` / `#6`, `1.2.3` / `#8`, `1.3.1` / `#9`, `1.4.2` / `#13`, `1.4.3` / `#14`), kèm `Estimate`, `Start Date`, `Target Date`, `Depends on` và trạng thái cập nhật trên GitHub Project #4 (`#3` đã hoàn tất `In Review` → `Done`).
- _(Ghi chú đồng bộ Task 03: Sau khi thực hiện Task 03, giá trị `Estimate`, `Start Date`/`Target Date` và `Assignees` (`#8`, `#9`, `#12`) trên GitHub Project #4 đã được cập nhật đồng bộ theo bảng PERT & cân bằng tải tại `../03-uoc-luong-nguon-luc/03_danh_gia_va_can_bang_nguon_luc.md`.)_
