# Đánh Giá Và Cân Bằng Nguồn Lực Dự Án (Capacity vs. Demand)

- **Tên đề tài NCKH:** Xây dựng hệ thống truy xuất tri thức ứng dụng AI để hỗ trợ xử lý sự cố trên dây chuyền sản xuất linh kiện ô tô
- **Nhóm thực hiện:** `nhom07-66httt2`
- **Người phụ trách tài liệu:** Lê Quang Duy (MSV: `2451160767` - Thành viên / QA - `froggie11`)
- **Tham chiếu:** `01_co_cau_va_nang_luc_nguon_luc.md` (`60.0h/người`, tổng `300.0h`), `02_bang_uoc_luong_pert_wbs.md` (tổng `E = 226.0h`)

---

## 1. Đánh Giá Cân Bằng Tải (Trước Điều Chỉnh)

Dựa trên phân công `R` ban đầu từ RACI (Task 01) và giá trị `E` từ bảng PERT (`02_`), ta có bảng sử dụng nguồn lực trước điều chỉnh trong **5 tuần (`05/12/2026` – `09/01/2027`)**:

| Thành viên | `Available Hours` (5 tuần) | Tổng `E` được giao (h) | `Utilization (%)` | Trạng thái phân loại | Phân bổ theo Milestone (1.1 / 1.2 / 1.3 / 1.4 / 1.5) |
| :--- | :---: | :---: | :---: | :--- | :---: |
| **Đặng Nguyên Trường** (`TruongD205`) | 60.0 | **32.0** | **53.3%** | Dư tải (`< 60%`) | 20.0 / 0.0 / 0.0 / 0.0 / 12.0 |
| **Vũ Thị Lê Vy** (`vyvu2006`) | 60.0 | **65.0** | **108.3%** | **Quá tải (`> 100%`)** | 8.0 / 26.0 / 16.0 / 15.0 / 0.0 |
| **Nguyễn Đình Kiên** (`kinnguyen186`) | 60.0 | **52.0** | **86.7%** | Cận biên (`86%–100%`) | 4.0 / 16.0 / 15.0 / 11.0 / 6.0 |
| **Lê Quang Duy** (`froggie11`) | 60.0 | **26.0** | **43.3%** | Dư tải (`< 60%`) | 4.0 / 0.0 / 0.0 / 0.0 / 22.0 |
| **Bùi Cao Thắng** (`buicaothang06`) | 60.0 | **51.0** | **85.0%** | Tối ưu (`60%–85%`) | 4.0 / 0.0 / 15.0 / 25.0 / 6.0 |
| **Tổng / Chênh lệch Max–Min** | **300.0** | **226.0** | **75.3%** | Chênh lệch: **65.0%** (`108.3% - 43.3%`) | — |

> [!WARNING]
> **Phát hiện 2 vấn đề nghiêm trọng nếu giữ nguyên phân công ban đầu:**
> 1. **Vũ Thị Lê Vy (`108.3%`) bị Quá tải**, đặc biệt dồn nặng ở Milestone `1.2` (`26.0h / 12.0h` tuần) và `1.3` (`16.0h`).
> 2. **Đặng Nguyên Trường (`53.3%`)** và **Lê Quang Duy (`43.3%`)** đang dư tải lớn, dẫn đến chênh lệch tải toàn nhóm lên tới **65.0%**.

---

## 2. Phân Tích Khoảng Trống Kỹ Năng (Skill Gap) & Điểm Nghẽn Đơn Điểm (SPOF)

### 2.1. Khoảng trống kỹ năng (`Skill Gap`)
Đối chiếu `Skill Matrix` (`01_`) với các gói WBS:
- **Bùi Cao Thắng (`mức 2`)** tham gia các gói lập trình cốt lõi (`#10` `1.3.2`, `#11` `1.3.3`, `#12` `1.4.1`, `#13` `1.4.2`, `#14` `1.4.3`, `#16` `1.5.2`) vốn đòi hỏi kỹ năng mức `3–4` → **Rủi ro chậm tiến độ hoặc lỗi code cao** nếu tự làm độc lập.
- **Lê Quang Duy (`mức 2`)** phụ trách `#15` (`1.5.1` Golden Dataset & đánh giá RAG — đo `Recall@5`), cần hiểu cấu trúc chunking và đầu ra API RAG để thiết kế bộ test sát thực tế.

### 2.2. Điểm nghẽn đơn điểm (`Single Point of Failure — SPOF`)
1. **Gói `#7` (`1.2.2` Kiến trúc RAG & DB) & `#12` (`1.4.1` Lõi RAG API):** Phụ thuộc chủ yếu vào **Nguyễn Đình Kiên (`kinnguyen186`)**; nếu Kiên bận đột xuất sẽ chặn toàn bộ nhóm `1.3` và `1.4`.
2. **Gói `#8` (`1.2.3` UI/UX) & `#13`, `#14` (Frontend):** Phụ thuộc chủ yếu vào **Vũ Thị Lê Vy (`vyvu2006`)**.

### 2.3. Biện pháp khắc phục bắt buộc
- **Cơ chế `Pair Work`:** Ghép **Đặng Nguyên Trường (`mức 4`)** cùng **Kiên (`3`)** & **Thắng (`2`)** ở gói lõi `#12` (`1.4.1`), và ghép **Trường** hỗ trợ **Vy** ở gói `#8` (`1.2.3`).
- **Phân công `Backup`:** Trường làm người dự phòng kỹ thuật (`Backup`) cho cả Backend/RAG lẫn Frontend; Kiên hỗ trợ kỹ thuật cho Duy khi đánh giá RAG (`#15`).

---

## 3. Phương Án Cân Bằng Nguồn Lực (Resource Smoothing & Leveling)

Nhóm thực hiện **3 điều chỉnh phân bổ công việc** (giữ nguyên tổng nỗ lực cơ sở `226.0h`) và **nén lịch trình từ `31/01/2027` về khung thực tế 5 tuần (`05/12/2026` – `09/01/2027`)**:

1. **Điều chuyển gói `#9` (`WBS-1.3.1` Thu thập, chuẩn hóa SOP & mã lỗi — `16.0h`):** Chuyển **Lê Quang Duy (`12.0h`)** làm chính và **Vy (`4.0h`)** rà soát nghiệp vụ *(giảm Vy `-12.0h`, tăng Duy `+12.0h`)*.
2. **Chia sẻ gói `#8` (`WBS-1.2.3` Thiết kế UI/UX — `12.0h`):** **Đặng Nguyên Trường (`6.0h`)** đồng thiết kế cùng **Vy (`6.0h`)** *(giảm Vy `-6.0h`, tăng Trường `+6.0h`)*.
3. **Pair Work gói `#12` (`WBS-1.4.1` Lõi RAG API — `22.0h`):** **Đặng Nguyên Trường (`6.0h`)** trực tiếp tham gia code lõi RAG cùng **Kiên (`9.0h`)** và **Thắng (`7.0h`)** *(giảm Kiên `-2.0h`, giảm Thắng `-4.0h` để bù Skill Gap, tăng Trường `+6.0h`)*.

### Bảng so sánh Trước – Sau điều chỉnh

| Thành viên | Quỹ giờ | Trước ĐC (h) | Trước ĐC (`Util %`) | Sau ĐC (h) | Sau ĐC (`Util %`) | Trạng thái mới |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Đặng Nguyên Trường** | 60.0 h | 32.0 h | 53.3% *(Dư tải)* | **44.0 h** | **73.3%** | **Tối ưu (`60%–85%`)** |
| **Vũ Thị Lê Vy** | 60.0 h | 65.0 h | **108.3%** *(Quá tải)* | **47.0 h** | **78.3%** | **Tối ưu (`60%–85%`)** |
| **Nguyễn Đình Kiên** | 60.0 h | 52.0 h | 86.7% *(Cận biên)* | **50.0 h** | **83.3%** | **Tối ưu (`60%–85%`)** |
| **Lê Quang Duy** | 60.0 h | 26.0 h | 43.3% *(Dư tải)* | **38.0 h** | **63.3%** | **Tối ưu (`60%–85%`)** |
| **Bùi Cao Thắng** | 60.0 h | 51.0 h | 85.0% *(Skill Gap)* | **47.0 h** | **78.3%** | **Tối ưu (`60%–85%`)** |
| **Tổng / Chênh lệch Max–Min** | **300.0 h** | **226.0 h** | **Chênh lệch: 65.0%** | **226.0 h** | **Chênh lệch: 20.0%** | **Đạt chuẩn `<= 20%`, 0 quá tải** |

---

## 4. Lịch Trình Đồng Bộ Ngược Lên GitHub Projects (`05/12/2026` – `09/01/2027`)

Sau khi cân bằng tải, toàn bộ 16 Issues trên GitHub Project `#4` được cập nhật lại **`Estimate` = `E` (PERT)** và **`Start Date` / `Target Date`** nằm gọn trong 5 tuần thực tế:

| Milestone (WBS Cấp 2) | Khung ngày mới (5 tuần) | Các Issues cập nhật (`Estimate` mới) |
| :--- | :---: | :--- |
| **1.1 Khởi tạo & QLDA** | `05/12/2026 – 12/12/2026` | `#1` (`8h`), `#3` (`8h`), `#4` (`12h`), `#5` (`12h`) |
| **1.2 Phân tích & Thiết kế** | `13/12/2026 – 19/12/2026` | `#6` (`14h`: `13–15/12`), `#7` (`16h`: `16–19/12`), `#8` (`12h`: `16–19/12`) |
| **1.3 Kho tri thức & Data** | `20/12/2026 – 26/12/2026` | `#9` (`16h`: `20–22/12`), `#10` (`18h`: `22–25/12`), `#11` (`12h`: `24–26/12`) |
| **1.4 AI RAG & Web App** | `27/12/2026 – 03/01/2027` | `#12` (`22h`: `27–31/12`), `#13` (`16h`: `30/12–02/01`), `#14` (`14h`: `31/12–03/01`) |
| **1.5 Kiểm thử & Bàn giao** | `04/01/2027 – 09/01/2027` | `#15` (`16h`: `04–06/01`), `#16` (`18h`: `05–08/01`), `#17` (`12h`: `08–09/01`) |
