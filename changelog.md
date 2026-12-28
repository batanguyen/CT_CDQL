# CHANGELOG — Bảng Vàng 4 Đường Đua (Chi nhánh Miền Tây)

Tài liệu này đóng vai trò **bộ nhớ phiên & nhật ký điều chỉnh** cho bộ công cụ Bảng Vàng 4 Đường Đua. Khi mở phiên mới hoặc cần review sâu, hãy đính kèm file này cùng bộ lõi (`chay_bang_vang.py`, `index.html`, `data.js`).

---

## Trạng thái hiện tại (Snapshot 26/12/2026 — Review 4 files v4)

- **Chốt dữ liệu chính:** `26/12/2026` (Ngày 19), Hero `683,9 TỶ`, Tiến độ Trong PB `18,41%`, Ngoài PB `3,52%`, `4.452` khách đồng ý, `Gọi 5 chốt 1`.
- **Mục 4 (`target_t12` — CT NVML):** Đọc từ sheet `Target_NVML` (copy value-only từ `CN-MTY-Target-CT CDQL (final).xlsx` sheet `KV!A3:E8`), sắp xếp `KV1 → KV4`, Grand Total `1.107,86 Tỷ` / đã giải quyết `683,96 Tỷ` (`61,7%`), còn lại dương hóa `423,90 Tỷ`.
- **Mục 5 (`revenue_ladder` — DTTH T12):** Đọc từ sheet `DTTH - CH T12` (`A3:G8` + `FC T12/2026`), Grand Total `80,1%`, `snapshot`: `22h 26/12/2026` (đã khớp ngày `26/12`).
- **Badge PA2 (Mục 1 & Mục 2):** Kiểm chứng toàn bộ 4 ASM & 64 cửa hàng trong `data_4.js` — `grp456_summary` và `grp23_summary` khớp 100% với tổng cửa hàng, `rem = max(0, slpb - tc_pb)` khớp 100%, `delta_tc` đang `null` (chờ snapshot `27/12` để hiện `↗ +xx`).
- **Thanh sort:** Đồng bộ thứ tự `Năng suất` → `Tiến độ % NV` → `Tiếp cận` → `Nhóm 4–5–6` → `Nhóm 2–3`.

---

## Lịch sử điều chỉnh theo phiên

### Phiên 2026-12-28 (v34 — Giữ nút ? rời trên mobile, ẩn Logic 4 đường đua trong menu xổ xuống)
- **File đổi:** `index.html`, `changelog.md`
- **Thay đổi chính:** Giữ cụm nút `☰ ▾` + `?` trên mobile như ảnh mẫu, ẩn mục `❓ Logic 4 đường đua` và vạch ngăn trong menu xổ xuống trên mobile (`<= 720px`) để tránh lặp chức năng; desktop vẫn giữ đầy đủ.


### Phiên 2026-12-28 (v33 — Áp dụng Phương án 2: bỏ nút ? rời trên mobile, giữ Logic 4 đường đua trong menu)
- **File đổi:** `index.html`, `changelog.md`
- **Thay đổi chính:** Bỏ nút `.mobile-help-btn` dư bên ngoài trên mobile để hàng 2 cân đối 3 cụm (`Nhóm 4–5–6`, `Nhóm 2–3`, `☰ ▾`), giữ nguyên mục `❓ Logic 4 đường đua` trong menu thả xuống.


### Phiên 2026-12-28 (v32 — Đổi nút menu sang SVG 3 gạch đồng bộ desktop & mobile)
- **File đổi:** `index.html`, `changelog.md`
- **Thay đổi chính:** Thay icon chữ/emoji ở `#file-menu-btn` (desktop) và `.mobile-menu-only-btn` (mobile siêu hẹp) bằng SVG 3 gạch gọn sắc nét kèm `▾`, giữ nút `?` riêng trên mobile để mở nhanh modal Logic 4 đường đua.


### Phiên 2026-12-27 (v31 — Fix DTBQ cần trên thanh tóm tắt FC 112 Tỷ Mục 5)
- **File đổi:** `index.html`, `changelog.md`
- **Thay đổi chính:** Đổi `summaryHtml` của chế độ FC ở Mục 5 sang `ld.fc_need_day || fcNeedDay` để khớp `7.916 Tr/ngày` với cột F Excel và dòng `FC T12/2026` trong bảng.


### Phiên 2026-12-27 (v30 — Bỏ chức năng Xuất PNG trên điện thoại)
- **File đổi:** `index.html`, `changelog.md`
- **Thay đổi chính:** Ẩn mục `📸 Xuất PNG` trong menu trên mobile (`<= 720px`) và chặn `exportPNG()` chạy trên thiết bị di động để tránh chớp/đơ màn hình; người dùng mobile dùng chụp full page của máy.


### Phiên 2026-12-27 (v29 — Fix xuất PNG bị đơ / không tải ảnh trên điện thoại)
- **File đổi:** `index.html`, `changelog.md`
- **Thay đổi chính:** Chuyển `exportPNG()` sang `async/await` có khóa chống bấm lặp, timeout an toàn, giảm scale trên mobile xuống `1.25` để tránh tràn RAM `html2canvas`, giải phóng canvas sau khi xuất và thêm tab xem trước lưu ảnh cho iOS.


### Phiên 2026-12-27 (v28 — Audit toàn bộ files & fix favicon 404 + popover ignore PNG)
- **File đổi:** `index.html`, `changelog.md`
- **Kết quả audit:**
  - `chay_bang_vang_4.py`: AST OK, đã đọc `fc_need_day` cột F & lưu `tc_456`/`tc_23` lịch sử.
  - `data_4.js` & `data.json`: Khớp 100% (chốt `27/12/2026`, Ngày 20, Hero `707,0 TỶ`, `revenue_ladder.fc_need_day = 7.916.398.772,5`, tổng `grp456_summary`/`grp23_summary` khớp 64 cửa hàng).
  - `index_4.html`: Thêm `<link rel="icon">` PNJ để giảm 404 favicon khi deploy online; gắn `data-html2canvas-ignore="true"` cho `#file-menu-popover`.


### Phiên 2026-12-27 (v27 — Badge Còn lại dùng màu xanh giống cột Tiếp cận)
- **File đổi:** `index.html`, `changelog.md`
- **Thay đổi chính:** Thêm style `.grp-sub-box.tc-ok` (`#e0f2fe` / `#0369a1`) cho các badge nhóm không bị cảnh báo đỏ để đồng bộ màu xanh với badge cột Tiếp cận.


### Phiên 2026-12-27 (v26 — Cảnh báo đỏ Mục 1 cột Nhóm 2–3 khi Còn/PB > 50%)
- **File đổi:** `index.html`, `changelog.md`
- **Thay đổi chính:** Cho phép `renderGroupBadge()` tô đỏ (`.tc-low`) cho dòng ASM và dòng Toàn CN ở Mục 1 cột **Nhóm 2–3** khi `rem / slpb > 0.50` (tức còn tồn trên 50% phân bổ).


### Phiên 2026-12-27 (v25 — Mobile grid 6 cột: hàng 2 gộp Nhóm 4–5–6, Nhóm 2–3, File/PNG ▾, ?)
- **File đổi:** `index.html`, `changelog.md`
- **Thay đổi chính:** Dùng grid 6 cột trên mobile (`<= 720px`) để hàng 1 là 3 nút sort đầu, hàng 2 cùng hàng là `Nhóm 4–5–6` + `Nhóm 2–3` + `File / PNG ▾` + `?`; máy siêu hẹp `<= 360px` tự gom sang `☰ ▾`.


### Phiên 2026-12-27 (v24 — Dàn đều nút sort & menu full-width trên mobile)
- **File đổi:** `index.html`, `changelog.md`
- **Thay đổi chính:** Trên mobile (`<= 720px`), nâng kích thước & chiều cao nút sort (grid 3 cột đều nhau) và kéo nút menu `☰ ▾` tràn full-width hàng dưới để cân đối toàn bộ thanh toolbar.


### Phiên 2026-12-27 (v23 — Fix mất Nhóm 2-3 trên iPhone SE 375px bằng grid wrap gọn)
- **File đổi:** `index.html`, `changelog.md`
- **Thay đổi chính:** Đổi `.toolbar-sort-group` trên mobile (`<= 720px`) sang grid 3 cột tự xuống dòng (không cắt/ẩn `Nhóm 2-3` khi cuộn ngang), nút `☰ ▾` nằm gọn hàng dưới bên phải.


### Phiên 2026-12-27 (v22 — Fix popover menu bị đè & tách cuộn sort trên mobile)
- **File đổi:** `index.html`, `changelog.md`
- **Thay đổi chính:** Đưa `.file-menu-popover` sang `position: fixed` canh theo tọa độ nút `☰ ▾`, nền đặc `#0f1736` + viền vàng rõ ràng; tách `overflow-x: auto` riêng cho `.toolbar-sort-group` để không đè chồng lên nút menu.


### Phiên 2026-12-27 (v21 — Gom File/PNG & ? vào menu ☰ ▾, giữ đủ chữ sort)
- **File đổi:** `index.html`, `changelog.md`
- **Thay đổi chính:** Gom `Nạp Excel`, `Nạp JSON`, `Xuất PNG` và `Logic 4 đường đua` vào menu `☰ ▾`; bỏ `overflow: hidden` cắt chữ trên 5 nút sort mobile để hiển thị đầy đủ.


### Phiên 2026-12-27 (v20 — Ép toolbar mobile 1 hàng ngang gọn)
- **File đổi:** `index.html`, `changelog.md`
- **Thay đổi chính:** Đổi media query `max-width: 720px` của `.toolbar-row-opt3` sang `flex-wrap: nowrap`, thu gọn padding/font/gap cho 5 nút sort + `File / PNG ▾` + `❓` nằm gọn trên 1 hàng ở màn hình điện thoại.


### Phiên 2026-12-26 (v19 — Rà soát toàn bộ & nối `fc_need_day` từ Excel vào Mục 5)
- **File đổi:** `index.html`, `changelog.md`
- **Nguyên nhân số Mục 5 chưa đổi trên ảnh:** `data_5.js` đã có `revenue_ladder.fc_need_day` lấy từ cột F sheet `DTTH - CH T12`, nhưng `index_7.html` vẫn render cứng `${fmtTr(fcNeedDay)}` (chia theo `meta.days` = `1.667 Tr/ngày`) mà chưa ưu tiên `ld.fc_need_day`.
- **Thay đổi chính:** Đổi dòng `FC T12/2026` trong `renderAsmLadderBox()` sang `${fmtTr(ld.fc_need_day || fcNeedDay)}` để bám 1-1 số cột F từ Excel.


### Phiên 2026-12-26 (v18 — Lấy trực tiếp cột F DTBQ từ Excel DTTH - CH T12)
- **File đổi:** `chay_bang_vang.py`, `changelog.md`
- **Thay đổi chính:** Bỏ tính bù/chia tay `need_day_vnd` ở Mục 5; đọc thẳng cột F (`DTBQ cần TH để về min 100%`) cho từng ASM, Grand Total và `fc_need_day` của dòng `FC T12/2026` để dễ đối soát 1-1 với Excel.


### Phiên 2026-12-26 (v17 — Đổi ngưỡng %HT Mục 5 thành Xanh >= 80%, Đỏ < 80%)
- **File đổi:** `index.html`, `changelog.md`
- **Thay đổi chính:** Đổi ngưỡng màu badge và thanh bar ở Mục 5 (`renderAsmLadderBox`) từ `70%` sang `80%` (áp dụng cho từng ASM, Grand Total và FC), đồng bộ lại nhãn chú thích.


### Phiên 2026-12-26 (v16 — Deep debug & kiểm chứng FC 112 Tỷ Mục 5)
- **File đổi:** `chay_bang_vang.py`, `index.html`, `changelog.md`
- **Kiểm chứng FC 112 Tỷ (Mục 5):** `fc_total = 112.000.000.000` (112 Tỷ), `MTD = 80,33 Tỷ` (`71,7%` so với FC), `MTG = 31,67 Tỷ`. Sheet `DTTH - CH T12` không có dòng FC riêng nên đang fallback đúng mốc `112 Tỷ`.
- **Bug đã fix:** Bỏ hardcode chia `9` ngày khi tính `fcNeedDay` ở Mục 5 (dùng `appData.meta.days` có guard `>= 1`), nhãn nút FC bám `fcTotal`; guard `fc_total > 0` và `max(1, DAYS)` ở Python.


### Phiên 2026-12-26 (v15 — Đỏ Nhóm 2–3 theo TC/PB < 60%, bỏ đỏ Nhóm 4–5–6)
- **File đổi:** `index.html`, `changelog.md`
- **Thay đổi chính:** Tắt cảnh báo đỏ trên badge Nhóm 4–5–6; chỉ bật đỏ cho badge Nhóm 2–3 ở Mục 2 khi `TC_PB / SLPB < 60%` (không gắn điều kiện `PB >= 10`).


### Phiên 2026-12-26 (v14 — Bỏ nhãn TC thấp, đổi logic đỏ theo tỷ lệ Còn lại/PB ở Mục 2)
- **File đổi:** `index.html`, `changelog.md`
- **Thay đổi chính:** Bỏ pill `⚠ TC thấp` dư thừa; đánh đỏ riêng từng cột (Nhóm 4–5–6 và Nhóm 2–3) khi `SLPB >= 10` và `Còn lại / SLPB >= 45%` (tức còn tồn phân bổ lớn chưa chạm).


### Phiên 2026-12-26 (v13 — Cảnh báo đỏ badge Nhóm 4–5–6 & 2–3 khi TC thấp ở Mục 2)
- **File đổi:** `index.html`, `changelog.md`
- **Thay đổi chính:** Khi cửa hàng ở Mục 2 có `TC < 75% BQ ASM` (fallback `3,0`), tô đỏ badge phụ của cột **Nhóm 4–5–6** và **Nhóm 2–3** kèm nhãn `⚠ TC thấp`.


### Phiên 2026-12-26 (v12 — Fix lỗi nền chữ số lớn Hero khi xuất PNG)
- **File đổi:** `index.html`, `changelog.md`
- **Thay đổi chính:** Thêm class `.exporting-png` trong `exportPNG()` để tắt `-webkit-background-clip: text` trên `.hero-big-num` khi `html2canvas` chụp ảnh, tránh bị khối chữ nhật vàng đè lên số `698,5`.


### Phiên 2026-12-26 (v11 — Debug bộ 4 file final & vá Excel loader 7.CH_data_23)
- **File đổi:** `index.html`, `changelog.md`
- **Thay đổi chính:**
  - Kiểm chứng toàn bộ 4 ASM & 64 cửa hàng trong `data_4.js` (`grp456_summary`, `grp23_summary`, `branch_summary` khớp 100%; Hero `698,5 TỶ` khớp `target_t12.grand_total.done`).
  - Vá `loadFromExcelInput()` trong `index.html` để đọc thêm `7.CH_data_23` và điền đầy đủ `grp23_meta`.
- **Schema / Key ảnh hưởng:** `asms[].stores[].grp23_meta`, `asms[].grp23_summary`.


### Phiên 2026-12-26 (v10 — Fix mất pie/donut Mục 4 khi xuất PNG)
- **File đổi:** `index.html`, `changelog.md`
- **Thay đổi chính:** Đổi vòng donut/pie của Mục 4 từ CSS `conic-gradient` sang SVG `<circle>` (`stroke-dasharray`) để `html2canvas` render giữ nguyên biểu đồ khi xuất PNG/JPG, đặt nền xuất ảnh `#0e1229`.


### Phiên 2026-12-26 (v9 — Thêm nút thu gọn/mở rộng Mục 3 & đồng bộ với Mục 2)
- **File đổi:** `index.html`, `changelog.md`
- **Thay đổi chính:** Thêm nút `Thu gọn / Mở rộng` cho Mục 3 (Gợi ý nhắc nhở ASM) và tự đồng bộ đóng/mở theo nút của Mục 2 vì hai mục đi chung theo ASM đang chọn.


### Phiên 2026-12-26 (v8 — Toolbar Option 3: 1 hàng sort + menu File / PNG ▾ + ❓)
- **File đổi:** `index.html`, `changelog.md`
- **Thay đổi chính:** Gom `Nạp Excel`, `Nạp JSON`, `Xuất PNG` vào popover `File / PNG ▾` bên phải, giữ 5 nút sort khớp cột bên trái và nút `❓` mở modal Logic. Trên màn hình hẹp tự rớt hàng gọn.


### Phiên 2026-12-26 (v7 — Dời nút chọn ASM xuống Mục 2 + đóng/mở gọn)
- **File đổi:** `index.html`, `changelog.md`
- **Thay đổi chính:** Dời `#asm-selector` từ thanh toolbar trên xuống ngay đầu Mục 2, thêm nút `Thu gọn / Mở rộng` (mặc định mở rộng để an toàn khi xuất PNG) và tự cập nhật lại chiều cao scale wrapper.


### Phiên 2026-12-26 (v6 — Review cuối & gia cố biên dữ liệu Python)
- **File đổi:** `chay_bang_vang.py`, `changelog.md`
- **Thay đổi chính:** Chặn `max_row` khi đọc `KV!A3:E8`, sửa `idx_sap` guard, và trả `None` cho `delta_tc` tổng Chi nhánh nếu chưa có snapshot ngày trước hợp lệ.


### Phiên 2026-12-26 (v5 — Bổ sung badge tổng PA2 cho dòng Total Mục 1 & Mục 2)
- **File đổi:** `index.html`, `chay_bang_vang.py`, `changelog.md`
- **Thay đổi chính:** Tổng hợp `grp456_summary` & `grp23_summary` lên `branch_summary` ở Python (kèm fallback `calcBranchGroupSummary` ở JS), gắn badge PA2 vào dòng **TOÀN CHI NHÁNH MIỀN TÂY** (Mục 1) và dòng **BÌNH QUÂN KV** (Mục 2).
- **Schema / Key ảnh hưởng:** `branch_summary.grp456_summary`, `branch_summary.grp23_summary`.


### Phiên 2026-12-26 (v4 — Review 4 files & đồng bộ Excel loader PA2)
- **File đổi:** `index.html`, `changelog.md`
- **Thay đổi chính:**
  - Rà soát đủ 4 file (`index_10.html`, `changelog_3.md`, `chay_bang_vang_8.py`, `data_4.js`), `py_compile` pass, đối chiếu chéo toàn bộ tổng ASM/CH của `grp456` & `grp23_meta`.
  - Bổ sung gắn `grp456`, `grp23_meta`, `grp456_summary`, `grp23_summary` vào `loadFromExcelInput()` trong `index.html` để khi nạp file Excel trực tiếp không bị mất badge PA2.
- **Schema / Key ảnh hưởng:** `asms[].grp456_summary`, `asms[].grp23_summary`, `asms[].stores[].grp456`, `asms[].stores[].grp23_meta`.
- **Rủi ro / Lưu ý kiểm thử:** `delta_tc` sẽ bắt đầu có số so sánh từ snapshot `27/12/2026` trở đi.

### Phiên 2026-12-26 (v3 — Đồng bộ thứ tự nút sort với 5 cột bảng)
- **File đổi:** `index.html`
- **Thay đổi chính:** Đổi thứ tự nút sort trên `.toolbar-row-sort` thành `Năng suất` → `Tiến độ % NV` → `Tiếp cận` → `Nhóm 4–5–6` → `Nhóm 2–3`, giữ `active` mặc định ở `Tiến độ % NV`.

### Phiên 2026-12-26 (v2 — Fix bug gộp value-only & đồng bộ Git)
- **File đổi:** `chay_bang_vang.py`, `changelog.md`
- **Thay đổi chính:** Nối `merge_excel_files()` sang `copy_sheet_values_only()` cho sheet có PivotTable/công thức; thêm `changelog.md` vào `GIT_FILES`.

### Phiên 2026-12-26 (v1 — Review & hoàn thiện Mục 4 + Mục 5 Onepage)
- **File đổi:** `chay_bang_vang.py`, `index.html`, `data.js`
- **Thay đổi chính:** Bổ sung `target_t12` (`Target_NVML`), giữ `revenue_ladder` (`DTTH - CH T12`), đảo thứ tự Mục 4/Mục 5 theo đúng luồng dữ liệu.

---

## Quy ước cập nhật `changelog.md` cho các phiên sau

- **Chạy kiểm thử 26/12/2026:** Ngày chốt `26/12/2026` · `revenue_ladder.snapshot`: `22h 26/12/2026` · Mục 4 (`target_t12`, KV1–KV4, Grand Total `61,7%`) & Mục 5 (`revenue_ladder`, `DTTH - CH T12`, Grand Total `80,1%`) hiển thị đầy đủ, không lỗi console.
