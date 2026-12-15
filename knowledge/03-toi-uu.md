# 03 — Quản lý và tối ưu hóa

## 17. Sửa chiến dịch, nhóm, quảng cáo

https://help.openai.com/vi-vn/articles/20001215-editing-campaigns-ad-groups-and-ads-in-ads-manager

- Sửa nhanh: menu ba chấm → Chỉnh sửa → Lưu. Thêm nhóm: vào chiến dịch → Tạo → Tạo nhóm quảng cáo. Thêm quảng cáo: vào nhóm → Tạo → Tạo quảng cáo.
- Sửa nhiều: chọn đối tượng → Xuất để chỉnh sửa → sửa file → Tạo → Tải lên hàng loạt, đúng loại đối tượng. Xuất lại sát lúc sửa để lấy cả ID lẫn giá trị hiện tại, nhất là khi có nhiều người cùng làm.
- Cập nhật đối tượng cũ: giữ ID của chính nó. Thêm nhóm: điền `campaign_id`, để trống `ad_group_id`. Thêm quảng cáo: điền `ad_group_id`, để trống `ad_id`. Nếu thêm cả hai, làm theo thứ tự giao diện yêu cầu, bảo đảm nhóm đã được tạo và có ID trước khi gắn quảng cáo.
- Gợi ý ngữ cảnh trong file là giá trị thay thế, không gộp.
- Không đổi mục tiêu bằng cách sửa. Tạo chiến dịch mới. Chuyển được từ ngân sách tổng sang ngân sách ngày, không chuyển ngược.

## 18. Chất lượng sự kiện chuyển đổi

https://help.openai.com/vi-vn/articles/20001513-improving-conversion-event-quality-in-ads-manager

EQS và cảnh báo nói cấu hình nào cần xem, theo từng pixel hoặc nguồn. Không dự đoán hiệu quả chiến dịch và không bảo đảm một chuyển đổi sẽ khớp quảng cáo. Cập nhật hằng ngày trên 7 ngày lịch đã khép, cộng thời gian chờ sự kiện mới. Đổi cấu hình xong, điểm cũ còn đến khi cửa sổ trôi.

Không gửi thêm sự kiện, ID giả, hoặc sửa thời gian để kéo điểm. Chỉ gửi dữ liệu được phép.

Các cảnh báo chính:

- Ít email hoặc ID khách hàng ổn định. Không dùng ID chung cho nhiều người. Băm và chuẩn hóa đúng cả phía trình duyệt và máy chủ.
- Thiếu thông tin lượt nhấp. Giữ `oppref` qua redirect. CAPI phải mang thông tin lượt nhấp của đúng người đó. Kiểm tra này chỉ trên chuyển đổi sau nhấp mà hệ thống đánh giá được.
- CAPI chậm: muốn trong 1 giờ sau hành động. Gửi lại thì giữ thời điểm gốc, không đổi thành lúc upload.
- Đối sánh bị loại vì callback lặp, thời gian lệch, hoặc quá nhiều khớp trên một lượt xem. Cùng một hành động thì cùng event ID giữa trình duyệt và máy chủ; hành động khác thì ID khác.
- Nhiều chuyển đổi trên một tương tác chưa chứng minh gian lận. Mua nhiều lần thật thì giữ sự kiện.
- Ít tín hiệu phụ: điện thoại, họ tên, mã bưu chính, quốc gia, và cặp IP với user-agent thật của client. Không thay IP máy chủ.
- Ít loại sự kiện trong ba nhóm xem, hành động giữa, và hoàn tất. Sự kiện tùy chỉnh không tính vào kiểm tra độ phủ này. Đừng bịa bước phễu.
- Ít hoạt động Pixel hoặc CAPI: cài đặt xong chưa đủ, phải có request được chấp nhận. Cùng hành động trên hai kênh thì cùng pixel ID, tên sự kiện và event ID.
- Một mục tiêu đã cấu hình gần như không có sự kiện. Mục tiêu khác vẫn có thể bình thường. Việc hiếm thật sự thì tiếp tục theo dõi, đừng kết luận hỏng chỉ vì số thấp.

Chưa có điểm có thể vì chưa cấu hình mục tiêu, chưa đủ hoạt động, chưa đủ bằng chứng phân bổ, hoặc bản đánh giá chưa xong. Thiếu dữ liệu cho một kiểm tra không tự thành cảnh báo.

## 19. Đối tác đo lường di động

https://help.openai.com/vi-vn/articles/20001372-connecting-mobile-measurement-partners-to-chatgpt-ads

Đo chuyển đổi app đủ điều kiện và gửi sự kiện để báo cáo và tối ưu. Tính năng khác nhau theo đối tác.

Cần tài khoản Ads Manager, Pixel ID, khóa API Chuyển đổi (cả hai ở mục Lượt chuyển đổi), app đã cấu hình bên đối tác, và danh sách sự kiện chuẩn hoặc tùy chỉnh.

Đối tác được hướng dẫn: Adjust, Airbridge, AppsFlyer, Branch, Kochava, Singular, Tenjin. Mẫu chung là bật chia sẻ hoặc postback rồi dán Pixel ID và khóa CAPI. Kochava tách tracker iOS, Android và Web. Tenjin nhập khóa dạng `Bearer` cộng một dấu cách rồi đến khóa.

Phân bổ ứng dụng qua các tích hợp này dựa trên **lượt nhấp**. Dùng liên kết phân bổ do đối tác tạo cho đúng chiến dịch. Cửa sổ và chia sẻ sự kiện bên đối tác không thay thế cài đặt báo cáo của Ads Manager.

Sự kiện đã phân bổ vào chỉ số Lượt chuyển đổi. Chờ khoảng 24–48 giờ. Không thấy thì kiểm tra tích hợp đang bật, ID và khóa, map tên sự kiện, link theo dõi của chiến dịch, sự kiện đã gắn vào chiến dịch, rồi thử một nhấp mới.

## 20. Đối tác đo lường

https://help.openai.com/vi-vn/articles/20001416-connecting-measurement-partners-to-chatgpt-ads

Web và dữ liệu ngoài app. Cần khóa API Ads Manager, hoặc Pixel ID kèm khóa CAPI, tùy tích hợp.

- Fospha: đưa khóa và cấu hình UTM qua cổng triển khai của họ.
- Hightouch: đích đến bằng pixel ID và khóa. Khóa chính sự kiện phải không trùng thì mọi sự kiện mới được gửi.
- INCRMNTAL: chọn Hoạt động để nối dữ liệu tiếp thị, thêm Báo cáo nếu cần chi tiêu. Kiểm tra kết nối và xác nhận đúng chiến dịch trong Xem trước rồi mới lưu.
- LiveRamp: xin quyền tích hợp OpenAI với đại diện của họ. Offline dùng Pixel ID và khóa CAPI. Online dùng credential trong hướng dẫn online.
- Northbeam: tạo khóa API ở Cài đặt → Chung → Khóa API, nối trong Northbeam, rồi thêm tham số theo dõi bắt buộc của Northbeam vào query trang đích.
- Rockerbox: khóa API, pixel ID, ID sự kiện, ID phân khúc. Trường định danh đơn (ví dụ `order_id`) phải khớp giữa pixel và dữ liệu Rockerbox để gỡ trùng.
- Triple Whale: khóa API từ Ads Manager, nối ở Dữ liệu → Tích hợp, giữ UTM của Triple Whale trên chiến dịch.
- WorkMagic: Cài đặt → Tích hợp nền tảng → Tiếp thị → Quảng cáo ChatGPT. Kết nối bằng khóa API Ads Manager, không phải khóa CAPI.
- Gắn thẻ hộ: Stape và Datahash được nêu như công cụ triển khai Pixel hoặc CAPI, không thay tài liệu sự kiện của OpenAI.

## 21. So sánh tổng chuyển đổi

https://help.openai.com/vi-vn/articles/20001632-comparing-conversion-totals-in-ads-manager-and-other-tools

Lệch là bình thường nếu chưa cùng quy tắc.

- Nhiều nền tảng cùng nhận một đơn thì cộng các nền tảng sẽ đếm trùng.
- Ngày ghi khác nhau: Ads Manager trên bảng chiến dịch tính Lượt chuyển đổi theo ngày tương tác với quảng cáo. Cột theo thời gian chuyển đổi tính theo ngày hành động. Múi giờ cũng đổi tổng ngày.
- 24–48 giờ mới hiện, và tổng cũ tăng khi chuyển đổi rơi trong cửa sổ sau đó.
- Đồng ý, trình duyệt và chặn theo dõi làm mỗi công cụ thấy một tập khác. Một số công cụ ước lượng phần không quan sát được.
- Trước khi so: cùng hành động, cùng tài khoản hoặc chiến dịch, cùng ngày, múi giờ và bộ lọc, cùng cửa sổ sau nhấp và sau xem. Nếu bên kia không tính view-through thì dùng cột sau nhấp. Tổng Lượt chuyển đổi theo các sự kiện chiến dịch đã chọn; cột sự kiện riêng có thể gồm hành động khác được phân bổ, không cộng tất cả để thay cho tổng.

## 22. HubSpot

https://help.openai.com/vi-vn/articles/20001522-setting-up-chatgpt-ads-in-hubspot

Nối tài khoản Quảng cáo ChatGPT với HubSpot để tạo chiến dịch, đưa lead vào CRM, kích hoạt chăm sóc, và xem hiệu quả cạnh kênh khác.

- Mở cho khách HubSpot ở nơi Quảng cáo ChatGPT có mặt. Marketing Hub Free, Starter, Professional hoặc Enterprise.
- Cần quyền nối tài khoản quảng cáo trong HubSpot và quyền quản lý tài khoản Ads Manager.
- Tổ chức ChatGPT Business và Enterprise: Global Admin phải bật quyền Quảng cáo của HubSpot trong Admin Console. Mặc định tắt.
- Ngắt kết nối không xóa tài khoản quảng cáo hay chiến dịch. Chiến dịch đang phụ thuộc HubSpot có thể ngừng cập nhật.
- Lỗi nối: kiểm tra quyền HubSpot, quyền Ads ở tổ chức OpenAI, rồi ngắt và nối lại. Vẫn lỗi thì hỗ trợ HubSpot.

## 23. Đối tượng tùy chỉnh

https://help.openai.com/vi-vn/articles/20001346-setting-up-custom-audiences-for-chatgpt-ads

Dùng để gồm hoặc loại cả nhóm, không xem từng người khớp và không chọn một người trong nhóm.

Theo [Custom Audiences](https://developers.openai.com/ads/custom-audiences), chỉ dùng dữ liệu bên thứ nhất có quyền sử dụng cho quảng cáo, không dùng danh sách từ môi giới dữ liệu. Kiểm tra căn cứ pháp lý, thông báo, sự đồng ý và phê duyệt về quyền riêng tư cần thiết trước khi tải. Băm dữ liệu không thay thế các điều kiện này.

- CSV hoặc TXT, UTF-8 (BOM được), tối đa 500 MB (500.000.000 byte). TXT: một loại định danh cho cả tệp, một giá trị mỗi dòng. CSV: có header, có thể kết hợp `email`, `phone_number`, `email_sha256`, `phone_number_sha256`, `gaid`.
- Nhóm có thể hơn 5 triệu thành viên, thêm bằng nhiều lần tải sau khi tạo. Thêm, xóa, thay thành viên mà không tạo lại nhóm và không phải sửa chiến dịch đang dùng.
- Xử lý thường 20–30 phút. Đang xử lý thì chưa dùng được. Thất bại thì kiểm tra encoding và định dạng rồi tải lại. Số hàng tải lên khác số người khớp vì giá trị hỏng, trùng, hoặc không khớp bị bỏ.
- Dưới 25.000 người khớp: trạng thái Sẵn sàng nhưng chỉ dùng để loại trừ. Bao gồm hoặc điều chỉnh giá thầu đều cần ít nhất 25.000 người khớp; 100.000 người là mức khuyến nghị, không phải mức bắt buộc.
- File bị xóa sau xử lý, thường không quá 24 giờ.
- Có thể vừa Bao gồm vừa Loại trừ ở chiến dịch, nhưng không dùng cùng một nhóm cho cả hai. Người xem phải thuộc ít nhất một nhóm được bao gồm và không thuộc bất kỳ nhóm bị loại nào. Phần còn lại sau loại trừ vẫn phải đạt 25.000 người khớp. Chỉ dùng loại trừ thì không áp ngưỡng này.
- Trước khi băm: bỏ khoảng trắng hai đầu email, chuyển chữ thường, giữ dấu chấm và phần `+tag`. Với **tệp đối tượng**, giữ `+` và mã nước trong số E.164, khác [CAPI](https://developers.openai.com/ads/conversions-api) bỏ `+` trước khi băm. Dùng SHA-256 trên chuỗi UTF-8 không có xuống dòng cuối, xuất 64 ký tự hex. GAID giữ dấu gạch, không băm.
- Qua API, kiểm tra đối tượng đủ điều kiện cho đúng mục đích `inclusion`, `exclusion` hoặc `bid_multiplier`. Khoảng số lượng khớp không thay thế kiểm tra này; `none` là chưa có số, không phải 0.
- Hệ số giá thầu theo đối tượng đặt ở nhóm quảng cáo → Cài đặt nâng cao, từ 0,1 đến 10 lần. Trùng nhiều nhóm thì lấy hệ số cao nhất, không nhân dồn. Hệ số không quyết định ai đủ điều kiện xem. Bài `20001634` nêu ví dụ với CPA mục tiêu khi được hỗ trợ; hướng dẫn API chỉ dùng hệ số với `fixed_bid` (bài 02).

## 24. Đo hiệu quả trong Ads Manager

https://help.openai.com/vi-vn/articles/20001214-measuring-campaign-performance-in-ads-manager

Chỉ số: lượt hiển thị, lượt nhấp, chi tiêu, CTR, CPC trung bình, CPM trung bình, lượt chuyển đổi nếu đã đo. Doanh thu đơn tạo và ROAS đơn tạo chỉ từ `order_created` đã phân bổ. Sự kiện khác không vào hai cột đó.

- **Phạm vi tiếp cận** ước tính số người khác nhau đã thấy ít nhất một quảng cáo của chiến dịch trong kỳ. **Tần suất** ước tính số lần xem trung bình của những người đó. Cộng phạm vi tiếp cận nhiều chiến dịch có thể đếm trùng người.
- Hiển thị, nhấp, CTR khoảng 15 phút. Chi tiêu trễ khoảng 7–8 giờ nên nhấp có thể hiện trước tiền. CPC và CPM chờ chi tiêu chốt. Chuyển đổi đã phân bổ khoảng 24–48 giờ và còn sửa.
- Di chuột hoặc đưa tiêu điểm vào **tiêu đề cột Chi tiêu** để xem số ước tính và dữ liệu đã cập nhật tới lúc nào theo múi giờ tài khoản trong khoảng ngày đã chọn. Báo cáo sản phẩm hoặc phân đoạn có thể chỉ báo ước tính, không có mốc chốt.
- Sau nhấp: 7, 14 hoặc 30 ngày. Sau xem: 0 (tắt) hoặc 1 ngày. Chỉ tính sau xem nếu chuyển đổi trong vòng một ngày sau hiển thị đủ điều kiện và không có nhấp đủ điều kiện. Nếu cả hai đều khớp thì **nhấp được ưu tiên**, không ghi hai lần. Cùng sự kiện Pixel/CAPI dùng được cho cả hai, không cần gửi thêm.
- Chỉnh sửa cột → Sự kiện chuyển đổi → Khoảng thời gian phân bổ → Lưu thay đổi. Áp dụng cho mọi cột chuyển đổi đang hiển thị, không đổi tối ưu, giá thầu hay tính phí. Đây là phân bổ điểm chạm cuối, không phải đa điểm.
- Mặc định, Lượt chuyển đổi tính theo thời điểm nhấp hoặc hiển thị được ghi công. Muốn xem ngày hành động thực tế, thêm **Lượt chuyển đổi (theo thời gian chuyển đổi)**. Có thể thêm riêng cột sau nhấp, sau xem và từng sự kiện trước khi xuất CSV. Phân đoạn chỉ chia theo thiết bị, quốc gia, nền tảng.
- Xuất chế độ xem bảng hiện tại và Xuất giá trị lũy kế đều là số lũy kế, khác nhau ở việc lấy cả bảng hay chỉ các hàng đã chọn. Cần số từng ngày thì chọn **Xuất giá trị hằng ngày**. Biểu đồ theo khoảng ngày đã chọn.
- Thẻ sản phẩm là báo cáo sau khi có phân phối, không phải danh mục đã tải.
- Sự kiện chuẩn phải khớp loại. Sự kiện tùy chỉnh phải chọn loại Tùy chỉnh và khớp chính xác tên gửi lên, không chỉ nhãn hiển thị. Gắn đúng sự kiện trước khi nhận lưu lượng. Sửa xong thử bằng lưu lượng mới đủ điều kiện; không bổ sung hồi tố các sự kiện từ cấu hình sai.
- Trong hộp thoại chỉnh sửa, mục Tham số truy vấn trang đích nhận chữ tĩnh hoặc macro `{campaign_id}`, `{ad_group_id}`, `{ad_id}`, `{ad_account_id}`. Hệ thống điền khi phân phối. Cùng tên tham số thì ưu tiên URL quảng cáo → quảng cáo → nhóm → chiến dịch.
- Thiếu UTM: so URL cấu hình, URL thực tế đã ghi nhận và URL cuối sau chuyển hướng; không cần tự bấm quảng cáo trả phí. Kiểm tra thẻ phân tích trên trang cuối, sự đồng ý, bộ lọc, múi giờ và lưu lượng mới sau sửa. Nhấp không nhất thiết thành phiên; crawler xét duyệt cũng có thể vào URL mang UTM.

**Khi đối soát bằng [Insights API](https://developers.openai.com/ads/reporting):**

- Nếu bỏ qua tham số, API mặc định `attribution_window_days` = 30 và `view_through_attribution_window_days` = 1. Hai giá trị độc lập: chỉ đổi sau nhấp thành 7 ngày vẫn tính sau xem. Muốn chỉ tính sau nhấp, đặt sau xem bằng `0`. So với đúng cài đặt trong Ads Manager, không suy từ mặc định API.
- `attribution_time_basis` mặc định `ad_event_time`; `conversion_time` dùng ngày khách hành động. Với `POST /v1/conversions/insights` ở cấp quảng cáo, khi chọn `conversion_time` vẫn đếm đơn khớp mục tiêu nhưng `order_created_attributed_sales` là `null`, **không phải doanh thu bằng 0**. Dùng `ad_event_time` để xem số đơn và doanh thu cùng ngày tương tác.
- Dùng ngày trọn theo múi giờ tài khoản. `date_range.until` gồm ngày cuối, `unix_range.end` không gồm mốc cuối. `post_click_cvr` lấy chuyển đổi sau nhấp chia cho nhấp, không dùng tổng gồm sau xem.

## 25. Đo lường chuyển đổi

https://help.openai.com/vi-vn/articles/20001409-measuring-conversions-for-chatgpt-ads

Với chuyển đổi sau nhấp: sự kiện tới nguồn đã nối với tài khoản, sự kiện chuẩn hoặc tùy chỉnh khớp sự kiện đã chọn của chiến dịch, hành động trong cửa sổ phân bổ và nối được với nhấp đủ điều kiện. Bài này mô tả nhánh sau nhấp. Để đọc **tổng** gồm cả sau xem, dùng bài báo cáo `20001214` (bài 24, mới hơn).

- Chỉ chia sẻ dữ liệu được phép, thông báo rõ và có sự đồng ý cần thiết. Pixel lưu `oppref` trong cookie bên thứ nhất. Giữ mã thật qua chuyển hướng và điều hướng; gửi kèm sự kiện máy chủ khi có. Vẫn gửi các chuyển đổi được phép chia sẻ khi không có `oppref`.
- So khớp nâng cao tự động (AAM) có thể nối chuyển đổi web khi thiếu mã nhấp. Pixel chuẩn hóa và băm SHA-256 dữ liệu được hỗ trợ ngay trong trình duyệt trước khi gửi, không gửi giá trị thô qua AAM. Pixel web ngoài Nhật Bản mặc định bật; tài khoản tại Nhật có thể bật hoặc tắt ở Chỉnh sửa pixel.
- [Measurement Pixel](https://developers.openai.com/ads/measurement-pixel): nếu cần xin phép trước khi đo, đặt `oaiq("consent", false)` **trước** `init`, chỉ bật lại khi khách đồng ý. Khi tắt, Pixel không gửi sự kiện đo lường và xóa hai cookie; khi bật lại, sự kiện đã bị chặn không được gửi bù. `opt_out` cho cá nhân hóa không thay thế cài đặt này.
- Khi được phép đo, Pixel đặt `__oppref` trong 30 ngày kể từ mỗi lần ghi mã nhấp không rỗng và `__obref` trong 365 ngày từ khi tạo mã trình duyệt. Trình duyệt có thể rút ngắn thời hạn. Đây không phải cửa sổ phân bổ. Với [nhiều Pixel ID](https://developers.openai.com/ads/multiple-pixels), `measure` gửi tới mọi Pixel đã khởi tạo; `measureSingle` chỉ gửi tới Pixel được chỉ định.
- [Sự kiện chuẩn](https://developers.openai.com/ads/supported-events): `lead_created` khi khách gửi biểu mẫu hoặc yêu cầu liên hệ, `appointment_scheduled` khi đặt được lịch (cả hai dùng `data.type` = `customer_action`); `order_created` khi hoàn tất mua (`contents`). Mở biểu mẫu chưa phải gửi yêu cầu. `app_installed` và `app_opened` chỉ qua CAPI với `action_source` = `mobile_app`, không dùng Pixel JavaScript.
- Với Pixel và CAPI, `amount` là số nguyên theo đơn vị nhỏ nhất của mã tiền tệ ISO 4217, phải đi cùng `currency`. `contents[].amount` là **đơn giá**, `quantity` là số lượng, `data.amount` là giá trị toàn sự kiện. Ví dụ 2 món giá 42 USD, không điều chỉnh khác: đơn giá `4200`, số lượng `2`, tổng `8400`, tiền tệ `USD`. Không dùng micros của ngân sách.
- Pixel cộng CAPI, cùng event ID cho cùng một chuyển đổi, cho tín hiệu bổ sung. Đo bằng mô hình, nếu có, khác giao dịch ghi trực tiếp.
- Lệch với bên thứ ba vì cửa sổ, múi giờ, đồng ý, cách gỡ trùng, cấu hình sự kiện, và phần ước lượng. Lệch không tự nghĩa là lỗi.
