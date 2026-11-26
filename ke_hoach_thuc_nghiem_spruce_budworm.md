# Kế hoạch Kiểm thử & Thực nghiệm — Mô hình Sâu róm Vân sam và Rừng Linh sam

> **Cơ sở khoa học:** Hệ động lực học nhanh–chậm Ludwig–Jones–Holling (1978) cho sâu róm ăn lá vân sam (*Choristoneura fumiferana*) và rừng linh sam balsam (*Abies balsamea*).  
> **Đồng bộ báo cáo:** Thiết kế bám sát trực tiếp **7 mục của Mục 2.3 (`2.3.1`–`2.3.7`)** và thống nhất toàn bộ ký hiệu, đơn vị với **Chương 1**, **Mục 2.1** và **Mục 2.2** trong báo cáo.  
> **Mã nguồn thực nghiệm:** [`source/spruce_budworm_simulation.ipynb`](source/spruce_budworm_simulation.ipynb)  
> **Dữ liệu thực địa:** 5 file Excel Dryad ([Royama et al., 2017](https://doi.org/10.5061/dryad.t175g)) tại `source/data/raw/`.

---

## 1. Tra cứu nhanh toàn bộ thực nghiệm trong 30 giây

| Phần | Khớp mục báo cáo | Câu hỏi kiểm tra chính | Đầu ra CSV & Biểu đồ (`source/outputs/` & `data/processed/`) |
| :--- | :---: | :--- | :--- |
| **Phần A** | Nối từ **Mục 2.1** | Code mô hình 1 biến có khớp 4 nghiệm cân bằng, 2 miền hút, điểm Cusp và vòng trễ Hysteresis không? | `equilibria.csv`, `thresholds.csv`, `fig_A2_initial_conditions.png`, `fig_A4_hysteresis.png` |
| **Phần B1** | **`2.3.1` & `2.3.2`** | Hệ 3 biến $(B, S, E)$ và bảng tham số Level II – Level III có khớp các chỉ số dẫn xuất $Q, M, S_{\text{up}}$ không? | `parameters_level2_level3.csv` |
| **Phần B2** | **`2.3.3`** | Vì sao nên dùng `Radau` thay vì `RK45`? Nghiệm có ổn định khi siết chặt dung sai không? | `solver_comparison_233.csv` |
| **Phần B3** | **`2.3.4`** | $B/S, S, E$ biến thiên thế nào khi $M < 0.25$ (sống sót) vs. $M > 0.25$ (sụp đổ) và mốc rừng non? | `timeseries_summary_234.csv`, `fig_234_time_series_BSE.png` |
| **Phần B4** | **`2.3.5`** | Quỹ đạo pha $(S, E)$ có lặp lại chu kỳ ~48 năm và $R(S, E)$ có thực sự cắt cả $R_{\text{up}}$ lẫn $R_{\text{down}}$ không? | `phase_cycle_235.csv`, `fig_235_phase_and_R_cycle.png` |
| **Phần B5** | **`2.3.6` & `2.3.7`** | So sánh 4 kịch bản: Không can thiệp, Phun thuốc diệt sâu, Tỉa thưa nhẹ và Tỉa thưa đủ ngưỡng $u_{S,\text{crit}}$? | `interventions_comparison_237.csv`, `fig_236_interventions_compare.png` |
| **Phần C–D** | Bổ trợ **`2.3.7`** | Dữ liệu thực địa Dryad (5 file Excel, 1981–1993) khớp mô hình ở đâu và chỉ ra hạn chế gì? | `dryad_annual_density.csv`, `dryad_mortality_summary.csv`, `dryad_metrics_comparison.csv`, `fig_C_dryad_field_data.png`, `fig_D_model_vs_dryad.png` |

---

## 2. Cấu trúc thư mục thực tế của phần thực nghiệm

```text
source/
├── spruce_budworm_simulation.ipynb      # Notebook chính: Cells 0–7 (Hình Mục 2.1) + Phần 2–9 (Kiểm thử & 2.3.1–2.3.7)
├── requirements.txt                     # Danh sách thư viện Python
├── data/
│   ├── raw/                             # 5 file Excel gốc từ Dryad (giữ nguyên, không sửa)
│   │   ├── NumericalData_Fig2.xlsx      #   Plot 1 (1981–1989): mật độ sâu non & trứng (larvae/m² branch)
│   │   ├── NumericalData_Fig3.xlsx      #   Plot 2 (1986–1991) & Plot 3 (1988–1993): mật độ sâu non & trứng
│   │   ├── NumericalData_Fig11.xlsx     #   Plot 1 (1981–1988): tỷ lệ sống sót cuối mùa (%)
│   │   ├── NumericalData_Fig12.xlsx     #   Plot 2 & 3 (1986–1993): tỷ lệ sống sót cuối mùa (%)
│   │   └── NumericalData_Fig15.xlsx     #   Plots 1–3 (1985–1992): sống sót sau ký sinh & bệnh dịch (%)
│   └── processed/                       # Dữ liệu sạch do notebook tự sinh
│       ├── dryad_annual_density.csv
│       └── dryad_mortality_summary.csv
└── outputs/
    ├── tables/                          # 8 bảng CSV tổng hợp số liệu kiểm thử & mô phỏng
    └── figures/                         # 7 biểu đồ PNG độ phân giải 200 DPI
```

---

## 3. Chi tiết các hạng mục kiểm thử & thực nghiệm

### Phần A — Kiểm chứng số mô hình 1 biến (Nền tảng từ Mục 2.1)

Phương trình không thứ nguyên khi giữ trạng thái rừng cố định:

$$\frac{d\mu}{d\tau} = f(\mu; R, Q) = R\mu\left(1 - \frac{\mu}{Q}\right) - \frac{\mu^2}{1 + \mu^2}, \qquad \mu = \frac{B}{\alpha}.$$

- **Test A1 (Nghiệm cân bằng & tính ổn định tại $R = 0.5, Q = 10$):**
  - *Cách làm:* Giải đa thức bậc ba, thế ngược từng nghiệm vào $f(\mu^*)$ và tính $f'(\mu^*)$.
  - *Tiêu chí PASS:* Khớp đúng 4 nghiệm $\mu_0 = 0$, $\mu_- \approx 0.6834$ (ổn định), $\mu_c = 2.0000$ (không ổn định), $\mu_+ \approx 7.3166$ (ổn định), với $\max|f(\mu^*)| < 10^{-10}$.
- **Test A2 (Hai miền hút từ 7 mật độ ban đầu):**
  - *Cách làm:* Giải ODE từ $\mu(0) \in \{0.0, 0.2, 1.0, 1.99, 2.01, 3.0, 9.0\}$ trên $\tau \in [0, 200]$.
  - *Tiêu chí PASS:* Mọi quỹ đạo $\mu(0) < 2$ hội tụ về $\mu_-$, mọi quỹ đạo $\mu(0) > 2$ hội tụ về $\mu_+$ với sai số $< 10^{-5}$.
- **Test A3 & A4 (Ngưỡng rẽ nhánh, điểm Cusp & vòng trễ Hysteresis):**
  - *Cách làm:* Tính $(R_{\text{down}}, R_{\text{up}})$ cho $Q \in \{4, 3\sqrt{3}, 10, 50, 301.8\}$; sau đó cố định $Q = 10$, quét chậm $R(\tau)$ tăng từ $0.30 \to 0.65$ rồi giảm về $0.30$.
  - *Tiêu chí PASS:* Tại $Q = 10$ thu được $R_{\text{down}} \approx 0.3840$, $R_{\text{up}} \approx 0.5595$, điểm Cusp $(5.196, 0.6495)$; chiều tăng nhảy lên sau $R_{\text{up}}$ và chiều giảm sụp xuống dưới $R_{\text{down}}$.

---

### Phần B1 — Liên kết hệ nhanh–chậm $(B, S, E)$ & Bảng tham số Level II – Level III (Khớp `2.3.1` & `2.3.2`)

#### 1. Hai phiên bản hệ 3 biến thống nhất với báo cáo
- **Hệ cơ bản có biến điều khiển (Ludwig 1978, công thức 3, 10, 11 — khớp Mục 2.2 & Slide):**

$$\begin{aligned}
\frac{dB}{dt} &= r_B B\left(1 - \frac{B}{K'S}\right) - \beta\frac{B^2}{(\alpha'S)^2 + B^2} - h(t)B, \\
\frac{dS}{dt} &= r_S S\left(1 - \frac{S K_E}{E K_S}\right) - u_S S, \\
\frac{dE}{dt} &= r_E E\left(1 - \frac{E}{K_E}\right) - P\frac{B}{S},
\end{aligned}$$

trong đó $h(t)$ ($\text{year}^{-1}$) là tỷ lệ diệt sâu do phun thuốc, $u_S$ ($\text{year}^{-1}$) là tỷ lệ tỉa thưa diện tích cành. Hệ cơ bản dùng để phân tích ngưỡng sống còn $M = \dfrac{P K'}{r_E K_E} \lessgtr 0.25$ cho một thế hệ rừng; khi $E$ giảm chạm $0.01$ (cây chết), bộ giải dừng bằng sự kiện (event) và ghi nhận **rừng sụp đổ**.

- **Hệ mở rộng nối trực tiếp từ Mục 2.1 (`\eqref{eq:KB_alpha_SE}` & `\eqref{eq:QR_as_functions_of_SE}`):**
  Đặt $f(E) = \dfrac{E^2}{T_E^2 + E^2}$, với $K_B(S,E) = K'S f(E)$, $\alpha(S,E) = \alpha'S f(E)$ và tiêu hao năng lượng $P'\frac{B}{S}f(E)$. Khi đó $Q = K'/\alpha'$ không đổi, còn $R(S, E) = \frac{\alpha' r_B}{\beta} S f(E)$ thay đổi theo cả $S$ và $E$, cho phép mô phỏng liên tục quá trình **sâu tự sụp đổ do cạn tán lá $\to$ rừng tái sinh $\to$ lặp lại chu kỳ**. *(Ghi chú: công thức (20) bản gốc Ludwig giữ $\alpha = \alpha'S$; kiểm tra số cho thấy cả hai biến thể đều cho chu kỳ ~48 năm gần như trùng khớp.)*

#### 2. Bảng tham số Level II và Level III (Ludwig et al., 1978, Bảng 1 & tr. 327)

| Ký hiệu | Ý nghĩa | Đơn vị | Level II (Ước lượng) | Level III (Dùng mô phỏng) |
| :---: | :--- | :---: | :---: | :---: |
| $r_B$ | Tốc độ tăng trưởng nội tại của sâu | $\text{year}^{-1}$ | `1.6` | `1.52` |
| $K'$ | Mật độ sâu tối đa trên mỗi cành | $\text{larvae/branch}$ | `100–300` | `335` *(văn bản tr. 327; Bảng 1 in 355)* |
| $\alpha'$ | Mật độ sâu nửa bão hòa săn mồi theo cành | $\text{larvae/branch}$ | `1–2` | `1.11` |
| $\beta$ | Tốc độ săn mồi cực đại của chim | $\text{larvae/acre/year}$ | `20 000–36 000` | `43 200` |
| $r_S$ | Tốc độ tăng trưởng diện tích cành | $\text{year}^{-1}$ | `0.15` | `0.095` |
| $K_S$ | Diện tích cành tối đa của rừng trưởng thành | $\text{branches/acre}$ | `24 000` | `25 440` |
| $r_E$ | Tốc độ phục hồi năng lượng tán lá | $\text{year}^{-1}$ | `1.0` | `0.92` |
| $K_E$ | Mức năng lượng tán lá tối đa | dimensionless | `1.0` | `1.0` |
| $P$ | Hệ số tiêu hao năng lượng do sâu ăn lá | $\text{larva}^{-1}$ | `0.0015` | `0.00195` |
| $Q$ | $K' / \alpha'$ | dimensionless | `50–300` | `301.8 ≈ 302` |
| $M$ | $P K' / (r_E K_E)$ | dimensionless | `0.15–0.45` | `0.710` |

- **Ngưỡng tới hạn suy ra trực tiếp từ Level III:**
  - $R_{\text{down}} \approx 0.01325$, $R_{\text{up}} \approx 0.50167$.
  - Ngưỡng diện tích cành gây bùng phát: $S_{\text{up}} = \dfrac{R_{\text{up}}\beta}{\alpha' r_B} \approx 12\,845\text{ branches/acre}$ ($\approx 50.5\%\,K_S$).

---

### Phần B2 — Lựa chọn phương pháp giải số & Kiểm chứng bộ giải (Khớp `2.3.3`)

- **Câu hỏi:** Vì sao cần chọn phương pháp giải ẩn `Radau` thay cho `RK45` khi giải hệ nhanh–chậm $(B, S, E)$, và sai số số học có đủ nhỏ không?
- **Cách làm:** Giải cùng một quỹ đạo hệ 3 biến mở rộng ($t \in [0, 60]\text{ year}$) bằng 3 cấu hình:
  1. `RK45` (Runge–Kutta tường minh bậc 4–5, `rtol=1e-7, atol=1e-9`),
  2. `Radau` chuẩn (Runge–Kutta ẩn bậc 5 cho hệ cứng, `rtol=1e-7, atol=1e-9`),
  3. `Radau` chặt (`rtol=1e-9, atol=1e-11`, làm mốc chuẩn tham chiếu).
- **Tiêu chí PASS:** Cả `RK45` và `Radau` chuẩn khớp mốc tham chiếu `Radau` chặt với sai khác tương đối nhỏ ($< 10^{-3}$), và bảng so sánh ghi rõ số lần gọi hàm (`nfev`) cùng thời gian chạy.
- **Đầu ra:** `outputs/tables/solver_comparison_233.csv`.

---

### Phần B3 — Mô phỏng diễn biến $B(t), S(t), E(t)$ theo thời gian (Khớp `2.3.4`)

- **Câu hỏi:** Với cùng phương trình cơ bản, trạng thái rừng tiến hóa thế nào giữa hai miền $M < 0.25$ và $M > 0.25$, và mốc rừng mới tái sinh có khớp chu kỳ ~40 năm của Ludwig (1978, Hình 5) không?
- **Cách làm:** Chạy 3 quỹ đạo:
  1. **Rừng sống sót ($M = 0.20 < 0.25$, $P = 0.00055$, $S_0 = 5\,000$):** Sâu vẫn tăng trưởng nhưng tán lá phục hồi kịp $\implies$ hệ ổn định lâu dài ở $E \approx 0.725$, $S \approx 18\,450\text{ branches/acre}$.
  2. **Rừng sụp đổ — rừng trẻ ($M = 0.71 > 0.25$, $S_0 = 5\,000$):** Vượt ngưỡng $S_{\text{up}}$ rồi bùng phát dữ dội và sụp đổ vào năm `27.5`.
  3. **Rừng sụp đổ — rừng mới tái sinh ($M = 0.71$, $B_0 = 50, S_0 = 1\,500, E_0 = 1.0$):** Lớn dần ~40 năm rồi bùng phát và sụp đổ vào năm `41.8` (khớp sát năm 43 trong Hình 5 của Ludwig).
- **Đầu ra:** `outputs/tables/timeseries_summary_234.csv`, `outputs/figures/fig_234_time_series_BSE.png`.

---

### Phần B4 — Quỹ đạo pha $(S, E)$, Chu kỳ bùng phát & Chuyển trạng thái $R(S, E)$ (Khớp `2.3.5`)

- **Câu hỏi:** Hệ mở rộng khớp Mục 2.1 có tự tạo ra chu kỳ bùng phát – sụp đổ – tái sinh nhiều thập kỷ và tham số $R(S, E)$ có thực sự đi qua cả hai ngưỡng rẽ nhánh $R_{\text{up}}, R_{\text{down}}$ không?
- **Cách làm:** Mô phỏng 130 năm trên hệ mở rộng ($T_E = 0.10, P' = 0.010$), đo chu kỳ giữa các đỉnh, tính chuỗi $R(S, E) = \frac{\alpha' r_B}{\beta} S \frac{E^2}{T_E^2 + E^2}$ và vẽ mặt phẳng pha $(S, E)$ kèm 4 pha chuyển trạng thái.
- **Tiêu chí PASS:**
  - Tái hiện $\ge 2$ chu kỳ hoàn chỉnh (3 đỉnh tại năm `25.4`, `73.4`, `121.3` $\implies$ chu kỳ `48.0 year`), $S > 0$ và $E > 0$ toàn miền.
  - $R(S, E)$ cắt qua **cả hai ngưỡng**: $\min R \approx 0.0105 < R_{\text{down}} = 0.0133$ và $\max R \approx 0.6813 > R_{\text{up}} = 0.5017$.
- **Đầu ra:** `outputs/tables/phase_cycle_235.csv`, `outputs/figures/fig_235_phase_and_R_cycle.png`.

---

### Phần B5 — Kịch bản can thiệp & So sánh hiệu quả – hạn chế (Khớp `2.3.6` & `2.3.7`)

- **Ngưỡng tỉa thưa giải tích:** Để giữ cân bằng diện tích cành $S^* = K_S(1 - u_S/r_S) < S_{\text{up}} \approx 12\,845\text{ branches/acre}$, tốc độ tỉa thưa tối thiểu là:

$$u_{S,\text{crit}} = r_S\left(1 - \frac{S_{\text{up}}}{K_S}\right) = 0.095\left(1 - \frac{12\,845}{25\,440}\right) \approx 0.0470\text{ year}^{-1}\ (\approx 4.7\%/\text{năm}).$$

- **So sánh 4 kịch bản từ cùng điều kiện đầu ($B_0 = 100,\ S_0 = 5\,000,\ E_0 = 0.80$, Level III $M = 0.71$):**
  1. **Không can thiệp ($h = 0,\ u_S = 0$):** Sụp đổ vào năm `27.5`.
  2. **Phun thuốc diệt sâu ($h = 1.1\text{ year}^{-1}$ trong năm 24–44, $u_S = 0$):** Kìm sâu suốt 20 năm nhưng làm $S$ phình to lên `19 697 branches/acre`; ngay khi ngừng phun năm 44, dịch bùng mạnh hơn và sụp đổ vào năm `46.7` (**nghịch lý phun thuốc**).
  3. **Tỉa thưa nhẹ chưa đủ ngưỡng ($h = 0,\ u_S = 0.030\text{ year}^{-1} < u_{S,\text{crit}}$):** Chỉ trì hoãn sụp đổ sang năm `45.1`.
  4. **Tỉa thưa chủ động đủ ngưỡng ($h = 0,\ u_S = 0.050\text{ year}^{-1} > u_{S,\text{crit}}$):** Giữ ổn định $S^* \approx 11\,586 < S_{\text{up}}$, chim săn mồi tự nhiên giữ sâu ở mức tiềm ẩn `0.70 larvae/branch`, năng lượng tán lá $E \approx 0.999$, **rừng sống khỏe bền vững không cần hóa chất**.
- **Đầu ra:** `outputs/tables/interventions_comparison_237.csv`, `outputs/figures/fig_236_interventions_compare.png`.

---

### Phần C–D — Làm sạch & Đối chiếu 5 file dữ liệu thực địa Dryad (Bổ trợ `2.3.7`)

- **Làm sạch dữ liệu (`source/data/raw/` $\to$ `source/data/processed/`):**
  - Trích xuất mật độ đỉnh sâu non sau ngủ đông (`larvae/m² branch`) từng năm tách biệt hoàn toàn với trứng từ `NumericalData_Fig2.xlsx` (Plot 1: 1981–1989) và `NumericalData_Fig3.xlsx` (Plot 2: 1986–1991; Plot 3: 1988–1993).
  - Trích xuất tỷ lệ sống sót cuối mùa tổng thể (`Fig11, Fig12`) và sống sót sau ký sinh trùng / bệnh dịch (`Fig15`).
- **Quy đổi đơn vị minh bạch & đối chiếu:**
  - Theo chú thích trang 326 của **Ludwig et al. (1978)**: $1\text{ cành chuẩn} \approx 10\text{ ft}^2 \approx 0.929\text{ m}^2$ bề mặt cành $\implies D_{\text{model}} = (B/S)/0.929$.
  - **Điểm khớp:** Mặt bằng đỉnh cân bằng $K'/0.929 \approx 361\text{ larvae/m}^2$ khớp rất sát mặt bằng dịch thực tế ở Plot 1 (`329–452`), Plot 2 (`204`) và Plot 3 (`215–348`); cả 3 Plot đều sụp đổ đột ngột $> 98\%$ về $< 5\text{ larvae/m}^2$.
  - **Hạn chế trung thực của mô hình:** Dữ liệu `Fig15` cho thấy vào các năm dịch sụp đổ, ký sinh trùng giết tới **74%–93.5%** quần thể sâu — tức ngoài thực tế, ký sinh trùng và bệnh dịch đóng vai trò rất quan trọng bên cạnh cơ chế chim săn mồi và cạn tán lá của hệ 3 biến; ngoài ra dữ liệu Dryad chỉ phủ pha đỉnh–suy giảm (6–9 năm/Plot) và không đo kèm $S(t), E(t)$.
- **Đầu ra:** `data/processed/dryad_annual_density.csv`, `data/processed/dryad_mortality_summary.csv`, `outputs/tables/dryad_metrics_comparison.csv`, `outputs/figures/fig_C_dryad_field_data.png`, `outputs/figures/fig_D_model_vs_dryad.png`.

---

## 4. Cách chạy lại toàn bộ kiểm thử trong 3 bước

1. Mở [`source/spruce_budworm_simulation.ipynb`](source/spruce_budworm_simulation.ipynb).
2. Chọn kernel Python của dự án: **`.venv/bin/python`**.
3. Nhấn **Run All** — toàn bộ các ô chạy nối tiếp trong ~10 giây, tự động xuất đủ 2 file dữ liệu sạch, 8 bảng CSV, 7 biểu đồ PNG và in bảng **Checklist PASS/FAIL** ở cuối notebook.
