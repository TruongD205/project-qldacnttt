# Checklist Tự Kiểm Tra 15 Tiêu Chí Self-Audit

- **Tên đề tài NCKH:** Xây dựng hệ thống truy xuất tri thức ứng dụng AI để hỗ trợ xử lý sự cố trên dây chuyền sản xuất linh kiện ô tô
- **Nhóm thực hiện:** `nhom07-66httt2`
- **Người phụ trách rà soát:** Vũ Thị Lê Vy (MSV: `2451160855` - Thành viên / BA - `vyvu2006`)

---

## Nhóm A - Phạm vi và độ bao phủ

- [x] **C01.** 100% WBS Cấp 3 In-Scope và Issue tương ứng có dòng ước lượng.
  - **Minh chứng / Vị trí đối chiếu:** Bảng Mục 1 tệp `02_bang_uoc_luong_pert_wbs.md` (đủ 16/16 gói từ `1.1.1` / `#1` đến `1.5.3` / `#17`).
- [x] **C02.** Đủ họp, làm sạch dữ liệu, tích hợp, test, bug fixing, báo cáo và slide.
  - **Minh chứng / Vị trí đối chiếu:** Bảng Mục 1 tệp `02_bang_uoc_luong_pert_wbs.md` — `1.1.4` (`#5`: họp tuần, Risk Register, báo cáo), `1.3.1–1.3.2` (`#9`, `#10`: làm sạch dữ liệu), `1.5.2` (`#16`: test E2E, tích hợp & bug fixing), `1.5.3` (`#17`: README, báo cáo & slide).
- [x] **C03.** Không ước lượng Out-of-Scope.
  - **Minh chứng / Vị trí đối chiếu:** Bảng Mục 1 tệp `02_bang_uoc_luong_pert_wbs.md` không chứa `#18` (`CR-01` kết nối PLC/camera thời gian thực — đã đóng `Closed as not planned`).
- [x] **C04.** Có đủ nhân lực và 3 nhóm nguồn lực phi nhân sự.
  - **Minh chứng / Vị trí đối chiếu:** Tệp `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 1 Nhân sự, Mục 3 Máy tính/GPU, Cloud/GPU, API/Dữ liệu, Phần mềm) và tệp `05_du_toan_chi_phi_va_ha_tang.md` (Mục 1 Phi nhân lực & Ngân sách quy đổi VNĐ).

---

## Nhóm B - Phương pháp và độ tin cậy

- [x] **C05.** PERT có O <= M <= P, E và sigma đúng công thức.
  - **Minh chứng / Vị trí đối chiếu:** Bảng Phần 2, 3 & 4 tệp `02_bang_uoc_luong_pert_wbs.md` (16/16 dòng thỏa `0 < O < M < P`, phân bố lệch phải `M < E < P`, giữ 2 chữ số thập phân, có cột $V_i = \sigma^2$, tổng `E = 226.00 h`, $\sum V_i = 54.44$, $\sigma_{\text{tổng}} = \sqrt{\sum V_i} = 7.38\text{ h}$, bảng khoảng tin cậy và xác suất đường găng $Z$-score).
- [x] **C06.** Gói sigma lớn được cảnh báo rủi ro.
  - **Minh chứng / Vị trí đối chiếu:** 3 gói vượt ngưỡng $\sigma_i \ge 2.00\text{ h}$ và $P_i - O_i \ge 12\text{ h}$ (`1.3.2` / `#10`: $\sigma = 2.67\text{ h}$, `1.4.1` / `#12`: $\sigma = 3.33\text{ h}$, `1.5.2` / `#16`: $\sigma = 2.67\text{ h}$) được gắn cảnh báo `Cao` tại Bảng Phần 2, cột `Nhận xét rủi ro` ở Bảng Phần 3 và lập riêng Bảng danh sách gói rủi ro cao tại Phần 5 tệp `02_`.
- [x] **C07.** Có Basis of Estimates thực tế.
  - **Minh chứng / Vị trí đối chiếu:** Cột `Basis of Estimates` tại Bảng Mục 1 tệp `02_bang_uoc_luong_pert_wbs.md` (ghi rõ số tài liệu, số parser, số màn hình, số test cases) và quy tắc quy tròn đầu tệp.
- [x] **C08.** Tính Focus Factor 0.70–0.80 và Contingency Reserve 10%–20%.
  - **Minh chứng / Vị trí đối chiếu:** `Focus Factor = 0.75` tại Bảng Mục 1 tệp `01_`; `Contingency Reserve 15%` (`33.90 h`, có giải thích lý do chọn) tách dòng riêng tại Bảng Mục 2 tệp `02_` và Bảng Mục 1 tệp `05_`.

---

## Nhóm C - Capacity và khả thi

- [x] **C09.** Available Hours đã trừ lịch học, thi và việc cá nhân.
  - **Minh chứng / Vị trí đối chiếu:** Mục 1 tệp `01_co_cau_va_nang_luc_nguon_luc.md` (`16 giờ/tuần` sau khi trừ lịch học chính khóa, lịch thi và việc cá nhân × `0.75` × `5 tuần` = `60.00 h/người`, tổng `300.00 h`).
- [x] **C10.** Không quá tải sau cân bằng; chênh lệch tải hợp lý.
  - **Minh chứng / Vị trí đối chiếu:** Bảng Mục 1 và 3 tệp `03_danh_gia_va_can_bang_nguon_luc.md` (5/5 thành viên sau cân bằng đạt `63.33% – 83.33%`, 0 người `> 100%`, chênh lệch Max–Min giảm từ `65.00` xuống `20.00` điểm phần trăm).
- [x] **C11.** Có Skill Matrix, Skill Gap, SPOF và biện pháp khắc phục.
  - **Minh chứng / Vị trí đối chiếu:** Bảng Mục 2 tệp `01_` (Skill Matrix 1–5, tổng `12.00 h` đào tạo & cặp Pair Work) và Mục 2 tệp `03_` (phân tích Skill Gap, SPOF và biện pháp khắc phục).
- [x] **C12.** Dữ liệu, phần cứng/Cloud và ngân sách đều có phương án khả thi.
  - **Minh chứng / Vị trí đối chiếu:** Bảng Mục 3 tệp `01_`, trả lời 5 câu hỏi tại Mục 4 tệp `03_`, và Bảng Mục 1 tệp `05_` (kèm cột `Phương án thay thế` miễn phí `BAAI/bge-m3` + Colab/Kaggle + Ollama).

---

## Nhóm D - GitHub và Git

- [x] **C13.** Estimate và ngày trên Project khớp PERT sau cân bằng.
  - **Minh chứng / Vị trí đối chiếu:** GitHub Project `#4` (`https://github.com/users/TruongD205/projects/4`) cập nhật đồng bộ 16 Issues (`#1`, `#3`–`#17`) theo bảng PERT (`02_`) & lịch 5 tuần, kèm bình luận giải trình trên các Issue thay đổi (`#4`–`#17`). _(Chỉ giữ `[x]` sau khi nhóm hoàn tất comment trên GitHub.)_
- [x] **C14.** 100% thành viên tự cập nhật phần việc và có commit [task03].
  - **Minh chứng / Vị trí đối chiếu:** 5/5 thành viên (`TruongD205`, `kinnguyen186`, `froggie11`, `vyvu2006`, `buicaothang06`) có commit cá nhân mang mã `[task03]` trên nhánh `nhom07-66httt2`.
- [x] **C15.** Không dùng main, không sửa tệp gốc, không commit tệp rác.
  - **Minh chứng / Vị trí đối chiếu:** Kiểm tra `git status` và `git diff --name-only origin/main..HEAD` chỉ gồm các tệp trong `nhom07-66httt2/`, không commit vào `main`, không sửa tệp gốc.
