# Quan Hệ Phụ Thuộc (PDM) Và Quy Đổi Nỗ Lực Sang Thời Lượng

- **Tên đề tài NCKH:** Xây dựng hệ thống truy xuất tri thức ứng dụng AI để hỗ trợ xử lý sự cố trên dây chuyền sản xuất linh kiện ô tô
- **Nhóm thực hiện:** `nhom07-66httt2` (5 thành viên: `TruongD205`, `vyvu2006`, `kinnguyen186`, `froggie11`, `buicaothang06`)
- **Người phụ trách tài liệu:** Nguyễn Đình Kiên (`kinnguyen186` - Planner)

---

## 1. Quy Ước Lịch Làm Việc & Công Thức Quy Đổi `Effort → Duration`

- **Ngày bắt đầu dự án (`Ngày 0`):** `2026-12-05`
- **Hạn chót mục tiêu (`T_mục tiêu`):** `2027-01-09` (**35 ngày lịch** = **5 tuần**)
- **Công suất khả dụng cá nhân chuẩn (từ Task 03):** `16 giờ rảnh/tuần × Focus Factor 0.75 = 12.00 giờ/tuần/người` (4 ngày/tuần × 4 giờ/ngày, đã trừ lịch học chính khóa và việc cá nhân).
- **Ảnh hưởng lịch thi / tuần bận (Tuần 3–4, `19/12/2026 – 02/01/2027`):** Công suất mỗi thành viên tham gia các gói kỹ thuật song song giảm xuống còn **`9.00 giờ/tuần/người`** (do trùng lịch ôn thi cuối kỳ); các gói có 2 hoặc 3 người đồng thực hiện lấy tổng công suất của các thành viên trực tiếp tham gia trong tuần đó (`18.00 h/tuần` hoặc `27.00 h/tuần`).
- **Công thức quy đổi chuẩn (tuyệt đối không chia cho 8h/ngày toàn thời gian):**
  $$\text{Duration (tuần)} = \frac{E_{\text{gói}}}{\sum (\text{Quỹ khả dụng/tuần của các TV tham gia})} \qquad \Longrightarrow \qquad D_i \text{ (ngày lịch)} = \left\lceil \text{Duration (tuần)} \times 7 \right\rceil$$

---

## 2. Bảng Ánh Xạ `Effort → Duration` Và Quan Hệ Phụ Thuộc PDM (100% WBS Cấp 3 In-Scope)

*(Bao phủ đủ 16/16 gói WBS Cấp 3 In-Scope `#1`, `#3`–`#17`; tuyệt đối không đưa Out-of-Scope `#18` `CR-01` vào lịch biểu.)*

| Mã WBS | Issue | Tên gói công việc | Phụ trách (`R`) | Effort `E` (h) | Quỹ khả dụng/tuần (h/w) | Duration `D` (ngày) | `Predecessors` & Loại (`FS/SS/FF`, `Lag`) | Lý do phụ thuộc kỹ thuật |
| :---: | :---: | :--- | :--- | :---: | :---: | :---: | :--- | :--- |
| `1.1.1` | [#1](https://github.com/TruongD205/project-qldacnttt/issues/1) | Khởi tạo nhóm, xác định đề tài & mục tiêu SMART | `TruongD205` | 8.00 | 12.00 | **5** | — | Gói khởi đầu dự án, lập repo và chốt đề tài. |
| `1.1.2` | [#3](https://github.com/TruongD205/project-qldacnttt/issues/3) | Xác định phạm vi dự án (In/Out-of-Scope, Deliverables) | `vyvu2006` | 8.00 | 12.00 | **5** | `1.1.1 (SS + 2)` | Có thể viết tuyên bố phạm vi ngay sau khi chốt tên đề tài & mục tiêu ở ngày thứ 2 của `1.1.1`. |
| `1.1.3` | [#4](https://github.com/TruongD205/project-qldacnttt/issues/4) | Lập WBS, tiến độ (Gantt), RACI & kiểm soát thay đổi | `kinnguyen186`, `froggie11`, `buicaothang06` | 12.00 | 24.00 | **4** | `1.1.2 (SS + 1)` | Bắt đầu dựng khung WBS & Project ngay khi có danh mục Deliverables sơ bộ của `1.1.2`. |
| `1.1.4` | [#5](https://github.com/TruongD205/project-qldacnttt/issues/5) | Quản lý rủi ro, họp tiến độ định kỳ & báo cáo tổng kết | `TruongD205` | 12.00 | 12.00 | **7** | `1.1.3 (SS + 1)` | Lập Risk Register và chốt khung báo cáo ngay sau khi có RACI & WBS cơ sở. |
| `1.2.1` | [#6](https://github.com/TruongD205/project-qldacnttt/issues/6) | Khảo sát quy trình xử lý sự cố & đặc tả SRS | `vyvu2006` | 14.00 | 12.00 | **9** | `1.1.2 (SS + 3)` | Cần chốt ranh giới In/Out-of-Scope ở `1.1.2` để khảo sát 4 công đoạn & đặc tả Use Case SRS. |
| `1.2.2` | [#7](https://github.com/TruongD205/project-qldacnttt/issues/7) | Thiết kế kiến trúc RAG (`FastAPI`, `SQLite`, `ChromaDB`) | `kinnguyen186` | 16.00 | 12.00 | **10** | `1.2.1 (SS + 3)` | Có thể thiết kế kiến trúc CSDL/API ngay khi SRS chốt xong Use Case cốt lõi (ngày thứ 3). |
| `1.2.3` | [#8](https://github.com/TruongD205/project-qldacnttt/issues/8) | Thiết kế giao diện UI/UX (Tra cứu & Quản trị) | `vyvu2006`, `TruongD205` | 12.00 | 18.00 | **5** | `1.2.1 (SS + 4)` | Wireframe 4 màn hình phụ thuộc vào danh sách Use Case đã hoàn thiện ở `1.2.1` (tuần bận `9+9=18 h/w`). |
| `1.3.1` | [#9](https://github.com/TruongD205/project-qldacnttt/issues/9) | Thu thập, chuẩn hóa bộ SOP, mã lỗi & nhật ký mẫu | `froggie11`, `vyvu2006` | 16.00 | 18.00 | **7** | `1.2.1 (SS + 4)` | Sau khi `1.2.1` xác định 4 công đoạn dây chuyền, nhóm bắt đầu thu thập đúng phạm vi SOP (`9+9=18 h/w`). |
| `1.3.2` | [#10](https://github.com/TruongD205/project-qldacnttt/issues/10) | Pipeline trích xuất (`PyMuPDF`, `python-docx`, `openpyxl`) | `kinnguyen186`, `buicaothang06` | 18.00 | 18.00 | **7** | `1.3.1 (SS + 3)` | Có bộ SOP mẫu đầu tiên từ `1.3.1` sau 3 ngày để lập trình & test parser (tuần thi `9+9=18 h/w`). |
| `1.3.3` | [#11](https://github.com/TruongD205/project-qldacnttt/issues/11) | Sinh vector `gemini-embedding-001` & chỉ mục `ChromaDB` | `kinnguyen186`, `buicaothang06` | 12.00 | 24.00 | **4** | `1.3.2 (FS)` | Chỉ vector hóa và nạp vào ChromaDB được khi pipeline chunking & metadata (`1.3.2`) hoàn tất. |
| `1.4.1` | [#12](https://github.com/TruongD205/project-qldacnttt/issues/12) | Lõi truy xuất Hybrid Search (`FastAPI`, `rank-bm25`, `Gemini`) | `kinnguyen186`, `buicaothang06`, `TruongD205` | 22.00 | 27.00 | **6** | `1.3.3 (FS)`, `1.2.2 (FS)` | RAG Engine cần cả Vector DB đã lập chỉ mục (`1.3.3`) lẫn API Spec & Schema (`1.2.2`) (`9×3=27 h/w`). |
| `1.4.2` | [#13](https://github.com/TruongD205/project-qldacnttt/issues/13) | Phát triển Frontend Tra cứu (`React Vite + Tailwind CSS`) | `vyvu2006`, `buicaothang06` | 16.00 | 18.00 | **7** | `1.2.3 (FS)`, `1.4.1 (SS + 2)` | Cần xong Wireframe (`1.2.3`) và chạy song song sau khi `1.4.1` chốt xong endpoint `/chat` (ngày 2). |
| `1.4.3` | [#14](https://github.com/TruongD205/project-qldacnttt/issues/14) | Phát triển Frontend Quản trị (`React Vite + Tailwind CSS`) | `vyvu2006`, `buicaothang06` | 14.00 | 18.00 | **6** | `1.2.3 (FS)`, `1.4.1 (SS + 2)` | Cần xong Wireframe (`1.2.3`) và chạy song song sau khi `1.4.1` chốt endpoint `/documents` & `/auth`. |
| `1.5.1` | [#15](https://github.com/TruongD205/project-qldacnttt/issues/15) | Xây dựng Golden Dataset & đánh giá độ chính xác RAG | `froggie11` | 16.00 | 12.00 | **10** | `1.4.1 (SS + 0)` | QA soạn trước 30–50 câu hỏi chuẩn song song khi Backend RAG code xong lõi rồi chạy đo `Recall@5`. |
| `1.5.2` | [#16](https://github.com/TruongD205/project-qldacnttt/issues/16) | Kiểm thử chức năng, tích hợp E2E & sửa lỗi hệ thống | `kinnguyen186`, `froggie11`, `buicaothang06` | 18.00 | 27.00 | **5** | `1.4.1 (FS)`, `1.4.2 (SS + 4)`, `1.4.3 (SS + 3)` | Kiểm thử tích hợp End-to-End chỉ bắt đầu khi RAG API xong hoàn toàn và các màn hình Frontend đã ghép xong. |
| `1.5.3` | [#17](https://github.com/TruongD205/project-qldacnttt/issues/17) | Đóng gói hướng dẫn demo, hoàn thiện báo cáo & PR | `TruongD205` | 12.00 | 24.00 | **4** | `1.5.2 (SS + 2)`, `1.5.1 (SS + 6)`, `1.1.4 (FS)` | Đóng gói `README.md`, slide & nghiệm thu PR dựa trên kết quả test E2E, báo cáo Recall@5 và khung báo cáo (`1.1.4`). |
