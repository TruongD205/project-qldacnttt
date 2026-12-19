# Cấu Trúc Phân Rã Công Việc (WBS) & Từ Điển WBS

- **Tên đề tài NCKH:** Xây dựng hệ thống truy xuất tri thức ứng dụng AI để hỗ trợ xử lý sự cố trên dây chuyền sản xuất linh kiện ô tô
- **Nhóm thực hiện:** `nhom07-66httt2`
- **Người phụ trách tài liệu:** Nguyễn Đình Kiên (MSV: `2451160798` - Thành viên / Planner)

---

## 1. Sơ Đồ Cây WBS (3 Cấp)

```text
1.0 Dự án Hệ thống truy xuất tri thức AI hỗ trợ xử lý sự cố dây chuyền sản xuất linh kiện ô tô
├── 1.1 Khởi tạo & Quản lý dự án
│   ├── 1.1.1 Khởi tạo nhóm, xác định đề tài & mục tiêu SMART
│   ├── 1.1.2 Xác định phạm vi dự án (In/Out-of-Scope, Deliverables)
│   ├── 1.1.3 Lập WBS, tiến độ (Gantt), phân công RACI & kiểm soát thay đổi
│   └── 1.1.4 Quản lý rủi ro, họp tiến độ định kỳ & báo cáo tổng kết
├── 1.2 Phân tích nghiệp vụ & Thiết kế hệ thống
│   ├── 1.2.1 Khảo sát quy trình xử lý sự cố dây chuyền linh kiện ô tô & đặc tả SRS
│   ├── 1.2.2 Thiết kế kiến trúc hệ thống RAG, CSDL quan hệ & Vector DB
│   └── 1.2.3 Thiết kế giao diện UI/UX (Tra cứu sự cố & Quản trị tri thức)
├── 1.3 Xây dựng Kho tri thức & Data Ingestion Pipeline
│   ├── 1.3.1 Thu thập, chuẩn hóa bộ tài liệu SOP, mã lỗi & nhật ký sự cố mẫu
│   ├── 1.3.2 Xây dựng pipeline trích xuất, làm sạch, chunking & gắn metadata
│   └── 1.3.3 Sinh vector embedding & lập chỉ mục vào Vector Database
├── 1.4 Phát triển Hệ thống AI RAG & Ứng dụng Web
│   ├── 1.4.1 Xây dựng lõi truy xuất Hybrid Search, Reranking & LLM RAG API
│   ├── 1.4.2 Phát triển Frontend Tra cứu sự cố (Chat UI, lọc công đoạn, trích dẫn)
│   └── 1.4.3 Phát triển Frontend Quản trị tri thức & Thống kê phản hồi
└── 1.5 Kiểm thử, Đánh giá & Bàn giao
    ├── 1.5.1 Xây dựng Golden Dataset & đánh giá độ chính xác RAG
    ├── 1.5.2 Kiểm thử chức năng, tích hợp & sửa lỗi hệ thống
    └── 1.5.3 Đóng gói hướng dẫn cài đặt/demo, hoàn thiện báo cáo & nộp bài
```

---

## 2. Từ Điển WBS (WBS Dictionary)

| Mã WBS | Tên gói công việc (Work Package) | Mô tả công việc | Đầu ra dự kiến (Deliverable) |
| :---: | :--- | :--- | :--- |
| **1.1.1** | Khởi tạo nhóm, xác định đề tài & mục tiêu SMART | Thành lập nhóm, thiết lập kho Git/GitHub, phân công vai trò, xác định bối cảnh bài toán, mục tiêu SMART và các bên liên quan. | `danhsachnhom.md`, `01_tong_quan_va_muc_tieu.md` |
| **1.1.2** | Xác định phạm vi dự án (In/Out-of-Scope, Deliverables) | Xây dựng tuyên bố phạm vi, danh mục sản phẩm bàn giao, tiêu chí nghiệm thu, phân định trong/ngoài phạm vi, giả định và ràng buộc. | `02_tuyen_bo_pham_vi.md` |
| **1.1.3** | Lập WBS, tiến độ (Gantt), phân công RACI & kiểm soát thay đổi | Phân rã công việc 3 cấp, lập từ điển WBS, ma trận RACI, quy trình kiểm soát thay đổi (Change Request) và biểu đồ tiến độ Gantt. | `03_wbs_phan_ra_cong_viec.md`, `04_raci_va_kiem_soat_pham_vi.md`, `05_kiem_soat_thay_doi_pham_vi.md`, kế hoạch Gantt |
| **1.1.4** | Quản lý rủi ro, họp tiến độ định kỳ & báo cáo tổng kết | Lập sổ đăng ký rủi ro (Risk Register), ghi biên bản họp nhóm theo tuần, theo dõi tiến độ và biên soạn báo cáo/slide tổng kết đồ án. | Sổ Risk Register, biên bản họp, `baocao_doan.pdf` & Slide |
| **1.2.1** | Khảo sát quy trình xử lý sự cố dây chuyền linh kiện ô tô & đặc tả SRS | Phân tích luồng nghiệp vụ xử lý sự cố (dập, CNC, hàn robot, lắp ráp), xác định Use Case cho Kỹ thuật viên & Quản trị viên, đặc tả yêu cầu chức năng/phi chức năng. | Tài liệu đặc tả yêu cầu (SRS) & Use Case |
| **1.2.2** | Thiết kế kiến trúc hệ thống RAG, CSDL quan hệ & Vector DB | Thiết kế kiến trúc tổng thể luồng Ingestion và luồng Query RAG (`FastAPI`), thiết kế schema CSDL quan hệ `SQLite` (tài liệu, người dùng, phản hồi), cấu trúc metadata `ChromaDB` và đặc tả API. | Tài liệu Thiết kế kiến trúc, Schema DB (`SQLite`, `ChromaDB`) & API Spec (`FastAPI`) |
| **1.2.3** | Thiết kế giao diện UI/UX (Tra cứu sự cố & Quản trị tri thức) | Thiết kế wireframe/mockup cho màn hình Chat tra cứu sự cố, khung hiển thị trích dẫn nguồn/cảnh báo an toàn LOTO và màn hình Quản trị tài liệu. | Bộ Wireframe / Mockup UI/UX |
| **1.3.1** | Thu thập, chuẩn hóa bộ tài liệu SOP, mã lỗi & nhật ký sự cố mẫu | Tổng hợp và chuẩn hóa 15–20+ tài liệu kỹ thuật mẫu (`.pdf`, `.docx`, `.xlsx`, `.md`) bao phủ tối thiểu 3 công đoạn dây chuyền linh kiện ô tô kèm quy tắc an toàn. | Bộ dữ liệu tri thức mẫu (`seed_data/`) |
| **1.3.2** | Xây dựng pipeline trích xuất, làm sạch, chunking & gắn metadata | Lập trình module đọc đa định dạng (`PyMuPDF`, `python-docx`, `openpyxl`, UTF-8 tiếng Việt), làm sạch văn bản, phân đoạn thông minh giữ ngữ cảnh bảng mã lỗi và gắn metadata (công đoạn, thiết bị, mã lỗi). | Module Data Ingestion & Chunking (`PyMuPDF`, `python-docx`, `openpyxl` — `src/backend/`) |
| **1.3.3** | Sinh vector embedding & lập chỉ mục vào Vector Database | Tích hợp `Gemini Embedding (gemini-embedding-001)` để vector hóa các đoạn văn bản, lưu vào `ChromaDB` và hỗ trợ cập nhật/xóa vector đồng bộ theo phiên bản tài liệu. | Dịch vụ Vector Indexing (`gemini-embedding-001`) & `ChromaDB` hoàn chỉnh |
| **1.4.1** | Xây dựng lõi truy xuất Hybrid Search, Reranking & LLM RAG API | Cài đặt tìm kiếm lai (`ChromaDB` + `rank-bm25`), tái xếp hạng (Reranking), kết hợp `Gemini API (gemini-2.5-flash)` (fallback `Ollama qwen2.5:7b`) sinh câu trả lời theo cấu trúc (Nguyên nhân → An toàn → Các bước xử lý) có trích dẫn bắt buộc và chống suy diễn trên `FastAPI`. | Backend `FastAPI` & RAG Engine (`rank-bm25`, `ChromaDB`, `Gemini API` — `src/backend/`) |
| **1.4.2** | Phát triển Frontend Tra cứu sự cố | Xây dựng giao diện Chat hội thoại nhiều lượt bằng `React (Vite + Tailwind CSS)`, bộ lọc theo công đoạn/thiết bị/mã lỗi, khung xem trích dẫn nguồn gốc và nút đánh giá phản hồi. | Phân hệ Frontend Tra cứu `React (Vite + Tailwind CSS)` (`src/frontend/`) |
| **1.4.3** | Phát triển Frontend Quản trị tri thức & Thống kê phản hồi | Xây dựng giao diện đăng nhập phân quyền (RBAC), upload/cập nhật/xóa tài liệu tri thức và dashboard thống kê lượt hỏi, tỷ lệ hài lòng bằng `React (Vite + Tailwind CSS)`. | Phân hệ Frontend Quản trị & Dashboard `React (Vite + Tailwind CSS)` (`src/frontend/`) |
| **1.5.1** | Xây dựng Golden Dataset & đánh giá độ chính xác RAG | Tạo bộ 30–50 câu hỏi–đáp án chuẩn (gồm câu hỏi mã lỗi, triệu chứng và câu hỏi ngoài phạm vi), đo lường Recall@5 (≥ 80%), thời gian phản hồi (≤ 5s) và tỷ lệ hallucination. | Bộ Golden Dataset & Báo cáo đánh giá RAG |
| **1.5.2** | Kiểm thử chức năng, tích hợp & sửa lỗi hệ thống | Viết tối thiểu 20+ test case chức năng/tích hợp, kiểm thử luồng end-to-end (upload tài liệu → tra cứu → phản hồi), ghi nhận và khắc phục lỗi. | Báo cáo kiểm thử (Test Report) |
| **1.5.3** | Đóng gói hướng dẫn cài đặt/demo, hoàn thiện báo cáo & nộp bài | Viết `README.md` hướng dẫn cài đặt (`.env.example`), kiểm tra không lộ API key/file rác, hoàn thiện hồ sơ và mở Pull Request nộp bài trên GitHub. | Hướng dẫn chạy demo, Repo sạch & Pull Request hoàn chỉnh |
