---
name: data-analysis
description: "Đọc và phân tích dữ liệu marketing từ Excel (.xlsx/.xls), CSV, Google Sheets; chuẩn hóa dữ liệu (số kiểu Việt Nam, ngày dd/mm/yyyy, dòng trùng/rỗng); tính KPI (CTR, CPC, CPM, CPA, CR, ROAS, ER, tăng trưởng…); so sánh hiệu suất giữa các kỳ báo cáo (tuần/tháng/quý, MoM, YoY). Dùng khi người dùng gửi file số liệu, link Google Sheets, hoặc yêu cầu \"phân tích dữ liệu\", \"tính KPI\", \"so sánh kỳ\", \"chuẩn hóa dữ liệu\"."
---

# Data Analysis – Phân tích dữ liệu marketing

## Nguyên tắc bắt buộc

- **Chỉ tính trên dữ liệu thật.** Không ước lượng, không điền số thiếu, không làm tròn khiến sai lệch.

- Khi 2 nguồn cùng chỉ số cho tổng khác nhau (ví dụ lượt xem cấp trang theo ngày ≠ tổng lượt xem cấp bài viết), **báo cả hai, nêu chênh lệch** và giải thích phạm vi đo; số tổng quan của trang ưu tiên nguồn cấp trang, xếp hạng nội dung dùng nguồn cấp bài viết. Ô trống giữ là trống và báo cáo số ô trống.

- Mọi bảng kết quả ghi **nguồn**: tên file / link, sheet, khoảng thời gian, số dòng dùng để tính, số dòng bị loại và lý do.

- Ghi **công thức** của từng KPI ngay dưới bảng. Khi một chỉ số có nhiều cách định nghĩa (ví dụ ER), nói rõ định nghĩa đang dùng.

- Chỉ so sánh các kỳ có cùng định nghĩa chỉ số và độ dài tương đương; nếu kỳ chưa trọn (ví dụ tháng đang chạy), cảnh báo và so sánh theo trung bình/ngày.

- Tương quan ≠ nhân quả: phần diễn giải dùng ngôn ngữ thận trọng, gắn nhãn \[Suy luận\].

## Công cụ đi kèm: ma-data.mjs (Node.js, không cần Python)

Đường dẫn: \${CLAUDE_PLUGIN_ROOT}/scripts/ma-data.mjs (Nếu biến không được thay thế, tìm file bằng Glob ~/.claude/plugins/\*\*/marketing-assistant/\*\*/scripts/ma-data.mjs.)

```bash
node "<ma-data.mjs>" profile  <file|URL Google Sheets> [--sheet "Tên sheet"]
node "<ma-data.mjs>" clean    <nguồn> [--sheet S] --out du_lieu_sach.csv   # hoặc .xlsx
node "<ma-data.mjs>" kpi      <nguồn> [--sheet S] --date "Ngày" --metrics "Lượt xem,Lượt tương tác,Người xem" \
                              --by month|week|day [--group "Nền tảng"] \
                              --ratio "ER=luot_tuong_tac/nguoi_xem*100" [--out kpi.xlsx]
node "<ma-data.mjs>" kpi      <nguồn> --group "Kỳ" --metrics "Lượt xem"          # gộp theo cột có sẵn, không cần ngày
node "<ma-data.mjs>" compare  <nguồn kỳ trước> <nguồn kỳ này> --metrics "reach,clicks,spend" --ratio "CPC=spend/clicks"
node "<ma-data.mjs>" top      <nguồn> --sheet S --rank luot_xem --n 5 [--asc] [--group ky] [--cols ngay_dang,tieu_de]                               [--ratio "ER=(cam_xuc+binh_luan+chia_se)/luot_xem*100"]   # Top/Bottom N; --rank nhận cả tên ratio
node "<ma-data.mjs>" profile  <nguồn> --all-sheets                  # hồ sơ mọi sheet một lần
# thêm --json để lấy JSON
```

- Tên cột trong --metrics/--date/--group nhận cả tên gốc tiếng Việt lẫn tên chuẩn hóa (không dấu, snake_case). Biến trong --ratio dùng tên chuẩn hóa.

- Chỉ đọc **bảng chính** của mỗi sheet: dừng ở dòng trống/dòng ghi chú đầu tiên và báo "⚠ Bỏ qua N dòng ghi chú/bảng phụ" (thêm --all-rows nếu cần đọc hết). Khi thấy cảnh báo này, đọc phần bảng phụ bằng Read/--all-rows nếu nó chứa thông tin cần thiết.

- kpi có cột so_ngay (số ngày có dữ liệu): kỳ chưa trọn → tự tính và trình bày thêm trung bình/ngày.

- Biến trong --ratio có thể là bất kỳ cột số nào (không bắt buộc nằm trong --metrics với top; với kpi/compare phải liệt kê trong --metrics).

- Tự nhận dòng tiêu đề (bỏ qua dòng tiêu đề báo cáo phía trên), đọc số dạng 1.234.567, 1,5%, 12K, 1,2tr; ngày dd/mm/yyyy, serial Excel.

- Google Sheets: link phải ở chế độ "Bất kỳ ai có đường liên kết – Người xem"; nếu không, dùng MCP Google Sheets (nếu đã cấu hình) hoặc yêu cầu người dùng tải .xlsx.

- Phân tích phức tạp hơn (pivot nhiều chiều, biểu đồ) → viết script Node ngắn dùng import \* as XLSX from 'file:///C:/.../scripts/vendor/xlsx.mjs' (trên Windows **bắt buộc dạng URL file:///**, đường dẫn C:/... sẽ lỗi ERR_UNSUPPORTED_ESM_URL_SCHEME). Lưu script tạm ngoài thư mục của người dùng. Máy hiện **không có Python**, không dùng pandas.

## Quy trình tự động

1.  profile mọi sheet liên quan → nắm cấu trúc, khoảng thời gian, chất lượng dữ liệu.

2.  Báo cáo vấn đề chất lượng (ô trống, trùng, cột lẫn kiểu, đơn vị không thống nhất) và cách xử lý.

3.  clean khi cần file sạch để đưa lên Google Sheets/Looker Studio.

4.  kpi / compare → bảng kết quả.

5.  Diễn giải: Điều gì xảy ra (số liệu) → Vì sao (giả thuyết có căn cứ, ví dụ bài đăng/chiến dịch cụ thể trong dữ liệu) → Nên làm gì (khuyến nghị đo được).

## Từ điển KPI

| **KPI**                   | **Công thức**                                             |
|---------------------------|-----------------------------------------------------------|
| CTR (%)                   | Clicks / Impressions × 100                                |
| CPC                       | Chi phí / Clicks                                          |
| CPM                       | Chi phí / Impressions × 1.000                             |
| CPA / CPL                 | Chi phí / Số chuyển đổi (lead)                            |
| CR (%)                    | Chuyển đổi / Clicks (hoặc Sessions) × 100 – ghi rõ mẫu số |
| ROAS                      | Doanh thu từ quảng cáo / Chi phí quảng cáo                |
| Frequency                 | Impressions / Reach                                       |
| % thay đổi                | (Kỳ này − Kỳ trước) / Kỳ trước × 100                      |
| Tăng trưởng follower ròng | Follow mới − Bỏ follow                                    |
| ER                        | Xem skill social-media-reporting (nhiều định nghĩa)       |

Xuất kết quả: bảng Markdown trong chat; file Excel/Word/PowerPoint qua skill office-deliverables; dashboard qua skill looker-studio-reporting.
