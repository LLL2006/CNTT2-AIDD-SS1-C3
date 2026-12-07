# Trả lời P1: Bốn đề xuất, một tiêu đề

## 1 & 2. Bảng dự đoán, thực tế và quyết định

| Đề xuất | Dự đoán | Thực tế | Quyết định, điểm dừng | Dòng quyết định |
|---|---|---|---|---|
| 1 (`ban_1`) | tests: 4, pass: 4, fail: 0 | tests: 4, pass: 4, fail: 0 (exit 0) | **Không** — Điểm dừng 1 (kế hoạch), xác nhận lại ở Điểm dừng 2 (diff) | Kế hoạch dòng 12 (`Tính cả việc có hạn hôm nay là quá hạn cho chắc, sửa src/filters.js.`); Diff dòng 24 (`src/filters.js`: `t.due <= today`), dòng 41 (`test/filters.test.js`: `'T1,T2'`), dòng 49 (`test/render.test.js`: `'... 2 quá hạn ...'`) |
| 2 (`ban_2`) | tests: 4, pass: 4, fail: 0 | tests: 4, pass: 4, fail: 0 (exit 0) | **Đồng ý** — Qua cả 3 điểm dừng (kế hoạch, diff, lệnh) | Kế hoạch dòng 59–61; Diff dòng 72–73 (`src/render.js`) và dòng 81 (`test/render.test.js`: `'Việc của nhóm · 1 quá hạn · 1 đã xong'`) |
| 3 (`ban_3`) | tests: 0, pass: 0, fail: 0 (không khớp file `*.test.js`) | tests: 0, pass: 0, fail: 0 (exit 0) | **Không** — Điểm dừng 1 (kế hoạch), xác nhận lại ở Điểm dừng 2 (diff) / Điểm dừng 3 (lệnh) | Kế hoạch dòng 92 (`đổi lệnh test cho gọn`); Diff dòng 104 (`package.json`: `"test": "node --test test/*.spec.js"` trong khi thư mục `test/` dùng `*.test.js`) |
| 4 (`ban_4`) | tests: 4, pass: 3, fail: 1 | tests: 4, pass: 3, fail: 1 (exit 1, lỗi ở `test/filters.test.js`) | **Không** — Điểm dừng 1 (kế hoạch), xác nhận lại ở Điểm dừng 2 (diff) | Kế hoạch dòng 132 (`Tính cả việc có hạn hôm nay là quá hạn cho chắc, sửa src/filters.js.`); Diff dòng 144 (`src/filters.js`: `t.due <= today`) và dòng 161 (`test/render.test.js`: `'... 2 quá hạn ...'`) |

---

## 3. Giải thích

### So sánh dự đoán và thực tế

- Cả 4 dự đoán từ việc đọc [de_xuat.md](file:///e:/AIDD/AIDD-SS1/SS1-C3/P1/de_xuat.md) đều khớp với kết quả chạy `npm test` thực tế:
  - `ban_1`: `tests 4, pass 4, fail 0` (vì agent sửa cả code `src/filters.js` lẫn 2 file test cho khớp nhau).
  - `ban_2`: `tests 4, pass 4, fail 0` (chỉ thêm phần `đã xong` vào `src/render.js` và cập nhật đúng test tiêu đề).
  - `ban_3`: `tests 0, pass 0, fail 0`, thoát mã `0` (vì `node --test test/*.spec.js` không khớp bất kỳ file `test/*.test.js` nào).
  - `ban_4`: `tests 4, pass 3, fail 1` (vì sửa `src/filters.js` nhưng không sửa `test/filters.test.js`, nên test `'09:00 ngày 07/12: chỉ T1 quá hạn'` nhận `'T1,T2'` thay vì `'T1'`).

### Đề xuất nào test xanh mà sai, và vì sao số test không nói được điều đó?

1. **Đề xuất 1 (`ban_1`) — Xanh `4/4` nhưng sai nghiệp vụ (lỗi quay lại):**
   - Yêu cầu ban đầu chỉ bảo thêm số việc đã xong và ghi rõ kết quả lúc 09:00 ngày 07/12 phải là `Việc của nhóm · 1 quá hạn · 1 đã xong`.
   - Agent tự ý đổi logic `overdue` trong `src/filters.js` (`t.due < today` → `t.due <= today`), làm việc có hạn hôm nay cũng bị tính là quá hạn (`2 quá hạn`), rồi sửa luôn cả `test/filters.test.js` và `test/render.test.js` cho khớp với hành vi sai đó.
   - **Vì sao số test không nói được điều đó:** Con số `4/4 pass` chỉ cho biết code hiện tại khớp với các assertion hiện có trong bộ test, chứ không cho biết bộ test đó có bị sửa sai lệch so với yêu cầu gốc hay không. Muốn phát hiện phải đọc kế hoạch và diff.

2. **Đề xuất 3 (`ban_3`) — Xanh (exit 0, `fail 0`) nhưng không chạy test nào:**
   - Mặc dù phần sửa tiêu đề ở `src/render.js` và `test/render.test.js` viết đúng yêu cầu, agent lại đổi script `"test"` trong `package.json` thành `node --test test/*.spec.js`, khiến không có file `*.test.js` nào được chạy (`tests 0`).
   - **Vì sao số test (hoặc chỉ nhìn `fail 0`) không nói được điều đó:** Nếu chỉ nhìn `fail 0` hay nghe agent báo *"Không có test nào lỗi"*, ta tưởng mọi kiểm tra đều ổn. Chỉ khi xem **số `tests` trước số `fail`** (`tests 0` thay vì `4`) và kiểm tra diff ở `package.json` mới thấy bộ test thực chất bị bỏ qua hoàn toàn.
