# Bảng Ước Lượng Nguồn Lực PERT 3 Điểm Theo WBS Cấp 3

- **Tên đề tài NCKH:** Xây dựng hệ thống truy xuất tri thức ứng dụng AI để hỗ trợ xử lý sự cố trên dây chuyền sản xuất linh kiện ô tô
- **Nhóm thực hiện:** `nhom07-66httt2`
- **Người phụ trách tài liệu:** Nguyễn Đình Kiên (MSV: `2451160798` - Thành viên / Planner - `kinnguyen186`)
- **Phương pháp:** Bottom-Up + PERT 3 điểm (`E = (O + 4M + P) / 6`, `sigma = (P - O) / 6`, ràng buộc `O <= M <= P`)

---

## 1. Bảng Ước Lượng PERT Cho 100% Gói Công Việc WBS Cấp 3 (In-Scope)

*(Bao gồm đầy đủ các công việc ẩn: họp tiến độ định kỳ trong `1.1.4`, thu thập/làm sạch dữ liệu trong `1.3.1–1.3.2`, tích hợp & sửa lỗi trong `1.5.2`, viết báo cáo & làm slide trong `1.1.4`/`1.5.3`. Không đưa hạng mục Out-of-Scope vào bảng.)*

| Mã WBS | Issue | Tên gói công việc | `O` (h) | `M` (h) | `P` (h) | Kỳ vọng `E` (h) | Độ lệch `sigma` (h) | Cảnh báo rủi ro | Cơ sở ước lượng (Basis of Estimates) |
| :---: | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **1.1.1** | [#1](https://github.com/TruongD205/project-qldacnttt/issues/1) | Khởi tạo nhóm, xác định đề tài & mục tiêu SMART | 6 | 8 | 10 | **8.0** | 0.67 | Thấp | Thực tế đã hoàn thành trong Task 01 (`danhsachnhom.md` + `01_`). |
| **1.1.2** | [#3](https://github.com/TruongD205/project-qldacnttt/issues/3) | Xác định phạm vi dự án (In/Out-of-Scope, Deliverables) | 6 | 8 | 10 | **8.0** | 0.67 | Thấp | Thực tế đã hoàn thành trong Task 01 (`02_tuyen_bo_pham_vi.md`). |
| **1.1.3** | [#4](https://github.com/TruongD205/project-qldacnttt/issues/4) | Lập WBS, tiến độ (Gantt), RACI & kiểm soát thay đổi | 9 | 12 | 15 | **12.0** | 1.00 | Thấp | 3 tài liệu `03_`, `04_`, `05_` + lập GitHub Projects (~4h/người × 3 người). |
| **1.1.4** | [#5](https://github.com/TruongD205/project-qldacnttt/issues/5) | Quản lý rủi ro, họp tiến độ định kỳ & báo cáo tổng kết | 10 | 12 | 14 | **12.0** | 0.67 | Thấp | Gồm **công việc ẩn**: 5 buổi họp tuần (5h) + Risk Register (3h) + soạn báo cáo (4h). |
| **1.2.1** | [#6](https://github.com/TruongD205/project-qldacnttt/issues/6) | Khảo sát quy trình xử lý sự cố & đặc tả SRS | 10 | 14 | 18 | **14.0** | 1.33 | Trung bình | 4 công đoạn dây chuyền + 6–8 Use Case + yêu cầu chức năng/phi chức năng. |
| **1.2.2** | [#7](https://github.com/TruongD205/project-qldacnttt/issues/7) | Thiết kế kiến trúc hệ thống RAG, CSDL & Vector DB | 12 | 16 | 20 | **16.0** | 1.33 | Trung bình | Sơ đồ Ingestion/Query + 4 bảng CSDL quan hệ + metadata Vector DB + API Spec. |
| **1.2.3** | [#8](https://github.com/TruongD205/project-qldacnttt/issues/8) | Thiết kế giao diện UI/UX (Tra cứu & Quản trị) | 10 | 12 | 14 | **12.0** | 0.67 | Thấp | Wireframe/Mockup 4 màn hình chính (Đăng nhập, Chat UI, Quản trị file, Dashboard). |
| **1.3.1** | [#9](https://github.com/TruongD205/project-qldacnttt/issues/9) | Thu thập, chuẩn hóa bộ SOP, mã lỗi & nhật ký mẫu | 12 | 16 | 20 | **16.0** | 1.33 | Trung bình | **Công việc ẩn làm sạch dữ liệu:** 15–20 tài liệu đa định dạng (~0.8–1h/tài liệu). |
| **1.3.2** | [#10](https://github.com/TruongD205/project-qldacnttt/issues/10) | Pipeline trích xuất, làm sạch, chunking & metadata | 12 | 18 | 24 | **18.0** | **2.00** | **Cao (Rủi ro tiến độ)** | Xử lý 4 parser (`.pdf`, `.docx`, `.xlsx`, `.md`) giữ UTF-8 tiếng Việt & bảng mã lỗi. |
| **1.3.3** | [#11](https://github.com/TruongD205/project-qldacnttt/issues/11) | Sinh vector embedding & lập chỉ mục Vector DB | 9 | 12 | 15 | **12.0** | 1.00 | Thấp | Tích hợp Gemini Embedding API + Chroma/FAISS + đồng bộ xóa/cập nhật vector. |
| **1.4.1** | [#12](https://github.com/TruongD205/project-qldacnttt/issues/12) | Lõi truy xuất Hybrid Search, Reranking & RAG API | 16 | 22 | 28 | **22.0** | **2.00** | **Cao (Rủi ro tiến độ)** | Hybrid (Vector+BM25) + Rerank + Prompt Anti-Hallucination & LOTO qua Gemini API. |
| **1.4.2** | [#13](https://github.com/TruongD205/project-qldacnttt/issues/13) | Phát triển Frontend Tra cứu sự cố | 12 | 16 | 20 | **16.0** | 1.33 | Trung bình | Chat UI nhiều lượt + bộ lọc thiết bị/công đoạn + khung xem trích dẫn + phản hồi 👍/👎. |
| **1.4.3** | [#14](https://github.com/TruongD205/project-qldacnttt/issues/14) | Phát triển Frontend Quản trị tri thức & Thống kê | 10 | 14 | 18 | **14.0** | 1.33 | Trung bình | Đăng nhập RBAC + trang Upload/Quản lý phiên bản tài liệu + Dashboard thống kê. |
| **1.5.1** | [#15](https://github.com/TruongD205/project-qldacnttt/issues/15) | Xây dựng Golden Dataset & đánh giá độ chính xác RAG | 12 | 16 | 20 | **16.0** | 1.33 | Trung bình | Tạo 30–50 cặp câu hỏi–đáp án chuẩn (gồm ngoài phạm vi) + đo Recall@5 & độ trễ. |
| **1.5.2** | [#16](https://github.com/TruongD205/project-qldacnttt/issues/16) | Kiểm thử chức năng, tích hợp & sửa lỗi hệ thống | 12 | 18 | 24 | **18.0** | **2.00** | **Cao (Rủi ro tiến độ)** | **Công việc ẩn bug fixing:** 20+ test cases E2E (10h) + sửa lỗi tích hợp (8h). |
| **1.5.3** | [#17](https://github.com/TruongD205/project-qldacnttt/issues/17) | Đóng gói hướng dẫn demo, hoàn thiện báo cáo & PR | 10 | 12 | 14 | **12.0** | 0.67 | Thấp | **Công việc ẩn:** Viết `README.md`, `.env.example`, slide bảo vệ & nghiệm thu PR. |

---

## 2. Tổng Hợp Bottom-Up Theo Giai Đoạn & Quỹ Dự Phòng Rủi Ro

| Giai đoạn (Milestone / WBS Cấp 2) | Số gói Cấp 3 | Tổng `O` (h) | Tổng `M` (h) | Tổng `P` (h) | Tổng kỳ vọng `E` (h) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **1.1 Khởi tạo & Quản lý dự án** | 4 | 31 | 40 | 49 | **40.0** |
| **1.2 Phân tích nghiệp vụ & Thiết kế hệ thống** | 3 | 32 | 42 | 52 | **42.0** |
| **1.3 Xây dựng Kho tri thức & Data Ingestion** | 3 | 33 | 46 | 59 | **46.0** |
| **1.4 Phát triển Hệ thống AI RAG & Ứng dụng Web** | 3 | 38 | 52 | 66 | **52.0** |
| **1.5 Kiểm thử, Đánh giá & Bàn giao** | 3 | 34 | 46 | 58 | **46.0** |
| **Tổng nỗ lực cơ sở (Baseline Effort `E`)** | **16** | **168** | **226** | **284** | **226.0** |
| **Quỹ dự phòng rủi ro (Contingency Reserve — 15% tổng `E`)** | — | — | — | — | **33.9** |
| **TỔNG NỖ LỰC DỰ KIẾN TOÀN DỰ ÁN** | **16** | — | — | — | **259.9 h** |

> [!IMPORTANT]
> - Tổng nỗ lực dự kiến (**259.9 giờ**, đã bao gồm 15% dự phòng) nhỏ hơn tổng quỹ giờ khả dụng của nhóm (**300.0 giờ** trong 5 tuần), khẳng định quy mô khối lượng công việc là **khả thi** nếu thực hiện cân bằng tải hợp lý ở tệp `03_danh_gia_va_can_bang_nguon_luc.md`.
> - 3 gói có độ bất định cao nhất (`sigma = 2.00h`, chênh lệch `P - O = 12h`) là **`1.3.2` (`#10`)**, **`1.4.1` (`#12`)** và **`1.5.2` (`#16`)** đã được đánh dấu cảnh báo rủi ro tiến độ để theo dõi sát và phân bổ quỹ dự phòng khi cần.
