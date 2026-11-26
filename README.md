# spruce_budworm

**Phân tích định tính và mô phỏng số hệ thống bùng phát dịch côn trùng: Sâu róm ăn lá vân sam (*Choristoneura fumiferana*) và Rừng linh sam balsam (*Abies balsamea*)**

Dự án môn Mô hình Toán Ứng dụng — Trường Đại học Khoa học Tự nhiên (ĐHQGHN), Khoa Toán - Cơ - Tin học, xây dựng dựa trên mô hình kinh điển của **Ludwig, Jones & Holling (1978)** và đối chiếu với bộ dữ liệu thực địa **Dryad** của **Royama et al. (2017)**.

---

## Thành viên thực hiện

| STT | Sinh viên | Mã sinh viên |
| :-: | :--- | :---: |
| 1 | Vũ Tiến Đạt | `23000111` |
| 2 | Lê Thành Công | `23000100` |
| 3 | Phạm Thu Huyền | `23000126` |

---

## Cấu trúc thư mục

```text
spruce_budworm/
├── README.md                                  # Giới thiệu dự án và hướng dẫn chạy
├── ke_hoach_thuc_nghiem_spruce_budworm.md     # Kế hoạch kiểm thử & thực nghiệm (khớp Mục 2.3.1–2.3.7)
├── HUONG_DAN_CHAY_LATEX.md                    # Hướng dẫn biên dịch báo cáo LaTeX
├── BAN_GIAO_DU_AN.md                          # Tài liệu bàn giao tiến độ nhóm
├── docs/                                      # Tài liệu tham khảo gốc (Ludwig 1978 và các bài báo liên quan)
├── report/                                    # Mã nguồn LaTeX của Báo cáo (Chương 1–3, hình ảnh, tài liệu tham khảo)
├── slide/                                     # Mã nguồn LaTeX Beamer của Slide thuyết trình
└── source/                                    # Mã nguồn thực nghiệm, dữ liệu và kết quả mô phỏng
    ├── spruce_budworm_simulation.ipynb        # Notebook kiểm thử & mô phỏng trọn bộ
    ├── requirements.txt                       # Các gói Python cần thiết
    ├── data/
    │   ├── raw/                               # 5 file Excel gốc từ Dryad (DOI: 10.5061/dryad.t175g)
    │   └── processed/                         # Dữ liệu thực địa đã làm sạch (CSV)
    └── outputs/
        ├── tables/                            # Các bảng kết quả kiểm thử & mô phỏng (CSV)
        └── figures/                           # Các biểu đồ kết quả (PNG 200 DPI)
```

---

## Hướng dẫn chạy nhanh

### 1. Chạy notebook mô phỏng & kiểm thử (Python)

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r source/requirements.txt
```

Mở [`source/spruce_budworm_simulation.ipynb`](source/spruce_budworm_simulation.ipynb), chọn kernel `.venv/bin/python` và nhấn **Run All**. Toàn bộ kiểm thử (mô hình 1 biến, so sánh bộ giải `RK45` vs. `Radau`, mô phỏng 3 biến $(B, S, E)$, mặt phẳng pha, 4 kịch bản can thiệp gồm phun thuốc & tỉa thưa rừng, và đối chiếu 5 file dữ liệu Dryad) sẽ tự chạy và in bảng tổng hợp `PASS/FAIL`.

### 2. Biên dịch báo cáo LaTeX

Xem chi tiết tại [`HUONG_DAN_CHAY_LATEX.md`](HUONG_DAN_CHAY_LATEX.md), hoặc chạy nhanh trong thư mục `report/`:

```bash
cd report
latexmk -pdf -outdir=build main.tex
```

---

## Nguồn tài liệu & dữ liệu chính

- Ludwig, D., Jones, D. D., & Holling, C. S. (1978). *Qualitative Analysis of Insect Outbreak Systems: The Spruce Budworm and Forest*. Journal of Animal Ecology, 47(1), 315–332.
- Royama, T., Eveleigh, E. S., Morin, J. R. B., Pollock, S. J., McCarthy, P. C., McDougall, G. A., & Lucarotti, C. J. (2017). *Mechanisms underlying spruce budworm outbreak processes as elucidated by a 14-year study in New Brunswick, Canada*. Ecological Monographs / Dryad DOI: `10.5061/dryad.t175g`.
