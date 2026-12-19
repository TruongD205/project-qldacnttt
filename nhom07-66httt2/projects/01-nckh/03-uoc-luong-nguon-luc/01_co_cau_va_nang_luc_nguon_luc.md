# Cơ Cấu Và Năng Lực Nguồn Lực Dự Án

- **Tên đề tài NCKH:** Xây dựng hệ thống truy xuất tri thức ứng dụng AI để hỗ trợ xử lý sự cố trên dây chuyền sản xuất linh kiện ô tô
- **Nhóm thực hiện:** `nhom07-66httt2`
- **Người phụ trách tài liệu:** Đặng Nguyên Trường (MSV: `2451160840` - Nhóm trưởng / PM - `TruongD205`)
- **Khung thời gian thực tế:** 5 tuần (`05/12/2026` – `09/01/2027`)

---

## 1. Bảng RBS Nhân Sự & Quỹ Thời Gian Khả Dụng (`Available Hours`)

- Quỹ giờ rảnh `16 giờ/tuần` (4 ngày/tuần × 4 giờ/ngày) là quỹ thời gian thực tế **sau khi đã trừ lịch học chính khóa, lịch thi và việc cá nhân**.
- Công thức mỗi dòng: `Available Hours = Giờ rảnh/tuần × Focus Factor × Số tuần`.

| Thành viên                        | Vai trò          | Giờ rảnh/tuần | Focus Factor | Số tuần | Available Hours |
| :-------------------------------- | :--------------- | :-----------: | :----------: | :-----: | :-------------: |
| Đặng Nguyên Trường (`TruongD205`) | PM               |      16       |     0.75     |    5    |      60.00      |
| Vũ Thị Lê Vy (`vyvu2006`)         | BA               |      16       |     0.75     |    5    |      60.00      |
| Nguyễn Đình Kiên (`kinnguyen186`) | Planner          |      16       |     0.75     |    5    |      60.00      |
| Lê Quang Duy (`froggie11`)        | QA               |      16       |     0.75     |    5    |      60.00      |
| Bùi Cao Thắng (`buicaothang06`)   | Change Control   |      16       |     0.75     |    5    |      60.00      |
| **Tổng cộng**                     | **5 thành viên** |    **80**     |   **0.75**   |  **5**  |   **300.00**    |

---

## 2. Bảng Ma Trận Kỹ Năng (`Skill Matrix`)

_Thang điểm 1–5: `1` = chưa biết hoặc cần hướng dẫn nhiều; `2` = đã học qua, cần hướng dẫn/ghép cặp; `3` = làm được công việc cơ bản độc lập; `4` = thành thạo; `5` = chuyên gia, có thể hỗ trợ người khác._

| Thành viên                        | Python/ML | Xử lý dữ liệu | Hệ thống | BA/Tài liệu | QA/Thử nghiệm |
| :-------------------------------- | :-------: | :-----------: | :------: | :---------: | :-----------: |
| Đặng Nguyên Trường (`TruongD205`) |     4     |       4       |    4     |      4      |       3       |
| Vũ Thị Lê Vy (`vyvu2006`)         |     3     |       3       |    2     |      4      |       3       |
| Nguyễn Đình Kiên (`kinnguyen186`) |     3     |       3       |    4     |      3      |       3       |
| Lê Quang Duy (`froggie11`)        |     2     |       2       |    2     |      3      |       3       |
| Bùi Cao Thắng (`buicaothang06`)   |     2     |       2       |    2     |      2      |       2       |

**Tổng số giờ dự kiến cần đào tạo và cặp ghép Pair Work cho từng gap:**

- **Gap 1 — Bùi Cao Thắng (`buicaothang06`, mức 2) ở nhóm Python/ML, Xử lý dữ liệu & Hệ thống (`#10`, `#11`, `#12`):** Dự kiến đào tạo/tự học **6.00 giờ**; ghép cặp **Pair Work** với **Đặng Nguyên Trường (`TruongD205`, mức 4)** và **Nguyễn Đình Kiên (`kinnguyen186`, mức 3–4)**; người `Backup`: `TruongD205`.
- **Gap 2 — Bùi Cao Thắng (`buicaothang06`, mức 2) ở nhóm Frontend/Tài liệu (`#13`, `#14`):** Dự kiến đào tạo/tự học **3.00 giờ**; ghép cặp **Pair Work** với **Vũ Thị Lê Vy (`vyvu2006`, mức 4)**; người `Backup`: `vyvu2006`.
- **Gap 3 — Lê Quang Duy (`froggie11`, mức 2) ở nhóm Python/ML & Xử lý dữ liệu cho đánh giá RAG (`#15`, `#16`):** Dự kiến đào tạo/tự học **3.00 giờ**; ghép cặp **Pair Work** với **Nguyễn Đình Kiên (`kinnguyen186`, mức 3)**; người `Backup`: `TruongD205`.
- **Tổng số giờ dự kiến cần đào tạo toàn nhóm:** **12.00 giờ** (lồng ghép vào quỹ nghiên cứu trước khi triển khai từng Milestone).

---

## 3. Bảng Hạ Tầng, Công Cụ Và Dữ Liệu

| Loại nguồn lực | Chi tiết                                                                                                                                                               | Khả năng cung ứng                                                                    | Giới hạn                                                                                                                                                                |
| :------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Máy tính/GPU   | 01 Dell Latitude 5430 (`Core i7-1265U`, `16 GB RAM`, UHD 128 MB, `477 GB SSD`) + 04 Laptop Dell cấu hình mạnh gấp ~2 lần (`32 GB RAM` / GPU rời tương đương)           | Có sẵn (5/5 thành viên)                                                              | Máy PM (`16 GB RAM`, không GPU rời) không phù hợp chạy LLM local nặng; chỉ chạy Ollama dự phòng trên 4 máy `32 GB RAM`.                                                 |
| Cloud/GPU      | Google Colab (Free-tier) / Kaggle Notebooks (T4 GPU)                                                                                                                   | 30 giờ GPU/tuần (Kaggle) + Colab miễn phí                                            | Giới hạn thời gian phiên chạy (Colab ngắt sau ~90 phút idle, giới hạn quota GPU theo ngày); không làm server 24/7.                                                      |
| API/Dữ liệu    | Gemini API (Free-tier LLM & Embedding); Dataset 15–20+ tài liệu SOP, bảng mã lỗi CNC/PLC/Robot hàn công khai & nhật ký mô phỏng (`~0.5 GB`) + 30–50 câu Golden Dataset | ~500,000 token (Gemini Free-tier); `0.5 GB` dữ liệu hợp pháp, không chứa dữ liệu mật | Gemini Free-tier giới hạn RPM/RPD (rủi ro lỗi `429` nếu gọi dồn dập → tách batch + `sleep`, dự phòng `BAAI/bge-m3 + Ollama (qwen2.5:7b)`); Dataset dùng cho mục đích học thuật NCKH. |
| Phần mềm       | VS Code, Git/GitHub, GitHub Projects (`#4`), Python 3.11+, FastAPI, SQLite, ChromaDB, PyMuPDF, python-docx, openpyxl, rank-bm25, React (Vite + Tailwind CSS)          | Miễn phí 100% (mã nguồn mở & GitHub Free/Education)                                  | GitHub giới hạn kích thước tệp `< 100 MB` (không đẩy `node_modules/` hay tệp nhị phân lớn).                                                                             |

_(Ngân sách và quỹ dự phòng `Contingency Reserve 15%` quy đổi VNĐ được trình bày chi tiết tại `05_du_toan_chi_phi_va_ha_tang.md`.)_
