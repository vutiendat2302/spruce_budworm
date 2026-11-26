# Hướng dẫn cài đặt và chạy LaTeX trên VS Code

Tài liệu này hướng dẫn chi tiết từ bước cài đặt trình biên dịch, cài extension trên VS Code, cấu hình đến các bước biên dịch (build) và xem file PDF cho cả phần **Báo cáo (`report/`)** và **Slide (`slide/`)** của dự án.

---

## 1. Tổng quan các file LaTeX trong dự án

Cả 2 phần trong dự án đều sử dụng trình biên dịch chuẩn **`pdflatex`** (hoặc **`latexmk`**):

1. **Báo cáo (`report/main.tex`)**
   - Sử dụng `inputenc`, `T5`, `babel[vietnamese]`, `biblatex` (`backend=biber`).
   - Trình biên dịch: **`pdflatex` + `biber`** (hoặc **`latexmk`** tự động gọi cả 2).
2. **Slide (`slide/main.tex`)**
   - Sử dụng `inputenc`, `T5`, `babel[vietnamese]`, `mathptmx` trên `beamer`.
   - Trình biên dịch: **`pdflatex`** (hoặc **`latexmk`**).

---

## 2. Cài đặt bộ biên dịch LaTeX (TeX Live)

> **Lưu ý:** VS Code chỉ là trình soạn thảo, để xuất ra PDF máy bạn **bắt buộc** phải có bộ biên dịch TeX (TeX Live trên Linux hoặc MiKTeX/TeX Live trên Windows).

### Trên Linux (Ubuntu / Debian)

Mở Terminal (`Ctrl + Alt + T`) và chạy một trong hai cách sau:

#### Cách 1: Cài bản đầy đủ (Khuyên dùng)
Đảm bảo không bao giờ bị lỗi thiếu gói (`.sty`), nhưng dung lượng tải khá lớn (~4–5 GB):
```bash
sudo apt update
sudo apt install -y texlive-full latexmk biber
```

#### Cách 2: Cài bản gọn nhẹ (Tiết kiệm dung lượng)
Chỉ cài các gói phổ biến mà báo cáo và slide đang dùng:
```bash
sudo apt update
sudo apt install -y \
  texlive-latex-base \
  texlive-latex-recommended \
  texlive-latex-extra \
  texlive-lang-other \
  texlive-bibtex-extra \
  texlive-science \
  texlive-fonts-recommended \
  latexmk \
  biber
```

#### Kiểm tra đã cài thành công chưa
Chạy lệnh sau trong terminal, nếu hiện ra phiên bản (không báo `command not found`) là đạt:
```bash
pdflatex --version
latexmk --version
biber --version
```

> **Ghi chú nếu dùng Windows:** Tải và cài **MiKTeX** (hoặc **TeX Live**) + cài **Strawberry Perl** (nếu dùng `latexmk`), sau đó khởi động lại VS Code.

---

## 3. Cài đặt các Extension trên VS Code

Mở VS Code, bấm vào biểu tượng **Extensions** ở thanh bên trái (hoặc nhấn tổ hợp phím **`Ctrl + Shift + X`**), tìm và cài:

### 3.1. Extension bắt buộc: **LaTeX Workshop**
- **Tên đầy đủ:** `LaTeX Workshop`
- **Tác giả:** `James Yu`
- **ID:** `james-yu.latex-workshop`
- **Chức năng:** Biên dịch file `.tex` sang `.pdf`, xem PDF trực tiếp trong VS Code, hỗ trợ SyncTeX (bấm từ PDF nhảy về đúng dòng code `.tex` và ngược lại), gợi ý lệnh LaTeX.

Hoặc cài nhanh qua Terminal:
```bash
code --install-extension james-yu.latex-workshop
```

### 3.2. Extension tùy chọn (cài thêm nếu cần)
1. **LaTeX Utilities** (`tecosaur.latex-utilities`)
   - Hỗ trợ đếm số từ, dán ảnh/bảng nhanh vào file `.tex`.
   - Cài qua terminal:
     ```bash
     code --install-extension tecosaur.latex-utilities
     ```
2. **LTeX – LanguageTool** (`valentjn.vscode-ltex`)
   - Kiểm tra ngữ pháp/chính tả trong văn bản LaTeX (tùy chọn, không bắt buộc để build PDF).

> Sau khi cài xong Extension và TeX Live, hãy **tắt hẳn VS Code và mở lại** để VS Code nhận đủ đường dẫn lệnh mới cài.

---

## 4. Cấu hình VS Code cho LaTeX Workshop (Khuyên dùng)

Mặc định LaTeX Workshop đã tự chạy được với `latexmk`/`pdflatex`, nhưng bạn nên thêm cấu hình sau để:
- Tự động chạy chuẩn `pdflatex` + `biber` khi có tài liệu tham khảo.
- Gom toàn bộ file tạm (`.aux`, `.log`, `.bbl`, `.toc`...) và file PDF kết quả vào riêng thư mục `build/`, tránh làm rối thư mục code.
- Mở file PDF xem ngay trong tab bên cạnh của VS Code.

**Cách mở file cấu hình:**
1. Nhấn **`Ctrl + Shift + P`** trong VS Code.
2. Gõ `Preferences: Open User Settings (JSON)` và nhấn `Enter`.
3. Thêm các dòng sau vào trong cặp ngoặc nhọn `{ ... }` của file `settings.json` (nhớ đặt dấu `,` ở cuối dòng trước đó nếu cần):

```json
{
  "latex-workshop.view.pdf.viewer": "tab",
  "latex-workshop.latex.autoBuild.run": "onSave",
  "latex-workshop.latex.outDir": "%DIR%/build",
  "latex-workshop.latex.recipe.default": "latexmk",
  "latex-workshop.latex.recipes": [
    {
      "name": "latexmk",
      "tools": [
        "latexmk"
      ]
    },
    {
      "name": "pdflatex -> biber -> pdflatex*2",
      "tools": [
        "pdflatex",
        "biber",
        "pdflatex",
        "pdflatex"
      ]
    },
    {
      "name": "pdflatex",
      "tools": [
        "pdflatex"
      ]
    }
  ],
  "latex-workshop.latex.tools": [
    {
      "name": "latexmk",
      "command": "latexmk",
      "args": [
        "-synctex=1",
        "-interaction=nonstopmode",
        "-file-line-error",
        "-pdf",
        "-outdir=%OUTDIR%",
        "%DOC%"
      ]
    },
    {
      "name": "pdflatex",
      "command": "pdflatex",
      "args": [
        "-synctex=1",
        "-interaction=nonstopmode",
        "-file-line-error",
        "-output-directory=%OUTDIR%",
        "%DOC%"
      ]
    },
    {
      "name": "biber",
      "command": "biber",
      "args": [
        "--output-directory=%OUTDIR%",
        "%DOCFILE%"
      ]
    }
  ]
}
```
Lưu lại file `settings.json` (`Ctrl + S`).

---

## 5. Các bước chạy (Build) và xem PDF trên VS Code

### Bước 1: Mở thư mục dự án trong VS Code
- Mở VS Code -> `File` -> `Open Folder...` -> chọn thư mục gốc `mhtud`.

### Bước 2: Mở đúng file gốc (`main.tex`)
- Để chạy **Báo cáo**: mở `report/main.tex`.
- Để chạy **Slide**: mở `slide/main.tex`.

> **Quan trọng:** Khi dự án có nhiều file (ví dụ `report/reference.tex` hoặc `slide/step1.tex`), hãy mở và chọn tab **`main.tex`** trước khi bấm Build.

### Bước 3: Biên dịch (Build) ra PDF
Bạn có 3 cách để build:
1. **Phím tắt (nhanh nhất):** Nhấn **`Ctrl + Alt + B`**.
2. **Nút trên thanh công cụ:** Bấm biểu tượng **Play màu xanh lá (Build LaTeX project)** ở góc trên bên phải màn hình editor.
3. **Lưu file để tự build:** Nhấn **`Ctrl + S`** (nếu đã bật `"autoBuild.run": "onSave"` ở Bước 4).

> Nếu vừa sửa `reference.bib` mà tài liệu tham khảo chưa cập nhật, bấm biểu tượng **TeX** ở thanh bên trái VS Code -> mục **COMMANDS** -> **Build LaTeX project** -> chọn **`pdflatex -> biber -> pdflatex*2`**.

### Bước 4: Xem file PDF kết quả
Sau khi build xong (thanh trạng thái phía dưới VS Code hiện dấu tích xanh), file PDF sẽ nằm tại `build/main.pdf` (ví dụ `report/build/main.pdf`). Bạn có thể xem PDF bằng một trong các cách:
- Nhấn phím tắt **`Ctrl + Alt + V`**.
- Hoặc bấm biểu tượng **View LaTeX PDF file** (kính lúp / trang giấy) ở góc trên bên phải cạnh nút Play.

**Mẹo dùng SyncTeX:**
- Giữ phím **`Ctrl` + Click chuột trái** vào một đoạn chữ bất kỳ trên file PDF -> VS Code tự nhảy đến đúng dòng code `.tex` tương ứng.
- Từ file `.tex`, nhấn **`Ctrl + Alt + J`** -> PDF tự cuộn tới đúng vị trí tương ứng.

### Bước 5: Dọn file tạm sau khi hoàn thành (tùy chọn)
Khi build, LaTeX sinh ra nhiều file phụ (`.aux`, `.log`, `.bbl`, `.bcf`, `.toc`, `.synctex.gz`...). Để xóa gọn các file tạm (giữ lại `.tex` và `.pdf`):
- Bấm biểu tượng **TeX** ở thanh bên trái -> **Clean up auxiliary files** (hoặc nhấn `Ctrl + Alt + C`).

---

## 6. Xử lý một số lỗi thường gặp

| Lỗi gặp phải | Nguyên nhân | Cách khắc phục |
| :--- | :--- | :--- |
| `Recipe terminated with fatal error` / `spawn latexmk ENOENT` | Chưa cài TeX Live hoặc chưa khởi động lại VS Code sau khi cài | Cài TeX Live ở Mục 2, kiểm tra `latexmk --version` rồi tắt mở lại VS Code |
| Tài liệu tham khảo hiện `[?]` hoặc không cập nhật | Chưa chạy `biber` sau khi sửa `reference.bib` | Chạy recipe `pdflatex -> biber -> pdflatex*2` (hoặc xóa file `.aux`, `.bbl`, `.bcf` rồi build lại) |
| Lỗi `File 'xxx.sty' not found` | Cài bản TeX Live rút gọn nên thiếu gói | Chạy `sudo apt install texlive-full` hoặc tìm tên gói chứa `xxx.sty` để cài bổ sung |
| Build xong nhưng báo lỗi khi đang mở file con (`step1.tex`, `reference.tex`) | Bấm build nhầm khi đang đứng ở file con không có `\documentclass` | Chuyển sang tab `main.tex` rồi bấm `Ctrl + Alt + B` lại |
