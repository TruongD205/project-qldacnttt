# Phân Công Công Việc, Cân Bằng Tải Và Báo Cáo Vòng Đời Issue

- **Tên đề tài NCKH:** Xây dựng hệ thống truy xuất tri thức ứng dụng AI để hỗ trợ xử lý sự cố trên dây chuyền sản xuất linh kiện ô tô
- **Nhóm thực hiện:** `nhom07-66httt2` (Học phần Quản Lý Dự Án Công Nghệ Thông Tin - 66HTTT2)
- **Người phụ trách tài liệu:** Lê Quang Duy (MSV: `2451160767` - Thành viên / QA - `froggie11`)
- **Tham chiếu dữ liệu:** [02_bang_anh_xa_wbs_issues.md](02_bang_anh_xa_wbs_issues.md) & GitHub Project [#4](https://github.com/users/TruongD205/projects/4)

---

## 1. Thống Kê & Đánh Giá Cân Bằng Tải Công Việc

Tổng khối lượng ước lượng toàn bộ **16 gói công việc WBS Cấp 3 (In-Scope)** là **212 giờ công (`person-hours`)**. Đối với các Issue có nhiều thành viên cùng giữ vai trò `R` (`#4`, `#10`, `#11`, `#12`, `#13`, `#14`, `#16`), cột **Estimate quy đổi** được chia đều theo số lượng thành viên đồng thực hiện để phản ánh sát tải thực tế của từng cá nhân.

| STT | Thành viên | GitHub Username | Vai trò chính | Các Issue phụ trách (`R`) | Số Issue (`R`) | Tổng Estimate các Issue tham gia (h) | Estimate quy đổi cá nhân (h) | Tỷ trọng tải (%) |
| :-: | :--- | :--- | :--- | :--- | :-: | :-: | :-: | :-: |
| 1 | Đặng Nguyên Trường | `TruongD205` | Nhóm trưởng (PM) | `#1`, `#5`, `#17` | 3 | 28 | **28.0** | 13.2% |
| 2 | Vũ Thị Lê Vy | `vyvu2006` | Thành viên (BA) | `#3`, `#6`, `#8`, `#9`, `#13`, `#14` | 6 | 76 | **61.0** | 28.8% |
| 3 | Nguyễn Đình Kiên | `kinnguyen186` | Thành viên (Planner) | `#4`, `#7`, `#10`, `#11`, `#12`, `#16` | 6 | 92 | **49.3** | 23.3% |
| 4 | Lê Quang Duy | `froggie11` | Thành viên (QA) | `#4`, `#15`, `#16` | 3 | 44 | **25.3** | 11.9% |
| 5 | Bùi Cao Thắng | `buicaothang06` | Thành viên (Change Control) | `#4`, `#10`, `#11`, `#12`, `#13`, `#14`, `#16` *(+ `#18` CR-01)* | 7 | 106 | **48.3** | 22.8% |
| **Tổng** | **5 thành viên** | — | — | **16 WBS Issues** *(+1 CR)* | — | — | **212.0** | **100%** |

### Nhận xét mức độ cân bằng tải
1. **Phân bổ theo năng lực & giai đoạn dự án:**
   - Nhóm phát triển kỹ thuật cốt lõi (`kinnguyen186` – 49.3h, `buicaothang06` – 48.3h, `vyvu2006` – 61.0h) đảm nhận phần lớn các gói phân tích nghiệp vụ, thiết kế, xây dựng pipeline dữ liệu, lõi RAG và Frontend. Các gói có `Estimate` lớn (`#10` 16h, `#12` 20h, `#13` 16h, `#14` 14h) đều được bố trí 2 thành viên phối hợp (`R` kép) để giảm tải và tránh điểm nghẽn đơn lẻ.
   - Nhóm quản trị & đảm bảo chất lượng (`TruongD205` – 28.0h, `froggie11` – 25.3h) có số giờ trực tiếp thực thi `R` thấp hơn nhằm dành quỹ thời gian cho công tác điều phối chung, quản lý rủi ro, phê duyệt (`A` trên 9/16 gói của PM và 5/16 gói của QA), kiểm thử Golden Dataset (`#15`) và kiểm duyệt Acceptance Criteria toàn bộ sản phẩm.
2. **Kiểm soát xung đột lịch trình (Timeline):**
   - Các gói phụ thuộc tuần tự (`#1` → `#3` → `#6` → `#7`/`#8`/`#9` → `#10` → `#11` → `#12` → `#13`/`#14` → `#15`/`#16` → `#17`) được rải đều từ `05/12/2026` đến `31/01/2027`, không có thành viên nào bị chồng chéo quá 2 gói thực thi đồng thời ở cùng một tuần.
   - Khuyến nghị theo dõi sát giai đoạn `10/01/2027 – 18/01/2027` (Vy & Thắng cùng chạy song song `#13` và `#14` khi `#12` vừa hoàn tất).

---

## 2. Báo Cáo Kết Quả Mô Phỏng Vòng Đời Issue (Issue Lifecycle)

Nhóm đã thực hành vận hành đầy đủ vòng đời khép kín (`Todo` → `In Progress` → Commit gắn `Refs #<id>` → `In Review` → Kiểm duyệt checklist Acceptance Criteria `- [x]` → `Done` & Close) trên tối thiểu **02 Issue** mẫu:

### 2.1. Issue `#1` — `[WBS-1.1.1] Khởi tạo nhóm, xác định đề tài & mục tiêu SMART`
- **Link Issue:** https://github.com/TruongD205/project-qldacnttt/issues/1
- **Người thực hiện (`R` / `A`):** Đặng Nguyên Trường (`TruongD205`)
- **Milestone:** `1.1 Khởi tạo & Quản lý dự án` | **Estimate:** `8h` (`2026-12-05` → `2026-12-07`)
- **Commit tham chiếu:**
  - **SHA:** `9970dbd344366dde3a633c211e6efc8b0c1f56f4` (rút gọn: `9970dbd`)
  - **Link Commit:** https://github.com/TruongD205/project-qldacnttt/commit/9970dbd344366dde3a633c211e6efc8b0c1f56f4
  - **Commit message:** `docs(nhom07-66httt2): [task02] bo sung cau hinh github project, labels va anh 3 views (Refs #1)`
- **Kết quả kiểm duyệt vòng đời:**
  - Issue được chuyển từ `Todo` → `In Progress`, gắn đầy đủ Assignee, Labels (`type:docs`, `priority:high`), Milestone và Custom Fields.
  - Sau khi đẩy commit `9970dbd` có mã `Refs #1`, Issue được chuyển sang `In Review`, tick hoàn thành `- [x]` toàn bộ tiêu chí nghiệm thu và chuyển `Done` (Closed).

### 2.2. Issue `#3` — `[WBS-1.1.2] Xác định phạm vi dự án (In/Out-of-Scope, Deliverables)`
- **Link Issue:** https://github.com/TruongD205/project-qldacnttt/issues/3
- **Người thực hiện (`R`):** Vũ Thị Lê Vy (`vyvu2006`) | **Người phê duyệt (`A`):** Đặng Nguyên Trường (`TruongD205`)
- **Milestone:** `1.1 Khởi tạo & Quản lý dự án` | **Estimate:** `8h` (`2026-12-08` → `2026-12-10`)
- **Commit tham chiếu:**
  - **SHA:** `bff3563b0b2c27c298323fe411e00fedf250f909` (rút gọn: `bff3563`)
  - **Link Commit:** https://github.com/TruongD205/project-qldacnttt/commit/bff3563b0b2c27c298323fe411e00fedf250f909
  - **Commit message:** `docs(nhom07-66httt2): [task02] xac nhan bang anh xa WBS-Issues cho vyvu2006 (Refs #3)`
- **Kết quả kiểm duyệt vòng đời:**
  - Thành viên `vyvu2006` nhận việc, thực hiện cập nhật xác nhận các dòng WBS phụ trách trong `02_bang_anh_xa_wbs_issues.md`, commit kèm `Refs #3` (`bff3563`) và chuyển Issue sang `In Review` kèm comment link commit.
  - Nhóm trưởng (`TruongD205`) đã rà soát, tick `- [x]` các tiêu chí nghiệm thu đạt yêu cầu và phê duyệt chuyển trạng thái sang `Done` / đóng Issue.

---

## 3. Báo Cáo Xử Lý Tình Huống Change Request `[CR-01]`

- **Người thực hiện báo cáo (Change Control):** Bùi Cao Thắng (MSV: `2451160827` - `buicaothang06`)
- **Issue tham chiếu:** [#18 — `[CR-01] Bổ sung kết nối cảm biến PLC/camera thời gian thực`](https://github.com/TruongD205/project-qldacnttt/issues/18)
- **Minh chứng xử lý:** [issue_review_sample.png](images/issue_review_sample.png)

### 3.1. Thông tin tổng quan phiếu Change Request `[CR-01]`

| Hạng mục | Nội dung thực tế trên GitHub |
| :--- | :--- |
| **Mã CR & Issue** | `CR-01` — Issue [#18](https://github.com/TruongD205/project-qldacnttt/issues/18) |
| **Ngày đề xuất & xử lý** | `11/12/2026` |
| **Người đề xuất / Tiếp nhận** | Bùi Cao Thắng (`buicaothang06` — Change Control) |
| **Mức độ thay đổi** | **Mức 3 — Lớn (Major)** *(theo quy trình tại `05_kiem_soat_thay_doi_pham_vi.md`)* |
| **Phân loại nhãn (Labels)** | `type:change-request`, `out-of-scope` |
| **Người phê duyệt (`A` / PM)** | Đặng Nguyên Trường (`TruongD205` — Nhóm trưởng) |
| **Trạng thái cuối cùng** | **Closed as not planned** — Status trên Project `#4`: `Done` |

### 3.2. Tóm tắt quy trình tiếp nhận & đánh giá tác động
1. **Nguồn phát sinh & mô tả yêu cầu:**
   - Phát sinh trong quá trình rà soát kịch bản vận hành dây chuyền sản xuất linh kiện ô tô (dập nguội, CNC, hàn tự động, lắp ráp), đề xuất bổ sung phân hệ kết nối trực tiếp vào mạng điều khiển công nghiệp (OT/PLC/SCADA) để đọc tín hiệu cảm biến thời gian thực và tích hợp luồng video camera giám sát dây chuyền nhằm cảnh báo sự cố tức thời trên giao diện Web.
2. **Đánh giá tác động (Phạm vi – Tiến độ – Nhân lực & Rủi ro):**
   - **Phạm vi (Scope & WBS):** Vi phạm trực tiếp mục **2.2. Ngoài phạm vi (Out-of-Scope)** trong `02_tuyen_bo_pham_vi.md` (Khoản 1: *không kết nối thời gian thực vào hệ thống OT/PLC/SCADA/MES/ERP* và Khoản 4: *không xử lý luồng video camera thời gian thực*). Nếu chấp thuận sẽ làm thay đổi kiến trúc lõi của các gói `WBS 1.2.2`, `WBS 1.3.2`, `WBS 1.4.1`.
   - **Tiến độ (Schedule):** Ước tính phát sinh tối thiểu **3–4 tuần** khảo sát giao thức công nghiệp (OPC-UA/Modbus/MQTT), xây dựng pipeline streaming và Computer Vision; vượt khung thời gian cứng kết thúc `31/01/2027` của học phần và làm trễ đường găng giai đoạn `1.3 – 1.5`.
   - **Nhân lực, hạ tầng & rủi ro:** Đội ngũ 5 sinh viên kiêm nhiệm không có thiết bị PLC/camera công nghiệp thật và không có kỹ sư OT cố vấn; ngân sách dự án bằng `0` (không đủ hạ tầng GPU/streaming) và tiềm ẩn rủi ro an toàn vận hành OT/an ninh mạng công nghiệp.
3. **Đề xuất phương án xử lý:**
   - Khuyến nghị **không bổ sung** tính năng này vào đồ án hiện tại để bảo vệ **Scope Baseline v1.0**; giữ nguyên cơ chế nạp tài liệu và log sự cố ngoại tuyến (`.pdf`, `.docx`, `.xlsx`, `.md`, `.txt`) qua Data Ingestion Pipeline (`WBS-1.3.2`) và ghi nhận ý tưởng vào mục *Hướng phát triển mở rộng (Future Work)* trong báo cáo tổng kết (`WBS-1.5.3`).

### 3.3. Kết quả phê duyệt của Nhóm trưởng (`TruongD205`) & Kết luận kiểm soát
- **Quyết định của PM (`TruongD205`):** Thống nhất **Từ chối (Rejected)** yêu cầu thay đổi `CR-01` dựa trên 3 nhóm lý do đã nêu (vi phạm `Out-of-Scope`, vượt khung thời gian `31/01/2027` & thiếu thiết bị/ngân sách, bảo vệ Scope Baseline v1.0).
- **Hành động đóng vòng đời trên GitHub:** Nhóm trưởng đã bình luận quyết định chính thức trên Issue `#18`, gắn bổ sung nhãn `out-of-scope`, đóng Issue theo trạng thái **`Close as not planned`** và cập nhật cột Status trên Project `#4` sang **`Done`**.
- **Tác động lên bảng cân bằng tải:** Không phát sinh công việc mới vào 16 gói WBS In-Scope (`#1`, `#3`–`#17`), giữ nguyên tổng khối lượng `212.0` giờ công và đảm bảo tiến độ cam kết của cả 5 thành viên.
