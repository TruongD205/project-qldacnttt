# Tuyên Bố Phạm Vi Dự Án (Project Scope Statement)

- **Tên đề tài NCKH:** Xây dựng hệ thống truy xuất tri thức ứng dụng AI để hỗ trợ xử lý sự cố trên dây chuyền sản xuất linh kiện ô tô
- **Nhóm thực hiện:** `nhom07-66httt2` (Học phần Quản Lý Dự Án Công Nghệ Thông Tin - 66HTTT2)
- **Người phụ trách tài liệu:** Vũ Thị Lê Vy (MSV: `2451160855` - Thành viên / BA - `vuthilevy2006@gmail.com`)
- **Phiên bản:** `v1.0` (Scope Baseline — đồng bộ `CR-00`)

---

## 1. Mô Tả Phạm Vi Sản Phẩm Và Mục Tiêu Dự Án (Product Scope & Objectives)

### 1.1. Bối cảnh và bài toán đặt ra
Trên dây chuyền sản xuất linh kiện ô tô (bao gồm các công đoạn điển hình như dập nguội, gia công CNC, hàn tự động, lắp ráp và kiểm tra chất lượng), khi xảy ra sự cố dừng máy (downtime) hoặc lỗi thiết bị, kỹ thuật viên vận hành và kỹ sư bảo trì thường phải mất nhiều thời gian tra cứu thủ công qua hàng trăm trang tài liệu kỹ thuật rời rạc (tài liệu hướng dẫn vận hành chuẩn SOP, phiếu bài học một điểm OPL, bảng mã lỗi PLC/CNC/Robot, sổ tay bảo trì nhà sản xuất và nhật ký xử lý sự cố quá khứ). Việc phụ thuộc vào kinh nghiệm cá nhân của kỹ sư lâu năm khiến thời gian khắc phục trung bình (MTTR — Mean Time To Repair) kéo dài và tiềm ẩn rủi ro thao tác sai quy trình an toàn.

### 1.2. Giải pháp và mục tiêu phạm vi
Dự án xây dựng một **Hệ thống truy xuất tri thức ứng dụng AI theo kiến trúc RAG (Retrieval-Augmented Generation)** đóng vai trò trợ lý tra cứu kỹ thuật thông minh cho dây chuyền sản xuất linh kiện ô tô:
- Số hóa, phân mảnh và lập chỉ mục các tài liệu kỹ thuật, bảng mã lỗi và lịch sử xử lý sự cố vào cơ sở dữ liệu vector kết hợp siêu dữ liệu thiết bị/công đoạn.
- Cho phép kỹ thuật viên đặt câu hỏi bằng ngôn ngữ tự nhiên (tiếng Việt/thuật ngữ kỹ thuật chuyên ngành) hoặc tra cứu theo mã lỗi/tên máy để nhận câu trả lời tổng hợp các bước kiểm tra, nguyên nhân khả dĩ và phương án khắc phục kèm **trích dẫn chính xác tên tài liệu, mục/trang nguồn** và **cảnh báo an toàn lao động**.
- Cung cấp giao diện quản trị tri thức để kỹ sư cập nhật tài liệu mới, kiểm soát phiên bản và thu thập phản hồi đánh giá chất lượng câu trả lời nhằm liên tục cải thiện độ chính xác của kho tri thức.

---

## 2. Phân Định Phạm Vi Dự Án (Project Boundaries)

### 2.1. Trong phạm vi (In-Scope)

Toàn bộ các hạng mục dưới đây thuộc trách nhiệm thiết kế, xây dựng, kiểm thử và bàn giao của nhóm dự án:

#### A. Phạm vi chức năng & sản phẩm phần mềm (Product Scope)
1. **Kho tri thức & Tiền xử lý dữ liệu (Knowledge Ingestion Pipeline):**
   - Hỗ trợ nạp và trích xuất nội dung từ các định dạng tài liệu kỹ thuật phổ biến: `.pdf`, `.docx`, `.xlsx`, `.md`, `.txt`.
   - Làm sạch văn bản, phân đoạn thông minh (chunking giữ nguyên ngữ cảnh bảng mã lỗi và quy trình từng bước), gắn siêu dữ liệu (công đoạn sản xuất, loại thiết bị, mã lỗi, phiên bản tài liệu, mức độ ưu tiên/an toàn).
   - Tạo vector nhúng (embeddings) và lưu trữ vào Vector Database phục vụ truy xuất tốc độ cao.
   - Xây dựng bộ dữ liệu tri thức mẫu mô phỏng dây chuyền sản xuất linh kiện ô tô (tài liệu SOP, bảng mã lỗi máy CNC/Robot hàn/Máy dập/Băng tải, nhật ký sự cố quá khứ và quy trình khóa an toàn LOTO).
2. **Lõi truy xuất & Tổng hợp tri thức AI (AI RAG Engine):**
   - Tìm kiếm lai (Hybrid Search): kết hợp tìm kiếm ngữ nghĩa (Vector Search) và tìm kiếm từ khóa/mã lỗi chính xác (Keyword/BM25 Search) kèm lọc theo metadata (thiết bị, công đoạn).
   - Tái xếp hạng kết quả (Reranking) để ưu tiên các đoạn tài liệu liên quan nhất.
   - Tổng hợp câu trả lời có cấu trúc rõ ràng (Nguyên nhân có thể -> Kiểm tra an toàn -> Các bước xử lý -> Lưu ý phòng ngừa) bằng mô hình ngôn ngữ lớn (LLM).
   - **Cơ chế chống suy diễn (Anti-Hallucination) & Trích dẫn bắt buộc:** Mọi hướng dẫn đưa ra phải đi kèm trích dẫn nguồn (tên tệp, trang/mục); nếu không tìm thấy thông tin đủ tin cậy trong kho tri thức, hệ thống phải thông báo rõ ràng thay vì tự bịa đặt hướng dẫn.
3. **Ứng dụng Web giao diện người dùng (Web Portal):**
   - **Phân hệ Tra cứu sự cố (dành cho Kỹ thuật viên / Vận hành viên):**
     - Giao diện hỏi đáp dạng hội thoại (Chat UI) hỗ trợ ngữ cảnh nhiều lượt hỏi.
     - Bộ lọc nhanh theo công đoạn/máy móc/mã lỗi và hiển thị khung xem nhanh đoạn trích dẫn gốc.
     - Lưu lịch sử tra cứu và nút đánh giá phản hồi chất lượng câu trả lời (Hữu ích / Chưa chính xác kèm ghi chú).
   - **Phân hệ Quản trị tri thức & Giám sát (dành cho Kỹ sư bảo trì / Quản trị viên):**
     - Quản lý tài liệu (tải lên, gắn thẻ thiết bị, cập nhật phiên bản, xóa/vô hiệu hóa tài liệu hết hạn, xem trạng thái lập chỉ mục).
     - Quản lý tài khoản và phân quyền cơ bản (RBAC: Admin, Kỹ sư tri thức, Kỹ thuật viên).
     - Dashboard thống kê cơ bản (số lượt truy vấn, các lỗi được tra cứu nhiều, tỷ lệ phản hồi tích cực/tiêu cực, các câu hỏi chưa có đáp án tốt).

#### B. Phạm vi quy trình quản lý dự án (Project Management Scope)
- Thực hiện đầy đủ hồ sơ quản lý dự án theo khung chuẩn học phần QLDACNTT: Project Charter, Scope Statement, WBS & WBS Dictionary, Kế hoạch tiến độ (Gantt), Kế hoạch chi phí & nhân lực, Sổ đăng ký rủi ro, Biên bản họp/Báo cáo tiến độ và Báo cáo tổng kết đồ án.
- Xây dựng bộ kịch bản kiểm thử hệ thống, bộ câu hỏi chuẩn (Golden Dataset) đánh giá chất lượng truy xuất RAG, tài liệu hướng dẫn cài đặt và chạy demo trên môi trường cục bộ/Docker.

### 2.2. Ngoài phạm vi (Out-of-Scope)

Các hạng mục sau **không nằm trong phạm vi thực hiện** của dự án này nhằm kiểm soát rủi ro và đảm bảo hoàn thành đúng thời hạn:

1. **Không kết nối thời gian thực vào hệ thống điều khiển công nghiệp (OT/PLC/SCADA/MES/ERP):** Hệ thống không đọc trực tiếp tín hiệu cảm biến, log máy móc theo thời gian thực từ dây chuyền sản xuất thực tế mà hoạt động trên dữ liệu tài liệu và log sự cố được nạp vào kho tri thức.
2. **Không tự động điều khiển hoặc can thiệp vận hành máy móc:** Hệ thống chỉ cung cấp thông tin tham khảo và hướng dẫn hỗ trợ con người ra quyết định (Human-in-the-loop), tuyệt đối không gửi lệnh dừng/khởi động hoặc thay đổi tham số thiết bị.
3. **Không tự huấn luyện (Pre-train) hoặc tinh chỉnh sâu (Fine-tune) mô hình LLM từ đầu:** Dự án sử dụng các mô hình LLM và Embedding có sẵn (qua API hoặc chạy cục bộ bằng mô hình mã nguồn mở) kết hợp kỹ thuật RAG và Prompt Engineering.
4. **Không xử lý luồng đa phương thức phức tạp theo thời gian thực:** Không phân tích video camera giám sát dây chuyền, không chẩn đoán lỗi qua âm thanh/tín hiệu rung động động cơ. Với hình ảnh sơ đồ trong tài liệu PDF/Word, chỉ dừng ở mức trích xuất văn bản/OCR cơ bản hoặc tham chiếu số trang tài liệu gốc.
5. **Không phát triển ứng dụng di động gốc (Native iOS/Android App) hoặc tích hợp thiết bị đeo/AR công nghiệp:** Giao diện chỉ xây dựng dưới dạng Web Responsive hoạt động trên trình duyệt máy tính và máy tính bảng.
6. **Không triển khai vận hành sản xuất thương mại (Production SLA 24/7):** Không bao gồm việc thuê hạ tầng cloud hiệu năng cao dài hạn, thiết lập cụm dự phòng đa vùng (High Availability), hay kiểm định đạt các chứng chỉ an ninh mạng công nghiệp chính thức (như IEC 62443, ISO 27001).

---

## 3. Danh Mục Sản Phẩm Bàn Giao (Deliverables) & Tiêu Chí Nghiệm Thu (Acceptance Criteria)

### 3.1. Nhóm sản phẩm bàn giao về Quản lý dự án (PM Deliverables)

| Mã SP | Tên sản phẩm bàn giao | Định dạng & Vị trí lưu trữ | Mô tả chi tiết | Tiêu chí nghiệm thu (Acceptance Criteria) |
| :---: | :--- | :--- | :--- | :--- |
| **D1.1** | Danh sách nhóm & Tổng quan, mục tiêu dự án | `danhsachnhom.md`, `projects/01-nckh/01-pham-vi-du-an/01_tong_quan_va_muc_tieu.md` | Thông tin thành viên, phân công vai trò, tỷ lệ đóng góp, bối cảnh bài toán, mục tiêu SMART, sản phẩm cốt lõi và các bên liên quan. | - Đúng biểu mẫu `_template_nhom/danhsachnhom.md` và quy chuẩn thư mục `nhom07-66httt2/`.<br>- Đầy đủ thông tin 100% thành viên, vai trò rõ ràng.<br>- Nêu rõ bối cảnh thực tiễn, mục tiêu SMART có chỉ số đo lường và danh sách Stakeholders. |
| **D1.2** | Tuyên bố phạm vi dự án (Scope Statement) | `projects/01-nckh/01-pham-vi-du-an/02_tuyen_bo_pham_vi.md` | Tài liệu xác định chi tiết sản phẩm bàn giao, tiêu chí nghiệm thu, In-Scope, Out-of-Scope, giả định và ràng buộc. | - Bao phủ đầy đủ 4 thành phần bắt buộc (Deliverables & AC, In/Out-of-Scope, Assumptions, Constraints).<br>- Danh mục sản phẩm bàn giao khớp 1-1 với WBS.<br>- Được toàn bộ thành viên nhóm rà soát và phê duyệt làm đường cơ sở phạm vi (Scope Baseline). |
| **D2.1** | Cấu trúc phân rã công việc (WBS & WBS Dictionary) | `projects/01-nckh/01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md` | Phân rã toàn bộ công việc quản lý và kỹ thuật tối thiểu 3 cấp thành các gói công việc (Work Packages) có mã định danh và Từ điển WBS chi tiết. | - Tuân thủ quy tắc 100% (bao quát toàn bộ phạm vi In-Scope, không chứa công việc Out-of-Scope).<br>- Mỗi Work Package đều có mã WBS, mô tả công việc và đầu ra dự kiến. |
| **D2.2** | Phân công RACI, Kiểm soát phạm vi & Kế hoạch tiến độ | `projects/01-nckh/01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md`, `05_kiem_soat_thay_doi_pham_vi.md`, `docs/02_ke_hoach/` (`.mpp`, `.xlsx`, `.md`) | Ma trận phân công trách nhiệm RACI ánh xạ WBS, quy trình kiểm soát thay đổi phạm vi (Change Request), biểu đồ Gantt và bảng ước lượng chi phí dự án. | - RACI phân bổ hợp lý, mỗi gói công việc có duy nhất 1 người chịu trách nhiệm phê duyệt (A) và rõ người thực hiện (R).<br>- Quy trình kiểm soát thay đổi quy định rõ phân loại mức độ, luồng phê duyệt và Change Log.<br>- Kế hoạch tiến độ đầy đủ các mốc kiểm soát (Milestones) phù hợp lịch học phần. |
| **D3.1** | Hồ sơ giám sát rủi ro & Tiến độ định kỳ | `docs/03_giam_sat_rui_ro/` (`.md`/`.xlsx`) | Sổ đăng ký rủi ro (Risk Register), biên bản họp nhóm và báo cáo tiến độ theo từng giai đoạn/tuần. | - Risk Register liệt kê ít nhất 8–10 rủi ro đặc thù (kỹ thuật AI, dữ liệu, tiến độ, nhân lực) kèm đánh giá xác suất × mức độ tác động và kế hoạch ứng phó.<br>- Có đầy đủ biên bản họp/báo cáo tiến độ cho từng sprint/giai đoạn triển khai. |
| **D4.1** | Báo cáo tổng kết đồ án & Slide thuyết trình | `docs/baocao_doan.pdf` & slide thuyết trình | Tài liệu tổng hợp toàn bộ kết quả quản lý dự án và sản phẩm kỹ thuật phục vụ bảo vệ cuối kỳ. | - Trình bày mạch lạc, đúng thể thức báo cáo học phần, không lỗi chính tả/định dạng.<br>- Phản ánh trung thực tiến độ, kết quả kiểm thử và bài học kinh nghiệm.<br>- Đạt yêu cầu nộp bài đúng hạn qua Pull Request trên nhánh `nhom07-66httt2`. |

### 3.2. Nhóm sản phẩm bàn giao kỹ thuật & phần mềm (Product Deliverables)

| Mã SP | Tên sản phẩm bàn giao | Định dạng & Vị trí lưu trữ | Mô tả chi tiết | Tiêu chí nghiệm thu (Acceptance Criteria) |
| :---: | :--- | :--- | :--- | :--- |
| **D5.1** | Tài liệu đặc tả yêu cầu & Thiết kế hệ thống (SRS & Architecture) | `docs/02_ke_hoach/` hoặc `docs/thiet_ke/` (`.md`) | Đặc tả Use Case, yêu cầu chức năng/phi chức năng, sơ đồ kiến trúc RAG, thiết kế CSDL quan hệ + Vector DB, đặc tả REST API. | - Mô tả đầy đủ các Use Case cho 2 nhóm vai trò (Kỹ thuật viên, Quản trị tri thức).<br>- Kiến trúc hệ thống thể hiện rõ luồng Ingestion và luồng Query RAG.<br>- Schema DB và danh sách API endpoint thống nhất với mã nguồn thực tế. |
| **D5.2** | Kho tri thức mẫu & Bộ dữ liệu kiểm thử (Knowledge Base & Golden Dataset) | `src/database/seed_data/` hoặc thư mục dữ liệu mẫu | Tập tài liệu kỹ thuật mô phỏng dây chuyền linh kiện ô tô (SOP, mã lỗi, nhật ký sự cố) và bộ câu hỏi–đáp án chuẩn để đánh giá AI. | - Tối thiểu 15–20 tài liệu kỹ thuật/nhật ký sự cố đa dạng định dạng (`.pdf`, `.docx`, `.xlsx`/`.md`) bao phủ tối thiểu 3 công đoạn (ví dụ: Dập/CNC, Hàn tự động, Lắp ráp/Kiểm tra).<br>- Bộ Golden Dataset gồm tối thiểu 30–50 cặp câu hỏi–đáp án chuẩn (gồm câu hỏi mã lỗi, câu hỏi mô tả triệu chứng, câu hỏi ngoài phạm vi tri thức) có gắn nhãn tài liệu nguồn đúng. |
| **D5.3** | Phân hệ xử lý tài liệu & Lập chỉ mục (Data Ingestion Pipeline) | `src/backend/` (mã nguồn Python/module xử lý) | Module đọc file, làm sạch, chia đoạn (chunking), gắn metadata, sinh vector embedding và lưu vào Vector DB. | - Xử lý thành công 100% các định dạng cam kết (`.pdf`, `.docx`, `.xlsx`, `.md`) không bị lỗi mã hóa tiếng Việt (UTF-8).<br>- Bảo toàn metadata (tên file, số trang, công đoạn, mã thiết bị) cho từng chunk.<br>- Hỗ trợ cập nhật/xóa vector khi tài liệu bị xóa hoặc thay đổi phiên bản (không để dữ liệu mồ côi). |
| **D5.4** | Dịch vụ lõi AI truy xuất tri thức (Backend & RAG API) | `src/backend/` (FastAPI (Python 3.11+) + RAG service) | Hệ thống Backend cung cấp API xác thực, quản lý tài liệu, truy xuất Hybrid Search + Rerank và sinh câu trả lời từ LLM kèm trích dẫn. | - Tất cả API cốt lõi hoạt động ổn định, trả về đúng mã HTTP status và schema JSON.<br>- Thời gian phản hồi truy vấn trung bình ≤ 5 giây (hoặc p95 ≤ 8 giây với luồng streaming).<br>- Độ chính xác truy xuất (Context Recall@5) trên Golden Dataset ≥ 80%.<br>- 100% câu trả lời từ kho tri thức có kèm trích dẫn nguồn; với câu hỏi ngoài tri thức, hệ thống từ chối trả lời suy diễn (tỷ lệ bịa thông tin/Hallucination trên tập test ngoài phạm vi ≤ 5%). |
| **D5.5** | Ứng dụng Web giao diện người dùng & Quản trị (Frontend Web App) | `src/frontend/` (React (Vite + Tailwind CSS)) | Giao diện Web cho Kỹ thuật viên tra cứu sự cố (Chat, lọc thiết bị, xem trích dẫn, phản hồi) và trang Quản trị tài liệu/người dùng/thống kê. | - Hiển thị tương thích trên trình duyệt Chrome/Edge mới nhất (Desktop & Tablet).<br>- Luồng đăng nhập, tra cứu sự cố, xem đoạn trích dẫn gốc và gửi phản hồi 👍/👎 thực hiện trơn tru không lỗi giao diện (console error nghiêm trọng = 0).<br>- Admin có thể upload tài liệu mới và kỹ thuật viên tra cứu được nội dung từ tài liệu đó ngay sau khi lập chỉ mục hoàn tất. |
| **D5.6** | Hồ sơ kiểm thử & Hướng dẫn cài đặt/Demo | `README.md` nhóm, `docs/` (Test Report) | Báo cáo kết quả chạy test chức năng, test đánh giá RAG và hướng dẫn chi tiết cách cài đặt, cấu hình `.env.example`, khởi chạy hệ thống. | - Có ít nhất 20+ test case chức năng/tích hợp với tỷ lệ Pass ≥ 95% (0 lỗi mức Critical/Blocker).<br>- Người đánh giá có thể cài đặt và chạy demo thành công trên máy sạch theo đúng hướng dẫn trong `README.md` (không lộ API key thật hay file rác lên Git). |

---

## 4. Các Giả Định (Assumptions)

Dự án được lập kế hoạch dựa trên các giả định sau; nếu bất kỳ giả định nào thay đổi trong quá trình thực hiện, phạm vi và tiến độ sẽ cần được rà soát lại:

1. **Giả định về dữ liệu đầu vào:** Do không tiếp cận trực tiếp tài liệu mật của nhà máy sản xuất ô tô thực tế, nhóm giả định rằng các tài liệu kỹ thuật, bảng mã lỗi và nhật ký sự cố mẫu được tổng hợp/mô phỏng từ tài liệu công khai và kịch bản công nghiệp chuẩn đủ tính đại diện để kiểm chứng hiệu năng thuật toán RAG.
2. **Giả định về tính sẵn sàng của dịch vụ AI:** Hệ thống có thể truy cập ổn định **Google Gemini API** (`gemini-2.5-flash`, `gemini-embedding-001`) ở gói miễn phí/giới hạn tín dụng, kèm phương án dự phòng cục bộ `Ollama (qwen2.5:7b)` + `BAAI/bge-m3` trên phần cứng máy tính của thành viên nhóm.
3. **Giả định về sự phối hợp của nhóm và giảng viên:** Các thành viên nhóm `nhom07-66httt2` duy trì kết nối đều đặn, hoàn thành phần việc được giao đúng tiến độ cam kết và nhận được phản hồi kịp thời từ giảng viên hướng dẫn tại các buổi thông qua/kiểm tra định kỳ.
4. **Giả định về môi trường người dùng mục tiêu:** Kỹ thuật viên và kỹ sư sử dụng hệ thống trong môi trường giả lập đều biết thao tác trình duyệt web cơ bản và có kết nối mạng cục bộ/Internet để truy cập ứng dụng Web.
5. **Giả định về ngôn ngữ:** Tài liệu tri thức chủ yếu bằng tiếng Việt hoặc tiếng Anh kỹ thuật (bảng mã lỗi CNC/PLC thường dùng tiếng Anh), và hệ thống LLM đủ năng lực hiểu thuật ngữ song ngữ Anh–Việt để trả lời bằng tiếng Việt chính xác.

---

## 5. Các Ràng Buộc (Constraints)

### 5.1. Ràng buộc về Thời gian (Time Constraints)
- Toàn bộ vòng đời dự án (từ khởi tạo, lập kế hoạch, phân tích thiết kế, xây dựng sản phẩm mẫu, kiểm thử đến hoàn thiện báo cáo) bị giới hạn chặt chẽ trong **khung thời gian 12–16 tuần (1 học kỳ)** theo tiến độ học phần Quản lý dự án CNTT và kế hoạch NCKH của khoa/trường.
- Phải tuân thủ các mốc thời gian nộp bài cứng (giữa kỳ, kiểm tra tiến độ, bảo vệ cuối kỳ) theo lịch đào tạo của nhà trường.
- Các thành viên phải thực hiện dự án song song với lịch học các môn chuyên ngành khác, dẫn đến quỹ thời gian tập trung toàn thời gian cho dự án bị phân tán.

### 5.2. Ràng buộc về Nhân lực (Resource & Human Constraints)
- Đội ngũ thực hiện cố định gồm các thành viên sinh viên thuộc **Nhóm 07 - Lớp 66HTTT2** (không bổ sung nhân sự từ bên ngoài trong suốt dự án).
- Thành viên phải kiêm nhiệm nhiều vai trò (PM, BA, AI/Backend Developer, Frontend Developer, QA/Tester).
- Kinh nghiệm thực tiễn về vận hành dây chuyền sản xuất linh kiện ô tô (OT, cơ điện tử, tự động hóa) và triển khai hệ thống AI quy mô công nghiệp của sinh viên còn hạn chế; không có kỹ sư bảo trì nhà máy tham gia cố vấn toàn thời gian.

### 5.3. Ràng buộc về Công nghệ & Hạ tầng (Technology & Infrastructure Constraints)
- **Ngân sách tài chính hạn chế (gần như bằng 0):** Dự án ưu tiên tuyệt đối các công nghệ mã nguồn mở, thư viện miễn phí và các gói dịch vụ đám mây/API miễn phí (Free-tier), dẫn đến giới hạn về hạn mức gọi API (Rate Limit / Token Quota) hoặc cấu hình GPU/RAM khi chạy mô hình cục bộ.
- **Cô lập hạ tầng công nghiệp:** Không được phép kết nối hay thử nghiệm trực tiếp trên hệ thống mạng OT, thiết bị PLC/SCADA hay máy móc sản xuất thật.
- **Quy chuẩn lưu trữ và quản lý mã nguồn:** Toàn bộ tài liệu và mã nguồn phải quản lý trên GitHub theo mô hình Fork và nhánh riêng `nhom07-66httt2`, tuân thủ nghiêm ngặt `.gitignore` (tuyệt đối không đưa API key, tệp `.env`, `node_modules/`, `venv/`, tệp nén dung lượng lớn lên kho lưu trữ).

### 5.4. Ràng buộc về Độ tin cậy & An toàn công nghiệp (Safety & Compliance Constraints)
- Trong bối cảnh xử lý sự cố dây chuyền sản xuất (liên quan đến điện cao áp, khí nén, máy dập, robot hàn), mọi phản hồi của AI bị ràng buộc phải có **trích dẫn nguồn xác thực** và **nhắc nhở quy tắc an toàn (như ngắt nguồn/LOTO)** trước khi thực hiện thao tác cơ khí/điện.
- Không được đưa dữ liệu nhạy cảm, bí mật công nghệ hoặc thông tin cá nhân thực tế của doanh nghiệp bên ngoài vào bộ dữ liệu mẫu hay gửi lên các API LLM công cộng.

---

## 6. Kiểm Soát Thay Đổi Phạm Vi (Scope Change Control)

Mọi đề xuất thay đổi liên quan đến tính năng hệ thống, sản phẩm bàn giao hoặc mốc nghiệm thu sau khi tài liệu này được phê duyệt phải tuân thủ cơ chế kiểm soát phạm vi tại `04_raci_va_kiem_soat_pham_vi.md` và quy trình xử lý Change Request 5 bước tại `05_kiem_soat_thay_doi_pham_vi.md`:
1. Thành viên đề xuất lập **Phiếu Yêu Cầu Thay Đổi (Change Request)** nêu rõ nội dung thay đổi và lý do, gửi phụ trách Change Control (**Bùi Cao Thắng**) và Nhóm trưởng (**Đặng Nguyên Trường**).
2. Nhóm kỹ thuật (BA, Planner, QA, Change Control) đánh giá tác động của thay đổi lên **Phạm vi, Tiến độ, Nhân lực/Chi phí và Rủi ro/Chất lượng**.
3. Chỉ những thay đổi được phê duyệt đúng thẩm quyền (Mức 1/2/3) và không làm vỡ mốc nộp bài học phần mới được cập nhật vào phiên bản mới của tài liệu phạm vi, WBS và RACI.
