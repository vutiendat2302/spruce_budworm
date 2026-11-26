# Tài liệu kỹ thuật thư mục thực nghiệm (`source/`)

Thư mục `source/` chứa toàn bộ mã nguồn tính toán, dữ liệu thực địa gốc, dữ liệu đã làm sạch, các bảng định lượng và hệ thống biểu đồ phục vụ nghiên cứu hệ động lực **sâu róm ăn lá vân sam (*Choristoneura fumiferana*) – rừng linh sam balsam (*Abies balsamea*)** dựa trên mô hình **Ludwig, Jones & Holling (1978)** và bộ dữ liệu thực địa **Dryad** của **Royama et al. (2017)**.

---

## 1. Kiến trúc thư mục và danh mục tệp

```text
source/
├── README.md                                       # Tài liệu giải thích chi tiết cấu trúc, dữ liệu và kết quả
├── requirements.txt                                # Danh sách thư viện Python và phiên bản cố định
├── spruce_budworm_simulation.ipynb                 # Notebook chính: phân tích định tính, mô phỏng ODE, quản lý và kiểm chứng
├── data/
│   ├── raw/                                        # 5 bộ dữ liệu Excel nguyên bản từ Dryad (không chỉnh sửa tay)
│   │   ├── NumericalData_Fig2.xlsx                 # Chuỗi từ sâu non sau ngủ đông đến vỏ nhộng và mật độ trứng theo ngày — Plot 1 (1981–1989)
│   │   ├── NumericalData_Fig3.xlsx                 # Chuỗi từ sâu non sau ngủ đông đến vỏ nhộng và mật độ trứng theo ngày — Plot 2 (1986–1991) & Plot 3 (1988–1993)
│   │   ├── NumericalData_Fig11.xlsx                # Đường cong sống sót tích lũy cuối mùa — Plot 1 (1981–1988)
│   │   ├── NumericalData_Fig12.xlsx                # Đường cong sống sót tích lũy cuối mùa — Plot 2 (1986–1988) & Plot 3 (1988–1993)
│   │   └── NumericalData_Fig15.xlsx                # Sống sót tách riêng theo tác nhân ký sinh & bệnh tật — Plot 1, 2, 3
│   └── processed/                                  # Dữ liệu thực địa sạch chuẩn hóa dạng bảng phẳng (CSV, 4 chữ số thập phân)
│       ├── dryad_annual_density.csv                # Chuỗi mật độ đỉnh sâu non & trứng theo năm (21 bản ghi)
│       └── dryad_mortality_summary.csv             # Tỷ lệ sống sót cuối mùa và mức tử vong do ký sinh/bệnh tật (17 bản ghi)
└── outputs/
    ├── tables/                                     # 8 bảng kết quả kiểm định và mô phỏng (CSV, 4 chữ số thập phân)
    │   ├── equilibria_stability.csv                # 4 nghiệm cân bằng, phần dư và đạo hàm ổn định tại R = 0.5000, Q = 10.0000
    │   ├── bifurcation_thresholds.csv              # Ngưỡng rẽ nhánh R_down, R_up và độ rộng vòng trễ theo Q
    │   ├── model_parameters.csv                    # Bộ tham số sinh học Level II và Level III của hệ (B, S, E)
    │   ├── ode_solver_benchmark.csv                # Đối chuẩn tốc độ và sai số giữa RK45 và Radau trên hệ cứng
    │   ├── forest_regime_summary.csv               # Tóm tắt 3 kịch bản động lực quanh ngưỡng phân vùng M = 0.2500
    │   ├── outbreak_cycle_trajectory.csv           # Chuỗi thời gian 130 năm của chu kỳ bùng phát lặp lại (1301 dòng)
    │   ├── management_scenarios_summary.csv        # So sánh định lượng 4 kịch bản quản lý rừng và kiểm soát dịch
    │   └── dryad_validation_metrics.csv            # Các chỉ số sai số đối chiếu giữa mô hình và 3 lô rừng thực địa Dryad
    └── figures/                                    # 7 biểu đồ thực nghiệm chuẩn xuất bản (PNG 300 DPI, 100% tiếng Anh khoa học)
        ├── basins_of_attraction.png                # Hội tụ hai miền hút từ 7 điều kiện đầu quanh ngưỡng phân tách
        ├── numerical_hysteresis_loop.png           # Vòng trễ động lực khi quét chậm tham số điều khiển R
        ├── forest_budworm_time_series.png          # Diễn biến chuỗi thời gian B/S, S và E quanh ngưỡng M = 0.2500
        ├── outbreak_cycle_phase_portrait.png       # Chu kỳ bùng phát lặp lại, các mốc cắt ngưỡng R và quỹ đạo (S, E)
        ├── management_scenarios_comparison.png     # Đối chiếu trực quan 4 chiến lược phun thuốc và tỉa thưa rừng
        ├── dryad_field_observations.png            # Chuỗi mật độ thực địa và áp lực tử vong do ký sinh (Dryad)
        └── model_vs_dryad_validation.png           # So sánh quy mô đỉnh dịch và hình dạng pha sụp đổ mô hình vs. thực địa
```

---

## 2. Quy ước khi đọc kết quả

- Số thực hiển thị với bốn chữ số sau dấu thập phân. Số khác 0 quá nhỏ dùng dạng `e`. Năm quan trắc và số lần đếm giữ kiểu số nguyên.
- Hệ sâu–rừng dùng `Radau` với `rtol=1e-7` và `atol=1e-9` trong các kịch bản chuẩn. Bảng đối chuẩn đo độ lệch so với một lần chạy tham chiếu và ghi thời gian của lần chạy hiện tại.
- Bảy hình thực nghiệm dùng nhãn tiếng Anh và xuất PNG 300 DPI. Mỗi hình đi cùng phần giải thích bằng tiếng Việt trong notebook.

## 3. Cài đặt môi trường và cách tái tạo toàn bộ kết quả

### Thư viện phụ thuộc (`requirements.txt`)

| Gói Python | Phiên bản | Vai trò trong thực nghiệm |
| :--- | :---: | :--- |
| `numpy` | `2.5.5` | Tính toán đại số, tìm nghiệm đa thức cân bằng/rẽ nhánh và xử lý mảng số học |
| `scipy` | `1.18.1` | Tích phân số ODE (`solve_ivp` với `RK45` và `Radau`), bắt sự kiện sụp đổ rừng |
| `pandas` | `3.1.1` | Làm sạch bảng dữ liệu Dryad, định dạng 4 chữ số thập phân và xuất CSV |
| `matplotlib` | `3.11.2` | Vẽ hình định tính và xuất 7 biểu đồ thực nghiệm 300 DPI |
| `openpyxl` | `3.1.5` | Đọc trực tiếp 5 tệp Excel gốc `.xlsx` trong `data/raw/` |
| `ipykernel` | `7.4.0` | Kết nối nhân thực thi Python `.venv` cho Jupyter Notebook |

### Quy trình chạy lại từ đầu

Dự án đã được chạy với Python 3.14.4. Từ thư mục gốc `spruce_budworm/`:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r source/requirements.txt
```

Sau đó mở [`spruce_budworm_simulation.ipynb`](spruce_budworm_simulation.ipynb), chọn kernel `.venv` và chọn **Run All**. Notebook tự nhận diện thư mục `source/` dù chạy từ thư mục gốc hay bên trong `source/`, giữ nguyên 3 hình vẽ định tính mở đầu (Hình 2.1–2.3) hiển thị trực tiếp trong notebook, đồng thời tự động đọc `data/raw/` và tái tạo toàn bộ 2 tệp trong `data/processed/`, 8 bảng trong `outputs/tables/` và 7 biểu đồ thực nghiệm trong `outputs/figures/`, in bảng tổng hợp tiêu chí ở mục 2.10.

---

## 4. Cấu trúc notebook `spruce_budworm_simulation.ipynb`

Notebook mở đầu bằng ba hình định tính của báo cáo. Phần thực nghiệm đi từ kiểm tra mô hình một biến đến mô phỏng hệ sâu–rừng và đối chiếu Dryad. Phần giải thích đi cùng bảng và hình để người đọc có thể lần theo từng kết quả.

| Phần | Nội dung | Bảng CSV sinh ra | Biểu đồ PNG sinh ra |
| :---: | :--- | :--- | :--- |
| **1** | Hình vẽ định tính gốc (Hình 2.1, Hình 2.2, Hình 2.3 — hiển thị trực tiếp trong notebook) | — | — |
| **2.1** | Thiết lập môi trường thực nghiệm, hàm làm tròn 4 chữ số thập phân và hàm lõi mô hình 1 biến | — | — |
| **2.2** | Kiểm định nghiệm cân bằng, tính ổn định và phân tách hai miền hút | `equilibria_stability.csv` | `basins_of_attraction.png` |
| **2.3** | Phân tích ngưỡng rẽ nhánh theo $Q$ và mô phỏng vòng trễ động lực khi quét $R$ | `bifurcation_thresholds.csv` | `numerical_hysteresis_loop.png` |
| **2.4** | Thiết lập hệ nhanh–chậm $(B, S, E)$, tham số Level II–III và các ngưỡng dẫn xuất | `model_parameters.csv` | — |
| **2.5** | So sánh hai bộ giải với cùng nghiệm tham chiếu (`RK45` vs. `Radau`) | `ode_solver_benchmark.csv` | — |
| **2.6** | Mô phỏng chuỗi thời gian mật độ sâu và trạng thái rừng quanh ngưỡng $M = 0.2500$ | `forest_regime_summary.csv` | `forest_budworm_time_series.png` |
| **2.7** | Đo khoảng cách giữa các đỉnh dịch trong 130 năm và theo dõi quỹ đạo $(S, E)$ | `outbreak_cycle_trajectory.csv` | `outbreak_cycle_phase_portrait.png` |
| **2.8** | So sánh hiệu quả 4 kịch bản can thiệp quản lý dịch (phun thuốc & tỉa thưa) | `management_scenarios_summary.csv` | `management_scenarios_comparison.png` |
| **2.9.1** | Tiền xử lý 5 bộ dữ liệu thực địa Dryad và phân tích áp lực tử vong | `dryad_annual_density.csv`, `dryad_mortality_summary.csv` | `dryad_field_observations.png` |
| **2.9.2** | Đối chiếu quy mô đỉnh dịch và hình dạng pha sụp đổ mô hình vs. thực địa | `dryad_validation_metrics.csv` | `model_vs_dryad_validation.png` |
| **2.10** | Tổng hợp số phép thử đạt tiêu chí, vị trí tệp đầu ra và kết luận mô hình | — | — |

---

## 5. Giải thích chi tiết thư mục `data/`

### 5.1. Dữ liệu gốc (`data/raw/`)

Nguồn: bộ dữ liệu thực địa kéo dài 14 năm tại tỉnh New Brunswick, Canada do **Royama et al. (2017)** công bố trên kho lưu trữ Dryad (`DOI: 10.5061/dryad.t175g`). Nguyên tắc tổ chức là **chỉ đọc**, không chỉnh sửa thủ công trực tiếp trên tệp Excel gốc để đảm bảo khả năng tái lập hoàn toàn.

| Tên tệp | Phạm vi dữ liệu | Nội dung đo đạc chính |
| :--- | :--- | :--- |
| `NumericalData_Fig2.xlsx` | Plot 1 (`1981–1989`) | Mật độ sâu non sau ngủ đông và mật độ trứng đo theo từng ngày Julian trong mùa sinh trưởng (`larvae/m^2 branch`) |
| `NumericalData_Fig3.xlsx` | Plot 2 (`1986–1991`), Plot 3 (`1988–1993`) | Mật độ sâu non và trứng theo ngày Julian tại hai lô rừng bổ sung phục vụ kiểm chứng pha sụp đổ |
| `NumericalData_Fig11.xlsx` | Plot 1 (`1981–1988`) | Đường cong tỷ lệ sống sót tổng tích lũy (`%`) từ giai đoạn sâu non đến cuối mùa |
| `NumericalData_Fig12.xlsx` | Plot 2 (`1986–1988`), Plot 3 (`1988–1993`) | Đường cong tỷ lệ sống sót tổng tích lũy (`%`) tại Plot 2 và Plot 3 |
| `NumericalData_Fig15.xlsx` | Plot 1, 2, 3 (`1985–1992`) | Tỷ lệ sống sót tách biệt dưới tác động của ký sinh (*parasitism*) và bệnh tật (*disease*) |

### 5.2. Dữ liệu đã làm sạch (`data/processed/`)

Thư mục `data/processed/` lưu các bảng CSV phẳng đã qua tiền xử lý tự động từ `data/raw/` (tách đúng bảng tiêu đề đa tầng, loại bỏ ô trống/thiếu dữ liệu, chuẩn hóa tên cột tiếng Anh, gộp khóa `(plot, year)` và làm tròn 4 chữ số thập phân).

#### `dryad_annual_density.csv` (21 bản ghi)

Tổng hợp chuỗi mật độ theo năm cho 3 lô rừng: Plot 1 (9 năm: `1981–1989`), Plot 2 (6 năm: `1986–1991`), Plot 3 (6 năm: `1988–1993`).

| Cột | Kiểu / Đơn vị | Ý nghĩa |
| :--- | :--- | :--- |
| `plot` | Chuỗi | Mã lô rừng quan trắc (`Plot 1`, `Plot 2`, `Plot 3`) |
| `year` | Số nguyên | Năm quan trắc |
| `n_samples` | Số nguyên | Số mốc ngày có ghi giá trị mật độ trong năm |
| `peak_day` | Số nguyên (ngày Julian) | Ngày trong năm đạt mật độ sâu non cực đại (tập trung trong khoảng `137–167`, tức giữa tháng 5 đến giữa tháng 6) |
| `peak_larvae_m2` | `larvae/m^2 branch` | Mật độ cực đại đã ghi trong năm của chuỗi từ sâu non sau ngủ đông đến vỏ nhộng |
| `top3_mean_m2` | `larvae/m^2 branch` | Trung bình tối đa ba giá trị mật độ cao nhất trong năm |
| `median_larvae_m2` | `larvae/m^2 branch` | Trung vị mật độ sâu non trong mùa |
| `peak_eggs_m2` | `eggs/m^2 branch` | Mật độ trứng cực đại đo được trong năm |
| `unit` | Chuỗi | Đơn vị mật độ chuẩn (`larvae/m^2 branch`) |
| `source_file` | Chuỗi | Tên tệp Excel nguồn gốc trong `data/raw/` |

**Các mốc định lượng nổi bật:**
- **Plot 1:** Đạt đỉnh **`993.3800 larvae/m^2 branch`** (trứng đỉnh `8523.8300`) năm 1985, rồi rơi xuống **`2.9600`** năm 1989 (giảm **`335.6014` lần**).
- **Plot 2:** Giảm từ **`203.8800`** (1986) xuống **`0.3100`** (1991).
- **Plot 3:** Duy trì mặt bằng bùng phát cao `215.3400–347.5900` trong 4 năm (`1988–1991`), sau đó rơi từ **`298.7000`** (1991) xuống **`4.1900`** (1993).

#### `dryad_mortality_summary.csv` (17 bản ghi)

Tổng hợp tỷ lệ sống ở lần ghi cuối và hai chuỗi theo tác nhân của Fig. 15. Các ô trống biểu thị thiếu số liệu. Mức mất sống sót của mỗi chuỗi được tính riêng bằng 100 trừ giá trị sống tương ứng.

| Cột | Đơn vị | Ý nghĩa |
| :--- | :---: | :--- |
| `plot` | — | Mã lô rừng (`Plot 1`, `Plot 2`, `Plot 3`) |
| `year` | Năm | Năm quan trắc |
| `surv_total_pct` | `%` | Tỷ lệ sống ở lần ghi cuối của mẫu nuôi (từ `Fig11`/`Fig12`) |
| `surv_parasitism_pct` | `%` | Giá trị sống cuối của chuỗi ký sinh (`Fig15`) |
| `surv_disease_pct` | `%` | Giá trị sống cuối của chuỗi bệnh (`Fig15`) |
| `parasitism_loss_pct` | `%` | Mức mất sống sót của chuỗi ký sinh $= 100.0000 - \text{surv\_parasitism\_pct}$ |
| `disease_loss_pct` | `%` | Mức mất sống sót của chuỗi bệnh $= 100.0000 - \text{surv\_disease\_pct}$ |

**Các mốc định lượng nổi bật:**
- Tỷ lệ sống sót tổng giảm mạnh trong pha suy tàn: Plot 1 từ **`62.0080%`** (1984) xuống **`15.0050%`** (1988); Plot 2 từ **`24.1710%`** (1986) xuống **`6.1830%`** (1988); Plot 3 từ **`40.0770%`** (1990) xuống **`11.1880%`** (1993).
- Mức mất sống sót trong chuỗi **ký sinh** đạt **`74.2360%`** tại Plot 1 (1988), **`93.5340%`** tại Plot 2 (1988), **`77.1070%`** (1991) và **`77.0930%`** (1992) tại Plot 3.
- Mức mất sống sót trong chuỗi **bệnh** dao động **`29.2870%–42.9520%`** ở Plot 1 và **`20.4810%–48.8720%`** ở Plot 3.

---

## 6. Giải thích chi tiết thư mục `outputs/tables/`

### 6.1. `equilibria_stability.csv`

Kết quả giải phương trình cân bằng mô hình một biến tại $(R, Q) = (0.5000, 10.0000)$ và kiểm định tính ổn định bằng dấu đạo hàm $f'(\mu^*)$.

| `mu_star` | `residual_abs_f` | `f_prime` | `stability` | Ý nghĩa |
| :---: | :---: | :---: | :---: | :--- |
| `0.0000` | `0.0000` | `0.5000` | `Unstable` | Trạng thái tuyệt chủng không ổn định |
| `0.6834` | `0.0000` | `-0.2034` | `Stable` | Cân bằng tiềm ẩn mật độ thấp ($\mu_-$) |
| `2.0000` | `4.4409e-16` | `0.1400` | `Unstable` | Ngưỡng phân tách hai miền hút ($\mu_c$) |
| `7.3166` | `2.4425e-15` | `-0.2366` | `Stable` | Cân bằng bùng phát mật độ cao ($\mu_+$) |

*Kiểm định bổ sung trên hai miền hút:* Cả bảy trường hợp từ $\mu(0) \in \{0.0000, 0.2000, 1.0000, 1.9900, 2.0100, 3.0000, 9.0000\}$ đạt tiêu chí về cân bằng dự kiến, gồm trường hợp giữ nguyên ở 0, với sai số lớn nhất **`2.6645e-15`**.

### 6.2. `bifurcation_thresholds.csv`

Bảng cặp ngưỡng rẽ nhánh saddle-node $(R_{\text{down}}, R_{\text{up}})$ và độ rộng vòng trễ $R_{\text{up}} - R_{\text{down}}$ tại 5 giá trị $Q$ đặc trưng.

| `Q` | `R_down` | `R_up` | `hysteresis_width` | `regime` |
| :---: | :---: | :---: | :---: | :--- |
| `4.0000` | — | — | — | `Monostable` |
| `5.1962` | `0.6495` | `0.6495` | `0.0000` | `Cusp point` |
| `10.0000` | `0.3840` | `0.5595` | `0.1756` | `Bistable hysteresis` |
| `50.0000` | `0.0799` | `0.5103` | `0.4304` | `Bistable hysteresis` |
| `301.8018` | `0.0133` | `0.5017` | `0.4884` | `Bistable hysteresis` |

*Kiểm định quét động lực tại $Q = 10.0000$:* Mật độ đi qua mốc $\mu = 2.5$ tại $R = 0.5835$ ở lượt tăng và $R = 0.3555$ ở lượt giảm. Chênh lệch so với ngưỡng tĩnh lần lượt là `+0.0239` và `-0.0285`.

### 6.3. `model_parameters.csv`

Tổng hợp 9 tham số sinh học của hệ phương trình vi phân ghép nối 3 biến $(B, S, E)$ giữa mức ước lượng lý thuyết Level II và bộ tham số định lượng thực nghiệm Level III (Ludwig et al., 1978).

| `symbol` | `description` | `unit` | `level_II` | `level_III` |
| :---: | :--- | :---: | :---: | :---: |
| `r_B` | Tốc độ tăng tự nhiên của sâu | `year^-1` | `1.6000` | `1.5200` |
| `K_prime` | Sức chứa sâu trên mỗi cành chuẩn | `larvae/branch` | `100.0000–300.0000` | `335.0000` |
| `alpha_prime` | Mật độ cho mức săn mồi bằng một nửa tối đa | `larvae/branch` | `1.0000–2.0000` | `1.1100` |
| `beta` | Số sâu chim ăn tối đa mỗi năm | `larvae/acre/year` | `20000.0000–36000.0000` | `43200.0000` |
| `r_S` | Tốc độ tăng diện tích cành | `year^-1` | `0.1500` | `0.0950` |
| `K_S` | Diện tích cành tối đa của rừng | `branches/acre` | `24000.0000` | `25440.0000` |
| `r_E` | Tốc độ phục hồi năng lượng của tán lá | `year^-1` | `1.0000` | `0.9200` |
| `K_E` | Mức dự trữ năng lượng tối đa | `dimensionless` | `1.0000` | `1.0000` |
| `P` | Hệ số mất năng lượng do sâu ăn lá | `larva^-1` | `1.5000e-03` | `1.9500e-03` |

**Các chỉ số dẫn xuất từ bộ Level III:**
- $Q = 301.8018$, $M = 0.7101 > 0.2500$, $r_B / r_S = 16.0000$.
- $R_{\text{down}} = 0.0133$, $R_{\text{up}} = 0.5017$.
- Ngưỡng diện tích cành kích hoạt dịch: $S_{\text{up}} = 12844.9077\text{ branches/acre}$ (`50.4910%` của $K_S$).
- Tốc độ tỉa thưa tới hạn: $u_{S,\text{crit}} = 0.0470\text{ year}^{-1}$ (`4.7034%/year`).

### 6.4. `ode_solver_benchmark.csv`

Đối chuẩn bộ giải số tường minh `RK45` và bộ giải ẩn `Radau` trên hệ mở rộng trong 60 năm, lấy `Radau` dung sai siêu chặt (`rtol=1e-9, atol=1e-11`) làm nghiệm tham chiếu.

| `solver` | `nfev` | `runtime_ms` | `max_err_B_per_S` | `max_err_E` |
| :--- | :---: | :---: | :---: | :---: |
| `RK45 explicit standard` | `1820` | `46.4599` | `1.5304e-04` | `4.8115e-07` |
| `Radau implicit standard` | `5155` | `335.2271` | `8.4258e-07` | `1.6964e-08` |
| `Radau implicit tight` | `15464` | `1015.8333` | `0.0000` | `0.0000` |

Trong lần đối chiếu này, Radau gần nghiệm tham chiếu hơn trên cả $B/S$ và $E$. RK45 cần ít lần tính đạo hàm hơn và chạy nhanh hơn. Thời gian trong cột `runtime_ms` thay đổi theo máy và lần chạy.

### 6.5. `forest_regime_summary.csv`

Ba lượt chạy trên hệ cơ bản minh họa hai mức áp lực ăn lá ở hai phía của mốc $M = 0.2500$. Hai lượt áp lực cao có trạng thái ban đầu khác nhau ở cả $B$, $S$ và $E$.

| `scenario` | `end_year` | `peak_B_per_S` | `max_S` | `final_E` | `outcome` |
| :--- | :---: | :---: | :---: | :---: | :--- |
| `Low stress regime: M = 0.2003, S0 = 5000` | `60.0000` | `334.1215` | `19280.2950` | `0.7249` | `Stable coexistence` |
| `Young forest: M = 0.7101, S0 = 5000` | `27.4946` | `406.8602` | `18334.4855` | `0.0100` | `Forest collapse` |
| `Regenerating forest: M = 0.7101, S0 = 1500` | `41.7587` | `406.8602` | `18334.4102` | `0.0100` | `Forest collapse` |

### 6.6. `outbreak_cycle_trajectory.csv`

Chuỗi thời gian chi tiết gồm **1301 dòng** ($t \in [0.0000, 130.0000]$ năm, bước `0.1000` năm) của hệ mở rộng với $T_E = 0.1000$, $P' = 0.0100$.

| Cột | Đơn vị | Ý nghĩa |
| :--- | :---: | :--- |
| `year` | `year` | Thời điểm mô phỏng |
| `B` | `larvae/acre` | Tổng mật độ sâu trên một mẫu Anh rừng |
| `S` | `branches/acre` | Tổng diện tích bề mặt cành trên một mẫu Anh rừng |
| `E` | `dimensionless` | Mức dự trữ năng lượng tán lá ($E \in [0.0229, 1.0000]$) |
| `B_per_S` | `larvae/branch` | Mật độ sâu chuẩn hóa trên mỗi cành chuẩn |
| `R_SE` | `dimensionless` | Tham số điều khiển chậm $R(S, E) = \frac{\alpha' r_B}{\beta} S f(E)$ |

**Tóm tắt chu kỳ:** Hệ sinh 3 đỉnh bùng phát tại các năm **`25.4000`**, **`73.4000`** và **`121.3000`** (mật độ đỉnh lần lượt `153.8303`, `152.5653`, `152.7497 larvae/branch`); chu kỳ lặp `48.0000` và `47.9000` năm (trung bình **`47.9500` năm**); $R(S, E)$ dao động trong **`[0.0105, 0.6813]`**, cắt trọn vẹn cả $R_{\text{down}} = 0.0133$ lẫn $R_{\text{up}} = 0.5017$.

### 6.7. `management_scenarios_summary.csv`

So sánh định lượng 4 kịch bản quản lý dịch trong khung thời gian 70 năm trên cùng rừng trẻ ($B_0 = 100, S_0 = 5000, E_0 = 0.8000$).

| `scenario` | `end_year` | `peak_B_per_S` | `max_S` | `final_S` | `final_E` | `outcome` |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `Không can thiệp` | `27.4946` | `406.8602` | `18334.4855` | `13429.6166` | `0.0100` | `Chạm E = 0.01` |
| `Phun thuốc` | `46.7378` | `407.4922` | `19696.7274` | `13851.7362` | `0.0100` | `Chạm E = 0.01` |
| `Tỉa thưa 3%/năm` | `45.0987` | `394.2866` | `14926.4988` | `11239.6534` | `0.0100` | `Chạm E = 0.01` |
| `Tỉa thưa 5%/năm` | `70.0000` | `0.6616` | `11345.9573` | `11345.9573` | `0.9986` | `Chạy hết thời gian` |

Trong mô phỏng, tán lá ở lượt phun chạm mốc suy kiệt sau khi ngừng phun `2.7378` năm. Tỉa thưa `3%`/năm lùi mốc suy kiệt tới năm `45.0987`. Lượt tỉa `5%`/năm giữ diện tích cành dưới ngưỡng bùng phát, với mật độ sâu cao nhất `0.6616` sâu/cành và năng lượng tán lá `0.9986` ở năm 70.

### 6.8. `dryad_validation_metrics.csv`

Phép đối chiếu dùng cành chuẩn khoảng $0.9290$ m² để quy đổi $B/S$. Đỉnh đầu tiên mô phỏng là **165.5817 cá thể/m²** bề mặt cành. Sức chứa $K'$ quy đổi là **360.5912 cá thể/m²**. Ngoài so quy mô tại mốc đầu, notebook còn chia mỗi chuỗi cho mật độ ở mốc đã chọn để so tốc độ suy giảm.

| `field_series` | `n_years` | `obs_peak_m2` | `obs_final_m2` | `collapse_drop_pct` | `shape_MAE` | `shape_RMSE` | `log10_RMSE` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `Plot 1: 1985–1989` | `5` | `993.3800` | `2.9600` | `99.7020` | `0.1017` | `0.1293` | `0.7977` |
| `Plot 2: 1986–1990` | `5` | `203.8800` | `1.5600` | `99.2348` | `0.1031` | `0.1209` | `0.7903` |
| `Plot 3: 1991–1993` | `3` | `298.7000` | `4.1900` | `98.5973` | `0.1745` | `0.2338` | `0.6052` |

- `obs_peak_m2` là mật độ tại năm được chọn làm mốc đầu. Ở Plot 3, năm 1991 là đỉnh cục bộ trước đoạn giảm mạnh.
- `collapse_drop_pct` đo mức giảm theo quan trắc từ đầu đến cuối mỗi đoạn. Ba giá trị nằm trong khoảng `98.5973%–99.7020%`.
- `shape_MAE` và `shape_RMSE` đo độ lệch sau khi đưa giá trị đầu về 1. RMSE nhạy hơn với độ lệch lớn.
- `log10_RMSE` tính trên $\log_{10}(D+1)$ của mật độ đã đổi đơn vị và giữ thông tin về quy mô.

Sau bốn năm, mô hình còn khoảng 16% mật độ ở đỉnh, trong khi Plot 1 và Plot 2 còn dưới 1% so với mốc đầu. Phần đối chiếu tập trung vào các đoạn suy giảm đã chọn và các số đo hiện có. Mục 2.10 báo trạng thái thực hiện phép so sánh. Hình và bảng độ lệch cho biết mức phù hợp.

---

## 7. Giải thích chi tiết thư mục `outputs/figures/`

Toàn bộ 7 biểu đồ thực nghiệm được lưu ở định dạng PNG 300 DPI với chú thích hoàn toàn bằng tiếng Anh khoa học, sẵn sàng chèn trực tiếp vào báo cáo LaTeX và slide trình chiếu.

| Tên tệp PNG | Phần sinh ảnh | Nội dung trực quan và thông điệp khoa học chính |
| :--- | :---: | :--- |
| [`basins_of_attraction.png`](outputs/figures/basins_of_attraction.png) | Mục 2.2 | Một quỹ đạo giữ nguyên ở 0 và sáu quỹ đạo dương tiến về hai cân bằng. Cặp sát ngưỡng cho thấy độ nhạy với mật độ ban đầu (`1.9900` vs. `2.0100`) |
| [`numerical_hysteresis_loop.png`](outputs/figures/numerical_hysteresis_loop.png) | Mục 2.3 | Vòng trễ động lực khi quét chậm $R(\tau)$ xuôi–ngược, đánh dấu hai lần mật độ đi qua $\mu = 2.5$ tại $R = 0.5835$ và $R = 0.3555$ |
| [`forest_budworm_time_series.png`](outputs/figures/forest_budworm_time_series.png) | Mục 2.6 | Biểu đồ 3 tầng ($B/S$, $S$, $E$) so sánh chế độ sống chung $M = 0.2003$ với hai kịch bản sụp đổ $M = 0.7101$ ($S_0 = 5000$ và $S_0 = 1500$) quanh ngưỡng $S_{\text{up}} = 12844.9077$ |
| [`outbreak_cycle_phase_portrait.png`](outputs/figures/outbreak_cycle_phase_portrait.png) | Mục 2.7 | Biểu đồ ghép 2 phần: (A) Chu kỳ bùng phát 47.9500 năm cùng quỹ đạo $R(S, E)$ cắt cả hai ngưỡng; (B) Quỹ đạo hồi phục và suy kiệt của rừng trên mặt phẳng $(S, E)$ |
| [`management_scenarios_comparison.png`](outputs/figures/management_scenarios_comparison.png) | Mục 2.8 | Ba ô so sánh bốn lượt trong 70 năm. Vùng vàng là lịch phun ở lượt màu cam. Tỉa thưa giữ $S$ dưới ngưỡng trong lượt $u_S = 0.0500\text{ year}^{-1}$ |
| [`dryad_field_observations.png`](outputs/figures/dryad_field_observations.png) | Mục 2.9.1 | Ba ô dùng chung màu lô. A biểu diễn mật độ đỉnh năm trên thang log. B cho tỷ lệ sống ở lần ghi cuối của mẫu nuôi. C cho mức mất sống sót tính riêng từ hai chuỗi ký sinh và bệnh |
| [`model_vs_dryad_validation.png`](outputs/figures/model_vs_dryad_validation.png) | Mục 2.9.2 | A đặt mốc thực địa cạnh đỉnh mô phỏng và sức chứa quy đổi. B đặt các chuỗi tại cùng mốc đầu để so tỷ lệ mật độ còn lại |

---

## 8. Nguồn tài liệu và trích dẫn

1. Ludwig, D., Jones, D. D., & Holling, C. S. (1978). *Qualitative Analysis of Insect Outbreak Systems: The Spruce Budworm and Forest*. Journal of Animal Ecology, 47(1), 315–332.
2. Royama, T., Eveleigh, E. S., Morin, J. R. B., Pollock, S. J., McCarthy, P. C., McDougall, G. A., & Lucarotti, C. J. (2017). *Mechanisms underlying spruce budworm outbreak processes as elucidated by a 14-year study in New Brunswick, Canada*. Ecological Monographs / Dryad Digital Repository: `https://doi.org/10.5061/dryad.t175g`.
