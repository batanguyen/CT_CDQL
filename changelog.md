# CHANGELOG — Bảng Vàng 4 Đường Đua (Chi nhánh Miền Tây)

Tài liệu này đóng vai trò **bộ nhớ phiên & nhật ký điều chỉnh** cho bộ công cụ Bảng Vàng 4 Đường Đua. Khi mở phiên mới hoặc cần review sâu, hãy đính kèm file này cùng bộ lõi (`chay_bang_vang.py`, `index.html`, `data.js`).

---

## Trạng thái hiện tại (Snapshot 26/12/2026 — Đã fix bug gộp)

- **Chốt dữ liệu chính:** `26/12/2026` (Ngày 19), Hero `683,9 TỶ`, Tiến độ Trong PB `18,41%`, Ngoài PB `3,52%`, `4.452` khách đồng ý, `Gọi 5 chốt 1`.
- **Mục 4 (`revenue_ladder`):** Đọc từ sheet `DTTH - CH T12` (`A3:G8` + `FC T12/2026`), có tính bù `%HT`, `MTG`, `DTBQ/ngày` khi thiếu cache.
- **Mục 5 (`target_t12`):** Đọc từ sheet `Target_NVML` (copy value-only từ `CN-MTY-Target-CT CDQL (final).xlsx` sheet `KV!A3:E8`), sắp xếp `KV1 → KV4`, Grand Total `1.107,86 Tỷ` / đã giải quyết `683,96 Tỷ` (`61,7%`), còn lại dương hóa `423,90 Tỷ`.
- **Lịch sử đối chiếu (`history_snapshots.json`):** Có 5 mốc ngày `22/12`, `23/12`, `24/12`, `25/12`, `26/12` (63–64 cửa hàng/ngày).

---

## Lịch sử điều chỉnh theo phiên

### Phiên 2026-12-26 (v2 — Fix bug gộp value-only & đồng bộ Git)
- **File đổi:** `chay_bang_vang.py`, `changelog.md`
- **Thay đổi chính:**
  - Nối `merge_excel_files()` sang `copy_sheet_values_only()` cho các sheet có PivotTable (`_pivots`) hoặc công thức (`=...`), khắc phục triệt để bug định nghĩa xong nhưng chưa gọi.
  - Thêm `changelog.md` vào `GIT_FILES` để lưu lịch sử phiên cùng `data.js` và `index.html`.
- **Schema / Key ảnh hưởng:** `revenue_ladder`, `target_t12`, `history_meta`.
- **Rủi ro / Lưu ý kiểm thử:** Khi chạy `python chay_bang_vang.py`, đối chiếu `revenue_ladder.snapshot` với `meta.updated_at` để đảm bảo không lệch ngày chốt.

### Phiên 2026-12-26 (v1 — Review & hoàn thiện Mục 4 + Mục 5 Onepage)
- **Giữ tên sheet `DTTH - CH T12`:** Bóc đúng vùng `A3:G8` và dòng `FC T12/2026`, bổ sung tính bù khi thiếu cache.
- **Sửa lỗi Mục 4 trống trên UI:** Gọi `renderAsmLadderBox()` trong `renderAll()`, làm đậm `select.asm-select`.
- **Bổ sung Mục 5 Onepage (`target_t12`):** Copy value-only `KV!A3:E8` sang `Target_NVML`, 4 KPI strip + Donut + 4 thanh ngang (`KV1 → KV4`) + Grand Total, ngưỡng màu `>= 70%` Xanh, `60–69%` Vàng, `< 60%` Đỏ, số còn lại dương hóa.
- **Đồng bộ luồng nạp song song:** `data.js`, `data.json` và `📊 Excel` (`Target_NVML` fallback `KV`).
