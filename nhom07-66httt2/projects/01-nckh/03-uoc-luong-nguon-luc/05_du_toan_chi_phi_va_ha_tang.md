# Dự Toán Chi Phí, Hạ Tầng Tính Toán Và Tính Khả Thi Phi Nhân Lực

- **Tên đề tài NCKH:** Xây dựng hệ thống truy xuất tri thức ứng dụng AI để hỗ trợ xử lý sự cố trên dây chuyền sản xuất linh kiện ô tô
- **Nhóm thực hiện:** `nhom07-66httt2`
- **Người phụ trách tài liệu:** Bùi Cao Thắng (MSV: `2451160827` - Thành viên / Change Control - `buicaothang06`)
- **Đơn vị tiền tệ:** Quy đổi nhất quán sang **VNĐ**.

---

## 1. Bảng Ước Lượng Phi Nhân Lực Và Ngân Sách

| Nhóm | Hạng mục | Số lượng | Đơn vị | Chi phí/đơn vị | Tổng VNĐ | Phương án thay thế |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| Compute | GPU Colab / Kaggle (dự phòng chạy batch embedding) | 30 | giờ | 0 | 0 | Kaggle T4 GPU (30h/tuần) / chạy trên 4 laptop Dell 32 GB RAM cá nhân |
| Data | Bộ tài liệu SOP, mã lỗi CNC/PLC công khai & Golden Dataset tự tạo | 0.5 | GB | 0 | 0 | Nguồn tài liệu công khai thay thế / tự biên soạn kịch bản mô phỏng |
| API | Gemini API (Free-tier LLM & Embedding) | 500,000 | token | 0 | 0 | Embedding mã nguồn mở `BAAI/bge-m3` trên Colab/Kaggle + Ollama (`qwen2.5:7b`) chạy cục bộ |
| Tooling | VS Code, Git/GitHub, ChromaDB, SQLite, React (Vite), chạy Demo cục bộ | 1 | tháng | 0 | 0 | GitHub Pages / mô phỏng cục bộ trên localhost |
| Vận hành | Chi phí điện, Internet & in ấn báo cáo NCKH (dự trù tối đa) | 1 | trọn gói | 200.000 | 200.000 | Nộp bản mềm PDF/Markdown qua GitHub nếu không in cứng |
| Nhân lực (quy đổi giả định) | Nỗ lực cơ sở toàn nhóm (`Baseline E` từ `02_bang_uoc_luong_pert_wbs.md`) | 226.00 | giờ công | 50.000 | 11.300.000 | Tối ưu tải bằng Resource Smoothing & Pair Work (`03_`) |
| Dự phòng (Contingency Reserve 15%) | Quỹ dự phòng rủi ro `15%` tổng `E` cho 3 gói `sigma >= 2.67` (`#10`, `#12`, `#16`) | 33.90 | giờ công | 50.000 | 1.695.000 | Tách dòng riêng theo chuẩn `10%–20%`, chỉ giải ngân khi phát sinh rủi ro |
| **Tổng chi phí trực tiếp cần chi** | — | — | — | — | **200.000** | Khả thi 100% với ngân sách sinh viên |
| **Tổng giá trị dự toán quy đổi** | — | **259.90** | **giờ công** | — | **13.195.000** | Đã bao gồm 15% Contingency Reserve |

---

## 2. Ghi Chú Chi Tiết Phần Cứng & Rủi Ro Hạn Mức Miễn Phí

### 2.1. Phần cứng thực tế của nhóm
- **Máy của Nhóm trưởng (`TruongD205`):** Dell Latitude 5430 — `12th Gen Intel Core i7-1265U (1.80 GHz)`, `16.0 GB RAM (3200 MT/s)`, `Intel UHD Graphics (128 MB)`, `477 GB SSD`.
- **Máy của 4 thành viên (`vyvu2006`, `kinnguyen186`, `froggie11`, `buicaothang06`):** Laptop Dell cấu hình mạnh gấp ~2 lần máy PM (`32 GB RAM` / GPU rời tương đương).

### 2.2. Rủi ro hạn mức Gemini API Free-tier & cách xử lý
- Gói miễn phí Gemini API có giới hạn số request/phút (RPM) và request/ngày (RPD). Với quy mô `15–20` tài liệu và `30–50` câu Golden Dataset, nhóm xử lý bằng cách tách batch & `sleep` ngắn khi lập chỉ mục; nếu chạm ngưỡng quota sẽ chuyển ngay sang phương án thay thế miễn phí (`BAAI/bge-m3` trên Colab/Kaggle + **Ollama** (`qwen2.5:7b`) trên 4 máy `32 GB RAM`).

## 3. Ghi Chú Nguồn Dữ Liệu NCKH
- Toàn bộ `15–20+` tài liệu SOP, bảng mã lỗi CNC/PLC/Robot hàn và nhật ký sự cố mô phỏng (`~0.5 GB`) đều từ nguồn công khai hợp pháp hoặc tự biên soạn phục vụ học thuật NCKH, không chứa dữ liệu mật doanh nghiệp.

---

## 4. Trả Lời Câu Hỏi Tự Đánh Giá Nhanh

1. **Vì sao không dùng một con số duy nhất để ước lượng công việc không chắc chắn?**
   - Một con số đơn lẻ dễ mang tính cảm tính, không phản ánh được biên độ rủi ro kỹ thuật. PERT 3 điểm (`O`, `M`, `P`) giúp tính kỳ vọng `E` khách quan và đo độ bất định `sigma` để chủ động cảnh báo sớm các gói dễ trễ hạn.
2. **`E` khác `M` như thế nào?**
   - `M` (*Most Likely*) là ước lượng khả dĩ nhất trong điều kiện bình thường, còn `E = (O + 4M + P) / 6` là **giá trị kỳ vọng có trọng số** đã tính cả kịch bản thuận lợi (`O`) lẫn rủi ro (`P`). Nếu `P` kéo dài nhiều hơn `O` (`P - M > M - O`), `E` sẽ lớn hơn `M` để phản ánh rủi ro lệch phải.
3. **Khi nào dùng Resource Leveling thay vì Resource Smoothing?**
   - Dùng **Resource Leveling** khi cần dời `Start Date`/`Target Date` hoặc giãn Milestone để triệt tiêu quá tải (khi giữ nguyên ngày sẽ vượt quỹ giờ); dùng **Resource Smoothing** khi mốc thời gian đã chốt cứng và xử lý quá tải bằng cách điều chuyển công việc giữa các thành viên trong giới hạn dự trữ cho phép.
4. **Tại sao 85% được xem là mức tối ưu nhưng 86% đã thuộc Cận biên?**
   - Ngưỡng `60%–85%` vẫn chừa lại ~15%–40% biên an toàn để hấp thụ các phát sinh nhỏ (sửa lỗi, trao đổi đột xuất). Từ `> 85%` (`85.1%` trở lên), thành viên gần như không còn đệm trống; chỉ cần một gói trễ nhẹ là lập tức đẩy tải vượt `100%`.
5. **Một thành viên dư tải có nhất thiết cần được phân thêm công việc không?**
   - Không nhất thiết mọi trường hợp, chỉ phân thêm **nếu hợp lý** về kỹ năng và vai trò (như PM/QA cần dành quỹ giờ điều phối, duyệt bài và kiểm thử). Tuy nhiên, nếu nhóm đang có người `> 100%` hoặc chênh lệch tải `> 20%` thì nên điều chuyển bớt sang người dư tải để cân bằng.
6. **SPOF khác Skill Gap ở điểm nào?**
   - **Skill Gap** là thiếu hụt năng lực của người được giao việc so với độ khó của gói WBS (ví dụ thành viên mức 2 làm gói mức 3–4). **SPOF** (*Single Point of Failure*) là rủi ro phụ thuộc vào duy nhất một người (dù người đó rất giỏi, mức 4–5), nếu họ bận/nghỉ đột xuất thì toàn dự án bị tắc do không có người `Backup`.
7. **Chuẩn 10%–20% dự phòng là Contingency Reserve hay Management Reserve?**
   - Là **Contingency Reserve** (dự phòng cho các rủi ro đã nhận diện được trong phạm vi Baseline, như 3 gói `sigma >= 2.67 h`), nằm trong tổng kế hoạch dự án (`226.00 + 33.90 = 259.90 h`), khác với *Management Reserve* dùng cho rủi ro chưa biết ngoài Baseline.
8. **Dòng dự phòng có phải che giấu việc thiếu ước lượng không?**
   - **Không.** Dòng dự phòng được tách riêng minh bạch (`15% = 33.90 h`) dựa trên nền tảng đã ước lượng chi tiết 100% gói WBS Cấp 3 kèm `Basis of Estimates` và độ bất định `sigma`, không phải cộng đệm cảm tính vào từng gói.
9. **Hạ tầng miễn phí có rủi ro nào cần ghi?**
   - Cần ghi rõ giới hạn **Rate Limit (RPM/RPD)** của Gemini API Free-tier (dễ gặp lỗi `429`), giới hạn thời gian phiên/ngắt idle của Google Colab và quota giờ GPU/tuần của Kaggle, kèm phương án thay thế sẵn sàng (`BAAI/bge-m3` + Ollama cục bộ).
10. **Cách nào chứng minh dữ liệu đã đồng bộ với GitHub Projects?**
    - Đối chiếu 1-1 mã Issue, `Estimate`, `Start Date`, `Target Date` và `Assignees` giữa bảng PERT/Cân bằng tải với Project view trên GitHub Project `#4`, kèm bình luận ghi rõ lý do điều chỉnh, `E` trước/sau, người phụ trách mới và ngày cập nhật ngay dưới từng Issue thay đổi.
