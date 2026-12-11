# Dự Toán Chi Phí, Hạ Tầng Tính Toán Và Tính Khả Thi Phi Nhân Lực

- **Tên đề tài NCKH:** Xây dựng hệ thống truy xuất tri thức ứng dụng AI để hỗ trợ xử lý sự cố trên dây chuyền sản xuất linh kiện ô tô
- **Nhóm thực hiện:** `nhom07-66httt2`
- **Người phụ trách tài liệu:** Bùi Cao Thắng (MSV: `2451160827` - Thành viên / Change Control - `buicaothang06`)

---

## 1. Đánh Giá Tính Khả Thi Hạ Tầng Tính Toán & Dịch Vụ AI

### 1.1. Phần cứng thực tế của nhóm
- **Máy của Nhóm trưởng (`TruongD205`):** Dell Latitude 5430 — `12th Gen Intel Core i7-1265U (1.80 GHz)`, `16.0 GB RAM (3200 MT/s)`, `Intel UHD Graphics (128 MB)`, `477 GB SSD`.
- **Máy của 4 thành viên (`vyvu2006`, `kinnguyen186`, `froggie11`, `buicaothang06`):** Laptop Dell cấu hình mạnh gấp ~2 lần máy PM (CPU hiệu năng cao, `32 GB RAM` / GPU rời tương đương).
- **Đánh giá:** Hoàn toàn **đủ khả năng** chạy đồng thời môi trường lập trình (VS Code, Python FastAPI, Node.js Frontend, ChromaDB/FAISS cục bộ) mà không cần thuê VPS/Server trả phí.

### 1.2. Dịch vụ AI & Phương án dự phòng hạn mức
- **Giải pháp chính:** Sử dụng **Gemini API (Free-tier)** cho cả tác vụ sinh vector (`text-embedding`) và mô hình sinh câu trả lời RAG.
- **Đánh giá rủi ro hạn mức (Rate Limit / Token Quota):** Gói Free-tier của Gemini API có giới hạn số request/phút (RPM). Với quy mô `15–20` tài liệu mẫu và `30–50` câu Golden Dataset, lưu lượng thực tế nằm gọn trong hạn mức miễn phí nếu có cơ chế tách batch & `sleep` ngắn khi lập chỉ mục.
- **Phương án dự phòng miễn phí:** Nếu chạm ngưỡng quota khi test liên tục, nhóm chuyển sang mô hình Embedding mã nguồn mở nhẹ (`BAAI/bge-m3` hoặc `sentence-transformers` chạy trên **Google Colab / Kaggle** miễn phí) kết hợp LLM chạy cục bộ qua **Ollama** (`Llama-3` / `Qwen-2.5` bản quantized) trên các máy `32 GB RAM` của thành viên.

---

## 2. Đánh Giá Tính Khả Thi Dữ Liệu NCKH

- **Nguồn dữ liệu:** Tổng hợp hợp pháp từ tài liệu SOP công khai, bảng mã lỗi CNC/PLC/Robot hàn phổ thông và kịch bản sự cố mô phỏng (không sử dụng dữ liệu mật của doanh nghiệp).
- **Dung lượng & Thời gian xử lý:** Khoảng `15–20+` tài liệu (`~300–500 MB` gồm PDF/DOCX/XLSX/MD) và `30–50` cặp câu hỏi–đáp án chuẩn (Golden Dataset). Với `16.0h` ở gói `1.3.1` (`#9`) và `16.0h` ở gói `1.5.1` (`#15`), khối lượng thu thập và gán nhãn là **hoàn toàn khả thi** trong 5 tuần.

---

## 3. Bảng Dự Toán Chi Phí & Quỹ Dự Phòng (Budget & Contingency)

*(Thực hành lập dự toán chuẩn CNTT: tách bạch **Chi phí trực tiếp thực tế** và **Chi phí nhân công quy đổi giả định** theo đơn giá thực tập sinh/sinh viên NCKH là `50.000 VNĐ / giờ công`.)*

| STT | Hạng mục chi phí | Số lượng / Định mức | Đơn giá | Thành tiền (VNĐ) | Ghi chú |
| :-: | :--- | :--- | :---: | :---: | :--- |
| **A** | **Chi phí trực tiếp (Out-of-pocket)** | | | | |
| 1 | Phần mềm, IDE, GitHub, Vector DB (Chroma/FAISS) | 5 bộ | `0 VNĐ` | **0** | Mã nguồn mở & gói Education/Free |
| 2 | Gemini API & Cloud (Colab/Kaggle) | Free-tier | `0 VNĐ` | **0** | Đáp ứng đủ quy mô prototype & Golden Dataset |
| 3 | Chi phí điện/Internet/in ấn tài liệu tham khảo | Trọn gói | `0 – 200.000` | **200.000** | Chi phí sinh hoạt/in báo cáo cuối kỳ (nếu cần) |
| **B** | **Chi phí nhân công quy đổi giả định (Reference)** | | | | |
| 4 | Nỗ lực cơ sở toàn nhóm (`Baseline E` từ `02_`) | `226.0` giờ | `50.000 VNĐ/h` | **11.300.000** | Giá trị công sức quy đổi thực hành dự toán |
| 5 | **Quỹ dự phòng rủi ro (Contingency Reserve — 15%)** | `33.9` giờ | `50.000 VNĐ/h` | **1.695.000** | Dự phòng cho 3 gói `sigma` cao (`1.3.2`, `1.4.1`, `1.5.2`) |
| | **TỔNG CHI PHÍ TRỰC TIẾP CẦN CHI** | — | — | **200.000 VNĐ** | **Khả thi 100% với ngân sách sinh viên** |
| | **TỔNG GIÁ TRỊ DỰ TOÁN QUY ĐỔI (A + B)** | **`259.9` giờ** | — | **13.195.000 VNĐ** | Đã bao gồm 15% Contingency Reserve |
