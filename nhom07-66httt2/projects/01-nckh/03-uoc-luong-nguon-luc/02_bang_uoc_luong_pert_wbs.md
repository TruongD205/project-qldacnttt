# Bảng Ước Lượng Nguồn Lực PERT 3 Điểm Theo WBS Cấp 3

- **Tên đề tài NCKH:** Xây dựng hệ thống truy xuất tri thức ứng dụng AI để hỗ trợ xử lý sự cố trên dây chuyền sản xuất linh kiện ô tô
- **Nhóm thực hiện:** `nhom07-66httt2`
- **Người phụ trách tài liệu:** Nguyễn Đình Kiên (MSV: `2451160798` - Thành viên / Planner - `kinnguyen186`)
- **Công thức PERT:** `O <= M <= P`; `E = (O + 4M + P) / 6`; `sigma = (P - O) / 6`; Phương sai `V_i = sigma^2`
- **Quy tắc đơn vị & làm tròn:** Đơn vị thống nhất là **giờ công (`person-hours`)**. Bảng tính PERT giữ **2 chữ số thập phân**; khi đồng bộ lên trường `Estimate` của GitHub Projects quy tròn về số nguyên gần nhất (hiện toàn bộ `E` đều chẵn `.00` nên khớp 1-1).
- **Phạm vi:** Bao phủ **100% 16 gói WBS Cấp 3 (In-Scope)**, đã tính đủ công việc ẩn (họp định kỳ, làm sạch dữ liệu, tích hợp, kiểm thử & bug fixing, báo cáo & slide). Tuyệt đối không đưa mục Out-of-Scope (`#18` `CR-01`) vào bảng.

---

## 1. Bảng Ước Lượng Nhân Lực (PERT 3 Điểm & Phương Sai $V_i$)

| WBS | Issue | Tên gói | O | M | P | E | sigma | $V_i = \sigma^2$ | Người phụ trách | Basis of Estimates |
| :---: | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- | :--- |
| 1.1.1 | [#1](https://github.com/TruongD205/project-qldacnttt/issues/1) | Khởi tạo nhóm, xác định đề tài & mục tiêu SMART | 6.00 | 8.00 | 10.00 | 8.00 | 0.67 | 0.44 | `TruongD205` | Thực tế đã hoàn thành ở Task 01 (`danhsachnhom.md` + `01_`). |
| 1.1.2 | [#3](https://github.com/TruongD205/project-qldacnttt/issues/3) | Xác định phạm vi dự án (In/Out-of-Scope, Deliverables) | 6.00 | 8.00 | 10.00 | 8.00 | 0.67 | 0.44 | `vyvu2006` | Thực tế đã hoàn thành ở Task 01 (`02_tuyen_bo_pham_vi.md`). |
| 1.1.3 | [#4](https://github.com/TruongD205/project-qldacnttt/issues/4) | Lập WBS, tiến độ (Gantt), RACI & kiểm soát thay đổi | 9.00 | 12.00 | 15.00 | 12.00 | 1.00 | 1.00 | `kinnguyen186`, `froggie11`, `buicaothang06` | 3 tài liệu `03_`, `04_`, `05_` + cấu hình GitHub Projects (~4h/người × 3 người). |
| 1.1.4 | [#5](https://github.com/TruongD205/project-qldacnttt/issues/5) | Quản lý rủi ro, họp tiến độ định kỳ & báo cáo tổng kết | 10.00 | 12.00 | 14.00 | 12.00 | 0.67 | 0.44 | `TruongD205` | Công việc ẩn: 5 buổi họp tuần (5h) + Risk Register (3h) + khung báo cáo NCKH (4h). |
| 1.2.1 | [#6](https://github.com/TruongD205/project-qldacnttt/issues/6) | Khảo sát quy trình xử lý sự cố & đặc tả SRS | 10.00 | 14.00 | 18.00 | 14.00 | 1.33 | 1.78 | `vyvu2006` | 4 công đoạn dây chuyền + 6–8 Use Case + yêu cầu chức năng/phi chức năng. |
| 1.2.2 | [#7](https://github.com/TruongD205/project-qldacnttt/issues/7) | Thiết kế kiến trúc hệ thống RAG, CSDL & Vector DB | 12.00 | 16.00 | 20.00 | 16.00 | 1.33 | 1.78 | `kinnguyen186` | Sơ đồ Ingestion/Query + 4 bảng CSDL quan hệ + metadata Vector DB + API Spec. |
| 1.2.3 | [#8](https://github.com/TruongD205/project-qldacnttt/issues/8) | Thiết kế giao diện UI/UX (Tra cứu & Quản trị) | 10.00 | 12.00 | 14.00 | 12.00 | 0.67 | 0.44 | `vyvu2006`, `TruongD205` | Wireframe/Mockup 4 màn hình chính (Đăng nhập, Chat UI, Quản trị file, Dashboard). |
| 1.3.1 | [#9](https://github.com/TruongD205/project-qldacnttt/issues/9) | Thu thập, chuẩn hóa bộ SOP, mã lỗi & nhật ký mẫu | 12.00 | 16.00 | 20.00 | 16.00 | 1.33 | 1.78 | `froggie11`, `vyvu2006` | Công việc ẩn làm sạch dữ liệu: 15–20 tài liệu đa định dạng (~0.8–1.0h/tài liệu). |
| 1.3.2 | [#10](https://github.com/TruongD205/project-qldacnttt/issues/10) | Pipeline trích xuất, làm sạch, chunking & metadata | 12.00 | 18.00 | 24.00 | 18.00 | **2.00** | **4.00** | `kinnguyen186`, `buicaothang06` | **[Cảnh báo rủi ro cao]** 4 parser (`.pdf`, `.docx`, `.xlsx`, `.md`) giữ UTF-8 tiếng Việt & bảng mã lỗi. |
| 1.3.3 | [#11](https://github.com/TruongD205/project-qldacnttt/issues/11) | Sinh vector embedding & lập chỉ mục Vector DB | 9.00 | 12.00 | 15.00 | 12.00 | 1.00 | 1.00 | `kinnguyen186`, `buicaothang06` | Tích hợp Gemini Embedding API + Chroma/FAISS + đồng bộ xóa/cập nhật vector. |
| 1.4.1 | [#12](https://github.com/TruongD205/project-qldacnttt/issues/12) | Lõi truy xuất Hybrid Search, Reranking & RAG API | 16.00 | 22.00 | 28.00 | 22.00 | **2.00** | **4.00** | `kinnguyen186`, `buicaothang06`, `TruongD205` | **[Cảnh báo rủi ro cao]** Hybrid (Vector+BM25) + Rerank + Prompt Anti-Hallucination & LOTO qua Gemini API. |
| 1.4.2 | [#13](https://github.com/TruongD205/project-qldacnttt/issues/13) | Phát triển Frontend Tra cứu sự cố | 12.00 | 16.00 | 20.00 | 16.00 | 1.33 | 1.78 | `vyvu2006`, `buicaothang06` | Chat UI nhiều lượt + bộ lọc thiết bị/công đoạn + khung xem trích dẫn + phản hồi 👍/👎. |
| 1.4.3 | [#14](https://github.com/TruongD205/project-qldacnttt/issues/14) | Phát triển Frontend Quản trị tri thức & Thống kê | 10.00 | 14.00 | 18.00 | 14.00 | 1.33 | 1.78 | `vyvu2006`, `buicaothang06` | Đăng nhập RBAC + trang Upload/Quản lý phiên bản tài liệu + Dashboard thống kê. |
| 1.5.1 | [#15](https://github.com/TruongD205/project-qldacnttt/issues/15) | Xây dựng Golden Dataset & đánh giá độ chính xác RAG | 12.00 | 16.00 | 20.00 | 16.00 | 1.33 | 1.78 | `froggie11` | 30–50 cặp câu hỏi–đáp án chuẩn (gồm ngoài phạm vi) + đo Recall@5 & độ trễ. |
| 1.5.2 | [#16](https://github.com/TruongD205/project-qldacnttt/issues/16) | Kiểm thử chức năng, tích hợp & sửa lỗi hệ thống | 12.00 | 18.00 | 24.00 | 18.00 | **2.00** | **4.00** | `kinnguyen186`, `froggie11`, `buicaothang06` | **[Cảnh báo rủi ro cao]** Công việc ẩn bug fixing: 20+ test cases E2E (10h) + tích hợp & sửa lỗi (8h). |
| 1.5.3 | [#17](https://github.com/TruongD205/project-qldacnttt/issues/17) | Đóng gói hướng dẫn demo, hoàn thiện báo cáo & PR | 10.00 | 12.00 | 14.00 | 12.00 | 0.67 | 0.44 | `TruongD205` | Công việc ẩn: `README.md`, `.env.example`, slide & kịch bản bảo vệ, nghiệm thu PR. |

---

## 2. Tổng Hợp Bottom-Up Theo Giai Đoạn & Quỹ Dự Phòng Rủi Ro

*Công thức hợp nhất phương sai và độ lệch chuẩn theo giả định các gói công việc độc lập thống kê:*
$$\sum V_i = \sum \sigma_i^2 = 26.89 \qquad \Longrightarrow \qquad \sigma_{\text{tổng}} = \sqrt{\sum V_i} = \sqrt{26.89} = 5.19\text{ giờ}$$

| Cấp 2/Milestone | Tổng E (giờ) | Tổng phương sai ($\sum V_i$) | Tổng sigma ($\sqrt{\sum V_i}$) | Nhận xét rủi ro |
| :--- | :---: | :---: | :---: | :--- |
| 1.1 Khởi tạo & Quản lý dự án | 40.00 | 2.33 | 1.53 | Rủi ro thấp; 4/4 gói đã hoàn thành. |
| 1.2 Phân tích nghiệp vụ & Thiết kế hệ thống | 42.00 | 4.00 | 2.00 | Rủi ro trung bình; cần chốt sớm API Spec (`#7`) để không chặn `1.3–1.4`. |
| 1.3 Xây dựng Kho tri thức & Data Ingestion | 46.00 | 6.78 | 2.60 | Cảnh báo rủi ro cao tại `#10` (`sigma = 2.00`, $V_i = 4.00$) do xử lý bảng PDF/DOCX tiếng Việt. |
| 1.4 Phát triển Hệ thống AI RAG & Ứng dụng Web | 52.00 | 7.56 | 2.75 | Cảnh báo rủi ro cao nhất tại `#12` (`sigma = 2.00`, $V_i = 4.00$) về Hybrid Search & Rate Limit API. |
| 1.5 Kiểm thử, Đánh giá & Bàn giao | 46.00 | 6.22 | 2.49 | Cảnh báo rủi ro cao tại `#16` (`sigma = 2.00`, $V_i = 4.00$) do bug tích hợp cuối kỳ. |
| **Tổng trước dự phòng** | **226.00** | **26.89** | **5.19** | Tổng nỗ lực cơ sở cho 16/16 gói WBS Cấp 3 (`O=168.00`, `M=226.00`, `P=284.00`). |
| **Contingency Reserve 15%** | **33.90** | — | — | Chọn `15%` (giữa chuẩn `10%–20%`) vì dự án có 3 gói `sigma = 2.00` và 2 thành viên mức kỹ năng `2`. |
| **Tổng kế hoạch** | **259.90** | — | — | Khả thi (`259.90 h < 300.00 h` tổng quỹ giờ khả dụng của nhóm). |

---

## 3. Bảng Khoảng Tin Cậy Tổng Nỗ Lực Dự Án (Confidence Interval / Z-score)

Từ tổng nỗ lực kỳ vọng $E_{\text{tổng}} = 226.00\text{ giờ}$ và độ lệch chuẩn tổng hợp $\sigma_{\text{tổng}} = \sqrt{\sum V_i} = 5.19\text{ giờ}$, áp dụng công thức $E_{\text{tổng}} \pm Z \cdot \sigma_{\text{tổng}}$:

| Mức độ tin cậy | Giá trị `Z-score` | Biên độ dao động ($Z \cdot \sigma_{\text{tổng}}$) | Khoảng tin cậy (giờ công) | Ý nghĩa kiểm soát tiến độ |
| :---: | :---: | :---: | :---: | :--- |
| **68.26%** | `1.00` | $\pm 5.19\text{ h}$ | **`[220.81, 231.19]`** | Khả năng hoàn thành trong điều kiện triển khai bình thường, ít phát sinh lỗi. |
| **90.00%** | `1.645` | $\pm 8.53\text{ h}$ | **`[217.47, 234.53]`** | Ngưỡng kiểm soát cảnh báo sớm khi các gói `1.3–1.4` có biến động nhẹ. |
| **95.00%** | `1.96` | $\pm 10.16\text{ h}$ | **`[215.84, 236.16]`** | Mức tin cậy chuẩn quản trị; cận trên `236.16 h` vẫn thấp hơn tổng kế hoạch có dự phòng (`259.90 h`). |
| **95.44%** | `2.00` | $\pm 10.37\text{ h}$ | **`[215.63, 236.37]`** | Ngưỡng $2\sigma$ (quy tắc thực nghiệm). |
| **99.73%** | `3.00` | $\pm 15.56\text{ h}$ | **`[210.44, 241.56]`** | Kịch bản cực đoan $3\sigma$; cận trên `241.56 h` vẫn nằm gọn trong trần dự phòng (`259.90 h`) và quỹ giờ nhóm (`300.00 h`). |

---

## 4. Bảng Cảnh Báo Các Gói Công Việc Có Độ Bất Định (`sigma`) Cao

Tổng hợp các gói có $\sigma = 2.00\text{ h}$ ($V_i = 4.00$, biên độ $P - O = 12.00\text{ h}$) chiếm **44.63%** tổng phương sai toàn dự án ($12.00 / 26.89$):

| Mã WBS | Issue | Tên gói công việc | $\sigma$ (h) | $V_i$ | Nguyên nhân bất định chính | Biện pháp kiểm soát & Giải ngân dự phòng |
| :---: | :---: | :--- | :---: | :---: | :--- | :--- |
| **1.3.2** | [#10](https://github.com/TruongD205/project-qldacnttt/issues/10) | Pipeline trích xuất, làm sạch, chunking & metadata | 2.00 | 4.00 | Bảng biểu PDF/DOCX tiếng Việt dễ vỡ cấu trúc hoặc lỗi encoding UTF-8. | Chuẩn hóa trước bộ mẫu ở `#9`; kiểm thử từng parser sớm; giải ngân dự phòng nếu cần viết rule làm sạch riêng. |
| **1.4.1** | [#12](https://github.com/TruongD205/project-qldacnttt/issues/12) | Lõi truy xuất Hybrid Search, Reranking & RAG API | 2.00 | 4.00 | Tinh chỉnh ngưỡng Hybrid + Rerank, chống hallucination và giới hạn RPM của Gemini Free-tier. | Áp dụng **Pair Work** (`TruongD205` + `kinnguyen186` + `buicaothang06`); chuẩn bị sẵn phương án fallback `BAAI/bge-m3` + Ollama. |
| **1.5.2** | [#16](https://github.com/TruongD205/project-qldacnttt/issues/16) | Kiểm thử chức năng, tích hợp & sửa lỗi hệ thống | 2.00 | 4.00 | Bug tích hợp giữa Frontend, RAG API và Vector DB thường phát sinh dồn vào cuối kỳ. | Chạy tích hợp từng phần ngay khi xong `#12`; trích quỹ `Contingency Reserve` (`33.90 h`) ưu tiên cho giai đoạn bug fixing. |

---

## 5. Ước Lượng Phi Nhân Lực Và Ngân Sách

*(Nhóm có 5 thành viên nên phần bảng ước lượng phi nhân lực và dự toán ngân sách VNĐ được tách thành tệp độc lập tại `05_du_toan_chi_phi_va_ha_tang.md` do thành viên `buicaothang06` phụ trách.)*
