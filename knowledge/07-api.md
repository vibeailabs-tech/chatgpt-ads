# 07 — Ads API và đo lường cho nhà phát triển

https://developers.openai.com/ads

Tóm tắt các trang hướng dẫn của OpenAI Developers — Ads, đọc ngày 17.12.2026 từ bản tiếng Anh. Các trang này không ghi ngày sửa; mốc thời gian duy nhất là nhật ký thay đổi ở cuối tệp. Trang tham chiếu của từng endpoint không tóm tắt ở đây: mở đặc tả của đúng thao tác trước khi gọi. Khi trang hướng dẫn và đặc tả thao tác lệch nhau, ưu tiên đặc tả sau khi đã xác nhận điều kiện của tài khoản.

Mọi số tiền trong ví dụ của OpenAI là minh họa, không phải đề xuất chi tiêu. Theo `AGENTS.md`, mặc định chỉ soạn và kiểm tra yêu cầu; không gọi API làm thay đổi tài khoản, bật quảng cáo hay chi tiền khi người dùng chưa yêu cầu.

## Quy ước chung

Nguồn: [Overview](https://developers.openai.com/ads/api-overview), [Authentication](https://developers.openai.com/ads/api-reference/authentication), [Quickstart](https://developers.openai.com/ads/api-quickstart), [API reference](https://developers.openai.com/ads/reference/overview).

- Địa chỉ gốc `https://api.ads.openai.com/v1`, header `Authorization: Bearer <khóa>`. Tạo khóa Advertiser API ở trang Cài đặt của Ads Manager. **Mỗi khóa gắn với một tài khoản quảng cáo**; đối tác dùng khóa của đúng tài khoản khách. Giữ khóa trên máy chủ, không để trong mã trình duyệt hay kho mã.
- Hai loại khóa, hai máy chủ: khóa Advertiser API gọi `api.ads.openai.com` để thiết lập, quản lý, báo cáo; khóa Conversions API gọi `bzr.openai.com` để gửi sự kiện. SDK Pixel tải từ `bzrcdn.openai.com`.
- Phần lớn endpoint nhận JSON. Tải ảnh nhận JSON có `image_url` hoặc `multipart/form-data`.
- Cập nhật chiến dịch, nhóm, quảng cáo dùng `POST`. Cập nhật Delta sản phẩm dùng `PATCH`. Ảnh tải qua `/v1/upload`; tệp đối tượng tùy chỉnh tải qua `/v1/uploads`.
- `Idempotency-Key`: gửi trên endpoint tạo có hỗ trợ. Thử lại cùng một lần tạo thì giữ nguyên key và nội dung; tài nguyên mới thì key mới. Cùng key với nội dung khác trả về xung đột. Key này **bắt buộc** khi tạo nhóm dùng Maximize Results.
- Tài nguyên mới được tạo ở trạng thái tạm dừng. Đổi trạng thái bằng `/activate`, `/pause`, `/archive` trên chiến dịch, nhóm, quảng cáo. Đổi trạng thái không duyệt được mẫu bị từ chối và không kết thúc lượt xét đang chờ.
- Kiểm tra khóa bằng `GET /ad_account`: xem tên, URL, tiền tệ, múi giờ, trạng thái và các lượt xét duyệt trước khi tạo chiến dịch. Tài khoản ghi `active` vẫn có thể còn một lượt xét chưa xong.
- Giới hạn tần suất, áp theo cả tài khoản quảng cáo lẫn địa chỉ IP: 600 yêu cầu mỗi phút cho từng endpoint, 1.200 yêu cầu mỗi phút tổng cộng. Tạo bulk job có giới hạn riêng: 10 yêu cầu mỗi 10 giây cho mỗi tài khoản.
- Audit Logs ghi lại thay đổi trên tài nguyên của tài khoản. Có bản đặc tả OpenAPI để tải.

**Cài đặt nằm ở cấp nào:**

| Cấp | Cấu hình |
|---|---|
| Tài khoản quảng cáo | Thương hiệu, tiền tệ, múi giờ, quyền truy cập, giới hạn chi |
| Chiến dịch | Mục tiêu, ngân sách, lịch, nhắm địa lý và nền tảng, đối tượng bao gồm hoặc loại trừ, sự kiện chuyển đổi |
| Nhóm quảng cáo | Chiến lược giá thầu, gợi ý ngữ cảnh, hệ số giá thầu theo đối tượng, tập sản phẩm |
| Quảng cáo | Nội dung, ảnh hoặc mẫu sản phẩm, URL đích |

Trình tự của Quickstart: xác nhận tài khoản, tải ảnh, tạo chiến dịch, tạo nhóm, tạo quảng cáo `chat_card`, lấy Insights.

## Tài khoản, thương hiệu, giới hạn chi

Nguồn: [Account Management](https://developers.openai.com/ads/account-management), [Creative assets](https://developers.openai.com/ads/creative-assets).

- Ba tên: `legal_name` (tên pháp lý), `account_name` (tên nội bộ trong Ads Manager), `brand_name` (tên công khai trên quảng cáo). Trường cũ `name` đặt cả ba cùng lúc; không gửi chung với các trường riêng. Tên bỏ qua thì giữ nguyên. **Đổi tên pháp lý hoặc tên thương hiệu làm tạm dừng phân phối đến khi tài khoản qua xét duyệt.** Tiền tệ và múi giờ chọn lúc tạo, không sửa được.
- Biểu tượng nhà quảng cáo: tải ảnh với `purpose` = `account_favicon` rồi gán vào tài khoản. API có thể tự lấy biểu tượng từ website của khách. Trang Account Management ghi JPEG, PNG hoặc WebP tối thiểu 256×256 px; trang Creative Assets và API Partner Setup ghi tối thiểu 128×128 px. Dùng ảnh từ 256×256 px để thỏa cả hai. `preview_url` trả về chỉ là bản xem trước, không phải URL lưu lâu dài.
- Trạng thái và xét duyệt là hai thứ khác nhau: `status` (active hay paused), `review.status` (xét duyệt thương hiệu), `review.reason` (ví dụ `missing_favicon`), `account_integrity_review` (xét duyệt tài khoản riêng, có thể không được trả về). Thiếu đối tượng này không có nghĩa là đã duyệt hay bị từ chối. **Tài khoản không phân phối được cho đến khi xét duyệt thương hiệu được duyệt.**
- Tạm dừng tài khoản thì dừng phân phối ở mọi chiến dịch; kích hoạt lại chỉ cho phép phân phối khi các điều kiện khác cũng đạt. Kích hoạt tài khoản không có nghĩa mọi chiến dịch đang bật, mọi quảng cáo đã duyệt hay mọi ngân sách còn tiền.
- Cửa sổ giới hạn chi của tài khoản (chỉ một số tài khoản có): trần tổng chi của mọi chiến dịch trong một khoảng ngày. `start_date` tính cả ngày đầu, `end_date` không tính ngày cuối, theo múi giờ tài khoản. Các cửa sổ không được chồng nhau; đặt trước tối đa 60 cửa sổ tương lai. Không đổi được ngày bắt đầu của cửa sổ đang chạy, không giảm số tiền xuống dưới mức đã chi, không sửa hay xóa cửa sổ đã xong.
- Giới hạn tài khoản không chia ngân sách cho từng chiến dịch và độc lập với ngân sách chiến dịch: chiến dịch còn ngân sách vẫn dừng khi giới hạn tài khoản đã hết, và nâng ngân sách chiến dịch không vượt được giới hạn đó. Xóa hoặc nâng một giới hạn đã cạn có thể làm phân phối chạy lại.

## Thiết lập cho đối tác API

Nguồn: [API Partner Setup](https://developers.openai.com/ads/api-partner-setup).

- Cần khóa Ads API của tài khoản khách, quyền vào website và tài sản thương hiệu của khách, và nơi lưu bí mật phía máy chủ.
- Cập nhật thương hiệu, quản lý Pixel và tạo khóa CAPI phải được bật cho tài khoản khách. Cập nhật thương hiệu trả 403, hoặc `/conversions/pixels`, `/conversions/api_keys` trả 404, thì liên hệ đại diện đối tác của OpenAI. Tạo chiến dịch chuyển đổi trả 403 `Conversion bidding is not enabled` cũng xử lý như vậy.
- Nếu `review.reason` là `missing_favicon`, tải và gán biểu tượng trước, rồi đợi `review.status` thành `approved`.
- Pixel web tạo qua Ads API tự bật so khớp nâng cao tự động.
- Khi gửi sự kiện thay nhà quảng cáo, đặt cùng một `integration_source` trên mọi yêu cầu CAPI: 1–64 ký tự ASCII, bắt đầu bằng chữ hoặc số, chỉ gồm chữ, số, dấu chấm, gạch dưới, gạch ngang. Trường này không ảnh hưởng xác thực.
- Tạo chiến dịch ở trạng thái tạm dừng, chỉ kích hoạt khi nhóm và quảng cáo con đã sẵn sàng.

## Chiến dịch, nhóm và quảng cáo

Nguồn: [Campaign Management](https://developers.openai.com/ads/campaign-management).

- Chiến dịch: đặt rõ `bidding_type` là `impressions`, `clicks` hoặc `conversions`. Tìm theo tên là khớp chính xác, không phân biệt hoa thường và có thể trả nhiều kết quả; lưu ID làm định danh.
- Trước khi sửa cài đặt lồng nhau hoặc mảng, đọc tài nguyên hiện tại rồi gửi **đủ danh sách mong muốn**: nhắm mục tiêu và danh sách sự kiện chuyển đổi bị thay thế, không được gộp.
- Nhóm quảng cáo: `context_hints` gửi lên thay cả danh sách. Bỏ `bidding_config` thì giữ cấu hình giá hiện tại; gửi thì phải đủ trường bắt buộc. Nhóm đang bật vẫn phụ thuộc chiến dịch cha đang bật và quảng cáo đủ điều kiện.
- Quảng cáo `chat_card`: tiêu đề 3–50 ký tự, mô tả tối đa 100, URL đích HTTP hoặc HTTPS tối đa 2.048 ký tự và crawler quảng cáo của OpenAI vào được. Ảnh JPEG, PNG hoặc WebP, tối thiểu 640×640 px. Tệp ảnh và nhóm phải thuộc cùng tài khoản. **Tạo quảng cáo là gửi nội dung đi xét duyệt.**
- Sửa nội dung tạo một phiên bản mới và bắt đầu lượt xét duyệt mới; gửi đủ nội dung mong muốn. Không chuyển được quảng cáo sang nhóm khác.
- Quảng cáo nhiều ảnh: 4–6 ảnh vuông khác nhau, tải từng ảnh rồi gửi `creative.file_ids` theo thứ tự hiển thị; một tiêu đề, một mô tả, một URL đích chung. Tài khoản phải được bật tính năng này; dùng trong chiến dịch tiêu chuẩn mục tiêu Reach, Clicks hoặc Conversions; dùng giá thầu cố định trừ khi tài khoản được bật nhiều ảnh với giá thầu tự động. Không gửi cùng lúc `file_id` và `file_ids`; không nhận `image_crop`, `price`, `business_agent_id`. Phản hồi có mảng `creative.images`.
- Khi sửa quảng cáo nhiều ảnh: gửi `type`, `title`, `body`; bỏ `file_ids` để giữ ảnh, hoặc gửi cả mảng 4–6 ảnh mới; bỏ `target_url` để giữ đích. Trang này nói phải tạo quảng cáo mới để đổi từ một ảnh sang nhiều ảnh; đặc tả Update Ad cho phép đổi trực tiếp khi đủ điều kiện (bài 41).
- Bản xem trước cho thấy hình thức, không xác nhận đủ điều kiện phân phối.

**Tham số theo dõi.** Đặt `landing_page_configuration.query_string_template` ở chiến dịch, nhóm hoặc quảng cáo; cài đặt theo dõi của tài khoản là mặc định. Tham số từ các cấp được gộp; cùng một khóa thì cấp ưu tiên cao hơn thắng, áp dụng cho mọi khóa chứ không riêng `utm_*`.

- Thứ tự từ thấp đến cao: URL trong feed (nếu có) < tài khoản < chiến dịch < nhóm < quảng cáo. Tham số đã cấu hình ghi đè khóa trùng trong URL feed; khóa của feed không bị trùng thì vẫn nằm trong URL cuối. Ví dụ: feed có `utm_medium=search&source=feed&offer=spring`, chiến dịch đặt `utm_medium=paid&source=campaign`, URL cuối là `utm_medium=paid&source=campaign&offer=spring`.
- Thứ tự cũ cho feed đặt URL feed cao nhất (tài khoản < chiến dịch < nhóm < quảng cáo < feed). Trang hướng dẫn ghi tài khoản còn dùng thứ tự cũ phải chuyển chậm nhất 05.11.2026, mốc này đã qua tại ngày đọc; admin tài khoản chuyển bằng Switch now trong biểu ngữ Feed tracking is changing của Ads Manager. Nếu tài khoản vẫn hiện biểu ngữ đó, kiểm tra URL cuối thực tế trước khi tin vào thứ tự mới.
- Bài Help Center `20001214` (bài 24) mô tả giao diện: tham số đã có sẵn trên URL quảng cáo không bị cấp chiến dịch, nhóm hay quảng cáo ghi đè. Hai nguồn nói về hai lớp khác nhau; kiểm tra URL cuối thực tế sau khi lưu.

**Bulk operations.** Một job tạo hoặc sửa nhiều chiến dịch, nhóm, quảng cáo không đồng bộ: tối đa 1.000 thao tác, thân yêu cầu tối đa 16 MiB. `validate_only: true` chỉ kiểm tra. Gửi thành công trả HTTP 202 kèm ID job.

- Loại thao tác: `campaign.create`, `campaign.update`, `ad_group.create`, `ad_group.update`, `ad.create`, `ad.update`. Mỗi thao tác cần `operation_id` riêng; mỗi thao tác tạo có `idempotency_key` riêng. Nhóm tham chiếu chiến dịch cha cùng job bằng `campaign_idempotency_key`, quảng cáo tham chiếu nhóm bằng `ad_group_idempotency_key`.
- Lược đồ bulk khác lược đồ từng tài nguyên, ví dụ chiến dịch trong bulk dùng `max_budget_micros`. Không dán thân yêu cầu đơn vào bulk.
- Chờ `completed`, `partially_failed` hoặc `failed`, rồi đọc hết các trang kết quả: `created`, `updated`, `validated`, `failed`, `skipped`. `partial_failure: true` cho các thao tác không liên quan chạy tiếp; `false` bỏ qua phần còn lại. **Không chế độ nào hoàn tác thao tác đã thành công.** Thao tác phụ thuộc vào thao tác lỗi bị bỏ qua.
- Thử lại khi không chắc mạng: cùng key job và cùng nội dung. Thử lại job đã xong và lỗi: giữ key của các thao tác tạo, dùng key job mới, theo `retryable` và `retry_after_seconds`.

## Giá thầu và ngân sách

Nguồn: [Bidding & Budgets](https://developers.openai.com/ads/bidding-and-budgets).

| Mục tiêu (`bidding_type`) | Sự kiện tính phí (`billing_event_type`) | Chiến lược (`strategy`) |
|---|---|---|
| `impressions` | `impression` | `fixed_bid` |
| `clicks` | `click` | `fixed_bid`, `target_cpc`, `maximize_clicks` |
| `conversions` | `click` | `fixed_bid`, `target_cpa`, `maximize_conversions` |

Bảng của trang này chỉ liệt kê `click` cho chuyển đổi. Đặc tả tạo nhóm cho phép `impression` với tài khoản đã bật oCPM (bài 38).

- **Giá cố định:** `fixed_bid` với `max_bid_micros`. Một đơn vị tiền tệ bằng 1.000.000 micros: 2,50 USD là `2500000`. Với giá theo hiển thị, API nhận giá **mỗi lượt hiển thị**: CPM 60 USD là 60 ÷ 1.000 × 1.000.000 = `60000`. Giới hạn giá và độ chính xác tùy tiền tệ và mục tiêu.
- **Mục tiêu chi phí:** cần tài khoản và chiến dịch đủ điều kiện. `strategy` = `target_cpc` hoặc `target_cpa`, số tiền trong `target_micros`, không gửi `max_bid_micros`. Dùng ngân sách ngày trừ khi tài khoản hỗ trợ mục tiêu với ngân sách trọn đời.
- **Giai đoạn chuyển tiếp 18.11–31.12.2026:** trên tài khoản đã đăng ký, yêu cầu kiểu cũ gửi `max_bid_micros` khi tạo nhóm tiêu chuẩn đủ điều kiện hoặc đổi chiến lược có thể đặt thành mục tiêu trung bình, kể cả khi ghi `fixed_bid`. Nhóm feed giữ giá cố định với yêu cầu kiểu cũ. **Từ 01.01.2027 các trường Max Bid và Max CPC ngừng hỗ trợ.**
- Trước khi bật nhóm, đọc `bidding_config` trả về: mục tiêu có `target_strategy` và `target_micros`; giá cố định có `strategy` = `fixed_bid` và `max_bid_micros`.
- Chỉ đổi số tiền: giữ `billing_event_type` hiện tại. Giá cố định thì gửi số mới trong `max_bid_micros` và bỏ `strategy`. Mục tiêu thì gửi `strategy` bằng `target_strategy` hiện tại, số mới trong `target_micros`, không gửi `max_bid_micros`.
- **Maximize Results** (tên API của Đặt giá thầu thông minh): `maximize_clicks` cho chiến dịch nhấp, `maximize_conversions` cho chiến dịch chuyển đổi, dùng được cho chiến dịch tiêu chuẩn và feed. Cần ngân sách ngày, `billing_event_type: "click"`, không gửi `max_bid_micros`, không cấu hình hệ số theo đối tượng, và bắt buộc có `Idempotency-Key` khi tạo nhóm. Chiến dịch chuyển đổi cần đúng một cài đặt sự kiện chuẩn đang hoạt động.
- Hệ số giá thầu theo đối tượng chỉ dùng với `fixed_bid`. Khi chuyển sang Maximize Results phải xóa hệ số; chỉ khôi phục khi chiến lược đã lưu là `fixed_bid`.
- Đổi chiến lược phải khớp mục tiêu và loại ngân sách của chiến dịch. Chiến dịch đang dùng ngân sách trọn đời thì đổi sang ngân sách ngày trước. Mục tiêu chiến dịch và sự kiện chuyển đổi đã chọn không đổi được; muốn đổi thì tạo chiến dịch mới.
- `bid_too_low: true` cảnh báo giá có thể quá thấp để phân phối ổn định. Đây là hướng dẫn, không phải lệnh chặn. Cảnh báo không xuất hiện với nhóm không hoạt động hoặc trong 24 giờ sau khi sửa nhóm, nên không thấy cảnh báo chưa chứng minh giá đủ cạnh tranh.

**Ngân sách chiến dịch.** Gửi đúng một trường: `daily_spend_limit_micros` hoặc `lifetime_spend_limit_micros`.

- Số nguyên micros, không ký hiệu tiền, không dấu phân cách. 50 USD là `50000000`.
- Mức tối thiểu ngày tùy tiền tệ; gửi thấp hơn thì nhận lỗi kèm số tiền yêu cầu.
- Cập nhật là **đặt** số mới, không cộng thêm vào số cũ. Ngân sách trọn đời không giảm xuống dưới số đã chi.
- Đổi được từ trọn đời sang ngày, không đổi ngược qua cập nhật; cần ngân sách trọn đời thì tạo chiến dịch mới.
- Trước khi hạ ngân sách ngày, kiểm tra mọi nhóm chưa lưu trữ, kể cả nhóm tạm dừng: nơi quy tắc được áp dụng, ngân sách ngày phải không thấp hơn từng CPA mục tiêu, CPC mục tiêu và giá cố định thực tế sau điều chỉnh theo đối tượng.

## Nhắm mục tiêu và gợi ý ngữ cảnh

Nguồn: [Targeting](https://developers.openai.com/ads/campaign-targeting).

- Địa lý, nền tảng và đối tượng cùng áp dụng; khớp một điều kiện không vượt được điều kiện khác. Người thuộc cả đối tượng bao gồm lẫn loại trừ thì **loại trừ thắng**. Một ID đối tượng không nằm ở cả hai danh sách của cùng chiến dịch.
- Bao gồm đối tượng là giới hạn người đủ điều kiện. Hệ số giá thầu chỉ chỉnh giá cố định cho người khớp, người ngoài đối tượng vẫn đủ điều kiện.
- Địa lý: mã quốc gia ISO 3166-1 alpha-2 hoặc ID vị trí lấy từ `/geo_lookup/search`. Bao gồm bằng `targeting.locations.include`; loại trừ bằng `targeting.excluded_locations.countries` hoặc `.include`. Tối đa 2.500 ID trong danh sách bao gồm và loại trừ. Mã ISO hợp lệ chưa chắc được phép quảng cáo trong tài khoản.
- **Chiến dịch nguồn cấp sản phẩm mới chỉ nhắm và loại trừ ở cấp quốc gia.** Nhãn sản phẩm không giới hạn nơi người xem ở.
- Nền tảng, đặt ở `targeting.platforms.included`: `ios_app`, `android_app`, `web`. `web` gồm cả trình duyệt máy tính lẫn di động; người dùng iPhone mở ChatGPT bằng trình duyệt thuộc `web`. Nhật ký thay đổi 10.09.2026 thêm `desktop_web`, `ios_web`, `android_web` để tách từng loại web. Danh sách không được rỗng; bỏ trường này lúc tạo nghĩa là mọi nền tảng.
- Cập nhật chỉ riêng nền tảng được xử lý tách khỏi địa lý và đối tượng. Khi sửa địa lý hoặc đối tượng, đọc chiến dịch trước và gửi đủ cấu hình muốn giữ vì cập nhật có thể thay thế tiêu chí cũ.
- Gợi ý ngữ cảnh: tối đa 2.000 mỗi nhóm, không cần dùng hết. Gửi `context_hints` là thay cả danh sách; mảng rỗng xóa hết; bỏ trường thì giữ nguyên. Gợi ý không phải từ khóa khớp chính xác và không thay cho nhắm địa lý, nền tảng hay đối tượng. Ví dụ của OpenAI: thay “Shoes” bằng “Lightweight trail running shoes for rocky terrain”; “California customers” thì dùng nhắm địa lý, còn gợi ý mô tả tình huống dùng sản phẩm.

## Đối tượng tùy chỉnh

Nguồn: [Custom Audiences](https://developers.openai.com/ads/custom-audiences). Điều kiện về quyền dùng dữ liệu và cách băm nằm ở bài 23.

- Tệp CSV hoặc TXT, UTF-8, tối đa 500.000.000 byte, tải qua `/v1/uploads` với `purpose` = `custom_audience`. Khi tạo đối tượng phải gửi lại ID tệp, tên tệp, MIME type và kích thước chính xác.
- CSV dùng `identifier_resolution: "auto"` để xử lý các cột `email`, `phone_number`, `email_sha256`, `phone_number_sha256`, `gaid`. TXT một loại định danh dùng `identifier_type`; đường xử lý một loại nhận tối đa 5.000.000 định danh. Tên đối tượng ít nhất 3 ký tự. Có thể tạo đối tượng rỗng rồi thêm thành viên sau.
- Trạng thái: `upload_pending`, `processing`, `rockset_ingest_pending`, `publishing`, `ready`, `too_small`, `failed`, `archived`. `ready` chưa có nghĩa đủ điều kiện cho mọi mục đích.
- Số lượng trả về là khoảng bảo vệ quyền riêng tư: `under_25k`, `25k_100k`, `100k_500k`, `500k_1m`, `1m_5m`, `5m_plus`. `none` là chưa có số, không phải 0. **Không dùng khoảng số lượng để quyết định điều kiện**; hỏi danh sách đối tượng đủ điều kiện theo `inclusion`, `exclusion` hoặc `bid_multiplier`.
- Bao gồm và điều chỉnh giá cần khoảng 25.000 người khớp (ngưỡng lập kế hoạch công khai; biện pháp bảo vệ quyền riêng tư có thể làm lệch ranh giới). Loại trừ không có mức tối thiểu. Kết hợp cả hai thì phần còn lại vẫn phải đủ.
- Thao tác trên thành viên, không đổi ID đối tượng: Add và Remove (định danh gửi kèm hoặc tệp), Replace (chỉ tệp, bắt buộc `expected_revision`), Merge (gộp 2–64 đối tượng `ready` thành một đối tượng mới độc lập). Gửi kèm tối đa khoảng 10.000 định danh đi theo đường cập nhật nhỏ; thân yêu cầu tối đa 16 MiB, vượt thì 413.
- Mỗi thao tác trả về `operation_id`; phải hỏi lại đến khi `succeeded` hoặc `failed`. Yêu cầu được nhận chưa có nghĩa đã cập nhật xong, kể cả khi đối tượng vẫn ghi `ready`. Gặp 409 `custom_audience_operation_recovery_required` thì tiếp tục (resume) đúng thao tác đó; không gửi thao tác mới hay thao tác ngược để đoán.
- Hủy chỉ được với Add hoặc Remove trước khi bắt đầu áp dụng; hủy thành công trả `status: "failed"`. Replace và Merge không hủy được. Lưu trữ đối tượng là vĩnh viễn.
- Gắn vào chiến dịch qua đối tượng `targeting`: `custom_audiences.ids` để bao gồm, `excluded_custom_audiences.ids` để loại trừ. Chiến dịch chỉ loại trừ thì bỏ `custom_audiences`. Không gửi trường `exclusion_only` khi tạo: điều kiện phụ thuộc cách dùng đối tượng.
- Danh sách đối tượng đủ điều kiện trả kèm mã `policy_revision`; gửi lại mã đó để kiểm tra lại lựa chọn. Gặp 409 `custom_audience_policy_revision_mismatch` thì hỏi lại không kèm mã cũ. Máy chủ vẫn kiểm tra điều kiện lần nữa khi lưu chiến dịch hoặc nhóm.
- Thay đổi thành viên phải giữ được yêu cầu về quy mô của các chiến dịch và hệ số giá đang dùng đối tượng đó: bớt người khỏi đối tượng bao gồm, hoặc thêm người vào đối tượng loại trừ, có thể bị API từ chối. Dùng tệp thay cho định danh gửi kèm không vượt được kiểm tra này. Cập nhật chiến dịch hoặc nhóm trong lúc đang đổi thành viên có thể trả 409 `custom_audience_mutation_conflict` và không được áp dụng.
- Hệ số giá: `custom_audience_bid_multipliers` trong `bidding_config`, `bid_multiplier_micros` từ `100000` (0,1 lần) đến `10000000` (10 lần). Khớp nhiều đối tượng thì lấy hệ số cao nhất.

## Đo lường chuyển đổi

Nguồn: [Conversion Tracking](https://developers.openai.com/ads/conversion-tracking), [Measurement Pixel](https://developers.openai.com/ads/measurement-pixel), [Image tag](https://developers.openai.com/ads/image-tag), [Multiple pixels](https://developers.openai.com/ads/multiple-pixels), [Conversions API](https://developers.openai.com/ads/conversions-api), [Supported Events](https://developers.openai.com/ads/supported-events).

**Ba thành phần.** Nguồn dữ liệu nhận sự kiện từ website hoặc máy chủ. Cài đặt sự kiện chuyển đổi xác định sự kiện nào của nguồn được tính là chuyển đổi. Chiến dịch gắn cài đặt đó để báo cáo và, khi cấu hình, để tối ưu. Gửi sự kiện và tạo cài đặt là hai bước riêng.

- Nguồn dữ liệu trả hai giá trị: `pixel_id` dùng để khởi tạo Pixel, gửi sự kiện máy chủ và xem sự kiện gần đây; `id` dùng trong `source_ids` khi tạo cài đặt sự kiện. Mỗi cài đặt chọn một nguồn. Tích hợp chỉ có máy chủ vẫn cần Pixel ID nhưng không cần cài Pixel trên web.
- Chiến dịch nhấp và hiển thị gắn được cài đặt sự kiện để theo dõi chuyển đổi mà không đổi mục tiêu. Gửi `conversion_event_setting_ids` là thay cả danh sách. Chiến dịch tối ưu chuyển đổi cần đúng một cài đặt sự kiện chuẩn đang hoạt động ngay lúc tạo; không đổi được sau đó. Sự kiện tùy chỉnh không làm mục tiêu tối ưu.
- Sự kiện gần đây: mẫu của khoảng 15 phút vừa qua, dùng để thử. Kênh trình duyệt ghi `pixel_sdk`, kênh máy chủ ghi `server_to_server`. Báo cáo chuyển đổi đã phân bổ thì dùng Insights.

**Sự kiện chuẩn và kiểu dữ liệu:**

| Sự kiện | `data.type` | Dùng khi |
|---|---|---|
| `page_viewed` | `contents` | Người dùng vào hoặc xem một trang quan trọng |
| `contents_viewed` | `contents` | Xem một sản phẩm hoặc nội dung cụ thể |
| `items_added` | `contents` | Thêm hàng vào giỏ |
| `checkout_started` | `contents` | Bắt đầu thanh toán |
| `order_created` | `contents` | Hoàn tất mua hàng |
| `lead_created` | `customer_action` | Gửi biểu mẫu hoặc yêu cầu liên hệ |
| `registration_completed` | `customer_action` | Hoàn tất đăng ký tài khoản hoặc sự kiện |
| `appointment_scheduled` | `customer_action` | Đặt lịch hẹn, demo, tư vấn |
| `subscription_created` | `plan_enrollment` | Bắt đầu gói trả phí |
| `trial_started` | `plan_enrollment` | Bắt đầu dùng thử |
| `app_installed`, `app_opened` | `customer_action` | Chỉ qua CAPI, `action_source` = `mobile_app` |
| `custom` | `custom` | Hành động không có sự kiện chuẩn phù hợp |

- `data.type` phải khớp sự kiện. Có `amount` thì phải có `currency` (ISO 4217). `amount` là số nguyên theo **đơn vị nhỏ nhất** của tiền tệ: `8900` là 89,00 USD hoặc 8.900 JPY. `contents[].amount` là giá một đơn vị, `quantity` là số lượng, `amount` ở cấp sự kiện là giá trị cả sự kiện. Ví dụ của OpenAI: 2 món giá 799,00 TRY thì đơn giá `79900`, số lượng `2`, tổng `159800`.
- Tên sự kiện tùy chỉnh: 1–64 ký tự, chỉ chữ, số, gạch dưới, gạch ngang, bắt đầu và kết thúc bằng chữ hoặc số, không trùng tên sự kiện chuẩn, nên viết thường.
- `contents[]` chỉ nhận `id`, `name`, `content_type`, `quantity`, `amount`, `currency`; `group_id` và `variant_dict` chỉ có ở CAPI.

**Measurement Pixel.**

- Đặt đoạn mã ở gần đầu `<head>` của mọi trang cần đo; `pixelId` bắt buộc; `debug` ghi hoạt động ra console khi thử. Trình duyệt không cần khóa API.
- Sự đồng ý: gọi `oaiq("consent", false)` **trước** `init`, rồi `oaiq("consent", true)` khi khách đồng ý. Mặc định là `true` trừ khi đặt `false` hoặc Pixel tìm thấy lựa chọn từ chối đã lưu. Khi `false`, Pixel không gửi sự kiện và xóa hai cookie; sự kiện bị chặn không được gửi bù.
- CSP: thêm `https://bzrcdn.openai.com` vào `script-src` (và `script-src-elem` nếu có), `https://bzr.openai.com` cùng `https://bzrcdn.openai.com` vào `connect-src`, `https://bzr.openai.com` vào `img-src`. Không thêm `'unsafe-inline'` chỉ vì Pixel; dùng nonce hoặc hash.
- `oaiq("measure", tên sự kiện, dữ liệu, tùy chọn)`. Tùy chọn gồm `event_id` (gỡ trùng với máy chủ), `custom_event_name` (bắt buộc với sự kiện tùy chỉnh) và `opt_out`. OpenAI ghi rõ hiện không dùng dữ liệu từ Pixel hay CAPI để cá nhân hóa ở cấp người dùng; `opt_out` dành cho việc đó nếu sau này có, và không tắt đo lường.
- Dữ liệu người dùng: đặt đối tượng `user` trong `init`, không đặt trong từng lệnh `measure`. Gửi giá trị đã băm SHA-256 dạng 64 ký tự hex viết thường: `email_sha256`, `phone_number_sha256`, `external_id_sha256`, `first_name_sha256`, `last_name_sha256`; và giá trị thô `country`, `city`, `region`, `postal_code`. Có dữ liệu sau đăng nhập thì gọi lại `init` với đủ đối tượng `user`.
- Chuẩn hóa trước khi băm: email bỏ khoảng trắng hai đầu và viết thường. Số điện thoại giữ mã quốc gia, bỏ khoảng trắng, ngoặc, dấu chấm, gạch ngang, rồi **bỏ dấu `+` và các số 0 ở đầu**, còn 8–15 chữ số: `+1 (415) 555-2671` thành `14155552671`. Quy tắc này khác tệp đối tượng tùy chỉnh, nơi số điện thoại giữ dấu `+` (bài 23). Họ tên viết thường, bỏ khoảng trắng và dấu câu ASCII, **giữ nguyên dấu**: `José` thành `josé`. ID ngoài chỉ bỏ khoảng trắng hai đầu, giữ nguyên hoa thường.
- So khớp nâng cao tự động: khi bật, Pixel tự nhận thông tin khách được hỗ trợ trên website, băm SHA-256 trong trình duyệt rồi gửi kèm; không gửi giá trị thô.
- SDK tự làm: bắt `oppref` từ URL trang đích, lưu vào cookie `__oppref`, thêm origin trang làm `source_url`, đóng dấu thời gian và gộp các lệnh `measure` sát nhau.
- Cookie bên thứ nhất: `__oppref` hết hạn sau 30 ngày kể từ mỗi lần Pixel ghi một `oppref` không rỗng (đọc cookie không gia hạn); `__obref` hết hạn sau 365 ngày kể từ khi tạo. Trình duyệt có thể rút ngắn. Thời hạn cookie khác cửa sổ phân bổ.
- Phiên thử trong Ads Manager: Lượt chuyển đổi → Nguồn dữ liệu → menu ba chấm của Web Pixel → Kiểm thử. Nhãn Test kéo dài tối đa 30 phút, chỉ trên cùng origin; sự kiện thử vẫn tính vào dữ liệu thường. Thoát màn kiểm thử không tắt nhãn trên website.
- Pixel không hỗ trợ `app_installed`, `app_opened`. Không gọi CAPI trực tiếp từ mã trang.
- Nhiều Pixel ID trên một website: tải SDK một lần, gọi `init` cho từng ID. `measure` gửi tới mọi Pixel đã khởi tạo tại thời điểm gọi; `measureSingle` chỉ gửi tới Pixel được chỉ định. Trang có nhiều Pixel thì luôn ghi rõ `pixelId` khi cập nhật dữ liệu người dùng.

**Image tag.** Ảnh ẩn 1×1 gửi một sự kiện khi trang tải, không cần JavaScript: `https://bzr.openai.com/v1/sdk/events?pid=<PIXEL-ID>&event=page_viewed&data[type]=contents`.

- Chỉ đo được lúc tải trang, không đo nhấp hay gửi biểu mẫu diễn ra sau đó. Mỗi yêu cầu một sự kiện, không gộp lô. Chỉ hiển thị thẻ sau khi có sự đồng ý cần thiết.
- Tham số: `pid`, `event`, `data[type]` bắt buộc; `custom_event_name` khi `event=custom`; `event_id`, `oppref`, `data[<trường>]` tùy chọn. Mọi giá trị động phải mã hóa URL. Trường lạ bị từ chối.
- Không hỗ trợ đối tượng `user`. **Không đặt dữ liệu cá nhân, bí mật, ID phiên, định danh khách hay mã đơn vào tham số.** Thẻ không tự bắt `oppref`.
- Yêu cầu được nhận trả `200 image/gif`: sự kiện đã vào hàng xử lý, chưa xác nhận xử lý xong.
- Dùng trong `<noscript>` làm phương án dự phòng cho Pixel. Không đặt trong `<noscript>` nếu thẻ ảnh là tích hợp độc lập cần chạy cả khi trình duyệt có JavaScript.

**Conversions API (CAPI).** `POST https://bzr.openai.com/v1/events?pid=<PIXEL-ID>` với khóa CAPI, chỉ gọi từ máy chủ.

- Thân yêu cầu: `events` bắt buộc, `validate_only` và `integration_source` tùy chọn. Tối đa 1.000 sự kiện mỗi lô; một sự kiện lỗi làm cả lô thất bại. Yêu cầu `validate_only` không hiện trong theo dõi sự kiện.
- Mỗi sự kiện: `id` (dùng lại khi thử lại hoặc gửi cùng chuyển đổi qua kênh khác), `type`, `timestamp_ms` (Unix mili giây, trong vòng 7 ngày qua và không quá 10 phút ở tương lai), `data`. `source_url` bắt buộc khi `action_source` là `web`, có giao thức và tên máy chủ.
- `action_source`: `web`, `mobile_app`, `offline`, `physical_store`, `phone_call`, `email`, `other`.
- CAPI không tự bắt `oppref`: tự lấy và gửi nguyên chuỗi gốc ở cấp sự kiện. OpenAI khuyên gửi mọi sự kiện chuyển đổi, không chỉ sự kiện có `oppref`, để tính được chuyển đổi sau xem.
- `user` nằm trong từng sự kiện. Dùng các trường danh sách: `emails_sha256`, `phone_numbers_sha256`, `external_ids_sha256`, `first_names_sha256`, `last_names_sha256`, `regions`, `postal_codes`, `cities`, `countries`; mỗi danh sách tối đa ba giá trị, vượt thì HTTP 400. Thêm `obref` (giá trị cookie `__obref`, không băm), `ip_address` và `user_agent` của thiết bị người dùng, `android_advertising_id` (chỉ GAID của Android; IDFA không được hỗ trợ).
- Sự kiện vòng đời ứng dụng dùng Pixel ID của một nguồn dữ liệu web sẵn có. SDK di động gốc và nguồn dữ liệu di động chưa được hỗ trợ.
- Gỡ trùng giữa Pixel và CAPI: cùng Pixel ID, cùng tên sự kiện và cùng ID (`event_id` trên Pixel, `id` trên CAPI); với sự kiện tùy chỉnh thêm cùng `custom_event_name`. OpenAI giữ bản nhận đầu tiên và bỏ bản trùng đến sau.

**Chỗ tài liệu nhà phát triển chưa khớp nhau về chuyển đổi sau xem.** Trang Measurement Pixel và Conversions API ghi Ads Manager báo chuyển đổi sau xem thành chỉ số riêng ở cấp chiến dịch, không nằm trong Conversions, và CPA, tối ưu, tính phí vẫn dựa trên sau nhấp. Trang Reporting, nhật ký thay đổi 30.09.2026 và bài Help Center `20001214` (sửa 16.12.2026) ghi tổng Conversions gồm cả sau nhấp lẫn sau xem theo cửa sổ đã chọn; bài `20001412` ghi oCPM có thể tối ưu cả chuyển đổi sau xem. Dùng mô tả của Reporting và Help Center khi đọc báo cáo; đối chiếu cột Lượt chuyển đổi sau nhấp và sau xem khi con số quan trọng.

## Nguồn cấp sản phẩm qua API

Nguồn: [Product Feeds](https://developers.openai.com/ads/product-feeds), [đặc tả tệp sản phẩm](https://developers.openai.com/commerce/specs/file-upload/products). Luồng trong Ads Manager ở bài 39.

- Cần quyền API về feed cho tài khoản; chưa có thì liên hệ nhóm phụ trách tài khoản OpenAI. Tạo feed, cấu hình SFTP (mật khẩu hoặc khóa SSH; tạo mật khẩu mới thay mật khẩu cũ), tải tệp vào **thư mục gốc** SFTP, không dùng thư mục con. Chia nhiều tệp thì mỗi sản phẩm chỉ xuất hiện một lần.
- Chín trường bắt buộc của mỗi dòng: `item_id`, `title`, `description`, `url`, `brand`, `seller_name`, `image_url`, `availability`, `price`; cùng `target_countries` và `store_country`. Tiêu đề nên tối đa 150 ký tự, mô tả tối đa 5.000 ký tự, dạng văn bản thuần.
- `availability`: `in_stock`, `out_of_stock`, `pre_order`, `backorder`, `unknown`; để trống hoặc giá trị lạ làm dòng bị loại. `price` ghi theo đơn vị chính kèm mã tiền, ví dụ `79.99 USD`. `sale_price` phải lớn hơn 0, thấp hơn `price` và cùng tiền tệ.
- `is_ads_eligible`: đặt `true` cho sản phẩm muốn xử lý cho quảng cáo. Trong định dạng chung, bỏ trống nghĩa là tắt trừ khi feed có mặc định cho quảng cáo; feed tạo trong Ads Manager mặc định bật (bài 39). `ads_metadata` là đối tượng chuỗi dùng để lọc sản phẩm, ví dụ `{"custom_label_0":"summer"}`; không tự đặt khóa, xác nhận khóa khi thiết lập.
- Biến thể: mỗi lựa chọn một dòng với `item_id` riêng, cùng `group_id`, `listing_has_variations=true` và `variant_dict`. Giữ `item_id` ổn định, không dùng lại cho mặt hàng khác.
- Đánh giá: `review_count` và `star_rating` (thang 0–5) phải mô tả cùng một tập đánh giá của sản phẩm, không gồm đánh giá cửa hàng.
- Trạng thái lượt tải: `scanning`, `received`, `processing` là đang xử lý; `completed`; `completed_with_errors`; `skipped`; `failed`. Tải xong không có nghĩa mọi sản phẩm chạy được. Mã chẩn đoán: `missing_required_column`, `invalid_value`, `unsupported_file_type`, `invalid_sftp_directory_layout`.
- Cập nhật: đổi tiêu đề, giá, tình trạng hàng của mặt hàng có sẵn bằng Delta API (`PATCH`, chỉ gửi trường thay đổi, áp dụng không đồng bộ); thêm sản phẩm hoặc đổi trường khác bằng cách tải lại danh mục qua SFTP. Giữ danh mục nguồn khớp với thay đổi đã gửi qua Delta.
- Giá trong Delta API là số nguyên theo đơn vị nhỏ nhất: `{"amount": 7999, "currency": "USD"}`; với JPY, `7999` là 7.999 yên. Không dùng micros của ngân sách.
- Định danh trong Delta: `products[].id` là `group_id` nếu có nhóm biến thể, nếu không thì là `item_id`; `products[].variants[].id` là `item_id` của biến thể.
- Thay toàn bộ danh mục (`is_full_refresh`): khi bật, mỗi lần tải toàn bộ phải có đủ sản phẩm muốn giữ; sản phẩm thiếu bị xóa trong vòng một ngày. Đặt lại `false` không khôi phục sản phẩm đã xóa. Không áp dụng cho Delta.
- Ngừng bán một sản phẩm: đặt rõ `availability` là `out_of_stock`, không chỉ bỏ khỏi tệp.
- Xét duyệt sản phẩm: `GET /v1/feeds/{feed_id}/products` với `is_approved=false` liệt kê cả sản phẩm đang chờ lẫn bị từ chối. `review_status` là `approved`, `pending` hoặc `rejected`; `null` là chưa có trạng thái. Thêm `include_rejection_reasons=true` để lấy lý do; lý do `null` vẫn có thể đi với sản phẩm bị từ chối. Tài khoản không có quyền xem xét duyệt chỉ nhận danh sách, không có `review_status`. Khi có quyền, mỗi trang tối đa 100 ID.
- Tập sản phẩm: bộ lọc gồm `field`, `operator`, `values` (giá trị gửi dạng chuỗi, kể cả số). Mọi bộ lọc phải cùng đúng. Truy vấn thử trước khi lưu; `"filters": []` chọn cả feed. Cập nhật `product_set` là thay cả danh sách bộ lọc. `product_feed_id` của nhóm phải trùng feed của chiến dịch.
- Chiến dịch feed: `mode: "product_feed"` và `product_feed_id`; `mode`, mục tiêu và feed không đổi được sau khi tạo. Dùng được mục tiêu hiển thị, nhấp hoặc chuyển đổi. Quảng cáo dùng `creative.type` = `product_ad_template` với macro `{{brand}}`, `{{product.title}}`, `{{product.body}}`, `{{product.price}}`; ảnh và URL đích lấy từ sản phẩm. Mỗi nhóm feed tối đa một mẫu chưa lưu trữ.
- Không lưu trữ được feed đang gắn với chiến dịch hoặc nhóm chưa lưu trữ; tạm dừng chưa đủ.

## Nguồn cấp khách sạn

Nguồn: [Hotel feeds](https://developers.openai.com/ads/hotel-feeds).

- **Beta giới hạn, chỉ cho nhà quảng cáo thí điểm đã được duyệt**, không phải beta mở. Định nghĩa trường, quy tắc kiểm tra và tính năng có thể đổi trong giai đoạn này. Tài khoản không thấy tùy chọn Hotels thì hỏi nhóm phụ trách tài khoản OpenAI.
- Định dạng `hotel_property_v1`: mỗi dòng là một cơ sở lưu trú, không phải phòng, ưu đãi hay kỳ nghỉ theo ngày. Không dùng lược đồ feed sản phẩm. Tải bản chụp toàn bộ dạng CSV hoặc TXT phân cách bằng tab, UTF-8; giữ `hotel_id` ổn định; không tạo feed mới cho mỗi lần cập nhật.
- Tạo trong Ads Manager (Feeds → Create Feed → Hotels, rồi tải tệp, URL lưu trữ HTTPS hoặc SFTP) hoặc qua Ads API (chỉ SFTP).
- Cột bắt buộc: `hotel_id` (tối đa 100 ký tự), `name` (150), `description` (5.000), `url` (2.048), `images` (mảng JSON 1–20 ảnh), `location.address.city`, `location.address.country_code`, `location.coordinates.latitude`, `location.coordinates.longitude`. Mã quốc gia mô tả nơi đặt cơ sở, không phải nơi muốn hiện quảng cáo.
- OpenAI khuyên mạnh nên có `base_price` (giá khởi điểm tĩnh, ví dụ `149.00 USD`, không phải báo giá cho một kỳ nghỉ) và điểm đánh giá của khách đầy đủ. `star_rating` từ 1,0 đến 5,0 theo bước 0,5 là hạng sao của cơ sở, không phải điểm khách đánh giá.
- Chiến dịch dùng `feed_selection` với loại hàng tồn Hotel; không gửi kèm `mode` hay `product_feed_id` kiểu cũ. Nhóm dùng `feed_set` (không dùng `product_set`), feed ID phải trùng feed của chiến dịch. Mỗi nhóm feed một quảng cáo mẫu.
- Chiến dịch khách sạn chỉ nhắm được **cả quốc gia**: không hỗ trợ loại trừ địa lý, vị trí nhỏ hơn quốc gia hay giới hạn nền tảng. Bỏ `targeting` thì API dùng mặc định của tài khoản; kiểm tra danh sách quốc gia đã lưu trước khi kích hoạt.
- Bộ lọc tập khách sạn nhận các trường `country`, `region`, `city`, `category` và `ads_metadata.<khóa>`; chúng chọn cơ sở, không chọn nơi người xem ở. Không lọc được theo `hotel_id`; dùng nhãn trong `ads_metadata` (tối đa 50 mục). Mọi điều kiện phải cùng đúng, so khớp không phân biệt hoa thường.
- Chiến lược giá thầu dùng được cho tài khoản thí điểm phải hỏi nhóm phụ trách tài khoản OpenAI; ví dụ của trang dùng `fixed_bid`.
- Xem trước cần một cơ sở đang hoạt động, đủ điều kiện quảng cáo và đã được duyệt khớp bộ lọc; không có thì trả HTTP 422. Liên kết xem trước hết hạn sau 24 giờ, không kiểm tra tình trạng phòng theo ngày và không bảo đảm phân phối.

## Báo cáo qua Insights

Nguồn: [Reporting](https://developers.openai.com/ads/reporting), [Insights queries](https://developers.openai.com/ads/api-reference/insights).

- Bốn endpoint `GET`: `/v1/ad_account/insights`, `/v1/campaigns/{id}/insights`, `/v1/ad_groups/{id}/insights`, `/v1/ads/{id}/insights`. Báo cáo chuyển đổi riêng: `POST /v1/conversions/insights`.
- `time_granularity=none` cho tổng cả kỳ, `daily` cho từng ngày. Thêm `includes[]=zero_impression_items` vào báo cáo không phân đoạn để lấy cả đối tượng chưa có hiển thị. Mỗi yêu cầu một phân đoạn: quốc gia, thiết bị, nền tảng hoặc sản phẩm. Kết quả có phân trang.
- `ctr` là tỷ lệ: `0.04` nghĩa là 4%. `spend`, `cpc`, `cpm` trả về theo **đơn vị tiền tệ chính** (ví dụ `12.50`), không phải micros của ngân sách. `cpc` và `cpm` tính trên hoạt động đã chốt.
- Chỉ số chuyển đổi: `conversions` là chuyển đổi mục tiêu từ nhấp cộng xem trong cửa sổ đã chọn; `cpa` là chi tiêu chia cho `conversions`; `post_click_cvr` chỉ lấy chuyển đổi sau nhấp chia cho lượt nhấp; `order_created_attributed_sales` và `order_created_roas` dựa trên giá trị gửi kèm `order_created`. **`null` nghĩa là không có hoặc không tính được, không phải 0.**
- Cửa sổ: `attribution_window_days` nhận 7, 14, 30, mặc định 30; `view_through_attribution_window_days` nhận 0 hoặc 1, mặc định 1. Hai mặc định độc lập: đổi cửa sổ nhấp không tắt sau xem. Cùng đủ điều kiện thì nhấp được ưu tiên. Không còn chế độ báo cáo kiểu cũ.
- `attribution_time_basis` mặc định `ad_event_time` (ngày tương tác với quảng cáo); `conversion_time` dùng ngày xảy ra chuyển đổi và phủ ít hơn với sự kiện không phải mục tiêu. Ở báo cáo cấp quảng cáo của endpoint chuyển đổi, `conversion_time` trả `order_created_attributed_sales` là `null`.
- Dùng ngày trọn theo múi giờ tài khoản, tối đa 365 ngày. `date_range.until` tính cả ngày cuối; `unix_range.end` không tính mốc cuối.
- Endpoint chuyển đổi trả `conversions`, `click_through_conversions`, `view_through_conversions`. Thêm `"include": ["attributed_events"]` để xem cả sự kiện đã phân bổ không phải mục tiêu của chiến dịch. `event_names` lọc theo tên sự kiện chính xác đã có trong cài đặt chuyển đổi của tài khoản hoặc trong lịch sử sự kiện đã nhận; tên không hợp lệ trả HTTP 400. Trường `conversions` bên ngoài chỉ đếm chuyển đổi mục tiêu, còn `attributed_event_count` của từng sự kiện gồm cả hoạt động không phải mục tiêu. `include_zero_rows` mặc định `true`. Giới hạn 2.000 dòng tổng hợp và 2.000 dòng sự kiện; vượt thì HTTP 413, không trả một phần và không có con trỏ phân trang, phải chia nhỏ yêu cầu.
- Báo cáo sản phẩm: ghép `feed_id` với `item_id` để nối với danh mục; không có độ chi tiết theo giờ. `product.carousel_product_card_impressions` và `product.carousel_product_card_clicks` đo từng thẻ sản phẩm; hiển thị thẻ không phải lượt hiển thị tính phí, nhấp thẻ khác chỉ số nhấp quảng cáo.
- Báo cáo tác nhân doanh nghiệp được tài trợ: `window_days` là 1, 7, 14 hoặc 30 (mặc định 7), theo ngày UTC, không lọc theo chiến dịch.
- Độ mới: hiển thị, nhấp, CTR có trong vài phút và còn đổi; chi tiêu, CPC, CPM phản ánh hoạt động đã chốt nên cập nhật sau; chuyển đổi xử lý theo ngày, chờ ít nhất một ngày. Lấy chi tiêu mới nhất chia cho số nhấp mới nhất có thể khác `cpc` trả về; dùng chỉ số chi phí do API trả.
- Lưu trữ: báo cáo theo giờ khoảng 30 ngày; báo cáo không theo giờ (trừ sản phẩm) 365 ngày gần nhất; báo cáo sản phẩm khoảng 30 ngày.

## Xử lý sự cố qua API

Nguồn: [Troubleshooting](https://developers.openai.com/ads/troubleshooting).

- Quảng cáo không chạy: lấy `serving_issues` trên quảng cáo, nhóm, chiến dịch trước khi đổi giá hay tạo lại. Đi từ trên xuống: tài khoản (đang bật, xét duyệt xong, giới hạn chi còn), chiến dịch (đang bật, trong lịch, còn ngân sách, nhắm mục tiêu hợp lệ), nhóm (đang bật, giá khớp mục tiêu, tập sản phẩm có hàng đủ điều kiện), quảng cáo (đang bật, đã duyệt, nội dung và trang đích truy cập được).
- Mảng `serving_issues` rỗng không hứa có hiển thị: có thể do ít cơ hội phù hợp, nhắm quá hẹp, giá không cạnh tranh hoặc tập sản phẩm nhỏ. So báo cáo trên một khoảng đủ dài, không soi vài phút.
- `status` là trạng thái cấu hình; `review_status` là kết quả xét duyệt: `in_review`, `approved`, `rejected`. Quảng cáo `active` với `in_review` là đã bật nhưng chưa duyệt xong. Quảng cáo đã duyệt vẫn bị chặn bởi cấp cha tạm dừng.
- Phân phối thấp: loại các lệnh chặn rõ ràng, xem cảnh báo giá thấp, xem tổ hợp địa lý, nền tảng, đối tượng và loại trừ, rồi xem chiến lược. Tăng giá không giải quyết chiến dịch tạm dừng, giới hạn tài khoản đã hết hay quảng cáo bị từ chối. Với Maximize Results, thêm `max_bid_micros` không phải cách chỉnh được hỗ trợ. Mỗi lần đổi một thứ và ghi lại thời điểm.
- Lỗi API: sai loại khóa hoặc header (xác thực), sai tài khoản hoặc tính năng chưa bật (từ chối truy cập), thiếu trường hay cấu hình không tương thích (kiểm tra hợp lệ), sai ID hoặc sai tài khoản (không tìm thấy), dùng lại key với nội dung khác hoặc revision cũ (xung đột), vượt kích thước hay số thao tác (quá lớn), vượt tần suất. Sửa lỗi hợp lệ trước khi gửi lại; lỗi tạm thời thì thử lại có giới hạn với khoảng chờ tăng dần.

## Nhật ký thay đổi API

Theo trang Overview, đọc ngày 17.12.2026.

| Ngày | Thay đổi |
|---|---|
| 26.10.2026 | Tài khoản được bật tạo quảng cáo 4–6 ảnh vuông qua `creative.file_ids`. |
| 30.09.2026 | Bốn endpoint GET Insights chọn được cửa sổ nhấp, xem và mốc thời gian. Mặc định: 30 ngày sau nhấp, 1 ngày sau xem, thời gian sự kiện quảng cáo. Tổng chuyển đổi gồm cả sau xem nên có thể khác báo cáo trước đó. |
| 10.09.2026 | Nhắm nền tảng web chi tiết: `desktop_web`, `ios_web`, `android_web`; `web` vẫn gồm tất cả. |
| 09.09.2026 | Giới hạn chi hằng ngày của tài khoản cho tài khoản trả sau theo hóa đơn. |
| 25.08.2026 | Đối tượng tùy chỉnh có Add, Remove, Replace, Merge, tự nhận loại định danh, hỗ trợ đối tượng nhỏ và rỗng chỉ để loại trừ. |
| 19.08.2026 | Pixel thêm trường khớp điện thoại, họ, tên, khu vực, mã bưu chính. CAPI thêm trường danh sách và GAID của Android. |
| 16.07.2026 | CAPI nhận tham chiếu trình duyệt của Pixel qua `events[].user.obref`. |
| 16.06.2026 | Chiến dịch tối ưu chuyển đổi với `bidding_type: "conversions"` và một cài đặt sự kiện chuẩn. |
| 11.06.2026 | Insights phân đoạn theo sản phẩm, quốc gia, thiết bị; mở rộng sản phẩm chưa có hiển thị. |
| 03.06.2026 | Nhắm vị trí qua `/geo_lookup/search`; endpoint thiết lập và báo cáo chuyển đổi. |
