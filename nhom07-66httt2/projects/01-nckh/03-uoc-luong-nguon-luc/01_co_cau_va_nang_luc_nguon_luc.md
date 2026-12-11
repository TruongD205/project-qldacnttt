# Cơ Cấu Và Năng Lực Nguồn Lực Dự Án (RBS, Skill Matrix & Available Hours)

- **Tên đề tài NCKH:** Xây dựng hệ thống truy xuất tri thức ứng dụng AI để hỗ trợ xử lý sự cố trên dây chuyền sản xuất linh kiện ô tô
- **Nhóm thực hiện:** `nhom07-66httt2` (Học phần Quản Lý Dự Án Công Nghệ Thông Tin - 66HTTT2)
- **Người phụ trách tài liệu:** Đặng Nguyên Trường (MSV: `2451160840` - Nhóm trưởng / PM - `TruongD205`)

---

## 1. Cấu Trúc Phân Rã Nguồn Lực (RBS — Resource Breakdown Structure)

Dự án được hoạch định trên **4 nhóm nguồn lực cốt lõi** phù hợp với quy mô đề tài NCKH sinh viên chạy trong **5 tuần thực tế (`05/12/2026` – `09/01/2027`)**:

| Nhóm nguồn lực (RBS) | Thành phần chi tiết | Số lượng / Thông số thực tế | Đơn vị đo |
| :--- | :--- | :--- | :--- |
| **1. Nhân lực (Human Resources)** | 5 sinh viên năm 3 ngành HTTT (`PM`, `BA`, `Planner`, `QA`, `Change Control`). Làm việc 4 ngày/tuần × 4 giờ/ngày = 16 giờ/tuần; `Focus Factor = 0.75`. | **5 thành viên** (`60.0` giờ thực tế/người; tổng **`300.0` giờ**) | Giờ công (`person-hours`) |
| **2. Hạ tầng tính toán & Thiết bị** | - **Laptop PM (`TruongD205`):** Dell Latitude 5430, Intel Core i7-1265U (Gen 12, 1.80 GHz), 16 GB RAM (3200 MT/s), Intel UHD Graphics, 477 GB SSD.<br>- **Laptop 4 thành viên (`vyvu2006`, `kinnguyen186`, `froggie11`, `buicaothang06`):** Laptop Dell cấu hình mạnh gấp ~2 lần máy PM (CPU hiệu năng cao, 32 GB RAM / GPU rời tương đương).<br>- **Cloud dự phòng:** Google Colab / Kaggle miễn phí nếu cần chạy batch embedding lớn. | **5 máy tính cá nhân** + tài nguyên Cloud miễn phí | Máy / GB RAM / Giờ GPU |
| **3. Phần mềm, Công cụ & Dữ liệu** | - **IDE & Quản lý:** VS Code, Git/GitHub, GitHub Projects (`#4`), Python 3.11+, FastAPI, React/Next.js.<br>- **AI & Vector DB:** **Gemini API** (Free-tier LLM & Embedding), ChromaDB/FAISS mã nguồn mở.<br>- **Dữ liệu NCKH:** 15–20+ tài liệu SOP, bảng mã lỗi, nhật ký sự cố mô phỏng (`.pdf`, `.docx`, `.xlsx`, `.md`) & 30–50 câu Golden Dataset. | Bộ công cụ mã nguồn mở + Gemini API Free-tier + ~500 MB dữ liệu mẫu | Tài khoản / Token / MB |
| **4. Ngân sách & Dự phòng** | - Chi phí API/Cloud/Phần mềm: `0 VNĐ` (dùng Free-tier & mã nguồn mở).<br>- Chi phí nhân công quy đổi giả định để lập dự toán CNTT + khoản **Dự phòng rủi ro (Contingency Reserve): 15%** tổng giờ công `E`. | Chi phí trực tiếp: `0 VNĐ` (Chi phí quy đổi & dự phòng chi tiết tại `05_`) | VNĐ / Giờ công |

---

## 2. Ma Trận Kỹ Năng Nhóm (Skill Matrix — Thang 1–5)

*Quy ước thang điểm: `1` = Mới biết sơ; `2` = Đã học qua, cần hướng dẫn/ghép cặp; `3` = Làm được độc lập mức cơ bản; `4` = Thành thạo; `5` = Rất thành thạo, hỗ trợ được người khác.*

| Thành viên | GitHub | Mức chung | Python & AI / Gemini API | Tiền xử lý dữ liệu & RAG | Backend API & Vector DB | Frontend Web | QLDA & Viết báo cáo |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Đặng Nguyên Trường** (PM) | `TruongD205` | **4** | 4 | 4 | 4 | 3 | 4 |
| **Vũ Thị Lê Vy** (BA) | `vyvu2006` | **3** | 3 | 3 | 2 | 4 | 3 |
| **Nguyễn Đình Kiên** (Planner) | `kinnguyen186` | **3** | 3 | 3 | 4 | 2 | 3 |
| **Lê Quang Duy** (QA) | `froggie11` | **2** | 2 | 2 | 2 | 2 | 3 |
| **Bùi Cao Thắng** (Change Control) | `buicaothang06` | **2** | 2 | 2 | 2 | 2 | 2 |

> [!NOTE]
> Từ bảng trên, **Lê Quang Duy (`2`)** và **Bùi Cao Thắng (`2`)** cần được bố trí cơ chế **Pair Work / Review** cùng **Đặng Nguyên Trường (`4`)**, **Nguyễn Đình Kiên (`3`)** và **Vũ Thị Lê Vy (`3`)** ở các gói lập trình và kiểm thử chuyên sâu.

---

## 3. Quỹ Thời Gian Khả Dụng Thực Tế (`Available Hours`)

- **Khung thời gian thực tế:** **5 tuần** (`05/12/2026` – `09/01/2027`).
- **Lịch rảnh thực tế:** Cả 5 thành viên đều rảnh **4 ngày/tuần × 4 giờ/ngày = `16.0` giờ/tuần** (vẫn duy trì đều trong ngày nghỉ và lịch thi).
- **Hệ số hiệu suất thực tế (`Focus Factor`):** **`0.75`** (trừ 25% thời gian chuyển ngữ cảnh, trao đổi phát sinh, sự cố môi trường).
- **Công thức:** `Available Hours = Số tuần × 16 giờ/tuần × 0.75`

| Thành viên | Số tuần | Giờ rảnh / tuần | Focus Factor | `Available Hours` / giai đoạn (1 tuần) | Tổng `Available Hours` (5 tuần) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Đặng Nguyên Trường** (`TruongD205`) | 5 | 16.0 | 0.75 | 12.0 h | **60.0 h** |
| **Vũ Thị Lê Vy** (`vyvu2006`) | 5 | 16.0 | 0.75 | 12.0 h | **60.0 h** |
| **Nguyễn Đình Kiên** (`kinnguyen186`) | 5 | 16.0 | 0.75 | 12.0 h | **60.0 h** |
| **Lê Quang Duy** (`froggie11`) | 5 | 16.0 | 0.75 | 12.0 h | **60.0 h** |
| **Bùi Cao Thắng** (`buicaothang06`) | 5 | 16.0 | 0.75 | 12.0 h | **60.0 h** |
| **TỔNG CỘNG TOÀN NHÓM** | **5 tuần** | **80.0 h/tuần** | **0.75** | **60.0 h/giai đoạn** | **300.0 h** |

---

## 4. Hạ Tầng & Công Cụ Sẵn Có Tại Thời Điểm Khởi Tạo
1. **Kho mã nguồn & quản trị:** Kho Fork `TruongD205/project-qldacnttt` (nhánh `nhom07-66httt2`) và GitHub Project `#4` (`Public`) đã cấu hình đầy đủ 16 Issues WBS (`#1`, `#3`–`#17`).
2. **Phần cứng:** 5/5 thành viên có laptop Dell cấu hình từ `16 GB RAM` (`Core i7-1265U`) trở lên, đáp ứng tốt việc chạy đồng thời Backend, Frontend và Vector DB cục bộ.
3. **Dịch vụ AI:** Sử dụng **Gemini API** qua kết nối Internet giúp giảm tải hoàn toàn áp lực GPU/VRAM khi sinh embedding và trả lời RAG.
