# Tổng Quan Và Mục Tiêu Dự Án

## 1. Thông Tin Chung Đề Tài

- **Tên đề tài NCKH:** Xây dựng hệ thống truy xuất tri thức ứng dụng AI để hỗ trợ xử lý sự cố trên dây chuyền sản xuất linh kiện ô tô
- **Nhóm thực hiện:** `nhom07-66httt2` (Học phần Quản Lý Dự Án Công Nghệ Thông Tin - 66HTTT2)
- **Người phụ trách tài liệu:** Đặng Nguyên Trường (MSV: `2451160840` - Nhóm trưởng / PM)

---

## 2. Bối Cảnh Và Bài Toán Thực Tiễn

### 2.1. Bối cảnh thực tiễn
Trong ngành công nghiệp sản xuất linh kiện ô tô, dây chuyền sản xuất vận hành liên tục với mức độ tự động hóa cao (máy CNC, robot hàn/lắp ráp, hệ thống cảm biến, PLC, băng tải, kiểm tra chất lượng...). Mỗi công đoạn đều đi kèm hệ thống tài liệu kỹ thuật đồ sộ như:
- Quy trình vận hành chuẩn (SOP - Standard Operating Procedure).
- Tài liệu hướng dẫn bảo trì, sửa chữa thiết bị từ nhà sản xuất (OEM Manuals).
- Bảng mã lỗi (Error Codes) và nhật ký xử lý sự cố (Troubleshooting Logs / Incident Reports).

### 2.2. Bài toán cần giải quyết
Thực tế tại các phân xưởng/dây chuyền sản xuất thường gặp các vấn đề sau:
1. **Tri thức phân tán và khó tra cứu:** Tài liệu nằm rải rác ở nhiều định dạng (PDF, Word, Excel, bản in giấy) hoặc lưu giữ dưới dạng kinh nghiệm cá nhân của kỹ sư lâu năm.
2. **Thời gian dừng máy (Downtime) kéo dài:** Khi phát sinh sự cố đột xuất trên dây chuyền, kỹ thuật viên trực ca (đặc biệt là nhân sự mới) mất nhiều thời gian tìm kiếm đúng tài liệu và đối chiếu triệu chứng để xác định nguyên nhân gốc rễ (Root Cause).
3. **Thiếu tính kế thừa tri thức:** Khi nhân sự giàu kinh nghiệm nghỉ việc hoặc chuyển ca, kinh nghiệm xử lý các lỗi hiếm gặp dễ bị thất thoát.
4. **Hạn chế của tìm kiếm từ khóa truyền thống:** Việc tìm kiếm theo từ khóa chính xác (Ctrl+F) không hiệu quả khi kỹ thuật viên mô tả sự cố bằng ngôn ngữ tự nhiên hoặc thuật ngữ hiện trường khác với văn bản gốc.

### 2.3. Giải pháp đề xuất
Xây dựng **hệ thống truy xuất tri thức ứng dụng AI** (sử dụng kỹ thuật xử lý ngôn ngữ tự nhiên, tìm kiếm ngữ nghĩa - Semantic Search và mô hình sinh kết hợp truy xuất - RAG: Retrieval-Augmented Generation) cho phép kỹ thuật viên nhập mô tả sự cố hoặc mã lỗi bằng ngôn ngữ tự nhiên để nhận ngay nguyên nhân tiềm ẩn, các bước khắc phục đề xuất và trích dẫn nguồn tài liệu kỹ thuật chính xác.

---

## 3. Mục Tiêu Dự Án (Theo Tiêu Chí SMART)

### 3.1. Mục tiêu tổng quát
Nghiên cứu, thiết kế và xây dựng hoàn chỉnh một nguyên mẫu (prototype) hệ thống truy xuất tri thức ứng dụng AI hỗ trợ kỹ thuật viên tra cứu và xử lý sự cố trên dây chuyền sản xuất linh kiện ô tô trong phạm vi đề tài NCKH sinh viên, đảm bảo độ chính xác, tính minh bạch của nguồn trích dẫn và khả năng triển khai thực nghiệm.

### 3.2. Phân tích mục tiêu theo khung SMART

| Tiêu chí | Nội dung cụ thể cho dự án |
| :--- | :--- |
| **S - Specific** (Cụ thể) | Xây dựng hệ thống gồm: (1) Kho dữ liệu tri thức đã chuẩn hóa từ tài liệu SOP, hướng dẫn bảo trì và nhật ký sự cố linh kiện ô tô; (2) Pipeline AI tìm kiếm ngữ nghĩa + RAG trả lời kèm trích dẫn nguồn; (3) Giao diện Web cho phép đặt câu hỏi, lọc theo công đoạn/thiết bị và đánh giá phản hồi. |
| **M - Measurable** (Đo lường được) | - Số hóa và lập chỉ mục tối thiểu **50–100 tài liệu/tình huống sự cố** mẫu trên dây chuyền linh kiện ô tô.<br>- Độ chính xác truy xuất tài liệu liên quan (Recall@5) đạt **≥ 80%** trên bộ test kiểm thử.<br>- Thời gian phản hồi trung bình cho mỗi truy vấn **≤ 5 giây**.<br>- **100%** câu trả lời AI phải đính kèm trích dẫn (tên tài liệu, mục/trang nguồn) để hạn chế ảo giác (hallucination). |
| **A - Achievable** (Khả thi) | Phù hợp với năng lực của nhóm 5 sinh viên năm 3 ngành HTTT (đã có kiến thức nền tảng về CSDL, lập trình Web và AI/NLP), tận dụng các mô hình embedding/LLM mã nguồn mở hoặc API sẵn có và dữ liệu kịch bản công nghiệp chuẩn hóa. |
| **R - Relevant** (Phù hợp / Thực tế) | Giải quyết trực tiếp bài toán giảm thời gian tìm kiếm thông tin và nâng cao hiệu quả xử lý sự cố trong sản xuất công nghiệp; gắn kết chặt chẽ với mục tiêu nghiên cứu khoa học sinh viên và định hướng ứng dụng AI vào quản trị tri thức doanh nghiệp. |
| **T - Time-bound** (Có thời hạn) | Hoàn thành toàn bộ hồ sơ quản lý dự án, xây dựng hệ thống nguyên mẫu, kiểm thử đánh giá và báo cáo tổng kết NCKH trong vòng **12–16 tuần** theo tiến độ học phần và kế hoạch NCKH của khoa/trường. |

---

## 4. Sản Phẩm Cốt Lõi Dự Kiến (Core Products)

1. **Bộ cơ sở tri thức chuẩn hóa (Knowledge Base):** Tập hợp dữ liệu SOP, bảng mã lỗi thiết bị, nhật ký sự cố dây chuyền sản xuất linh kiện ô tô đã được làm sạch, phân đoạn (chunking) và lưu trữ dưới dạng vector database.
2. **Mô-đun AI truy xuất và tổng hợp tri thức (AI Retrieval & RAG Engine):** Thành phần xử lý truy vấn ngôn ngữ tự nhiên, tìm kiếm ngữ nghĩa (Vector Search / Hybrid Search) và tổng hợp hướng dẫn xử lý sự cố có trích dẫn nguồn gốc rõ ràng.
3. **Ứng dụng Web hỗ trợ tra cứu sự cố (Web Application Prototype):** Giao diện trực quan cho kỹ thuật viên nhập triệu chứng/mã lỗi, xem từng bước khắc phục, xem tài liệu gốc đối chiếu và phản hồi mức độ hữu ích.
4. **Bộ dữ liệu kiểm thử và Báo cáo đánh giá thực nghiệm:** Tập câu hỏi kiểm thử sự cố thực tế kèm kết quả đo lường độ chính xác truy xuất, thời gian phản hồi và mức độ tin cậy của hệ thống.
5. **Hồ sơ quản lý dự án & Báo cáo NCKH:** Đầy đủ tài liệu phạm vi, WBS, RACI, kế hoạch tiến độ, quản lý rủi ro và báo cáo tổng kết đề tài.

---

## 5. Danh Sách Các Bên Liên Quan Chính (Stakeholders)

| STT | Bên liên quan (Stakeholder) | Vai trò / Nhóm | Mối quan tâm & Kỳ vọng chính | Mức độ ảnh hưởng |
| :-: | :--- | :--- | :--- | :---: |
| 1 | **Giảng viên hướng dẫn** | Định hướng & Nghiệm thu học thuật | Đảm bảo đề tài có tính khoa học, phương pháp nghiên cứu hợp lý, tiến độ đúng kế hoạch và tài liệu chuẩn mực. | Cao |
| 2 | **Nhóm thực hiện dự án (`nhom07-66httt2`)** | Đội ngũ phát triển & NCKH (PM, BA, Planner, QA, Change Control) | Phối hợp đúng tiến độ, hoàn thành sản phẩm kỹ thuật và hồ sơ quản lý dự án đạt chất lượng cao. | Cao |
| 3 | **Kỹ sư / Kỹ thuật viên dây chuyền sản xuất** | Người dùng cuối (End-users) / Chuyên gia miền (SME) | Hệ thống dễ sử dụng tại hiện trường, trả lời nhanh, hướng dẫn xử lý sự cố chính xác và có trích dẫn tài liệu gốc để đối chiếu an toàn. | Cao |
| 4 | **Quản lý phân xưởng / Bộ phận Bảo trì & QA** | Đơn vị hưởng lợi giả định / Tư vấn nghiệp vụ | Giảm thời gian dừng máy (downtime), chuẩn hóa quy trình xử lý sự cố và lưu giữ tri thức vận hành. | Trung bình |
| 5 | **Hội đồng đánh giá NCKH / Giảng viên học phần QLDACNTT** | Cơ quan phê duyệt & Chấm điểm | Đánh giá tính khả thi, giá trị thực tiễn của sản phẩm AI và tính chuyên nghiệp trong quy trình quản lý dự án. | Cao |
