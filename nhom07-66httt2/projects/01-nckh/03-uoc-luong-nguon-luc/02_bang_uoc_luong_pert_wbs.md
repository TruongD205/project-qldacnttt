# Bảng Ước Lượng Nguồn Lực PERT 3 Điểm Theo WBS Cấp 3

- **Tên đề tài NCKH:** Xây dựng hệ thống truy xuất tri thức ứng dụng AI để hỗ trợ xử lý sự cố trên dây chuyền sản xuất linh kiện ô tô
- **Nhóm thực hiện:** `nhom07-66httt2`
- **Người phụ trách tài liệu:** Nguyễn Đình Kiên (MSV: `2451160798` - Thành viên / Planner - `kinnguyen186`)
- **Phạm vi:** Bao phủ **100% 16 gói WBS Cấp 3 (In-Scope)**, đã tính đủ 6 nhóm công việc ẩn (họp định kỳ & rủi ro, thu thập/làm sạch dữ liệu, tích hợp thành phần, kiểm thử & bug fixing, báo cáo NCKH, slide & kịch bản bảo vệ). Tuyệt đối không đưa mục Out-of-Scope (`#18` `CR-01`) vào bảng.

---

## Phần 1. Quy Ước Tính Toán Và Ngưỡng Cảnh Báo Rủi Ro

- **Ràng buộc cận bắt buộc:** $0 < O_i \le M_i \le P_i$ (đơn vị: **giờ công / `person-hours`**). Toàn bộ bảng áp dụng phân bố **lệch phải (right-skewed)** với $M_i < E_i < P_i$ ($P_i - M_i > M_i - O_i$), **không** gán `O`, `P` đối xứng máy móc theo `M ± x%`.
- **Công thức PERT & Phương sai:**
  $$E_i = \frac{O_i + 4M_i + P_i}{6} \qquad \sigma_i = \frac{P_i - O_i}{6} \qquad V_i = \sigma_i^2 = \left(\frac{P_i - O_i}{6}\right)^2$$
- **Hợp nhất độ lệch chuẩn (giả định rủi ro giữa các gói độc lập thống kê):**
  $$E_{\text{tổng}} = \sum_{i=1}^{16} E_i \qquad \sigma_{\text{tổng}} = \sqrt{\sum_{i=1}^{16} V_i} = \sqrt{\sum_{i=1}^{16} \sigma_i^2}$$
- **Quy tắc làm tròn:** Bảng tính PERT giữ **2 chữ số thập phân**; khi đồng bộ lên trường `Estimate` của GitHub Projects quy tròn về số nguyên gần nhất (hiện toàn bộ $E_i$ đều chẵn `.00` nên khớp 1-1).
- **Ngưỡng cảnh báo rủi ro (`sigma` & biên độ `P - O`):**
  - **Thấp:** $\sigma_i < 1.50\text{ h}$ ($P_i - O_i < 9\text{ h}$).
  - **Trung bình:** $1.50\text{ h} \le \sigma_i < 2.00\text{ h}$ ($9\text{ h} \le P_i - O_i < 12\text{ h}$).
  - **Cao (Cảnh báo rủi ro):** $\sigma_i \ge 2.00\text{ h}$ và $P_i - O_i \ge 12\text{ h}$ — bắt buộc lập phương án kiểm soát và ưu tiên phân bổ từ quỹ `Contingency Reserve`.

---

## Phần 2. Bảng PERT Chi Tiết Cho 100% WBS Cấp 3 (Khớp 1-1 GitHub Issues)

| Mã WBS | Issue | Tên gói công việc | Phụ trách (`R`) | `O` (h) | `M` (h) | `P` (h) | `E` (h) | `sigma` (h) | $V_i = \sigma_i^2$ | Cảnh báo rủi ro | Cơ sở ước lượng (`Basis of Estimates`) |
| :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| `1.1.1` | [#1](https://github.com/TruongD205/project-qldacnttt/issues/1) | Khởi tạo nhóm, xác định đề tài & mục tiêu SMART | `TruongD205` | 6.00 | 7.00 | 14.00 | 8.00 | 1.33 | 1.78 | Thấp | Thực tế hoàn thành ở Task 01 (`danhsachnhom.md` + `01_`); dự trù `P` nếu phải chốt lại đề tài. |
| `1.1.2` | [#3](https://github.com/TruongD205/project-qldacnttt/issues/3) | Xác định phạm vi dự án (In/Out-of-Scope, Deliverables) | `vyvu2006` | 6.00 | 7.00 | 14.00 | 8.00 | 1.33 | 1.78 | Thấp | Thực tế hoàn thành ở Task 01 (`02_tuyen_bo_pham_vi.md`) + 2 vòng rà soát In/Out-of-Scope. |
| `1.1.3` | [#4](https://github.com/TruongD205/project-qldacnttt/issues/4) | Lập WBS, tiến độ (Gantt), RACI & kiểm soát thay đổi | `kinnguyen186`, `froggie11`, `buicaothang06` | 10.00 | 11.00 | 18.00 | 12.00 | 1.33 | 1.78 | Thấp | 3 tài liệu `03_`, `04_`, `05_` + cấu hình GitHub Projects (~4h/người × 3 người). |
| `1.1.4` | [#5](https://github.com/TruongD205/project-qldacnttt/issues/5) | Quản lý rủi ro, họp tiến độ định kỳ & báo cáo tổng kết | `TruongD205` | 10.00 | 11.00 | 18.00 | 12.00 | 1.33 | 1.78 | Thấp | Công việc ẩn: 5 buổi họp tuần (5h) + Risk Register (3h) + khung báo cáo NCKH (4h). |
| `1.2.1` | [#6](https://github.com/TruongD205/project-qldacnttt/issues/6) | Khảo sát quy trình xử lý sự cố & đặc tả SRS | `vyvu2006` | 11.00 | 13.00 | 21.00 | 14.00 | 1.67 | 2.78 | Trung bình | 4 công đoạn dây chuyền + 6–8 Use Case + yêu cầu chức năng/phi chức năng; rủi ro bổ sung đặc tả. |
| `1.2.2` | [#7](https://github.com/TruongD205/project-qldacnttt/issues/7) | Thiết kế kiến trúc hệ thống RAG, CSDL & Vector DB | `kinnguyen186` | 13.00 | 15.00 | 23.00 | 16.00 | 1.67 | 2.78 | Trung bình | Sơ đồ Ingestion/Query (`FastAPI`) + 4 bảng `SQLite` + metadata `ChromaDB` + API Spec. |
| `1.2.3` | [#8](https://github.com/TruongD205/project-qldacnttt/issues/8) | Thiết kế giao diện UI/UX (Tra cứu & Quản trị) | `vyvu2006`, `TruongD205` | 10.00 | 11.00 | 18.00 | 12.00 | 1.33 | 1.78 | Thấp | Wireframe/Mockup 4 màn hình chính (Đăng nhập, Chat UI, Quản trị file, Dashboard). |
| `1.3.1` | [#9](https://github.com/TruongD205/project-qldacnttt/issues/9) | Thu thập, chuẩn hóa bộ SOP, mã lỗi & nhật ký mẫu | `froggie11`, `vyvu2006` | 13.00 | 15.00 | 23.00 | 16.00 | 1.67 | 2.78 | Trung bình | Công việc ẩn làm sạch dữ liệu: 15–20 tài liệu đa định dạng (~0.8–1.0h/tài liệu). |
| `1.3.2` | [#10](https://github.com/TruongD205/project-qldacnttt/issues/10) | Pipeline trích xuất, làm sạch, chunking & metadata | `kinnguyen186`, `buicaothang06` | 14.00 | 16.00 | 30.00 | 18.00 | **2.67** | **7.11** | **Cao** | 4 parser (`PyMuPDF`, `python-docx`, `openpyxl`, `.md`) giữ UTF-8 tiếng Việt & bảng mã lỗi; dễ phát sinh lỗi vỡ bảng. |
| `1.3.3` | [#11](https://github.com/TruongD205/project-qldacnttt/issues/11) | Sinh vector embedding & lập chỉ mục Vector DB | `kinnguyen186`, `buicaothang06` | 10.00 | 11.00 | 18.00 | 12.00 | 1.33 | 1.78 | Thấp | Tích hợp `Gemini Embedding (gemini-embedding-001)` + `ChromaDB` + đồng bộ xóa/cập nhật vector. |
| `1.4.1` | [#12](https://github.com/TruongD205/project-qldacnttt/issues/12) | Lõi truy xuất Hybrid Search, Reranking & RAG API | `kinnguyen186`, `buicaothang06`, `TruongD205` | 16.00 | 20.00 | 36.00 | 22.00 | **3.33** | **11.11** | **Cao** | `FastAPI` + Hybrid (`ChromaDB` + `rank-bm25`) + Rerank + `Gemini API (gemini-2.5-flash)` (fallback `Ollama qwen2.5:7b`); rủi ro Rate Limit. |
| `1.4.2` | [#13](https://github.com/TruongD205/project-qldacnttt/issues/13) | Phát triển Frontend Tra cứu sự cố | `vyvu2006`, `buicaothang06` | 13.00 | 15.00 | 23.00 | 16.00 | 1.67 | 2.78 | Trung bình | `React (Vite + Tailwind CSS)`: Chat UI nhiều lượt + bộ lọc thiết bị/công đoạn + khung xem trích dẫn + phản hồi 👍/👎. |
| `1.4.3` | [#14](https://github.com/TruongD205/project-qldacnttt/issues/14) | Phát triển Frontend Quản trị tri thức & Thống kê | `vyvu2006`, `buicaothang06` | 11.00 | 13.00 | 21.00 | 14.00 | 1.67 | 2.78 | Trung bình | `React (Vite + Tailwind CSS)`: Đăng nhập RBAC + trang Upload/Quản lý phiên bản tài liệu + Dashboard thống kê. |
| `1.5.1` | [#15](https://github.com/TruongD205/project-qldacnttt/issues/15) | Xây dựng Golden Dataset & đánh giá độ chính xác RAG | `froggie11` | 13.00 | 15.00 | 23.00 | 16.00 | 1.67 | 2.78 | Trung bình | 30–50 cặp câu hỏi–đáp án chuẩn (gồm ngoài phạm vi) + đo Recall@5 & độ trễ. |
| `1.5.2` | [#16](https://github.com/TruongD205/project-qldacnttt/issues/16) | Kiểm thử chức năng, tích hợp & sửa lỗi hệ thống | `kinnguyen186`, `froggie11`, `buicaothang06` | 14.00 | 16.00 | 30.00 | 18.00 | **2.67** | **7.11** | **Cao** | Công việc ẩn bug fixing: 20+ test cases E2E (10h) + tích hợp & sửa lỗi dồn cuối kỳ (8–14h). |
| `1.5.3` | [#17](https://github.com/TruongD205/project-qldacnttt/issues/17) | Đóng gói hướng dẫn demo, hoàn thiện báo cáo & PR | `TruongD205` | 10.00 | 11.00 | 18.00 | 12.00 | 1.33 | 1.78 | Thấp | Công việc ẩn: `README.md`, `.env.example`, slide & kịch bản bảo vệ, nghiệm thu PR. |

---

## Phần 3. Bảng Tổng Hợp Bottom-Up Theo Milestone (WBS Cấp 2) Và Dự Phòng

$$\sum_{i=1}^{16} V_i = \sum_{i=1}^{16} \sigma_i^2 = 54.44 \qquad \Longrightarrow \qquad \sigma_{\text{tổng}} = \sqrt{54.44} = 7.38\text{ giờ}$$

| Mã WBS Cấp 2 | Tên Milestone / Giai đoạn | Số gói | Tổng `O` | Tổng `M` | Tổng `P` | Tổng `E` (h) | Tổng phương sai ($\sum V_i$) | $\sigma_{\text{nhóm}} = \sqrt{\sum V_i}$ | Nhận xét rủi ro |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| `1.1` | Khởi tạo & Quản lý dự án | 4 | 32.00 | 36.00 | 64.00 | 40.00 | 7.11 | 2.67 | Rủi ro thấp; 4/4 gói đã hoàn thành. |
| `1.2` | Phân tích nghiệp vụ & Thiết kế hệ thống | 3 | 34.00 | 39.00 | 62.00 | 42.00 | 7.33 | 2.71 | Rủi ro trung bình; cần chốt sớm API Spec (`#7`) để không chặn `1.3–1.4`. |
| `1.3` | Xây dựng Kho tri thức & Data Ingestion | 3 | 37.00 | 42.00 | 71.00 | 46.00 | 11.67 | 3.42 | Cảnh báo rủi ro cao tại `#10` (`sigma = 2.67`, $V_i = 7.11$) do xử lý bảng PDF/DOCX tiếng Việt. |
| `1.4` | Phát triển Hệ thống AI RAG & Ứng dụng Web | 3 | 40.00 | 48.00 | 80.00 | 52.00 | 16.67 | 4.08 | Cảnh báo rủi ro cao nhất tại `#12` (`sigma = 3.33`, $V_i = 11.11$) về Hybrid Search & Rate Limit API. |
| `1.5` | Kiểm thử, Đánh giá & Bàn giao | 3 | 37.00 | 42.00 | 71.00 | 46.00 | 11.67 | 3.42 | Cảnh báo rủi ro cao tại `#16` (`sigma = 2.67`, $V_i = 7.11$) do bug tích hợp cuối kỳ. |
| **Tổng cơ sở** | **Baseline Effort (`100% In-Scope`)** | **16** | **180.00** | **207.00** | **348.00** | **226.00** | **54.44** | **7.38** | Phân bố lệch phải ($M_{\text{tổng}} = 207 < E_{\text{tổng}} = 226 < P_{\text{tổng}} = 348$). |
| **Dự phòng** | **Contingency Reserve (`15%`)** | — | — | — | — | **33.90** | — | — | Chọn `15%` (giữa chuẩn `10%–20%`) vì có 3 gói `sigma >= 2.67 h` và 2 thành viên mức kỹ năng `2`. |
| **Tổng kế hoạch** | **Baseline + Dự phòng** | **16** | — | — | — | **259.90** | — | — | Khả thi (`259.90 h < 300.00 h` tổng quỹ `Available Hours` của 5 thành viên). |

---

## Phần 4. Phân Tích Khoảng Tin Cậy Và Xác Suất Hoàn Thành

### 4.1. Khoảng tin cậy tổng nỗ lực dự án ($E_{\text{tổng}} = 226.00\text{ h}$, $\sigma_{\text{tổng}} = 7.38\text{ h}$)

| Mức tin cậy | Công thức | Khoảng nỗ lực (giờ) | Đối chiếu quỹ giờ khả dụng (`Available Hours = 300.00 h`) | Kết luận khả thi |
| :---: | :--- | :---: | :--- | :--- |
| `68.26%` | $E_{\text{tổng}} \pm 1\sigma_{\text{tổng}}$ | `[218.62, 233.38]` | Cận trên `233.38 h < 300.00 h` (dư `66.62 h`) | **Đạt** |
| `95.45%` | $E_{\text{tổng}} \pm 2\sigma_{\text{tổng}}$ | `[211.24, 240.76]` | Cận trên `240.76 h < 300.00 h` và `< 259.90 h` (tổng kế hoạch) | **Đạt** |
| `99.73%` | $E_{\text{tổng}} \pm 3\sigma_{\text{tổng}}$ | `[203.86, 248.14]` | Cận trên `248.14 h < 300.00 h` và `< 259.90 h` (tổng kế hoạch) | **Đạt** |

### 4.2. Phân tích xác suất hoàn thành trên Đường găng (Critical Path)
Theo ma trận phụ thuộc `Depends on` trong `02_bang_anh_xa_wbs_issues.md`, chuỗi đường găng dài nhất gồm **9 gói nối tiếp**: `#1 → #3 → #6 → #9 → #10 → #11 → #12 → #16 → #17`:
- **Tổng thời lượng kỳ vọng đường găng:** $E_{CP} = 8 + 8 + 14 + 16 + 18 + 12 + 22 + 18 + 12 = 128.00\text{ giờ}$.
- **Độ lệch chuẩn đường găng:** $\sigma_{CP} = \sqrt{1.78 + 1.78 + 2.78 + 2.78 + 7.11 + 1.78 + 11.11 + 7.11 + 1.78} = \sqrt{38.00} = 6.16\text{ giờ}$.
- **Kiểm định $Z$-score với mức đệm $T = 140.00\text{ giờ}$** (trích `12.00 h` từ quỹ `Contingency Reserve 33.90 h` cho các gói găng):
  $$Z = \frac{T - E_{CP}}{\sigma_{CP}} = \frac{140.00 - 128.00}{6.16} = 1.95 \qquad \Longrightarrow \qquad P(X \le 140.00) \approx 97.42\%$$
  *Kết luận:* Với quỹ dự phòng `15%`, xác suất hoàn thành chuỗi đường găng đúng hạn đạt **97.42%**.

---

## Phần 5. Danh Sách Gói Rủi Ro Cao (`sigma >= 2.00 h`) Và Biện Pháp Giảm Thiểu

Tổng hợp 3 gói vượt ngưỡng cảnh báo rủi ro cao, chiếm **46.53%** tổng phương sai toàn dự án ($25.33 / 54.44$):

| Mã WBS | Issue | `P - O` (h) | `sigma` (h) | Nguyên nhân bất định chính | Biện pháp kiểm soát / Giảm thiểu |
| :---: | :---: | :---: | :---: | :--- | :--- |
| `1.3.2` | [#10](https://github.com/TruongD205/project-qldacnttt/issues/10) | 16.00 | 2.67 | Bảng biểu PDF/DOCX tiếng Việt dễ vỡ cấu trúc hoặc lỗi encoding UTF-8. | Chuẩn hóa trước bộ mẫu ở `#9`; spike kiểm thử từng parser sớm; giải ngân dự phòng nếu cần viết rule làm sạch riêng. |
| `1.4.1` | [#12](https://github.com/TruongD205/project-qldacnttt/issues/12) | 20.00 | 3.33 | Tinh chỉnh ngưỡng Hybrid + Rerank, chống hallucination và giới hạn RPM của Gemini Free-tier. | Áp dụng **Pair Work** (`TruongD205` + `kinnguyen186` + `buicaothang06`); chuẩn bị sẵn phương án fallback `BAAI/bge-m3` + Ollama. |
| `1.5.2` | [#16](https://github.com/TruongD205/project-qldacnttt/issues/16) | 16.00 | 2.67 | Bug tích hợp giữa Frontend, RAG API và Vector DB thường phát sinh dồn vào cuối kỳ. | Chạy tích hợp từng phần ngay khi xong `#12`; trích quỹ `Contingency Reserve` (`33.90 h`) ưu tiên cho giai đoạn bug fixing. |

---

## 6. Ước Lượng Phi Nhân Lực Và Ngân Sách

*(Nhóm có 5 thành viên nên phần bảng ước lượng phi nhân lực và dự toán ngân sách VNĐ được tách thành tệp độc lập tại `05_du_toan_chi_phi_va_ha_tang.md` do thành viên `buicaothang06` phụ trách.)*
