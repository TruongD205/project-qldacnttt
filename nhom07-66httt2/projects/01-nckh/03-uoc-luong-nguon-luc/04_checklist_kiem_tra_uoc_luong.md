# Checklist Tự Kiểm Tra Ước Lượng Nguồn Lực (15 Tiêu Chí Self-Audit)

- **Tên đề tài NCKH:** Xây dựng hệ thống truy xuất tri thức ứng dụng AI để hỗ trợ xử lý sự cố trên dây chuyền sản xuất linh kiện ô tô
- **Nhóm thực hiện:** `nhom07-66httt2`
- **Người phụ trách rà soát:** Vũ Thị Lê Vy (MSV: `2451160855` - Thành viên / BA - `vyvu2006`)

---

## Nhóm A — Kiểm Tra Phạm Vi Và Độ Bao Phủ Ước Lượng

- [x] **C01.** 100% gói công việc WBS Cấp 3 (In-Scope) và GitHub Issues tương ứng đều có dòng ước lượng nguồn lực (không bỏ sót gói nào).
  - **Minh chứng:** Bảng Mục 1 tệp `02_bang_uoc_luong_pert_wbs.md` liệt kê đủ 16/16 gói từ `1.1.1` (`#1`) đến `1.5.3` (`#17`).
- [x] **C02.** Đã tính đủ các **công việc ẩn thường bị bỏ quên**: họp nhóm định kỳ, thu thập/làm sạch dữ liệu, tích hợp hệ thống, kiểm thử, sửa lỗi (bug fixing), viết báo cáo NCKH và chuẩn bị slide bảo vệ.
  - **Minh chứng:** Đã tính rõ trong `1.1.4` (`#5`: họp tuần, Risk Register, báo cáo), `1.3.1–1.3.2` (`#9`, `#10`: làm sạch dữ liệu), `1.5.2` (`#16`: bug fixing 8h), `1.5.3` (`#17`: README, slide).
- [x] **C03.** Tuyệt đối không đưa hạng mục thuộc danh sách **Out-of-Scope** (Task 01) vào bảng ước lượng.
  - **Minh chứng:** Bảng PERT chỉ gồm 16 gói In-Scope; `#18` (`CR-01` kết nối PLC/camera) đã bị loại và không đưa vào ước lượng nỗ lực.
- [x] **C04.** Đã tách bạch và ước lượng đủ cả nguồn lực nhân sự (Human) lẫn phi nhân sự (Hạ tầng/GPU, Phần mềm/API, Dữ liệu, Ngân sách); sử dụng đơn vị đo thống nhất toàn bảng.
  - **Minh chứng:** Tệp `01_co_cau_va_nang_luc_nguon_luc.md` (RBS 4 nhóm) và tệp `05_du_toan_chi_phi_va_ha_tang.md` (thống nhất đơn vị giờ công `h` và `VNĐ`).

---

## Nhóm B — Kiểm Tra Phương Pháp Và Độ Tin Cậy Số Liệu

- [x] **C05.** Mọi gói công việc WBS Cấp 3 đều áp dụng ước lượng 3 điểm PERT thỏa mãn `O <= M <= P` và tính chính xác `E = (O + 4M + P) / 6`, `sigma = (P - O) / 6`.
  - **Minh chứng:** Kiểm tra toàn bộ 16 dòng bảng Mục 1 tệp `02_bang_uoc_luong_pert_wbs.md` (tổng `O=168`, `M=226`, `P=284`, `E=226.0h`).
- [x] **C06.** Các gói công việc có độ bất định cao (`sigma` lớn hoặc chênh lệch `P - O` lớn) đã được đánh dấu cảnh báo rủi ro tiến độ.
  - **Minh chứng:** 3 gói có `sigma = 2.00h` (`1.3.2`, `1.4.1`, `1.5.2`) đã được gắn cảnh báo **Cao (Rủi ro tiến độ)** tại cột Cảnh báo rủi ro trong `02_`.
- [x] **C07.** Có cột hoặc mục giải trình **Cơ sở ước lượng (Basis of Estimates)** rõ ràng (không điền số tròn cảm tính thiếu căn cứ).
  - **Minh chứng:** Cột cuối cùng của bảng Mục 1 tệp `02_bang_uoc_luong_pert_wbs.md` giải trình chi tiết định lượng (số tài liệu, số màn hình, số API, số test case).
- [x] **C08.** Quỹ giờ làm việc áp dụng hệ số hiệu suất thực tế (`Focus Factor` 0.70–0.80), không giả định năng suất 100%; khoản **dự phòng rủi ro (10%–20%)** được tách thành dòng riêng, không giấu đệm tùy tiện.
  - **Minh chứng:** `Focus Factor = 0.75` tại Mục 3 tệp `01_`; quỹ dự phòng `15%` (`33.9h`) tách thành dòng riêng tại Mục 2 tệp `02_` và Mục 3 tệp `05_`.

---

## Nhóm C — Kiểm Tra Đánh Giá Năng Lực Thực Tế Và Cân Bằng Nguồn Lực

- [x] **C09.** Quỹ giờ khả dụng (`Available Hours`) của từng thành viên đã trừ lịch học chính khóa, lịch thi giữa kỳ/cuối kỳ và lịch bận cá nhân.
  - **Minh chứng:** Mục 3 tệp `01_` ghi nhận quỹ rảnh thực tế 4 ngày/tuần × 4 giờ/ngày = `16h/tuần` (đã trừ lịch học; ngày nghỉ & lịch thi vẫn duy trì tiến độ) × 5 tuần × `0.75` = `60.0h/người`.
- [x] **C10.** Sau khi cân bằng tải, **không có thành viên nào bị quá tải (`Utilization > 100%`)** và chênh lệch `Utilization %` giữa thành viên cao nhất và thấp nhất ở mức hợp lý (khuyến nghị `<= 20%`).
  - **Minh chứng:** Bảng Mục 3 tệp `03_danh_gia_va_can_bang_nguon_luc.md`: 5/5 thành viên đều ở mức `63.3% – 83.3%` (0 người `> 100%`), chênh lệch Max–Min = `83.3% - 63.3% = 20.0%`.
- [x] **C11.** Đã hoàn thành **Skill Matrix**, chỉ rõ các **Skill Gap** và **Single Point of Failure**, kèm phương án đào tạo/dự phòng cụ thể.
  - **Minh chứng:** `Skill Matrix` tại Mục 2 tệp `01_` (`Trường 4`, `Vy 3`, `Kiên 3`, `Duy 2`, `Thắng 2`) và phân tích Skill Gap + SPOF + Pair Work/Backup tại Mục 2 tệp `03_`.
- [x] **C12.** Đã đánh giá tính khả thi của dữ liệu, cấu hình phần cứng/Cloud và chi phí; có phương án dự phòng miễn phí/khả thi nếu vượt hạn mức.
  - **Minh chứng:** Mục 1 & Mục 2 tệp `05_du_toan_chi_phi_va_ha_tang.md` đánh giá máy Dell (`16 GB` & `32 GB RAM`), nguồn dữ liệu công khai và phương án thay thế miễn phí (`Ollama` / `Colab`) nếu vượt quota Gemini API.

---

## Nhóm D — Kiểm Tra Tính Đồng Bộ Với GitHub Projects Và Kỷ Luật Git

- [x] **C13.** Trường `Estimate` và `Start Date`/`Target Date` trên **GitHub Projects** (Task 02) đã được cập nhật khớp với kết quả PERT sau cân bằng tải.
  - **Minh chứng:** Đã đồng bộ lại 16 Issues (`#1`, `#3`–`#17`) trên Project `#4` (`https://github.com/users/TruongD205/projects/4`) theo bảng Mục 4 tệp `03_`.
- [x] **C14.** 100% thành viên có tên trong `danhsachnhom.md` tự tham gia ước lượng phần việc của mình và có ít nhất **01 commit** mang mã `[task03]` từ tài khoản GitHub cá nhân.
  - **Minh chứng:** 5/5 thành viên (`TruongD205`, `kinnguyen186`, `froggie11`, `vyvu2006`, `buicaothang06`) đều phụ trách 1 tệp độc lập và commit `[task03]` lên nhánh `nhom07-66httt2`.
- [x] **C15.** Không commit vào nhánh `main`, không sửa tệp gốc (`README.md`, `.gitignore`, `_template_nhom/`), không đẩy tệp rác (`~$*`, `*.zip`, `node_modules/`...).
  - **Minh chứng:** Kiểm tra `git status` & `git diff --name-only origin/main..HEAD` chỉ gồm tệp trong `nhom07-66httt2/`.
