---
name: social-media-reporting
description: "Phân tích và báo cáo hiệu quả Facebook Page và TikTok – tăng trưởng người theo dõi, lượt xem, reach, tương tác, Engagement Rate, hiệu quả từng bài/video, định dạng, khung giờ, content pillar, so sánh kỳ. Dùng khi người dùng gửi file export Meta Business Suite / Facebook Insights / TikTok Studio Analytics hoặc yêu cầu \"báo cáo fanpage\", \"báo cáo TikTok\", \"đánh giá nội dung\", \"engagement rate\", \"tăng trưởng follower\"."
---

# Social Media Reporting – Facebook & TikTok

## Nguyên tắc bắt buộc

- Số liệu chỉ lấy từ file export/ảnh chụp Insights do người dùng cung cấp hoặc từ công cụ được cấp quyền. **Không ước tính số liệu của trang khác**; với đối thủ chỉ dùng số công khai quan sát được (follower, view hiển thị) và ghi ngày quan sát.

- Nêu rõ định nghĩa chỉ số theo nền tảng (Meta đã thay "Reach/Impressions" bằng "Viewers/Views" từ 2024–2025 ở nhiều báo cáo; ghi đúng tên cột trong file).

- Kỳ chưa trọn → so sánh theo trung bình/ngày và cảnh báo.

## Nguồn dữ liệu & cách lấy (hướng dẫn người dùng khi chưa có file)

- **Facebook**: Meta Business Suite → Insights → Nội dung/Đối tượng → Xuất dữ liệu (.csv/.xlsx); hoặc Meta Business Suite → "Thông tin chi tiết" → "Xuất".

- **TikTok**: TikTok Studio (web) → Analytics → Tải dữ liệu (Overview, Content, Followers; tối đa 60 ngày gần nhất).

- **Quảng cáo**: Meta Ads Manager / TikTok Ads Manager → Báo cáo → Xuất.

## Định nghĩa Engagement Rate (luôn ghi rõ dùng định nghĩa nào)

| **Tên**                                                                                                                        | **Công thức**                          | **Ghi chú**                             |
|--------------------------------------------------------------------------------------------------------------------------------|----------------------------------------|-----------------------------------------|
| ER theo reach/viewers                                                                                                          | Tổng tương tác / Reach (Viewers) × 100 | Phổ biến cho Facebook                   |
| ER theo lượt xem                                                                                                               | Tổng tương tác / Views × 100           | Phổ biến cho TikTok/video               |
| ER theo follower                                                                                                               | Tổng tương tác / Follower × 100        | So sánh với đối thủ (dữ liệu công khai) |
| **Mặc định**: Facebook dùng ER theo người xem/reach; TikTok và xếp hạng bài/video dùng ER theo lượt xem. Ghi rõ trong báo cáo. |                                        |                                         |
| Tương tác = like/reaction + comment + share (+ save với TikTok) – liệt kê đúng thành phần có trong file.                       |                                        |                                         |

## Quy trình tự động

1.  Dùng ma-data.mjs profile --all-sheets (skill data-analysis) cho mọi file export.

2.  Tính tổng quan kỳ: follower đầu–cuối kỳ, follow mới, bỏ follow, tăng trưởng ròng & %; reach/viewers, views, tương tác, ER, click link, lượt truy cập trang.

3.  kpi --by week\|month cho xu hướng; compare cho kỳ này vs kỳ trước.

4.  **Hiệu quả nội dung**: xếp hạng Top/Bottom 5 bài theo views và ER bằng lệnh top (--rank, --asc, --group ky, --ratio); tổng hợp theo định dạng (Reels/Video/Ảnh/Carousel/Live), theo pillar (nếu có cột hoặc gắn nhãn thủ công – gắn nhãn là \[Suy luận\], ghi rõ), theo khung giờ/thứ đăng. Chỉ kết luận khi mỗi nhóm có đủ số bài (nêu n); n \< 5 → ghi "mẫu nhỏ, chưa đủ kết luận".

5.  **Đột biến**: ngày/bài vượt trung bình kỳ \> 2 lần → chỉ ra bài/chiến dịch tương ứng trong dữ liệu.

6.  **Đánh giá & khuyến nghị** theo cấu trúc: Kết quả nổi bật → Vấn đề → Nguyên nhân có căn cứ → Hành động kỳ tới (gắn KPI mục tiêu cụ thể, đo được).

## Cấu trúc báo cáo

1.  Tóm tắt điều hành · 2. Tổng quan KPI kỳ (bảng kỳ này/kỳ trước/% thay đổi) · 3. Tăng trưởng người theo dõi · 4. Lượt xem & tiếp cận · 5. Tương tác & ER · 6. Hiệu quả nội dung (Top/Bottom, định dạng, pillar, khung giờ) · 7. Quảng cáo (nếu có) · 8. Kết luận & kế hoạch kỳ tới · Phụ lục: nguồn dữ liệu, định nghĩa chỉ số.

Xuất Excel/Word/PowerPoint qua office-deliverables; dashboard qua looker-studio-reporting. Báo cáo dài → agent social-media-analyst.
