---
name: looker-studio-reporting
description: "Tạo và chỉnh báo cáo/dashboard trực tiếp trên Google Looker Studio từ nguồn Google Sheets – chuẩn bị dữ liệu dạng bảng chuẩn, kết nối nguồn, tạo trường tính toán (ER, CTR, tăng trưởng), dựng scorecard, biểu đồ, bảng, bộ lọc, so sánh kỳ – bằng công cụ trình duyệt được cấp quyền. KHÔNG xây website dashboard riêng. Dùng khi người dùng nhắc \"Looker Studio\", \"Data Studio\", \"dashboard\", \"báo cáo trực quan từ Google Sheets\"."
---

# Looker Studio Reporting

## Phạm vi

- Chỉ thao tác trên **Google Looker Studio** (lookerstudio.google.com) với nguồn **Google Sheets**. Không dựng web dashboard riêng (HTML/React/Streamlit…).

- Không bịa số liệu: dashboard chỉ hiển thị dữ liệu nguồn; không nhập số tay vào biểu đồ.

- Thao tác chia sẻ (công khai báo cáo, chia sẻ email, đổi quyền nguồn dữ liệu), xóa báo cáo/nguồn: **luôn hỏi người dùng trước**.

## Công cụ trình duyệt (dùng cái đầu tiên khả dụng)

1.  **Browser pane của Claude Desktop** (mcp\_\_Claude_Browser\_\_preview\_\*): thêm cấu hình vào .claude/launch.json của thư mục làm việc rồi preview_start:

```json
{ "name": "looker-studio", "url": "https://lookerstudio.google.com/" }
```

> Dùng preview_snapshot để đọc cây phần tử, preview_click/preview_fill để thao tác, preview_screenshot để xác nhận.

2.  **Playwright MCP** (máy chủ playwright của plugin, mở Chrome với hồ sơ riêng – người dùng đăng nhập Google 1 lần): browser_navigate, browser_snapshot, browser_click, browser_type, browser_take_screenshot.

3.  **Claude in Chrome** (nếu người dùng đã cài tiện ích). Nếu chưa đăng nhập Google: dừng lại, yêu cầu người dùng tự đăng nhập trong cửa sổ trình duyệt (không bao giờ hỏi hay nhập mật khẩu).

## Quy trình tự động

### Bước 1 – Chuẩn bị dữ liệu cho Looker (skill data-analysis)

- Mỗi tab = một mức chi tiết (grain): Kenh_ngay (ngày × nền tảng), Bai_dang (mỗi bài/video 1 dòng), Quang_cao (ngày × chiến dịch).

- Dạng bảng chuẩn (tidy/long): 1 dòng tiêu đề ở hàng 1, không ô gộp, không dòng tổng, không dòng trống; ngày yyyy-mm-dd; số không định dạng chữ; tên cột không dấu, snake_case. Dùng ma-data.mjs clean --out file.xlsx.

- Gộp Facebook + TikTok vào cùng bảng với cột nen_tang để lọc/so sánh.

### Bước 2 – Đưa lên Google Sheets

- MCP Google Sheets đã cấu hình → ghi trực tiếp.

- Hoặc qua trình duyệt: Google Drive → Mới → Tải tệp lên → mở bằng Google Sheets (bật "Chuyển đổi tệp tải lên").

- Hoặc người dùng tự tải lên và gửi link. Ghi lại spreadsheetId và gid từng tab.

### Bước 3 – Tạo báo cáo nhanh bằng Linking API (không cần bấm nhiều)

Mở URL (mỗi nguồn dữ liệu một alias ds0, ds1…):

```text
https://lookerstudio.google.com/reporting/create?r.reportName=<Tên báo cáo>
  &ds.ds0.connector=googleSheets&ds.ds0.spreadsheetId=<ID>&ds.ds0.worksheetId=<GID>
  &ds.ds0.datasourceName=<Tên nguồn>
```

(viết liền 1 dòng; mã hóa URL cho tiếng Việt). Có báo cáo mẫu → thêm c.reportId=\<ID mẫu\> để sao chép bố cục mẫu. Người dùng bấm "Thêm vào báo cáo"/"Chỉnh sửa và chia sẻ" để lưu.

### Bước 4 – Trường tính toán (Resource → Manage data sources → Add field)

| **Trường**                                                    | **Công thức Looker**                                       |
|---------------------------------------------------------------|------------------------------------------------------------|
| ER (%)                                                        | SUM(luot_tuong_tac) / SUM(nguoi_xem) – định dạng Phần trăm |
| CTR                                                           | SUM(clicks) / SUM(impressions)                             |
| CPC                                                           | SUM(chi_phi) / SUM(clicks)                                 |
| Tăng trưởng ròng                                              | SUM(follow_moi) - SUM(bo_follow)                           |
| Luôn chia **tổng cho tổng** (không lấy trung bình của tỷ lệ). |                                                            |

### Bước 5 – Bố cục chuẩn

1.  Tiêu đề + bộ chọn khoảng ngày (bật **So sánh: Kỳ trước**) + bộ lọc nen_tang.

2.  Hàng scorecard: Lượt xem, Người xem/Reach, Tương tác, ER, Follow mới – hiển thị % thay đổi so kỳ trước.

3.  Biểu đồ chuỗi thời gian (ngày) Lượt xem & Tương tác.

4.  Biểu đồ cột theo định dạng / pillar; biểu đồ tròn tỷ trọng nền tảng.

5.  Bảng Top bài đăng (tiêu đề, ngày, định dạng, views, ER) có heatmap.

6.  Trang 2: Quảng cáo (chi phí, CPC, CPM, CTR, kết quả).

7.  Chú thích nguồn dữ liệu + ngày cập nhật ở chân trang.

### Bước 6 – Kiểm tra

Đối chiếu tổng trong scorecard với kết quả ma-data.mjs kpi của cùng khoảng ngày; chụp màn hình xác nhận; gửi người dùng link báo cáo (chế độ xem).

## Bàn giao

Viết file hướng dẫn ngắn (Markdown/Word): nguồn dữ liệu, tab, trường tính toán, cách cập nhật dữ liệu kỳ sau.
