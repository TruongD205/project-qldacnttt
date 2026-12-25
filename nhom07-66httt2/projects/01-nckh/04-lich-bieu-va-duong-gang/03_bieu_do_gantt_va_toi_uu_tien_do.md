# Biểu Đồ Gantt, Giả Lập Nén Tiến Độ Và Schedule Baseline

- **Tên đề tài NCKH:** Xây dựng hệ thống truy xuất tri thức ứng dụng AI để hỗ trợ xử lý sự cố trên dây chuyền sản xuất linh kiện ô tô
- **Nhóm thực hiện:** `nhom07-66httt2`
- **Người phụ trách tài liệu:** Đặng Nguyên Trường (`TruongD205` - PM) & Bùi Cao Thắng (`buicaothang06` - Change Control)

---

## 1. Biểu Đồ Gantt Chuẩn Hóa (Mermaid `gantt`)

*(100% gói WBS Cấp 3 khớp `Start Date` và `Duration D` với bảng CPM tại `02_`; 10 gói trên đường găng được gắn từ khóa `crit`.)*

```mermaid
gantt
    title Lịch Biểu Schedule Baseline — Dự Án RAG Hỗ Trợ Xử Lý Sự Cố (nhom07-66httt2)
    dateFormat YYYY-MM-DD
    axisFormat %d/%m

    section 1.1 Khởi tạo & Quản lý dự án
    1.1.1 Khởi tạo nhóm & SMART (#1)         :crit, done, w111, 2026-12-05, 5d
    1.1.2 Xác định phạm vi dự án (#3)        :crit, done, w112, 2026-12-07, 5d
    1.1.3 WBS, Gantt, RACI & CR (#4)         :done, w113, 2026-12-08, 4d
    1.1.4 Quản lý rủi ro & họp tuần (#5)     :done, w114, 2026-12-09, 7d

    section 1.2 Phân tích & Thiết kế
    1.2.1 Khảo sát quy trình & SRS (#6)      :crit, done, w121, 2026-12-10, 9d
    1.2.2 Kiến trúc RAG & DB (#7)            :w122, 2026-12-13, 10d
    1.2.3 Thiết kế UI/UX (#8)                :w123, 2026-12-14, 5d

    section 1.3 Kho tri thức & Ingestion
    1.3.1 Thu thập SOP & mã lỗi (#9)         :crit, w131, 2026-12-14, 7d
    1.3.2 Pipeline chunking & metadata (#10) :crit, w132, 2026-12-17, 7d
    1.3.3 Embedding & ChromaDB (#11)         :crit, w133, 2026-12-24, 4d

    section 1.4 Hệ thống AI RAG & Web
    1.4.1 Lõi Hybrid Search & RAG API (#12)  :crit, w141, 2026-12-28, 6d
    1.4.2 Frontend Tra cứu sự cố (#13)       :crit, w142, 2026-12-30, 7d
    1.4.3 Frontend Quản trị tri thức (#14)   :w143, 2026-12-30, 6d

    section 1.5 Kiểm thử & Bàn giao
    1.5.1 Golden Dataset & Recall@5 (#15)    :w151, 2026-12-28, 10d
    1.5.2 Kiểm thử E2E & sửa lỗi (#16)       :crit, w152, 2027-01-03, 5d
    1.5.3 Đóng gói demo, báo cáo & PR (#17)  :crit, w153, 2027-01-05, 4d
```

---

## 2. Bài Toán Giả Lập Nén Tiến Độ (Schedule Compression Scenario)

- **Tình huống giả định:** Gói kỹ thuật có độ bất định (`sigma`) lớn nhất trên đường găng là **`1.4.1` (`#12` — Lõi Hybrid Search & RAG API, $\sigma = 3.33\text{ h}$)** bị **trễ 7 ngày** (`D` tăng từ `6` lên `13 ngày`, `EF` đẩy từ ngày `29` sang ngày `36`) do gặp lỗi giới hạn RPM Gemini API và phải tinh chỉnh lại bộ lọc Hybrid + Reranking. Khi đó tổng thời gian dự án bị đẩy từ `35 ngày` (`09/01/2027`) lên **`42 ngày` (`16/01/2027`)**, vượt hạn chót 7 ngày.
- **Mục tiêu nén tiến độ:** Tác động trực tiếp vào các gói trên đường găng từ `1.4.1` trở đi (`1.4.1`, `1.4.2`, `1.5.2`, `1.5.3`) để kéo tổng thời lượng về lại sát mốc `35–36 ngày`:

| Phương án | Gói găng tác động | Số ngày rút ngắn | Ảnh hưởng Utilization / Chi phí | Rủi ro phát sinh (Rework / Đường găng mới) | Quyết định chọn |
| :--- | :--- | :---: | :--- | :--- | :--- |
| **Fast Tracking** | `1.4.2` (`#13`), `1.5.2` (`#16`), `1.5.3` (`#17`) | **-4 ngày** *(từ 42 xuống 38 ngày)* | **Không tăng giờ công (`0 h`), chi phí `0 VNĐ`**: Cho phép `1.4.2` khởi chạy song song từ `1.4.1 SS+0` bằng Mock API Schema; `1.5.2` test module song song từ `1.4.2 SS+2`; `1.5.3` viết trước `README` & slide từ `1.5.2 SS+1`. | Tăng rủi ro **rework Frontend** nếu API Schema của `1.4.1` thay đổi giữa chừng; đường găng mới có thể dịch chuyển sang `1.4.3` (`TF = 1`) hoặc `1.5.1` (`TF = 2`). | **Chọn làm phương án chính (đợt 1)** vì nhóm ngân sách `0 VNĐ` và đã chốt API Spec từ `#7`. |
| **Crashing** | `1.4.1` (`#12`), `1.5.2` (`#16`), `1.5.3` (`#17`) | **-3 ngày** *(từ 38 xuống 35 ngày)* | **Tăng tải nhân sự dự phòng (`0 VNĐ` tiền mặt)**: Bổ sung `froggie11` (đang có tải thấp nhất `63.33%`) tham gia hỗ trợ viết test/tài liệu API ở `#12` và dồn thêm 6h cho `#16`/`#17` (tải `froggie11` tăng từ `63.33%` lên `73.33%`, vẫn `< 85%` tối ưu). | Cần `1–2h` họp bàn giao ngữ cảnh ban đầu; phải kiểm soát không để tổng giờ vượt `300.00 h` và không làm ai vượt `100%` Capacity; `1.5.1` trở thành nhánh găng song song nếu `#15` không giảm theo. | **Chọn kết hợp (đợt 2)** nếu sau Fast Tracking vẫn còn trễ `> 2 ngày` so với mốc `09/01/2027`. |

- **Xác nhận kiểm soát thay đổi (`buicaothang06`):** Các phương án Fast Tracking và Crashing trên giữ nguyên 100% Scope Baseline, không cắt giảm Acceptance Criteria và không đưa Out-of-Scope vào lịch biểu.

---

## 3. Bảng Schedule Baseline Chốt Cuối Cùng (Đồng Bộ GitHub Projects)

| Mã WBS | Issue | Tên gói công việc | `Start Date` | `Target Date` | Milestone & `Due Date` | Đường găng (`critical-path`)? |
| :---: | :---: | :--- | :---: | :---: | :--- | :---: |
| `1.1.1` | [#1](https://github.com/TruongD205/project-qldacnttt/issues/1) | Khởi tạo nhóm, xác định đề tài & mục tiêu SMART | `2026-12-05` | `2026-12-10` | `1.1` (`2026-12-16`) | **Có** |
| `1.1.2` | [#3](https://github.com/TruongD205/project-qldacnttt/issues/3) | Xác định phạm vi dự án (In/Out-of-Scope, Deliverables) | `2026-12-07` | `2026-12-12` | `1.1` (`2026-12-16`) | **Có** |
| `1.1.3` | [#4](https://github.com/TruongD205/project-qldacnttt/issues/4) | Lập WBS, tiến độ (Gantt), RACI & kiểm soát thay đổi | `2026-12-08` | `2026-12-12` | `1.1` (`2026-12-16`) | Không |
| `1.1.4` | [#5](https://github.com/TruongD205/project-qldacnttt/issues/5) | Quản lý rủi ro, họp tiến độ định kỳ & báo cáo tổng kết | `2026-12-09` | `2026-12-16` | `1.1` (`2026-12-16`) | Không |
| `1.2.1` | [#6](https://github.com/TruongD205/project-qldacnttt/issues/6) | Khảo sát quy trình xử lý sự cố & đặc tả SRS | `2026-12-10` | `2026-12-19` | `1.2` (`2026-12-23`) | **Có** |
| `1.2.2` | [#7](https://github.com/TruongD205/project-qldacnttt/issues/7) | Thiết kế kiến trúc RAG (`FastAPI`, `SQLite`, `ChromaDB`) | `2026-12-13` | `2026-12-23` | `1.2` (`2026-12-23`) | Không |
| `1.2.3` | [#8](https://github.com/TruongD205/project-qldacnttt/issues/8) | Thiết kế giao diện UI/UX (Tra cứu & Quản trị) | `2026-12-14` | `2026-12-19` | `1.2` (`2026-12-23`) | Không |
| `1.3.1` | [#9](https://github.com/TruongD205/project-qldacnttt/issues/9) | Thu thập, chuẩn hóa bộ SOP, mã lỗi & nhật ký mẫu | `2026-12-14` | `2026-12-21` | `1.3` (`2026-12-28`) | **Có** |
| `1.3.2` | [#10](https://github.com/TruongD205/project-qldacnttt/issues/10) | Pipeline trích xuất (`PyMuPDF`, `python-docx`, `openpyxl`) | `2026-12-17` | `2026-12-24` | `1.3` (`2026-12-28`) | **Có** |
| `1.3.3` | [#11](https://github.com/TruongD205/project-qldacnttt/issues/11) | Sinh vector `gemini-embedding-001` & chỉ mục `ChromaDB` | `2026-12-24` | `2026-12-28` | `1.3` (`2026-12-28`) | **Có** |
| `1.4.1` | [#12](https://github.com/TruongD205/project-qldacnttt/issues/12) | Lõi truy xuất Hybrid Search (`FastAPI`, `rank-bm25`, `Gemini`) | `2026-12-28` | `2027-01-03` | `1.4` (`2027-01-06`) | **Có** |
| `1.4.2` | [#13](https://github.com/TruongD205/project-qldacnttt/issues/13) | Phát triển Frontend Tra cứu (`React Vite + Tailwind CSS`) | `2026-12-30` | `2027-01-06` | `1.4` (`2027-01-06`) | **Có** |
| `1.4.3` | [#14](https://github.com/TruongD205/project-qldacnttt/issues/14) | Phát triển Frontend Quản trị (`React Vite + Tailwind CSS`) | `2026-12-30` | `2027-01-05` | `1.4` (`2027-01-06`) | Không |
| `1.5.1` | [#15](https://github.com/TruongD205/project-qldacnttt/issues/15) | Xây dựng Golden Dataset & đánh giá độ chính xác RAG | `2026-12-28` | `2027-01-07` | `1.5` (`2027-01-09`) | Không |
| `1.5.2` | [#16](https://github.com/TruongD205/project-qldacnttt/issues/16) | Kiểm thử chức năng, tích hợp E2E & sửa lỗi hệ thống | `2027-01-03` | `2027-01-08` | `1.5` (`2027-01-09`) | **Có** |
| `1.5.3` | [#17](https://github.com/TruongD205/project-qldacnttt/issues/17) | Đóng gói hướng dẫn demo, hoàn thiện báo cáo & PR | `2027-01-05` | `2027-01-09` | `1.5` (`2027-01-09`) | **Có** |

---

## 4. Minh Chứng Đồng Bộ GitHub Projects Roadmap

*(Sau khi đồng bộ `Start Date`, `Target Date`, `Milestone Due Date` và gắn nhãn `critical-path` màu đỏ `#B60205` cho 10 Issue găng trên Project `#4`, chụp ảnh Roadmap View lưu vào `images/roadmap_baseline.png` để hiển thị tại đây.)*

![GitHub Projects Roadmap Baseline](images/roadmap_baseline.png)
