# Checklist Tự Kiểm Tra Lịch Biểu & Đường Găng (S01–S15)

- **Tên đề tài NCKH:** Xây dựng hệ thống truy xuất tri thức ứng dụng AI để hỗ trợ xử lý sự cố trên dây chuyền sản xuất linh kiện ô tô
- **Nhóm thực hiện:** `nhom07-66httt2`
- **Người phụ trách rà soát:** Vũ Thị Lê Vy (`vyvu2006` - BA)

---

## Nhóm A — Quy Đổi Duration Và Mạng Phụ Thuộc

- [x] **S01.** 100% gói WBS Cấp 3 In-Scope có mặt trong bảng quy đổi Effort -> Duration và bảng CPM; không chứa Out-of-Scope.
  - **Minh chứng / Vị trí đối chiếu:** Bảng Mục 2 tệp `01_quan_he_phu_thuoc_va_thoi_luong.md` và Bảng Mục 1 tệp `02_mang_cong_viec_va_duong_gang_cpm.md` (đủ 16/16 gói `1.1.1`/`#1` đến `1.5.3`/`#17`; không chứa `#18` `CR-01`).
- [x] **S02.** Công thức quy đổi Effort E (Task 03) sang Duration sử dụng quỹ giờ khả dụng thực tế (không chia cho 8h/ngày toàn thời gian).
  - **Minh chứng / Vị trí đối chiếu:** Mục 1 tệp `01_` sử dụng công suất thực `12.00 h/tuần/người` (đã nhân `Focus Factor 0.75`) và công thức `D_i = ceil(E_i / sum(cap_w) * 7)`.
- [x] **S03.** Đã tính đến ảnh hưởng của lịch thi/tuần bận khi quy đổi Duration và xếp lịch.
  - **Minh chứng / Vị trí đối chiếu:** Mục 1 và cột `Quỹ khả dụng/tuần` tại Bảng Mục 2 tệp `01_` giảm công suất cá nhân từ `12.00 h/w` xuống `9.00 h/w` trong Tuần 3–4 (`19/12/2026 – 02/01/2027`).
- [x] **S04.** Mọi quan hệ phụ thuộc (FS/SS/FF/SF, Lead/Lag) đều có giải trình lý do kỹ thuật hợp lý; mạng là DAG (không có vòng lặp, không có nút mồ côi).
  - **Minh chứng / Vị trí đối chiếu:** Cột `Lý do phụ thuộc kỹ thuật` tại Mục 2 tệp `01_` và sơ đồ `mermaid flowchart LR` tại Mục 2 tệp `02_`.

---

## Nhóm B — Độ Chính Xác Của CPM Và PERT–CPM

- [x] **S05.** Duyệt xuôi (ES, EF) tính đúng 100% cho toàn bộ các gói công việc.
  - **Minh chứng / Vị trí đối chiếu:** Cột `ES`, `EF` tại Bảng Mục 1 tệp `02_mang_cong_viec_va_duong_gang_cpm.md` (`T_dự án = 35 ngày`).
- [x] **S06.** Duyệt ngược (LS, LF) tính đúng 100% cho toàn bộ các gói công việc.
  - **Minh chứng / Vị trí đối chiếu:** Cột `LS`, `LF` tại Bảng Mục 1 tệp `02_mang_cong_viec_va_duong_gang_cpm.md`.
- [x] **S07.** Tính đúng Total Float và Free Float (`FF_i <= TF_i` ở mọi gói).
  - **Minh chứng / Vị trí đối chiếu:** Cột `Total Float (TF)` và `Free Float (FF)` tại Bảng Mục 1 tệp `02_` (16/16 dòng thỏa `FF <= TF`).
- [x] **S08.** Xác định đúng chuỗi Đường găng (`TF = 0`) liên tục từ đầu đến cuối dự án và tô nổi bật trên sơ đồ Mermaid PDM.
  - **Minh chứng / Vị trí đối chiếu:** Chuỗi 10 gói `1.1.1 → 1.1.2 → 1.2.1 → 1.3.1 → 1.3.2 → 1.3.3 → 1.4.1 → 1.4.2 → 1.5.2 → 1.5.3` được tô đỏ (`crit`) tại Mục 2 tệp `02_`.
- [x] **S09.** Tính đúng $D_{CP}$, $\sigma_{CP} = \sqrt{\sum \sigma^2_{D,i}}$ và xác suất hoàn thành đúng hạn $P(X \le T)$ qua $Z$-score.
  - **Minh chứng / Vị trí đối chiếu:** Mục 3 tệp `02_` ($D_{CP} = 35.00\text{ ngày}$, $\sum V_{D,i} = 5.60$, $\sigma_{CP} = 2.37\text{ ngày}$, $Z = 0.00 \Rightarrow P = 50.00\%$ tại mốc 35 ngày; đạt $95.45\%$ với đệm 4 ngày).

---

## Nhóm C — Biểu Đồ Gantt Và Nén Tiến Độ

- [x] **S10.** Biểu đồ Gantt (Mermaid) khớp 100% ngày bắt đầu, thời lượng và đánh dấu `crit` đúng với bảng CPM.
  - **Minh chứng / Vị trí đối chiếu:** Mục 1 tệp `03_bieu_do_gantt_va_toi_uu_tien_do.md` (16/16 thanh Gantt khớp `Start Date`, `Duration` và `crit` với `02_`).
- [x] **S11.** Phương án nén tiến độ (Fast Tracking & Crashing) tác động đúng vào gói trên đường găng, có phân tích rủi ro rework, tải nguồn lực và kiểm tra đường găng mới.
  - **Minh chứng / Vị trí đối chiếu:** Mục 2 tệp `03_` (giả lập `#12` trễ 7 ngày → đề xuất Fast Tracking `-4 ngày` và Crashing `-3 ngày` sử dụng `froggie11` từ `63.33%` lên `73.33%`).
- [x] **S12.** Schedule Baseline nằm trong khung thời gian cho phép của học phần và khớp với các mốc Milestone.
  - **Minh chứng / Vị trí đối chiếu:** Bảng Mục 3 tệp `03_` (`2026-12-05` → `2027-01-09`, khớp 5 tuần thực tế).

---

## Nhóm D — Đồng Bộ GitHub Projects Và Kỷ Luật Git

- [x] **S13.** 100% Issues trên GitHub Projects khớp Start Date, Target Date với Schedule Baseline; các gói găng đã gắn label `critical-path`; có ảnh `images/roadmap_baseline.png`.
  - **Minh chứng / Vị trí đối chiếu:** Đã đồng bộ 16/16 Issues (`#1`, `#3`–`#17`) trên GitHub Project `#4` (`https://github.com/users/TruongD205/projects/4`), cập nhật `Due Date` 5 Milestones (`1.1`–`1.5`), gắn label `critical-path` (`#B60205`) cho 10 Issue găng (`#1`, `#3`, `#6`, `#9`, `#10`, `#11`, `#12`, `#13`, `#16`, `#17`) và lưu ảnh tại `images/roadmap_baseline.png`.
- [x] **S14.** 100% thành viên tự tham gia xây dựng/rá soát phần lịch biểu của mình và có ít nhất 01 commit mang mã `[task04]` từ tài khoản GitHub cá nhân.
  - **Minh chứng / Vị trí đối chiếu:** 5/5 thành viên (`TruongD205`, `kinnguyen186`, `froggie11`, `vyvu2006`, `buicaothang06`) có commit cá nhân mang mã `[task04]` trên nhánh `nhom07-66httt2`.
- [x] **S15.** Không commit vào `main`, không sửa tệp gốc của kho lưu trữ, không đẩy tệp rác.
  - **Minh chứng / Vị trí đối chiếu:** Kiểm tra `git status` và `git diff --name-only origin/main..HEAD` chỉ gồm các tệp trong `nhom07-66httt2/`, không commit trên `main`, không đẩy tệp rác.

---

## Câu Hỏi Tự Đánh Giá Nhanh (Mục 15)

1. **Tại sao một gói công việc có `E = 16 giờ công` nhưng Duration của sinh viên thường kéo dài 10–14 ngày chứ không phải 2 ngày?**
   - Vì sinh viên làm việc bán thời gian song song với lịch học/thi (chỉ rảnh ~`12 giờ/tuần` sau Focus Factor `0.75`), nên `16 / 12 × 7 ≈ 10 ngày lịch`, không thể chia cho `8 giờ/ngày` như nhân sự toàn thời gian.
2. **Total Float khác Free Float ở điểm nào? Có khi nào `Free Float > Total Float` không?**
   - `TF` là độ trễ tối đa không làm trễ **hạn chót toàn dự án**, còn `FF` là độ trễ tối đa không làm trễ **ES của gói kế tiếp gần nhất**. **Không bao giờ** có `FF > TF`, vì nếu trễ vượt `TF` thì chắc chắn làm trễ cả dây chuyền sau và hạn chót dự án ($0 \le FF_i \le TF_i$).
3. **Nếu một gói công việc nằm ngoài đường găng (`TF = 5 ngày`) bị trễ 7 ngày, điều gì xảy ra với dự án?**
   - Dự án sẽ bị **trễ 2 ngày** (`7 - 5 = 2 ngày`) và gói đó trở thành đường găng mới.
4. **Tại sao nén tiến độ (Crashing/Fast Tracking) trên một gói có `TF = 4 ngày` lại vô ích đối với hạn chót tổng?**
   - Vì gói đó không nằm trên đường găng; rút ngắn nó chỉ làm tăng thêm `TF` của riêng nhánh phụ chứ **không rút ngắn tổng thời lượng đường găng** ($D_{CP}$).
5. **Khi áp dụng Crashing vào gói trên đường găng, cần kiểm tra ngược ràng buộc nào từ Task 03?**
   - Kiểm tra **Utilization / Capacity** (không vượt `100%`), **Skill Matrix / Skill Gap** của người được bổ sung, và giới hạn ngân sách (`0 VNĐ` / tiền mặt tối đa).
6. **Một dự án có thể có 2 đường găng song song không? Nếu có, rủi ro tiến độ thay đổi như thế nào?**
   - **Có.** Khi có 2 đường găng song song, **rủi ro trễ hạn tăng gấp đôi** vì chỉ cần 1 trong 2 nhánh trễ 1 ngày là toàn dự án trễ theo, và khi nén tiến độ bắt buộc phải nén **đồng thời cả 2 nhánh**.
7. **Vì sao khi tính xác suất hoàn thành đúng hạn theo `Z`-score chỉ cộng phương sai $\sigma^2$ của các gói trên đường găng chứ không cộng toàn bộ các gói trong dự án?**
   - Vì tổng thời lượng dự án $T_{\text{dự án}}$ được quyết định trực tiếp bởi chuỗi dài nhất (Đường găng); các gói ngoài đường găng có `TF > 0` nên độ biến động nhỏ của chúng được hấp thụ bởi độ dự trữ mà không làm dời hạn chót.
8. **Giữa Fast Tracking và Crashing, kỹ thuật nào phù hợp hơn khi nhóm đang thiếu kinh phí nhưng đã chốt xong API Contract?**
   - **Fast Tracking** phù hợp hơn vì không tốn thêm chi phí/giờ công, và việc chốt xong API Contract giúp giảm thiểu rủi ro rework khi Frontend và Backend chạy song song.
9. **Khi đồng bộ Schedule Baseline lên GitHub Projects, những trường nào bắt buộc phải khớp với bảng CPM?**
   - `Start Date`, `Target Date` của 100% Issues WBS Cấp 3, `Due Date` của các Milestones, và nhãn `critical-path` cho các gói có `TF = 0`.
10. **Nếu sau khi áp dụng Fast Tracking, đường găng cũ giảm xuống còn ngắn hơn một nhánh phụ, cần thực hiện bước tính lại nào?**
    - Phải chạy lại **Forward Pass (`ES, EF`)** và **Backward Pass (`LS, LF`)** cho toàn mạng để xác định **Đường găng mới**, tính lại `TF, FF`, $D_{CP}$, $\sigma_{CP}$ và $Z$-score trước khi chốt Schedule Baseline.
