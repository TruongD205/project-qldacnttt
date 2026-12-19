# Cơ Cấu Phân Rã Nguồn Lực Dự Án (RBS — Resource Breakdown Structure)

- **Tên đề tài NCKH:** Xây dựng hệ thống truy xuất tri thức ứng dụng AI để hỗ trợ xử lý sự cố trên dây chuyền sản xuất linh kiện ô tô
- **Nhóm thực hiện:** `nhom07-66httt2` (5 thành viên)
- **Khung thời gian thực tế:** 5 tuần (`05/12/2026` – `09/01/2027`)
- **Nguồn tổng hợp:** `01_co_cau_va_nang_luc_nguon_luc.md`, `02_bang_uoc_luong_pert_wbs.md`, `05_du_toan_chi_phi_va_ha_tang.md`

---

## 1. Sơ Đồ Cây RBS (4 Nhóm Bắt Buộc)

```text
RBS — Nguồn lực Dự án Hệ thống truy xuất tri thức AI (nhom07-66httt2)
├── 1. Nhân lực (Human Resources) — Tổng quỹ: 300.00 giờ khả dụng
│   ├── 1.1 Vai trò & Phân công (PM, BA, Planner, QA, Change Control)
│   ├── 1.2 Năng lực kỹ năng (Skill Matrix thang 1–5; quỹ đào tạo 12.00 h + Pair Work)
│   └── 1.3 Quỹ thời gian thực tế (16 h/tuần sau trừ lịch học/thi × Focus Factor 0.75 × 5 tuần = 60.00 h/người)
├── 2. Hạ tầng và Thiết bị (Infrastructure & Hardware)
│   ├── 2.1 Máy cá nhân (01 Dell Latitude 5430 i7-1265U/16GB RAM/477GB SSD + 04 Laptop Dell 32GB RAM/GPU rời)
│   ├── 2.2 Cloud thử nghiệm (Google Colab Free-tier + Kaggle Notebooks T4 GPU 30h/tuần)
│   └── 2.3 Hệ quản trị CSDL & Lưu trữ (SQLite cục bộ, ChromaDB Vector Store, 477GB SSD)
├── 3. Phần mềm, API và Dữ liệu (Software, API & Data)
│   ├── 3.1 IDE, Quản lý mã nguồn & Framework (VS Code, Git/GitHub, GitHub Projects #4, Python 3.11+, FastAPI, PyMuPDF, python-docx, openpyxl, rank-bm25, React [Vite + Tailwind CSS])
│   ├── 3.2 Dịch vụ AI / API (Google Gemini API Free-tier: gemini-2.5-flash & gemini-embedding-001, ~500,000 token)
│   └── 3.3 Bộ dữ liệu NCKH (~0.5 GB: 15–20+ tài liệu SOP, mã lỗi CNC/PLC/Robot hàn công khai & 30–50 câu Golden Dataset)
└── 4. Ngân sách và Dự phòng (Budget & Contingency Reserve)
    ├── 4.1 Chi phí hạ tầng, API, dữ liệu & tooling (0 VNĐ — tận dụng Free-tier & mã nguồn mở)
    ├── 4.2 Chi phí vận hành trực tiếp (tối đa 200.000 VNĐ — điện, Internet, in ấn báo cáo)
    ├── 4.3 Nhân công quy đổi giả định (226.00 h × 50.000 VNĐ/h = 11.300.000 VNĐ)
    └── 4.4 Quỹ dự phòng rủi ro (Contingency Reserve 15%: 33.90 h × 50.000 VNĐ/h = 1.695.000 VNĐ)
```

---

## 2. Bảng Tổng Hợp Chi Tiết 4 Nhóm RBS

| Nhóm RBS | Thành phần chi tiết | Định lượng / Quy mô | Chi phí (VNĐ) | Giới hạn & Phương án thay thế (đối với tài nguyên 0 VNĐ) |
| :--- | :--- | :---: | :---: | :--- |
| **1. Nhân lực** | 5 thành viên (`TruongD205` PM, `vyvu2006` BA, `kinnguyen186` Planner, `froggie11` QA, `buicaothang06` Change Control); Skill Matrix `1–5`; `16 h/tuần` (đã trừ lịch học/thi) × `Focus Factor 0.75` × `5 tuần` | `60.00 h/người` (tổng **`300.00 h`** khả dụng); `12.00 h` đào tạo Pair Work | `11.300.000` *(quy đổi giả định `50k/h` cho `226.00 h`)* | Cân bằng tải bằng *Resource Smoothing/Leveling* về vùng tối ưu `63.33%–83.33%`; chỉ định `TruongD205` & `kinnguyen186` làm Backup chống SPOF. |
| **2. Hạ tầng & Thiết bị** | **Máy cá nhân:** 1 Dell `16 GB RAM` (`Core i7-1265U`, UHD 128 MB, `477 GB SSD`) + 4 Laptop Dell `32 GB RAM`/GPU rời.<br>**Cloud:** Google Colab (Free-tier) & Kaggle T4 GPU.<br>**CSDL & Lưu trữ:** `SQLite` + `ChromaDB` cục bộ. | `5` laptop; `30 h GPU/tuần` (Kaggle) | `0` | Máy `16 GB RAM` không chạy LLM local nặng; Colab ngắt sau ~90 phút idle, Kaggle giới hạn `30h/tuần` → chạy cục bộ trên 4 máy `32 GB RAM` khi cần. |
| **3. Phần mềm, API & Dữ liệu** | **Phần mềm:** VS Code, Git/GitHub, GitHub Projects `#4`, Python 3.11+, FastAPI, `PyMuPDF`, `python-docx`, `openpyxl`, `rank-bm25`, React (Vite + Tailwind CSS).<br>**API:** Google Gemini API (`gemini-2.5-flash`, `gemini-embedding-001`).<br>**Dataset:** SOP & mã lỗi công khai + Golden Dataset. | `~500,000 token`; `0.5 GB` (`15–20+` tài liệu, `30–50` câu hỏi chuẩn) | `0` | Gemini Free-tier giới hạn RPM/RPD (lỗi `429`) → tách batch + `sleep`; nếu hết quota chuyển sang **`BAAI/bge-m3`** (Colab/Kaggle) + **`Ollama (qwen2.5:7b)`** cục bộ. GitHub giới hạn file `< 100 MB`. |
| **4. Ngân sách & Dự phòng** | **Vận hành:** Điện, Internet, in báo cáo.<br>**Dự phòng:** `Contingency Reserve 15%` tách riêng cho 3 gói rủi ro cao (`#10`, `#12`, `#16`). | Vận hành `1` gói; Dự phòng **`33.90 h`** (`15%` của `226.00 h`) | Trực tiếp: **`200.000`**<br>Dự phòng quy đổi: **`1.695.000`** | Nếu không in cứng, nộp bản mềm Markdown/PDF qua GitHub (`0 VNĐ`). Quỹ dự phòng chỉ giải ngân khi rủi ro phát sinh. |

---

## 3. Tóm Tắt Chỉ Số Đối Chiếu Nhanh

- **Tổng quỹ giờ khả dụng (`Available Hours`):** `300.00 giờ`
- **Tổng nỗ lực cơ sở (`Baseline E`):** `226.00 giờ` ($\sigma_{\text{tổng}} = 7.38\text{ giờ}$)
- **Quỹ dự phòng (`Contingency Reserve 15%`):** `33.90 giờ`
- **Tổng nỗ lực kế hoạch (`E + Dự phòng`):** **`259.90 giờ`** (`< 300.00 giờ` → **Khả thi**)
- **Chi phí tiền mặt thực chi:** tối đa **`200.000 VNĐ`**
- **Tổng giá trị dự toán quy đổi VNĐ:** **`13.195.000 VNĐ`** (`11.300.000 + 1.695.000 + 200.000`)
