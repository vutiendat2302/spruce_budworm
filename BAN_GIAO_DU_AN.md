# Tài liệu Bàn giao Dự án — Báo cáo Mô hình Toán Ứng dụng

> **Ngày cập nhật:** 26/11/2026  
> **Thư mục dự án:** `/home/vutienndat2302/Documents/mhtud`  
> **Trạng thái tổng thể:** Đã hoàn thiện hạ tầng LaTeX, bộ khung báo cáo 3 chương, trang bìa, tài liệu tham khảo và **hoàn thành 100% phần việc của Vũ Tiến Đạt (Chương 1 + Mục 2.1 + toàn bộ hình ảnh/đồ thị)**. Các phần còn lại (`Mục 2.2`, `Mục 2.3`, `Chương 3`, và mã nguồn mô phỏng trong `source/`) đã có sẵn khung mục lục để tiếp tục triển khai.

---

## 1. Bối cảnh và Thông tin chung của Dự án

- **Đơn vị:** Trường Đại học Khoa học Tự nhiên (ĐHQGHN) — Khoa Toán - Cơ - Tin học.
- **Tên đề tài:** *Phân tích định tính hệ thống bùng phát dịch côn trùng, sử dụng hệ thống sâu róm ăn lá vân sam và rừng linh sam balsam*.
- **Cơ sở khoa học:** Dựa trên công trình kinh điển của **Ludwig, D., Jones, D. D., & Holling, C. S. (1978)** — *"Qualitative Analysis of Insect Outbreak Systems: The Spruce Budworm and Forest"*, *Journal of Animal Ecology*, 47(1), 315–332 (file gốc lưu tại `docs/ludwig.pdf`).
- **Thành viên thực hiện & Phân công:**

| STT | Sinh viên thực hiện | Mã sinh viên | Phạm vi phụ trách trong báo cáo | Trạng thái |
| :-: | :--- | :---: | :--- | :---: |
| 1 | **Vũ Tiến Đạt** | `23000111` | **Chương 1** (`1.1`–`1.3`) & **Chương 2 – Mục 2.1** (`2.1.1`–`2.1.7`) | ✅ Hoàn thành |
| 2 | **Lê Thành Công** | `23000100` | **Chương 2 – Mục 2.2** (`2.2.1`–`2.2.6`): Hệ động lực rừng $(S, E)$ | ⏳ Chưa viết nội dung |
| 3 | **Phạm Thu Huyền** | `23000126` | **Chương 2 – Mục 2.3** (`2.3.1`–`2.3.7`): Mô phỏng số & kịch bản can thiệp | ⏳ Chưa viết nội dung |
| — | **Cả nhóm** | — | **Chương 3** (`3.1`–`3.3`): Kết luận, đánh giá mô hình & hướng mở rộng | ⏳ Chờ hoàn thành 2.2 & 2.3 |

---

## 2. Cấu trúc Thư mục Dự án Hiện tại

```text
mhtud/
├── .gitignore                              # Chặn file rác LaTeX, build/, Python/C++/MATLAB, IDE, OS
├── HUONG_DAN_CHAY_LATEX.md                 # Hướng dẫn cài đặt TeX Live, VS Code & biên dịch LaTeX
├── BAN_GIAO_DU_AN.md                       # File bàn giao hiện tại
├── docs/                                   # Tài liệu tham khảo gốc (PDF)
│   ├── ludwig.pdf                          # Bài báo gốc Ludwig–Jones–Holling (1978)
│   ├── CookeRegniere2025.pdf
│   ├── Sturtevantetal2015.pdf
│   ├── The_Spruce_Budworm_and_Forest_A_Qualitative_Compar.pdf
│   ├── spruce_budworm.pdf
│   └── fd_wms_tordeuse_bourgeons_epinette.pdf
├── report/                                 # Mã nguồn LaTeX của Báo cáo (trọng tâm)
│   ├── main.tex                            # File gốc: cấu hình, trang bìa, mục lục, ghép các chương
│   ├── reference.bib                       # Cơ sở dữ liệu tài liệu tham khảo chuẩn (BibLaTeX/Biber)
│   ├── reference.tex                       # Gọi lệnh in mục Tài liệu tham khảo
│   ├── build/                              # Thư mục đầu ra tự động (chứa main.pdf và các file tạm)
│   │   └── main.pdf                        # File PDF mới nhất đã biên dịch thành công (~2.68 MB)
│   ├── chapters/                           # Tách riêng từng phần để 3 thành viên làm không xung đột
│   │   ├── chap1_tong_quan.tex             # [Đạt] Chương 1 — Đã hoàn thành (204 dòng)
│   │   ├── chap2_1_quan_the_sau.tex        # [Đạt] Mục 2.1 — Đã hoàn thành (413 dòng)
│   │   ├── chap2_2_he_rung.tex             # [Công] Mục 2.2 — Đã dựng khung + ghi chú dàn ý
│   │   ├── chap2_3_mo_phong.tex            # [Huyền] Mục 2.3 — Đã dựng khung + ghi chú dàn ý
│   │   └── chap3_ket_luan.tex              # [Nhóm] Chương 3 — Đã dựng khung + ghi chú dàn ý
│   └── pictures/                           # Ảnh báo cáo chia rõ theo phần (tiếng Anh)
│       ├── logo_hus.png                    # Logo ĐHKHTN trên trang bìa
│       ├── background/                     # Ảnh Chương 1 (Bối cảnh)
│       │   ├── forest_impact.jpeg
│       │   ├── forest_defoliation.jpeg
│       │   ├── spruce_budworm_larva.jpeg
│       │   └── ecological_interaction.png  # Sơ đồ 3 mắt xích (tự render 300 DPI)
│       └── qualitative_analysis/           # Ảnh Mục 2.1 (Phân tích định tính)
│           ├── holling_type3_response.png  # Đồ thị Holling loại III (tự render 300 DPI)
│           ├── fig1_equilibria.png         # Giao điểm xác định 3 nghiệm cân bằng
│           ├── fig2_cusp_plane.jpeg        # Mặt phẳng tham số (Q, R) & điểm chóp Cusp
│           └── fig3_hysteresis_loop.png    # Đường cong chữ S & vòng trễ Hysteresis (tự render 300 DPI)
├── slide/                                  # Mã nguồn LaTeX Beamer của Slide thuyết trình
│   ├── main.tex                            # Đã chuyển sang pdflatex, đồng bộ thứ tự SV & ngày 19/11/2026
│   ├── introduction.tex, step1.tex .. step5.tex, reference.tex
│   └── images/                             # Ảnh gốc của slide
└── source/                                 # Thư mục lưu code mô phỏng số (hiện đang trống)
```

---

## 3. Những gì Đã Hoàn thành Chi tiết

### 3.1. Hạ tầng biên dịch & Cấu hình VS Code
- **Trình biên dịch:** Đã cài đặt đầy đủ `TeX Live 2025/Debian` (`pdflatex`, `latexmk` 4.87, `biber` 2.21) và thống nhất chuyển toàn bộ cả `report/` lẫn `slide/` sang **`pdflatex`** (bỏ hoàn toàn `xelatex`).
- **Cấu hình VS Code (`~/.config/Code/User/settings.json`):**
  - Đã cấu hình extension `james-yu.latex-workshop` chạy mặc định `latexmk -pdf`, kèm recipe `pdflatex -> biber -> pdflatex*2` và `pdflatex`.
  - Đã thiết lập `"latex-workshop.latex.outDir": "%DIR%/build"` để gom toàn bộ file rác (`.aux`, `.log`, `.bbl`, `.bcf`, `.toc`, `.synctex.gz`...) và `main.pdf` vào riêng thư mục `build/`.
  - Bật tự động build khi lưu (`onSave`) và xem PDF trực tiếp trong tab VS Code (`Ctrl + Alt + V`).
- **Tài liệu vận hành & Git:** Đã tạo `HUONG_DAN_CHAY_LATEX.md` và `.gitignore` đầy đủ cho LaTeX + Python/C++/MATLAB/R + IDE/OS.

### 3.2. Khung báo cáo, Trang bìa & Tài liệu tham khảo (`report/main.tex`, `reference.bib`)
- **Trang bìa (`report/main.tex`):**
  - Đổi tiêu đề loại báo cáo thành **`BÁO CÁO`**, cập nhật tên đề tài chuẩn và ngắt thành 4 dòng cân xứng.
  - Sửa lỗi lệch khung và tràn lề bằng `\newgeometry{top=2.6cm, bottom=2.6cm, left=2.8cm, right=2.8cm}` kết hợp khung TikZ đối xứng `2.0cm`.
  - Cập nhật bảng sinh viên đúng thứ tự: **Vũ Tiến Đạt (`23000111`)**, **Lê Thành Công (`23000100`)**, **Phạm Thu Huyền (`23000126`)**, ngày **`Hà Nội, 19/11/2026`**.
  - Bỏ chữ `Nhóm 2` khỏi header bên phải.
- **Cấu trúc mục lục:** Định dạng đánh số học thuật (`Chương 1.`, `1.1.`, `2.1.1.`), ẩn số trang toàn bộ phần Mục lục và bắt đầu đánh số trang `1` từ Chương 1.
- **Tài liệu tham khảo (`report/reference.bib`):** Đã thay thế toàn bộ nguồn cũ không liên quan bằng 5 nguồn chuẩn của đề tài: `Ludwig1978`, `Morris1963`, `Holling1973`, `Strogatz2015`, `NRCanBudworm`.

### 3.3. Nội dung chuyên môn đã hoàn thành (Phần của Vũ Tiến Đạt)

1. **Chương 1 — Tổng quan và cơ sở mô hình (`report/chapters/chap1_tong_quan.tex`):**
   - `1.1. Bối cảnh và vấn đề nghiên cứu`: Hệ sinh thái rừng lá kim Bắc Mỹ, sâu *Choristoneura fumiferana*, cây chủ *Abies balsamea*, giai đoạn tiềm ẩn vs. bùng phát (50 triệu ha năm 1975), so sánh tiếp cận thực nghiệm (Morris, 1963) và mô phỏng 78 biến của Jones. Kèm **Hình 1.1** (ghép 3 ảnh thực tế).
   - `1.2. Mục tiêu và phạm vi nghiên cứu`: 4 mục tiêu trọng tâm và **Bảng 1.1** (Khung phương pháp luận 3 cấp độ thông tin Level I – II – III).
   - `1.3. Giới thiệu mô hình Ludwig–Jones–Holling (1978)`: Cơ chế tương tác 3 mắt xích (**Hình 1.2** tự render 300 DPI), 5 giả thiết cốt lõi, phân tách thang thời gian nhanh–chậm (**Bảng 1.2** & **Hình 1.3** biểu đồ TikZ) và ý nghĩa phương pháp xấp xỉ tựa dừng.

2. **Chương 2 – Mục 2.1 — Phân tích định tính động lực quần thể sâu (`report/chapters/chap2_1_quan_the_sau.tex`):**
   - `2.1.1`: Thiết lập phương trình vi phân $\dfrac{dB}{dt} = r_B B\left(1 - \dfrac{B}{K_B}\right) - \beta \dfrac{B^2}{\alpha^2 + B^2}$.
   - `2.1.2`: Giải thích biến, tham số (**Bảng 2.1**) và 3 miền mật độ của hàm săn mồi Holling loại III (**Bảng 2.2** & **Hình 2.1** tự render 300 DPI).
   - `2.1.3`: Không thứ nguyên hóa theo $\mu = B/\alpha$, $\tau = \frac{\beta}{\alpha}t$, gom từ 4 tham số về 2 tham số $R = \frac{\alpha r_B}{\beta}$ và $Q = \frac{K_B}{\alpha}$.
   - `2.1.4`: Biện luận điểm cân bằng $B_0 = 0$ và nghiệm dương $R(1 - \mu/Q) = \frac{\mu}{1+\mu^2}$ (đa thức bậc 3 & phương pháp giao điểm hình học, **Hình 2.2**).
   - `2.1.5`: Chứng minh tính ổn định bằng $f'(\mu^*)$ cho cả 4 điểm cân bằng $B_0, B_-, B_c, B_+$ (**Bảng 2.3**).
   - `2.1.6`: Giải hệ điều kiện tiếp xúc tìm phương trình tham số đường rẽ nhánh Saddle-node $R(\mu) = \frac{2\mu^3}{(1+\mu^2)^2}$, $Q(\mu) = \frac{2\mu^3}{\mu^2 - 1}$ ($\mu > 1$), tọa độ chính xác điểm chóp Cusp $(3\sqrt{3}, \frac{3\sqrt{3}}{8}) \approx (5.196, 0.6495)$ (**Hình 2.3**), và phân tích vòng trễ Hysteresis (**Hình 2.4** tự render 300 DPI).
   - `2.1.7`: Cầu nối sang biến chậm qua $K_B(S,E), \alpha(S,E) \implies Q = K'/\alpha' \approx 302 \gg 3\sqrt{3}$ không đổi và $R(S,E) \propto S$, giải thích trọn vẹn 4 pha của chu kỳ bùng phát – sụp đổ.

---

## 4. Quy ước Ký hiệu Toán học Thống nhất cho Cả nhóm

Để phần `2.2` (Công) và `2.3` (Huyền) khớp 100% với `2.1` (Đạt) và `slide/`, cả nhóm cần giữ nguyên bộ ký hiệu sau:

- **Biến trạng thái:** $B(t)$ (mật độ sâu), $S(t)$ (tổng diện tích bề mặt cành của rừng), $E(t) \in [0, 1]$ (mức dự trữ năng lượng của tán cây).
- **Liên hệ tham số nhanh–chậm:**
  $$K_B(S, E) = K' S \frac{E^2}{T_E^2 + E^2}, \qquad \alpha(S, E) = \alpha' S \frac{E^2}{T_E^2 + E^2}$$
  $$\mu = \frac{B}{\alpha}, \qquad Q = \frac{K_B}{\alpha} = \frac{K'}{\alpha'}, \qquad R = \frac{\alpha r_B}{\beta} = \frac{\alpha' r_B}{\beta} S \frac{E^2}{T_E^2 + E^2}$$
- **Hệ phương trình biến chậm của rừng (theo `slide/step3.tex`, `step4.tex`):**
  $$\frac{dS}{dt} = r_S S\left(1 - \frac{S}{K_S}\frac{K_E}{E}\right), \qquad \frac{dE}{dt} = r_E E\left(1 - \frac{E}{K_E}\right) - P \frac{B}{S}$$
- **Tham số phân vùng kịch bản (theo `slide/step5.tex`):** $M = \dfrac{P K'}{r_E K_E}$ với ngưỡng tới hạn $M = 0.25$ (Kịch bản 1: $M < 0.25$ rừng sống sót; Kịch bản 2: $M > 0.25$ rừng sụp đổ; Kịch bản 3: can thiệp phun thuốc diệt sâu).

---

## 5. Công việc Còn lại (Đang làm đến đâu & Bước tiếp theo)

| Hạng mục | File liên quan | Công việc cần làm tiếp |
| :--- | :--- | :--- |
| **1. Viết Mục 2.2 (Công)** | `report/chapters/chap2_2_he_rung.tex` | Điền nội dung chi tiết cho `2.2.1`–`2.2.6`: thiết lập ODE cho $S, E$, tìm đường đẳng trị (nullclines), xây dựng ma trận Jacobi, xét giá trị riêng và chèn ảnh mặt phẳng pha rừng (`pictures/forest_dynamics/`). |
| **2. Viết Mục 2.3 & Code mô phỏng (Huyền)** | `report/chapters/chap2_3_mo_phong.tex`, `source/` | Lưu code mô phỏng Python/MATLAB vào `source/`; điền nội dung `2.3.1`–`2.3.7` gồm hệ ghép nối $(B, S, E)$, bảng tham số Level II & III, đồ thị thời gian, quỹ đạo pha và so sánh 3 kịch bản (không can thiệp / $M \lessgtr 0.25$, tỉa thưa rừng, phun thuốc diệt sâu). |
| **3. Viết Chương 3 (Cả nhóm)** | `report/chapters/chap3_ket_luan.tex` | Hoàn thiện `3.1` (Tổng kết), `3.2` (Đánh giá ưu/nhược điểm, giả thiết đơn giản hóa, hạn chế dữ liệu) và `3.3` (Hướng mở rộng: khí hậu, PDE không gian, điều khiển tối ưu). |
| **4. Hoàn thiện xuất bản cuối** | `report/main.tex` | Mở lại `\listoffigures`, `\listoftables` (và thêm `thanks.tex`, `symbols.tex`, `abstract.tex` nếu muốn); kiểm tra lại toàn bộ trích dẫn chéo và lỗi tràn lề trước khi nộp PDF. |
| **5. Kiểm tra Slide (tùy chọn)** | `slide/main.tex`, `slide/step4.tex`, `slide/step5.tex` | Lưu ý: hiện `slide/main.tex` build bị thiếu file `slide/step5/5_1.tex` và ảnh `slide/images/fig4_forest_many_budworm.png` — cần bổ sung nếu muốn biên dịch lại slide hoàn chỉnh. |
| **6. Khởi tạo Git (khuyến nghị)** | `.gitignore` | Thư mục hiện chưa phải Git repo (`git init` chưa chạy). Có thể chạy `git init` để quản lý lịch sử và chia sẻ dễ dàng giữa 3 thành viên. |

---

## 6. Cách Mở lại và Tiếp tục Biên dịch nhanh

1. Mở thư mục `/home/vutienndat2302/Documents/mhtud` bằng VS Code.
2. Mở file `report/main.tex`.
3. Nhấn **`Ctrl + Alt + B`** (hoặc bấm nút **Play xanh lá**) để biên dịch ra `report/build/main.pdf`.
4. Nhấn **`Ctrl + Alt + V`** để xem PDF ngay bên cạnh code (giữ `Ctrl + Click` trên PDF để nhảy về dòng code `.tex` tương ứng).
