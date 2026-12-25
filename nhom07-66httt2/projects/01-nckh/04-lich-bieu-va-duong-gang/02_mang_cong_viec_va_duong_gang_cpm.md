# Mạng Công Việc PDM Và Tính Toán Đường Găng (CPM)

- **Tên đề tài NCKH:** Xây dựng hệ thống truy xuất tri thức ứng dụng AI để hỗ trợ xử lý sự cố trên dây chuyền sản xuất linh kiện ô tô
- **Nhóm thực hiện:** `nhom07-66httt2`
- **Người phụ trách tài liệu:** Lê Quang Duy (`froggie11` - QA)
- **Quy ước thời gian:** Đơn vị thống nhất là **ngày lịch**; thời điểm bắt đầu dự án là `Ngày 0` (`2026-12-05`); hạn chót mục tiêu `T_mục tiêu = 35 ngày` (`2027-01-09`).

---

## 1. Bảng Tính CPM Đầy Đủ (100% WBS Cấp 3 In-Scope)

| Mã WBS | `Duration D` (ngày) | `Predecessors` | `ES` | `EF` | `LS` | `LF` | `Total Float (TF)` | `Free Float (FF)` | Găng (`TF = 0`)? |
| :---: | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `1.1.1` | 5 | — | 0 | 5 | 0 | 5 | **0** | 0 | **Có** |
| `1.1.2` | 5 | `1.1.1 (SS + 2)` | 2 | 7 | 2 | 7 | **0** | 0 | **Có** |
| `1.1.3` | 4 | `1.1.2 (SS + 1)` | 3 | 7 | 23 | 27 | 20 | 0 | Không |
| `1.1.4` | 7 | `1.1.3 (SS + 1)` | 4 | 11 | 24 | 31 | 20 | 20 | Không |
| `1.2.1` | 9 | `1.1.2 (SS + 3)` | 5 | 14 | 5 | 14 | **0** | 0 | **Có** |
| `1.2.2` | 10 | `1.2.1 (SS + 3)` | 8 | 18 | 13 | 23 | 5 | 5 | Không |
| `1.2.3` | 5 | `1.2.1 (SS + 4)` | 9 | 14 | 20 | 25 | 11 | 11 | Không |
| `1.3.1` | 7 | `1.2.1 (SS + 4)` | 9 | 16 | 9 | 16 | **0** | 0 | **Có** |
| `1.3.2` | 7 | `1.3.1 (SS + 3)` | 12 | 19 | 12 | 19 | **0** | 0 | **Có** |
| `1.3.3` | 4 | `1.3.2 (FS)` | 19 | 23 | 19 | 23 | **0** | 0 | **Có** |
| `1.4.1` | 6 | `1.3.3 (FS)`, `1.2.2 (FS)` | 23 | 29 | 23 | 29 | **0** | 0 | **Có** |
| `1.4.2` | 7 | `1.2.3 (FS)`, `1.4.1 (SS + 2)` | 25 | 32 | 25 | 32 | **0** | 0 | **Có** |
| `1.4.3` | 6 | `1.2.3 (FS)`, `1.4.1 (SS + 2)` | 25 | 31 | 26 | 32 | 1 | 1 | Không |
| `1.5.1` | 10 | `1.4.1 (SS + 0)` | 23 | 33 | 25 | 35 | 2 | 2 | Không |
| `1.5.2` | 5 | `1.4.1 (FS)`, `1.4.2 (SS + 4)`, `1.4.3 (SS + 3)` | 29 | 34 | 29 | 34 | **0** | 0 | **Có** |
| `1.5.3` | 4 | `1.5.2 (SS + 2)`, `1.5.1 (SS + 6)`, `1.1.4 (FS)` | 31 | 35 | 31 | 35 | **0** | 0 | **Có** |

- **Kiểm tra điều kiện CPM:** $FF_i \le TF_i$ đúng ở **16/16 gói**; mạng phụ thuộc là đồ thị có hướng không chu trình (**DAG**), không có nút mồ côi.
- **Tổng thời lượng dự án:** $T_{\text{dự án}} = \max(EF_i) = 35\text{ ngày lịch}$ (`2026-12-05` → `2027-01-09`).

---

## 2. Sơ Đồ Mạng Công Việc PDM (Mermaid `flowchart LR`)

Các nút viền đỏ đậm thuộc **Đường găng (`TF = 0`)**:

```mermaid
flowchart LR
    classDef crit fill:#FEE2E2,stroke:#B91C1C,stroke-width:3px,color:#7F1D1D
    classDef norm fill:#EFF6FF,stroke:#2563EB,stroke-width:1.5px,color:#1E293B

    N111["1.1.1 (#1)<br/>D=5 | ES=0, EF=5 | TF=0"]:::crit
    N112["1.1.2 (#3)<br/>D=5 | ES=2, EF=7 | TF=0"]:::crit
    N113["1.1.3 (#4)<br/>D=4 | ES=3, EF=7 | TF=20"]:::norm
    N114["1.1.4 (#5)<br/>D=7 | ES=4, EF=11 | TF=20"]:::norm
    N121["1.2.1 (#6)<br/>D=9 | ES=5, EF=14 | TF=0"]:::crit
    N122["1.2.2 (#7)<br/>D=10 | ES=8, EF=18 | TF=5"]:::norm
    N123["1.2.3 (#8)<br/>D=5 | ES=9, EF=14 | TF=11"]:::norm
    N131["1.3.1 (#9)<br/>D=7 | ES=9, EF=16 | TF=0"]:::crit
    N132["1.3.2 (#10)<br/>D=7 | ES=12, EF=19 | TF=0"]:::crit
    N133["1.3.3 (#11)<br/>D=4 | ES=19, EF=23 | TF=0"]:::crit
    N141["1.4.1 (#12)<br/>D=6 | ES=23, EF=29 | TF=0"]:::crit
    N142["1.4.2 (#13)<br/>D=7 | ES=25, EF=32 | TF=0"]:::crit
    N143["1.4.3 (#14)<br/>D=6 | ES=25, EF=31 | TF=1"]:::norm
    N151["1.5.1 (#15)<br/>D=10 | ES=23, EF=33 | TF=2"]:::norm
    N152["1.5.2 (#16)<br/>D=5 | ES=29, EF=34 | TF=0"]:::crit
    N153["1.5.3 (#17)<br/>D=4 | ES=31, EF=35 | TF=0"]:::crit

    N111 ==>|"SS+2"| N112
    N112 -->|"SS+1"| N113
    N113 -->|"SS+1"| N114
    N112 ==>|"SS+3"| N121
    N121 -->|"SS+3"| N122
    N121 -->|"SS+4"| N123
    N121 ==>|"SS+4"| N131
    N131 ==>|"SS+3"| N132
    N132 ==>|"FS"| N133
    N133 ==>|"FS"| N141
    N122 -->|"FS"| N141
    N123 -->|"FS"| N142
    N141 ==>|"SS+2"| N142
    N123 -->|"FS"| N143
    N141 -->|"SS+2"| N143
    N141 -->|"SS+0"| N151
    N141 -->|"FS"| N152
    N142 ==>|"SS+4"| N152
    N143 -->|"SS+3"| N152
    N152 ==>|"SS+2"| N153
    N151 -->|"SS+6"| N153
    N114 -->|"FS"| N153
```

---

## 3. Kết Hợp PERT–CPM: Xác Suất Hoàn Thành Đúng Hạn (`Z`-Score)

- **Chuỗi Đường găng (`CP`, 10 gói):** `1.1.1 → 1.1.2 → 1.2.1 → 1.3.1 → 1.3.2 → 1.3.3 → 1.4.1 → 1.4.2 → 1.5.2 → 1.5.3` (`#1, #3, #6, #9, #10, #11, #12, #13, #16, #17`).
- **Tổng thời lượng kỳ vọng trên đường găng:** $D_{CP} = T_{\text{dự án}} = 35.00\text{ ngày lịch}$.
- **Quy đổi độ lệch chuẩn thời lượng từng gói trên đường găng** ($\sigma_{D,i} = \sigma_i / \text{Quỹ khả dụng}_i \times 7$):

| Gói găng | $\sigma_i$ (giờ công) | Quỹ khả dụng (h/w) | $\sigma_{D,i}$ (ngày) | $V_{D,i} = \sigma_{D,i}^2$ |
| :---: | :---: | :---: | :---: | :---: |
| `1.1.1` (`#1`) | 1.33 | 12.00 | 0.78 | 0.60 |
| `1.1.2` (`#3`) | 1.33 | 12.00 | 0.78 | 0.60 |
| `1.2.1` (`#6`) | 1.67 | 12.00 | 0.97 | 0.95 |
| `1.3.1` (`#9`) | 1.67 | 18.00 | 0.65 | 0.42 |
| `1.3.2` (`#10`) | 2.67 | 18.00 | 1.04 | 1.08 |
| `1.3.3` (`#11`) | 1.33 | 24.00 | 0.39 | 0.15 |
| `1.4.1` (`#12`) | 3.33 | 27.00 | 0.86 | 0.75 |
| `1.4.2` (`#13`) | 1.67 | 18.00 | 0.65 | 0.42 |
| `1.5.2` (`#16`) | 2.67 | 27.00 | 0.69 | 0.48 |
| `1.5.3` (`#17`) | 1.33 | 24.00 | 0.39 | 0.15 |
| **Tổng đường găng** | — | — | **$\sigma_{CP} = \sqrt{5.60} = 2.37\text{ ngày}$** | **$\sum V_{D,i} = 5.60$** |

- **Tính chỉ số chuẩn hóa $Z$ ứng với hạn chót `T_mục tiêu = 35 ngày` (`2027-01-09`):**
  $$Z = \frac{T_{\text{mục tiêu}} - D_{CP}}{\sigma_{CP}} = \frac{35 - 35}{2.37} = 0.00 \qquad \Longrightarrow \qquad P(X \le 35) = 50.00\% < 85\%$$
- **Nhận xét & Cảnh báo:** Với hạn chót cứng 35 ngày không có đệm, xác suất đúng hạn chỉ đạt **50.00%** (`< 85%`) — mức rủi ro trễ cao nếu các gói `sigma` lớn (`#10`, `#12`, `#16`) gặp sự cố. Để đạt độ tin cậy $\ge 95\%$ ($Z \ge 1.65$), nhóm cần dự phòng đệm $1.65 \times 2.37 \approx 4\text{ ngày}$ (tức $T = 39\text{ ngày} \Rightarrow Z = 1.69, P = 95.45\%$) **hoặc** chuẩn bị sẵn phương án nén tiến độ **Fast Tracking / Crashing** ở Bước 3 (`03_bieu_do_gantt_va_toi_uu_tien_do.md`).
