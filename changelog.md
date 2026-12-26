# CHANGELOG — Bảng Vàng 4 Đường Đua (Chi nhánh Miền Tây)

Tài liệu này đóng vai trò **bộ nhớ phiên & nhật ký điều chỉnh** cho bộ công cụ Bảng Vàng 4 Đường Đua. Khi mở phiên mới hoặc cần review sâu, hãy đính kèm file này cùng bộ lõi (`chay_bang_vang.py`, `index.html`, `data.js`).

---

## Trạng thái hiện tại (Snapshot 26/12/2026)

- **Chốt dữ liệu chính:** `26/12/2026` (Ngày 19), Hero `683,9 TỶ`, Tiến độ Trong PB `18,41%`, Ngoài PB `3,52%`, `4.452` khách đồng ý, `Gọi 5 chốt 1`.
- **Mục 4 (`revenue_ladder`):** Đọc từ sheet `DTTH - CH T12` (`A3:G8` + `FC T12/2026`). *Lưu ý:* Trong bản `data_6.js` / `data_2.json` ngày 26/12, `revenue_ladder.snapshot` vẫn ghi `22h 22/12/2026` (cần đối chiếu lại ngày chốt với sheet `DTTH - CH T12`).
- **Mục 5 (`target_t12`):** Đọc từ sheet `Target_NVML` (copy value-only từ `CN-MTY-Target-CT CDQL (final).xlsx` sheet `KV!A3:E8`), sắp xếp `KV1 → KV4`, Grand Total `1.107,86 Tỷ` / đã giải quyết `683,96 Tỷ` (`61,7%`), còn lại dương hóa `423,90 Tỷ`.
- **Lịch sử đối chiếu (`history_snapshots.json`):** Có 5 mốc ngày `22/12`, `23/12`, `24/12`, `25/12`, `26/12` (63–64 cửa hàng/ngày).

---

## Các bug / lưu ý cần xử lý ở lần chạy tiếp theo

1. **`chay_bang_vang.py` — `merge_excel_files()` chưa gọi `copy_sheet_values_only()`:** Hiện hàm `copy_sheet_values_only()` đã được định nghĩa nhưng nhánh gộp vẫn gọi `copy_sheet_content()`, dễ làm mất cache giá trị của sheet có PivotTable hoặc công thức chưa tính sẵn.
2. **`chay_bang_vang.py` — `GIT_FILES`:** Đang là `["data.js", "index.html"]` (chưa bao gồm `changelog.md` nếu muốn track lịch sử phiên trên Git).
3. **Đồng bộ ngày chốt Mục 4:** Kiểm tra lại `snapshot` của `revenue_ladder` khi xuất `26/12/2026` để tránh lệch ngày so với `meta.updated_at`.

---

## Lịch sử điều chỉnh theo phiên

### Phiên 2026-12-26 (v3 — Đồng bộ thứ tự nút sort với 5 cột bảng)
- **File đổi:** `index.html`
- **Thay đổi chính:** Đổi thứ tự nút sort trên `.toolbar-row-sort` thành `Năng suất` → `Tiến độ % NV` → `Tiếp cận` → `Nhóm 4–5–6` → `Nhóm 2–3`, giữ `active` mặc định ở `Tiến độ % NV`.
- **Schema / Key ảnh hưởng:** Không đổi.
- **Rủi ro / Lưu ý kiểm thử:** Kiểm tra highlight cột (`th.col-active`) khi bấm từng nút sort trên desktop và mobile.


### Phiên 2026-12-26 (Review & hoàn thiện Mục 4 + Mục 5 Onepage)
- **Giữ tên sheet `DTTH - CH T12`:** Không đổi sang `8.Leo_thang_T12`; bóc đúng vùng `A3:G8` và dòng `FC T12/2026`, bổ sung tính bù `%HT`, `MTG`, `DTBQ/ngày` khi thiếu cache.
- **Sửa lỗi Mục 4 trống trên UI:** Thêm gọi `renderAsmLadderBox()` trong `renderAll()`, làm đậm `select.asm-select`.
- **Bổ sung Mục 5 Onepage (`target_t12`):**
  - Đặt `CN-MTY-Target-CT CDQL (final).xlsx` trong `input_files/`, copy value-only `KV!A3:E8` sang sheet `Target_NVML` trong `file_tong_hop.xlsx`.
  - Hiển thị 4 KPI strip + 1 Donut + 4 thanh ngang (`KV1 → KV4`) + Grand Total, ngưỡng màu `>= 70%` Xanh, `60–69%` Vàng, `< 60%` Đỏ, số còn lại dương hóa.
  - Đồng bộ luồng nạp song song cho `data.js`, `data.json` và `📊 Excel` (`Target_NVML` fallback `KV`).

---

## Quy ước cập nhật `changelog.md` cho các phiên sau

Mỗi lần sửa code, đổi schema hoặc chốt số mới, thêm 1 mục theo mẫu:
- **Chạy kiểm thử 26/12/2026:** Ngày chốt `26/12/2026` · `revenue_ladder.snapshot`: `13h 26/12/2026` · Mục 4 (`target_t12`, KV1–KV4, Grand Total `61,7%`) & Mục 5 (`revenue_ladder`, `DTTH - CH T12`, Grand Total `80,1%`) hiển thị đầy đủ, không lỗi console.

```markdown
### Phiên YYYY-MM-DD — <Tóm tắt ngắn>
- **File đổi:** `chay_bang_vang.py`, `index.html`, `data.js`
- **Thay đổi chính:** ...
- **Schema / Key ảnh hưởng:** `revenue_ladder`, `target_t12`, ...
- **Rủi ro / Lưu ý kiểm thử:** ...
```
