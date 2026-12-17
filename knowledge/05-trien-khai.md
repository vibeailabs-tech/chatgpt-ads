# 05 — Triển khai chiến dịch

## 44. Khởi chạy chiến dịch

https://help.openai.com/vi-vn/articles/20001209-launching-campaigns-in-ads-manager

Trước khi chạy: có tài khoản, tên và favicon, hồ sơ thanh toán và phương thức thanh toán, rồi mới tới chiến dịch, nhóm và quảng cáo.

Hai lối:

- Tạo có hướng dẫn trong Ads Manager.
- Tải workbook. Tạo → Tải lên hàng loạt, chọn mẫu Tiêu chuẩn, Nguồn cấp dữ liệu sản phẩm, hoặc Kết hợp.

Workbook có ba tab. Tên chiến dịch và tên nhóm phải khớp tuyệt đối giữa các tab. Không đổi tên tab hay header.

- Chiến dịch: tên không trùng, ngân sách đúng loại trong mẫu, ngày `YYYY-MM-DD`, một mục tiêu, quốc gia. Theo checklist `20001218`, ngày kết thúc trong file là 00:00 UTC đầu ngày ghi trong ô, không gồm phần còn lại của ngày. Không dùng Conversions cho feed trong bulk upload.
- Nhóm: tên chiến dịch khớp, tên nhóm không trùng, gợi ý ngữ cảnh là mảng JSON. Dùng các cột giá thầu đúng mẫu vừa tải cho tài khoản.
- Nếu mẫu hỗ trợ mục tiêu chi phí: đặt `bidding_strategy` là `target_cpc` cho Lượt nhấp hoặc `target_cpa` cho Lượt chuyển đổi. Điền cột cùng tên bằng **đơn vị tiền tệ tài khoản**, không dùng micros của API. Để trống `max_bid`.
- `max_bid` chỉ dùng khi mẫu còn hỗ trợ giá thủ công tương ứng: CPM tối đa cho Tiếp cận, CPC tối đa cho Lượt nhấp. Không tự thêm cột hoặc điền đồng thời giá tối đa và chi phí mục tiêu. Xem lịch thay đổi giá thầu ở bài 02.
- Quảng cáo: tên nhóm khớp, tiêu đề nên 16–24 và tối đa 50, mô tả nên 32–48 và tối đa 100, URL đích crawler vào được, ảnh PNG hoặc JPG vuông không quá 1200×1200 mở thẳng từ URL công khai.

Bài khởi chạy `20001209` (14.12.2026) và checklist `20001218` ghi tối đa 5.000 chiến dịch, 5.000 nhóm và 5.000 quảng cáo **mỗi tài khoản**. Bài tạo nhóm `20001211` (sửa 17.12.2026) ghi 10.000 nhóm **mỗi chiến dịch**. Hai con số khác phạm vi và cùng áp dụng: khi tải hàng loạt, trần 5.000 của tài khoản chạm trước, nên không dựa vào mức 10.000 để vượt. Kiểm tra mức giao diện thực sự cho phép.

Nhập bằng Excel: Tạo → Tải lên hàng loạt → file `.xlsx` → Nhập tệp. Đây không phải luồng tải CSV/TXT để cập nhật danh mục. Xử lý xong chưa chắc mọi hàng thành công. Kiểm tra từng dòng, đúng `ad_group_id` và URL trả về dữ liệu ảnh. Không gửi lại dòng đã tạo thành công với `ad_id` trống vì có thể tạo quảng cáo trùng.

Tạo có hướng dẫn: khi sẵn sàng chạy, kiểm tra trạng thái Đang hoạt động. Với cả hai cách, sau khi xét duyệt kiểm tra chiến dịch, nhóm và quảng cáo, rồi xác nhận phân phối bằng trạng thái, hiển thị và nhấp. Xem cả cảnh báo giá thầu ở nhóm quảng cáo để biết mức giá nào đang hạn chế phân phối. Chi tiêu có thể trễ 7–8 giờ; thấy 0 chưa chắc chưa phát sinh phí.

**Đối chiếu đơn vị khi chuyển giữa Excel và API.** Các số dưới đây chỉ minh họa cách nhập, không phải đề xuất chi tiêu.

| Dữ liệu | Cách ghi theo từng luồng |
|---|---|
| [Lịch chiến dịch](https://developers.openai.com/ads/reference/resources/campaigns/methods/create_campaign) | Excel: đầu ngày UTC (bài 11). API: `start_time`, `end_time` theo Unix **giây**. Bỏ `start_time` không hẹn chạy trễ. `timestamp_ms` của sự kiện CAPI lại dùng **mili giây**. |
| [Ngân sách và giá thầu](https://developers.openai.com/ads/bidding-and-budgets) | Excel: đơn vị tiền tệ tài khoản. Ads API: một đơn vị bằng 1.000.000 micros. Với giá thầu theo hiển thị, API nhận giá **mỗi hiển thị**, không phải mỗi nghìn: CPM 60 USD → 60 ÷ 1.000 × 1.000.000 = 60.000 micros/hiển thị. |
| [Giá sản phẩm](https://developers.openai.com/ads/product-feeds) và [giá trị sự kiện](https://developers.openai.com/ads/supported-events) | Giá trong CSV: `79.99 USD`. Cùng giá đó trong Delta API hoặc Pixel/CAPI: `amount` = `7999`, `currency` = `USD`. Theo số chữ số thập phân của tiền tệ, không nhân 100 cho mọi loại tiền và không dùng micros. |

[Xem trước qua API](https://developers.openai.com/ads/reference/resources/ads/methods/create_ad_preview) dùng quảng cáo đã gửi, kể cả đang tạm dừng, không dùng được với bản chỉ lưu nháp. Bản xem trước hết hạn sau 24 giờ, không xác nhận đủ điều kiện phân phối. Không gửi quảng cáo thật chỉ để xem thử.

## 45. Chiến dịch đầu tiên (video)

https://help.openai.com/vi-vn/articles/20001224-launching-your-first-chatgpt-ads-campaign-video

Video đi ba bước, không thêm quy tắc ngoài các bài chữ. Video nhúng từ YouTube: https://www.youtube.com/watch?v=oIehXl9z9YY

1. Tạo tài khoản ở `ads.openai.com`: đăng nhập email công việc, logo ở Settings, hồ sơ thanh toán, xác minh, mời thành viên.
2. Dựng chiến dịch có hướng dẫn hoặc bằng mẫu. Cấu trúc vẫn là chiến dịch (mục tiêu, ngân sách, ngày, nhắm), nhóm (chủ đề và gợi ý ngữ cảnh), quảng cáo (tiêu đề, mô tả, ảnh, trang đích). Gửi để xét duyệt.
3. Sau khi duyệt, xác nhận đang phân phối rồi xem hiển thị, nhấp, chi tiêu, CTR, CPC trung bình, CPM trung bình, và chuyển đổi nếu đã đo. Bảng, biểu đồ, CSV theo ngày hoặc lũy kế. Sửa nhỏ thì sửa trực tiếp. Sửa nhiều thì xuất rồi tải lên.

Chi tiết từng bước nằm ở bài thiết lập tài khoản, tạo chiến dịch, tạo nhóm, tạo quảng cáo và đo hiệu quả.
