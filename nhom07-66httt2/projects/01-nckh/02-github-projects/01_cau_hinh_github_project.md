# Cấu Hình GitHub Projects, Labels, Milestones Và Biểu Mẫu Issue

- **Tên đề tài NCKH:** Xây dựng hệ thống truy xuất tri thức ứng dụng AI để hỗ trợ xử lý sự cố trên dây chuyền sản xuất linh kiện ô tô
- **Nhóm thực hiện:** `nhom07-66httt2` (Học phần Quản Lý Dự Án Công Nghệ Thông Tin - 66HTTT2)
- **Người phụ trách tài liệu:** Đặng Nguyên Trường (MSV: `2451160840` - Nhóm trưởng / PM - `TruongD205`)

---

## 1. Thông Tin Hạ Tầng GitHub & Phân Quyền

| Thành phần | Đường dẫn / Giá trị cấu hình | Trạng thái |
| :--- | :--- | :---: |
| **Kho Fork của nhóm (`origin`)** | https://github.com/TruongD205/project-qldacnttt | Public |
| **Nhánh làm việc nhóm** | `nhom07-66httt2` | Hợp lệ |
| **Tab Issues kho Fork** | https://github.com/TruongD205/project-qldacnttt/issues | Đã bật |
| **GitHub Project (Public)** | https://github.com/users/TruongD205/projects/4 | **Public** |
| **Tên GitHub Project** | `[QLDACNTT] nhom07-66httt2 - Xây dựng hệ thống truy xuất tri thức ứng dụng AI để hỗ trợ xử lý sự cố trên dây chuyền sản xuất linh kiện ô tô` | Đã liên kết repo |
| **Phân quyền thành viên** | `TruongD205` (Admin); `vyvu2006`, `kinnguyen186`, `froggie11`, `buicaothang06` (Write) | Đủ 5/5 thành viên |

---

## 2. Danh Sách Milestones (Ánh Xạ WBS Cấp 2)

| Mã WBS | Tên Milestone | Hạn hoàn thành (Due date) | Đường dẫn |
| :---: | :--- | :---: | :--- |
| **1.1** | `1.1 Khởi tạo & Quản lý dự án` | `15/12/2026` | https://github.com/TruongD205/project-qldacnttt/milestone/1 |
| **1.2** | `1.2 Phân tích nghiệp vụ & Thiết kế hệ thống` | `25/12/2026` | https://github.com/TruongD205/project-qldacnttt/milestone/2 |
| **1.3** | `1.3 Xây dựng Kho tri thức & Data Ingestion Pipeline` | `06/01/2027` | https://github.com/TruongD205/project-qldacnttt/milestone/3 |
| **1.4** | `1.4 Phát triển Hệ thống AI RAG & Ứng dụng Web` | `20/01/2027` | https://github.com/TruongD205/project-qldacnttt/milestone/4 |
| **1.5** | `1.5 Kiểm thử, Đánh giá & Bàn giao` | `31/01/2027` | https://github.com/TruongD205/project-qldacnttt/milestone/5 |

---

## 3. Bộ Nhãn Phân Loại Chuẩn (11 Labels)

| Nhóm nhãn | Tên nhãn (`Label`) | Ý nghĩa sử dụng |
| :--- | :--- | :--- |
| **Loại công việc** | `type:research` | Khảo sát, thu thập tài liệu kỹ thuật, phân tích yêu cầu |
| | `type:docs` | Hồ sơ quản lý dự án, báo cáo, hướng dẫn cài đặt |
| | `type:design` | Thiết kế kiến trúc RAG, CSDL, API Spec, UI/UX |
| | `type:dev` | Lập trình Data Ingestion, AI RAG Engine và Frontend Web |
| | `type:test` | Xây dựng Golden Dataset, kiểm thử tích hợp & sửa lỗi |
| | `type:change-request` | Yêu cầu thay đổi phạm vi phát sinh (Change Request) |
| **Độ ưu tiên** | `priority:high` | Ưu tiên cao, nằm trên đường găng hoặc bắt buộc |
| | `priority:medium` | Ưu tiên trung bình |
| | `priority:low` | Ưu tiên thấp |
| **Kiểm soát** | `blocked` | Công việc đang bị tắc do phụ thuộc chưa hoàn thành |
| | `out-of-scope` | Hạng mục ngoài phạm vi dự án, bị từ chối thực thi |

---

## 4. Cấu Hình Trường Dữ Liệu (Custom Fields) & Khung Nhìn (Views)

### 4.1. Trường dữ liệu trên GitHub Project
- **Status (`Single select`):** `Todo`, `In Progress`, `In Review`, `Done`
- **Phase (`Single select`):** `1.1 Khởi tạo & QLDA`, `1.2 Phân tích & Thiết kế`, `1.3 Kho tri thức & Data`, `1.4 AI RAG & Web`, `1.5 Kiểm thử & Bàn giao`
- **Priority (`Single select`):** `High`, `Medium`, `Low`
- **Estimate (`Number`):** Ước lượng nỗ lực theo giờ công (`person-hours`)
- **Start Date (`Date`) & Target Date (`Date`):** Ngày bắt đầu và ngày hoàn thành dự kiến cho từng Issue

### 4.2. Biểu mẫu mô tả Issue chuẩn (5 mục bắt buộc)
```markdown
### 1. Mã WBS
- `WBS-x.y.z`

### 2. Mô tả công việc
- [Mô tả chi tiết công việc theo Từ điển WBS trong 03_wbs_phan_ra_cong_viec.md]

### 3. Sản phẩm đầu ra (Deliverable)
- [Tên tài liệu / module đầu ra dự kiến]

### 4. Phụ thuộc công việc
- Depends on #<id> *(hoặc "Không có" nếu là gói khởi đầu)*

### 5. Tiêu chí nghiệm thu (Acceptance Criteria)
- [ ] [Tiêu chí nghiệm thu 1 theo 02_tuyen_bo_pham_vi.md]
- [ ] [Tiêu chí nghiệm thu 2 theo 02_tuyen_bo_pham_vi.md]
```

---

## 5. Minh Chứng 3 Khung Nhìn & Mẫu Kiểm Duyệt / Change Request

### 5.1. View 1 — Table (`Backlog`, Group by Milestone)
![Table View](images/table_view.png)

### 5.2. View 2 — Board (Kanban 4 cột Status)
![Board View](images/board_view.png)

### 5.3. View 3 — Roadmap (Timeline theo Start Date – Target Date)
![Roadmap View](images/roadmap_view.png)

### 5.4. Minh chứng xử lý Change Request `[CR-01]` (`#18`)
![Issue Review Sample](images/issue_review_sample.png)
