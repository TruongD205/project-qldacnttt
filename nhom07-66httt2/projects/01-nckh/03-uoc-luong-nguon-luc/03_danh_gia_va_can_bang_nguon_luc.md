# Đánh Giá Và Cân Bằng Nguồn Lực Dự Án (Capacity vs. Demand)

- **Tên đề tài NCKH:** Xây dựng hệ thống truy xuất tri thức ứng dụng AI để hỗ trợ xử lý sự cố trên dây chuyền sản xuất linh kiện ô tô
- **Nhóm thực hiện:** `nhom07-66httt2`
- **Người phụ trách tài liệu:** Lê Quang Duy (MSV: `2451160767` - Thành viên / QA - `froggie11`)
- **Tham chiếu:** `01_co_cau_va_nang_luc_nguon_luc.md` (`60.00 h/người`, tổng `300.00 h`), `02_bang_uoc_luong_pert_wbs.md` (tổng `E = 226.00 h`), `05_du_toan_chi_phi_va_ha_tang.md`

---

## 1. Bảng Demand Trước Cân Bằng

| Thành viên | Available Hours | Tổng E được giao | Utilization | Trạng thái |
| :--- | :---: | :---: | :---: | :--- |
| Đặng Nguyên Trường (`TruongD205`) | 60.00 | 32.00 | 53.33% | Dư tải |
| Vũ Thị Lê Vy (`vyvu2006`) | 60.00 | 65.00 | 108.33% | Quá tải |
| Nguyễn Đình Kiên (`kinnguyen186`) | 60.00 | 52.00 | 86.67% | Cận biên |
| Lê Quang Duy (`froggie11`) | 60.00 | 26.00 | 43.33% | Dư tải |
| Bùi Cao Thắng (`buicaothang06`) | 60.00 | 51.00 | 85.00% | Tối ưu |

- **Chênh lệch tải trước cân bằng:** `108.33% - 43.33% = 65.00` điểm phần trăm.
- **Nguyên nhân quá tải & mất cân bằng:** `vyvu2006` gánh 6 gói (`#3`, `#6`, `#8`, `#9`, `#13`, `#14`) dẫn đến quá tải (`108.33%`), `kinnguyen186` ở mức Cận biên (`86.67%`), trong khi `TruongD205` (`53.33%`) và `froggie11` (`43.33%`) dư tải lớn.

---

## 2. Tiêu Chí Cân Bằng, Phân Tích Skill Gap & SPOF

### Kiểm soát tiêu chí cân bằng (ngày điều chỉnh: `11/12/2026`)
- Không còn thành viên có `Utilization > 100%` (tất cả đều về `63.33% – 83.33%`, vùng Tối ưu).
- Chênh lệch tải tối đa giảm từ `65.00` xuống còn **`20.00` điểm phần trăm** (`83.33% - 63.33%`, đạt ngưỡng `<= 20` điểm phần trăm).
- Giữ nguyên 100% Acceptance Criteria và không thay đổi Out-of-Scope; đồng bộ khung tiến độ về 5 tuần thực tế (`05/12/2026` – `09/01/2027`), gối đầu `#6` (`13–15/12`) và `#8` (`16–19/12`) bằng Resource Leveling để tránh dồn tải tuần 2 cho Vy.

### Phân tích Skill Gap & Single Point of Failure (SPOF)
- **Skill Gap:**
  - `buicaothang06` (mức 2) tham gia các gói dev cốt lõi (`#10`, `#11`, `#12`, `#13`, `#14`, `#16`, yêu cầu mức `3–4`).
  - `froggie11` (mức 2) phụ trách `#15` (Golden Dataset & đo `Recall@5`), cần nắm rõ cấu trúc chunking/API RAG.
- **SPOF:**
  - `#7` (`1.2.2` Kiến trúc RAG & DB) và `#12` (`1.4.1` Lõi RAG API) phụ thuộc chủ yếu vào `kinnguyen186`.
  - `#8` (`1.2.3` UI/UX) và `#13`, `#14` (Frontend) phụ thuộc chủ yếu vào `vyvu2006`.
- **Biện pháp khắc phục:** Ghép cặp **Pair Work** (`TruongD205` cùng `kinnguyen186` & `buicaothang06` ở `#12`, `TruongD205` cùng `vyvu2006` ở `#8`); bố trí **12.00 giờ** đào tạo/tự học (chi tiết tại Mục 2 tệp `01_`); chỉ định `TruongD205` làm **Backup** cho Backend/RAG & Frontend, `kinnguyen186` hỗ trợ `froggie11` ở `#15`.

---

## 3. Bảng So Sánh Trước / Sau Cân Bằng Tải

| Thành viên | Utilization trước | Utilization sau | Giờ điều chuyển | Cách xử lý |
| :--- | :---: | :---: | :---: | :--- |
| Vũ Thị Lê Vy (`vyvu2006`) | 108.33% | 78.33% | -18.00 giờ | Chuyển 12 giờ gói `#9` sang `froggie11` và chia 6 giờ gói `#8` sang `TruongD205` bằng Resource Smoothing; gối đầu lịch `#6`/`#8` (`13–19/12`) bằng Resource Leveling (ngày ĐC: `11/12/2026`). |
| Nguyễn Đình Kiên (`kinnguyen186`) | 86.67% | 83.33% | -2.00 giờ | Chia 2 giờ gói `#12` sang `TruongD205` bằng Resource Smoothing + Pair Work (ngày ĐC: `11/12/2026`) để rời vùng Cận biên và xóa SPOF. |
| Bùi Cao Thắng (`buicaothang06`) | 85.00% | 78.33% | -4.00 giờ | Chia 4 giờ gói `#12` sang `TruongD205` bằng Resource Smoothing + Pair Work (ngày ĐC: `11/12/2026`) nhằm giảm rủi ro Skill Gap. |
| Đặng Nguyên Trường (`TruongD205`) | 53.33% | 73.33% | +12.00 giờ | Nhận 6 giờ gói `#8` (UI/UX) từ `vyvu2006` và 6 giờ gói `#12` (lõi RAG) từ `kinnguyen186`/`buicaothang06` bằng Resource Smoothing (ngày ĐC: `11/12/2026`). |
| Lê Quang Duy (`froggie11`) | 43.33% | 63.33% | +12.00 giờ | Nhận vai trò làm chính (12 giờ) gói `#9` (thu thập & chuẩn hóa SOP/mã lỗi) từ `vyvu2006` bằng Resource Smoothing (ngày ĐC: `11/12/2026`). |

---

## 4. Đánh Giá Tính Khả Thi Hạ Tầng, Dữ Liệu Và Ngân Sách

1. **Dataset có nguồn tải hợp pháp, giấy phép phù hợp không?**
   - **Có.** Nhóm dùng 15–20+ tài liệu SOP công khai, bảng mã lỗi CNC/PLC/Robot hàn phổ thông và nhật ký sự cố tự mô phỏng cho mục đích học thuật NCKH, không dùng dữ liệu mật doanh nghiệp *(Minh chứng: Bảng Mục 3 tệp `01_`, Mục 3 tệp `05_`, Issue `#9`)*.
2. **Số bản ghi đã gán nhãn có phù hợp thời gian không?**
   - **Phù hợp.** Quy mô `15–20` tài liệu (`E = 16.00 h` tại `#9`) và `30–50` cặp câu hỏi–đáp án Golden Dataset (`E = 16.00 h` tại `#15`) tương ứng ~0.8–1.0h/tài liệu và ~20 phút/câu, nằm gọn trong quỹ giờ sau cân bằng của `froggie11` (`63.33%`) và `vyvu2006` (`78.33%`) *(Minh chứng: Bảng Mục 1 tệp `02_`, Bảng Mục 3 tệp `03_`, Issue `#9`, `#15`)*.
3. **GPU/VRAM/RAM có đủ cho huấn luyện thử nghiệm không?**
   - **Đủ.** Hệ thống dùng kiến trúc RAG gọi Gemini API (không fine-tune mô hình lớn cục bộ). 5/5 thành viên có laptop Dell từ `16 GB RAM` (`Core i7-1265U`) đến `32 GB RAM` / GPU rời, chạy tốt FastAPI, React và ChromaDB/FAISS cục bộ; có thêm Google Colab/Kaggle (30h GPU/tuần) dự phòng *(Minh chứng: Bảng Mục 3 tệp `01_`, Mục 2.1 tệp `05_`)*.
4. **API/Hosting có nằm trong ngân sách không?**
   - **Có.** IDE, Git/GitHub, Vector DB và Gemini API đều dùng mã nguồn mở / gói Free-tier (`0 VNĐ`); chi phí trực tiếp dự trù tối đa chỉ `200.000 VNĐ` (điện/Internet/in báo cáo) *(Minh chứng: Bảng Mục 1 tệp `05_`)*.
5. **Nếu hết hạn mức miễn phí, phương án thay thế nào đang sẵn sàng?**
   - **Đã sẵn sàng phương án 0 VNĐ:** Tách batch + `sleep` khi gọi Gemini API để tránh Rate Limit; nếu vẫn hết quota sẽ chuyển sang Embedding mã nguồn mở `BAAI/bge-m3` trên Google Colab/Kaggle miễn phí kết hợp LLM chạy cục bộ qua **Ollama** (`Llama-3` / `Qwen-2.5` quantized) trên 4 máy `32 GB RAM` *(Minh chứng: Bảng Mục 3 tệp `01_`, Mục 2.2 & Bảng Mục 1 tệp `05_`)*.
