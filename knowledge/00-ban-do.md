# Bản đồ Quảng cáo ChatGPT

Mở [sổ vận hành](00-khi-chay.md) trước. Khi soạn nội dung, thiết kế, thiết lập hoặc kiểm tra, dùng bảng “Câu hỏi này mở bài nào” cuối tệp để tìm các bài cần đọc. Ngoài các bài Help Center, bộ kiến thức có bản tóm tắt [Chính sách quảng cáo](06-chinh-sach.md) và [Ads API cùng đo lường cho nhà phát triển](07-api.md).

Xem [mục lục](muc-luc.md) để biết ngày đối chiếu Help Center, chính sách và tài liệu API. Sản phẩm còn beta: phân phối, định dạng và cách mua có thể đổi; email gắn với tài khoản Trình quản lý quảng cáo là kênh báo tính năng mới.

Địa chỉ vận hành: `ads.openai.com` (Trình quản lý quảng cáo), `admin.openai.com` (Bảng điều khiển quản trị), `ads-support@openai.com`. Điều khoản tự phục vụ là điều khoản chuẩn; hỗ trợ không điền form nhà cung cấp, không ký hợp đồng riêng của khách, không đàm phán điều khoản riêng.

## Cấu trúc

Tài khoản quảng cáo → Chiến dịch → Nhóm quảng cáo → Quảng cáo.

- Chiến dịch giữ mục tiêu, ngân sách, ngày chạy, quốc gia, nền tảng, đối tượng bao gồm hoặc loại trừ.
- Nhóm quảng cáo gom quảng cáo cùng chủ đề và giữ gợi ý ngữ cảnh cùng chiến lược giá thầu. Một chiến dịch được mô tả là chứa tối đa 10.000 nhóm quảng cáo.
- Quảng cáo là tiêu đề, mô tả, hình ảnh, trang đích, tên nhà quảng cáo và logo.
- Checklist tải lên `20001218` và bài khởi chạy `20001209` ghi tối đa 5.000 chiến dịch, 5.000 nhóm và 5.000 quảng cáo mỗi tài khoản. Bài tạo nhóm `20001211` (sửa 17.12.2026) ghi 10.000 nhóm mỗi chiến dịch. Hai con số khác phạm vi và cùng áp dụng. Khi nhập hàng loạt, không dựa vào mức 10.000 để vượt trần tài khoản; kiểm tra giới hạn giao diện áp dụng.

Một người đăng nhập OpenAI có thể thuộc nhiều tài khoản quảng cáo. Từ 10 tài khoản đã tham gia (kể cả qua lời mời) thì không tự tạo thêm, nhưng vẫn nhận được lời mời khác. Tạo thêm từ menu tài khoản tự phục vụ thanh toán thẻ đủ điều kiện trong Ads Manager. Quyền tạo tài khoản ở tenant khác quyền quản lý từng tài khoản; SSO hay SCIM không tự cấp quyền quảng cáo (bài 14).

Ba tên, tách từ 25.09.2026, sửa ở Cài đặt → Chung:

- Tên tài khoản: chỉ trong Trình quản lý quảng cáo, không xét duyệt.
- Tên thương hiệu: hiện cạnh quảng cáo trong ChatGPT. Đổi tên thì xét duyệt thương hiệu và tạm dừng phân phối đến khi duyệt.
- Tên pháp lý: hóa đơn và xác minh doanh nghiệp. Đổi tên thì xét duyệt doanh nghiệp lại và có thể tạm dừng phân phối.

Quốc gia hoặc khu vực, đơn vị tiền tệ và múi giờ khóa sau khi tạo tài khoản.

## Ai thấy quảng cáo

Có thể thấy quảng cáo: gói Free và Go ở khu vực đang thử. Nếu có quảng cáo khi chưa đăng nhập thì chỉ hiện nội dung phù hợp mọi đối tượng. Quảng cáo dành cho người trưởng thành chỉ hiện khi đã đăng nhập và đủ điều kiện. Không hiện cho Plus, Pro, Business, Enterprise, Edu, tài khoản được xác định dưới 18 tuổi, Trò chuyện tạm thời, hay cuộc trò chuyện về sức khỏe cá nhân, sức khỏe tinh thần hoặc chính trị.

Quảng cáo nằm dưới câu trả lời, có nhãn, không đổi câu trả lời của mô hình. Nhà quảng cáo không nhận nội dung trò chuyện, bộ nhớ, tên, email, IP hay vị trí chính xác; họ nhận báo cáo tổng hợp. Người dùng có thể tắt cá nhân hóa, xóa dữ liệu quảng cáo (xóa khỏi máy chủ trong tối đa 30 ngày), ẩn hoặc báo cáo quảng cáo. Tắt cá nhân hóa vẫn còn quảng cáo theo cuộc trò chuyện hiện tại. Gói Free có lối “Không quảng cáo” đổi lấy hạn mức thấp hơn. Cá nhân hóa chưa có ở EEA và Thụy Sĩ trong giai đoạn đầu.

Thử nghiệm quảng cáo tại Hoa Kỳ bắt đầu 09.02.2026. Đang thử thêm định dạng nhiều hình ảnh trong lúc tạo ảnh. Ngôn ngữ quảng cáo không nhất thiết trùng với giao diện hoặc hội thoại. Mặc định ChatGPT không thấy quảng cáo; người dùng có thể chủ động chia sẻ quảng cáo qua “Hỏi ChatGPT”.

## Đấu giá và giá

Hệ thống chọn quảng cáo theo mức phù hợp và kết quả dự kiến: ngữ cảnh cuộc trò chuyện, trang đích, tiêu đề, nội dung, gợi ý ngữ cảnh, và (khi cá nhân hóa bật) một số tín hiệu từ lịch sử ChatGPT. Gợi ý ngữ cảnh không phải từ khóa khớp chính xác và không bảo đảm phân phối.

Giá trả là giá thầu thắng. Ba chiến lược đang được mô tả:

- Đặt giá thầu thông minh (tên mới của Tối đa hóa kết quả): hệ thống tìm nhiều kết quả trong ngân sách, không có CPA hoặc CPC mục tiêu. Bài `20001425` vẫn gọi đây là mặc định của nhóm quảng cáo mới đủ điều kiện.
- CPA mục tiêu: chi phí trung bình mong muốn cho một chuyển đổi. Từ 09.11.2026, thay Giá thầu tối đa cho chiến dịch chuyển đổi mới muốn một mức chi phí cụ thể.
- CPC mục tiêu: chi phí trung bình mong muốn cho một lượt nhấp, cho chiến dịch lượt nhấp mới từ 09.11.2026.

Mục tiêu là trung bình, không phải trần và không phải giá bảo đảm. CPA thực tế có thể cao hoặc thấp hơn mục tiêu. Hệ số theo đối tượng không quyết định ai được xem. Bài `20001634` nêu ví dụ áp dụng hệ số lên CPA mục tiêu khi có hỗ trợ; [hướng dẫn API](https://developers.openai.com/ads/bidding-and-budgets) chỉ dùng hệ số với `fixed_bid`.

Giá thầu tối đa (chuyển đổi) và CPC tối đa (lượt nhấp) là kiểm soát cũ. Chúng ngừng trong tuần bắt đầu 04.01.2027. Trước đó nên chuyển sang CPA mục tiêu, CPC mục tiêu, hoặc Đặt giá thầu thông minh, lấy chi phí trung bình gần đây làm mốc đầu. Khi còn giá thầu CPC thủ công, gợi ý khởi đầu là 3–5 USD mỗi lượt nhấp. Giá thầu thấp có thể chặn phân phối; tăng giá thầu không bảo đảm có lượt hiển thị.

API, giá thầu ở cấp nhóm quảng cáo:

- Trước 18.11.2026: trường Giá thầu tối đa và CPC tối đa vẫn chạy; có thể dùng trường mục tiêu khi đã có.
- 18.11.2026 đến 31.12.2026: tài khoản đã đăng ký, khi tạo nhóm chuẩn hoặc đổi chiến lược, số tiền gửi lên có thể thành mục tiêu trung bình. Nguồn cấp sản phẩm giữ giá thầu cố định trừ khi chủ động chọn mục tiêu.
- Từ 01.01.2027: API ngừng hỗ trợ các trường Max Bid và Max CPC. Chọn mục tiêu bằng `bidding_config.strategy` = `target_cpc` hoặc `target_cpa` và `target_micros` (một phần triệu đơn vị tiền tệ). Không gửi `max_bid_micros` trong trường hợp đó.

Trước khi bật nhóm, đọc lại `bidding_config` trả về: mục tiêu dùng `target_strategy` và `target_micros`, giá cố định dùng `strategy` và `max_bid_micros`. Khi chỉ sửa số tiền, xem khác biệt giữa bài 02 và tài liệu API. Cột `target_cpc` hoặc `target_cpa` trong workbook Excel dùng đơn vị tiền tệ của tài khoản, **không phải micros** (bài 44).

Tối ưu chuyển đổi và sự kiện tính phí là hai việc khác nhau. Có thể tối ưu mua hàng nhưng thu theo lượt nhấp (oCPC) hoặc lượt hiển thị (oCPM) nếu tài khoản được bật. Không thu tiền theo mỗi chuyển đổi. Sự kiện tùy chỉnh không được làm mục tiêu tối ưu. Bài 38 giải thích sự khác biệt giữa bảng giá thầu API và đặc tả tạo nhóm.

## Ngân sách

- Ngân sách hằng ngày là mức trung bình trong tuần Chủ nhật–thứ Bảy theo múi giờ tài khoản. Một ngày có thể chi tới 2 lần mức đó (nếu đổi ngân sách trong ngày thì lấy mức cao nhất trong ngày rồi nhân 2). Cả tuần không quá 7 lần. Đổi giữa tuần thì trần 7 ngày tính tỷ lệ từ lần đổi gần nhất đến 0 giờ Chủ nhật kế tiếp.
- Tối thiểu hằng ngày chuẩn tại Mỹ: 25 USD. Bảng theo loại tiền nằm trong bài tạo chiến dịch. Với giá thầu cố định, ngân sách hằng ngày không được thấp hơn giá thầu thực tế cao nhất của các nhóm chưa lưu trữ, kể cả nhóm đang tạm dừng. CPA mục tiêu và CPC mục tiêu cũng phải nhỏ hơn hoặc bằng ngân sách hằng ngày muốn đặt. Kiểm tra này không áp dụng cho Tối đa hóa kết quả khi không có chi phí mục tiêu, và không áp dụng cho ngân sách trọn đời.
- Tổng ngân sách chiến dịch là trần cả đời chiến dịch. Điều tiết dùng thời gian đến ngày kết thúc, tối đa 365 ngày; không có ngày kết thúc thì cửa sổ 60 ngày. Ngày kết thúc không bảo đảm ngân sách còn đến hôm đó. Có thể chuyển từ tổng sang hằng ngày, không chuyển ngược. Đổi tổng ngân sách thì ngân sách mới phải ít nhất bằng số đã chi.
- Ngưỡng thanh toán thẻ là lúc bị trừ tiền, không phải ngân sách và không phải trần chi tiêu. Ví dụ minh họa USD (không bảo đảm mọi tài khoản): bắt đầu 25 USD, sau hai hóa đơn thành công đạt ngưỡng thì nâng 50, rồi 100, rồi 200. Cuối tháng thu nốt số dư dù chưa tới ngưỡng. Hỗ trợ không sửa ngưỡng tay. Thất bại, tranh chấp, bồi hoàn có thể dừng việc nâng ngưỡng.
- Tài khoản trả sau theo hóa đơn (không phải thẻ tự phục vụ) có thể đặt giới hạn chi tiêu hằng ngày của cả tài khoản tại Thanh toán → Giới hạn tài khoản. Reset nửa đêm theo múi giờ tài khoản, có hiệu lực sớm nhất ngày hôm sau. Không được chồng lên giới hạn theo khoảng ngày. Giới hạn này không chia ngân sách giữa các chiến dịch.

Tạm dừng chiến dịch có thể vẫn còn hiển thị tới 24 giờ; chi phí trong khoảng đó vẫn tính. Báo cáo sau khi dừng có thể cập nhật chi tiêu cũ nhưng không vượt trần ngân sách đang áp dụng.

## Thanh toán

Trả sau, sau khi quảng cáo đã chạy. Thẻ tự phục vụ: hồ sơ thanh toán (tên pháp lý, địa chỉ, email hóa đơn) rồi thêm thẻ. Khoản tạm giữ xác minh thẻ khác phí quảng cáo và có thể còn hiện 8 ngày hoặc lâu hơn tùy ngân hàng. Thẻ và địa chỉ phải khớp pháp nhân và quốc gia lúc tạo tài khoản.

Ấn Độ: hóa đơn theo ngưỡng đủ điều kiện có thể Thanh toán ngay trong Trình quản lý quảng cáo, gồm xác thực ngân hàng. Lưu ủy quyền không có nghĩa hóa đơn đã trả.

Nhật Bản: hóa đơn Quảng cáo ChatGPT hiện không tính thuế tiêu dùng Nhật Bản.

Sửa chính tả cùng pháp nhân thì nhờ hỗ trợ; hóa đơn đã phát hành không đổi. Không đổi pháp nhân trên tài khoản thẻ tự phục vụ. Đại lý trả thẻ hộ không trở thành bên đứng tên hóa đơn. Hoàn tiền cho chi tiêu hợp lệ đã phân phối thường không được chấp nhận chỉ vì đổi ý hoặc ít chuyển đổi hơn kỳ vọng.

Mã số thuế thêm ở Thanh toán → Cài đặt, áp dụng hóa đơn sau.

## Credit Business

Chủ sở hữu workspace ChatGPT Business, địa chỉ thanh toán Mỹ, Anh, Đức hoặc Pháp, có thể nhận tối đa 50 USD mỗi tháng đến hết 31.01.2027 hoặc đến khi hết suất. Credit bằng phí suất người dùng sau chiết khấu, trần 50 USD; thuế và phí sử dụng không tính vào cơ sở. Hết hạn sau 30 ngày, không tiền mặt, không chuyển nhượng. Mỗi workspace một tài khoản quảng cáo và ngược lại; tài khoản đang có ưu đãi đăng ký khác thì không chọn được. Chiến dịch vẫn chạy quá credit và phần vượt bị tính phí. Xem Thanh toán → Hoạt động → Khuyến mãi. Nhìn thấy ưu đãi không có nghĩa đã nhận credit.

## Đo lường

Nguồn: Pixel trình duyệt, API Chuyển đổi (CAPI), đối tác, Shopify, Cafe24, GA4 (beta, chỉ đọc, một property mỗi tài khoản).

Một chuyển đổi được ghi cho quảng cáo khi: sự kiện tới nguồn dữ liệu đã nối, khớp sự kiện đã chọn của chiến dịch, nằm trong cửa sổ phân bổ, và nối được với lượt nhấp hoặc lượt xem đủ điều kiện. Giữ tham số `oppref` qua chuyển hướng và gửi kèm sự kiện máy chủ. Không bịa `oppref`. Cùng một hành động gửi từ Pixel và CAPI phải cùng ID Pixel, tên sự kiện và ID sự kiện (`event_id` trên Pixel, `id` trên CAPI).

Cửa sổ báo cáo sau nhấp: 7, 14 hoặc 30 ngày. Sau xem: 0 (tắt) hoặc 1 ngày. Nếu cùng đủ điều kiện thì ưu tiên nhấp, không cộng thêm một chuyển đổi sau xem. Không cần gửi thêm sự kiện Pixel/CAPI để bật báo cáo sau xem. Đổi cửa sổ chỉ đổi báo cáo, không đổi tối ưu, giá thầu hay cách thu tiền. Phân bổ điểm chạm cuối, không phải đa điểm.

Bài báo cáo `20001214` mới hơn bài đo lường `20001409` chỉ mô tả nhánh sau nhấp. Cột Lượt chuyển đổi mặc định theo ngày nhấp hoặc hiển thị được ghi công; có cột riêng theo thời gian chuyển đổi. Không cộng các cột sự kiện để thay cho tổng của chiến dịch.

Phạm vi tiếp cận là ước tính số người khác nhau thấy ít nhất một quảng cáo của chiến dịch trong kỳ. Tần suất là số lần xem trung bình ước tính của những người đó. Một người có thể thấy nhiều chiến dịch nên tổng phạm vi tiếp cận từng chiến dịch không phải số người duy nhất toàn tài khoản.

Độ trễ thường gặp:

- Lượt hiển thị, nhấp, CTR: khoảng 15 phút.
- Chi tiêu: trễ khoảng 7–8 giờ. Di chuột vào tiêu đề cột Chi tiêu để xem mốc chốt dữ liệu theo múi giờ tài khoản nếu có. Chi tiêu bằng 0 không chứng minh chưa phát sinh phí. CPC và CPM chờ chi tiêu chốt.
- Chuyển đổi đã phân bổ: khoảng 24–48 giờ, tổng gần đây còn sửa.
- Hàng sản phẩm trên thẻ Sản phẩm: có thể tới 7 giờ sau khi chiến dịch nguồn cấp bắt đầu chạy. Thẻ trống trước khi có phân phối là bình thường.
- Điểm chất lượng sự kiện (EQS): cập nhật hằng ngày trên 7 ngày lịch đã khép. EQS nói dữ liệu có hữu ích cho đo lường, không nói có bao nhiêu chuyển đổi và không bảo đảm đối sánh. Không gửi sự kiện giả để kéo điểm.

CAPI: thời điểm hành động gốc theo Unix mili giây, không cũ hơn 7 ngày và không đi trước giờ hiện tại quá 10 phút. Khác với kiểm tra độ trễ của EQS (nhận trong 1 giờ sau hành động) và cửa sổ phân bổ. Tối đa 1.000 sự kiện một lô; một sự kiện không hợp lệ làm hỏng cả lô. `validate_only: true` kiểm tra mà không lưu. Khóa CAPI khác khóa API nhà quảng cáo.

Đối soát với GA4, CRM hay Shopify sẽ lệch vì cửa sổ, múi giờ, ngày ghi nhận, sự đồng ý, trùng lặp và việc nhiều nền tảng cùng nhận một đơn. Doanh thu và ROAS từ đơn chỉ tính sự kiện `order_created` đã phân bổ. Dữ liệu GA4 nhập vào là cả property, không phải chuyển đổi của chiến dịch.

## Sáng tạo

- Tiêu đề tối đa 50 ký tự, nên 16–24, mở bằng lợi ích.
- Mô tả tối đa 100, nên 32–48.
- Kích thước đề xuất: 1:1, 1200×1200 cho dạng nhỏ gọn cạnh chữ; 16:9, 1200×675 cho dạng nổi bật đang mở dần. Băng chuyền tiêu chuẩn: 4–6 ảnh vuông, cùng một trang đích. Định dạng nhiều hình ảnh đang là beta công khai, có cho chiến dịch tiêu chuẩn ở cả ba mục tiêu.
- Phân biệt tải bằng Excel (bài 11), trực tiếp trong Ads Manager (bài 12) và qua API (bài 41). Ví dụ, API nhận WebP nhưng Excel yêu cầu PNG hoặc JPG.
- Trang đích phải cho OAI-AdsBot đọc được nội dung thật. Nên cho cả OAI-SearchBot vào trang đích (bài tạo quảng cáo `20001212` ghi không được chặn cả hai bot); với feed cần cho OAI-SearchBot vào cả URL ảnh. Dải IP công bố: `https://openai.com/adsbot.json` và `https://openai.com/searchbot.json`. OAI-AdsBot đã được Cloudflare xác minh.
- Cải tiến nội dung, khi bật, có thể đổi chữ, cắt ảnh hoặc URL theo cuộc trò chuyện mà không duyệt từng biến thể. Không đổi câu trả lời của ChatGPT. Giá và tồn kho trên trang đích phải đúng vì bản cải tiến bám nội dung đó.

## Vị trí và nguồn cấp sản phẩm

Chiến dịch tiêu chuẩn có thể chọn địa bàn nhỏ hơn quốc gia khi được hỗ trợ. Với **chiến dịch feed mới**, bài chuyên về feed `20001268` (15.12.2026) và [hướng dẫn nhắm mục tiêu](https://developers.openai.com/ads/campaign-targeting) ghi chỉ nhắm hoặc loại trừ theo quốc gia. Bài tạo chiến dịch `20001210` (11.12.2026) vẫn liệt kê cả tiểu bang/khu vực, thị trường và mã bưu chính. Ưu tiên bài feed mới hơn. `ads_metadata` lọc sản phẩm ở nhóm quảng cáo, không lọc vị trí người xem.

Với CSV/TXT, nếu có tùy chọn Giữ sản phẩm không hết hạn thì mặc định bật và xử lý lại tệp mới nhất mỗi ngày. Tắt thì sản phẩm hết hạn 14 ngày sau khi tải lên. Thay đổi giá hoặc tình trạng hàng vẫn cần tệp mới.

Ba nơi đếm khác nhau: Kết nối nguồn cấp dữ liệu đếm bản ghi chào bán; bước tạo nhóm cho biết số sản phẩm khớp bộ lọc; thẻ Sản phẩm báo cáo hàng đã có phân phối. Không lấy chênh lệch giữa các số này làm số mặt hàng bị từ chối.

Tích hợp cửa hàng tự đồng bộ danh mục vào nguồn cấp: Shopify (`20001523`, hiện chỉ khách tại Mỹ) và Cafe24 (`20001748`, người bán Hàn Quốc, cửa hàng tiếng Hàn dùng KRW). Ngắt kết nối không xóa tài khoản hay chiến dịch. Với Cafe24, quảng cáo đang chạy vẫn tiếp tục và vẫn tính phí sau khi ngắt, cho đến khi được tạm dừng; tài khoản quảng cáo chỉ nối lại được với đúng cửa hàng ban đầu. Trang chỉ mục `20001749` liệt kê các nền tảng có hướng dẫn riêng.

## Đối tượng

CSV hoặc TXT, UTF-8, tối đa 500 MB. Email, điện thoại E.164, SHA-256 64 ký tự hex, hoặc GAID không băm. Xử lý thường 20–30 phút. File tải lên bị xóa sau xử lý, thường trong 24 giờ.

Bao gồm hoặc điều chỉnh giá thầu cần tối thiểu 25.000 người khớp; 100.000 là khuyến nghị. Dưới 25.000 chỉ dùng để loại trừ. Có thể bao gồm và loại trừ các nhóm khác nhau ở chiến dịch, miễn phần còn lại vẫn đủ 25.000. Hệ số giá thầu ở nhóm quảng cáo từ 0,1 đến 10 lần; nhiều nhóm trùng thì lấy hệ số cao nhất.

## Tác nhân được tài trợ

Định dạng để người dùng trò chuyện với đại diện của doanh nghiệp từ quảng cáo. Chỉ tài khoản đủ điều kiện thấy mục Tác nhân doanh nghiệp. Xuất bản không làm quảng cáo chạy; phải bật trò chuyện trên chiến dịch đủ điều kiện. Không có phí riêng theo tin nhắn. Không gắn plugin riêng. Tiện ích Trình quản lý quảng cáo không tạo quảng cáo tác nhân.

## Khi quảng cáo không chạy

Kiểm tra lần lượt: xét duyệt, xác minh tài khoản (kể cả yêu cầu xác minh bổ sung xuất hiện sau một ngưỡng chi tiêu), thanh toán, ngân sách và trần tuần, ngày kết thúc, đổi tên thương hiệu hoặc tên pháp lý, URL đích quá dài, giá thầu hoặc tín hiệu chuyển đổi yếu, và tài khoản tự phục vụ mới có thể chỉ phân phối trong quốc gia của tài khoản. Chiến dịch mới chưa có lỗi rõ thì đợi ít nhất 24 giờ trước khi báo không phân phối. Sửa lỗi crawler không tự làm quảng cáo được duyệt.

## Câu hỏi này mở bài nào

Chọn các hàng liên quan, tra mã trong [mục lục](muc-luc.md) rồi tìm chính mã đó trong tệp chuyên đề. Ví dụ, “làm băng chuyền từ URL này” cần cả định dạng, nội dung, chính sách và trang đích. Nếu không có hàng khớp, tra toàn mục lục theo chủ đề, không đoán theo tên gần nhất.

| Câu hỏi | Bài |
|---|---|
| Viết, dịch, sửa tiêu đề, mô tả, CTA; thiết kế ảnh đơn hoặc băng chuyền tiêu chuẩn | `20001207`, `20001212` |
| Quy cách ảnh theo kênh tải, URL đích, chuyển ảnh đơn thành nhiều ảnh qua API | `20001218`, `20001217`, `20001212` |
| Chọn góc tiếp cận, chia nhóm theo nhu cầu, viết và cập nhật context hints | `20001211`, `20001521` |
| Tự động đổi câu chữ, dịch, cắt ảnh, đổi URL khi phân phối | `20001614` |
| Đối chiếu trang đích, vai trò trung gian thu lead, tin tuyển dụng, nhà ở và thương hiệu | `20001212`, `20001534`, [06-chinh-sach.md](06-chinh-sach.md) Mục 2–3 |
| Ngành và nội dung được phép, chuẩn nền của mẫu (lời hứa, so sánh, chứng thực, từ ngữ, giả giao diện), ngữ cảnh không đặt quảng cáo, cách OpenAI xét duyệt và xử lý vi phạm | [06-chinh-sach.md](06-chinh-sach.md), `20001534` |
| Lập chiến dịch, chọn mục tiêu, thị trường, nền tảng, nhóm quảng cáo | `20001210`, `20001211`, `20001245` |
| Tối ưu chuyển đổi, chọn sự kiện và cách tính phí oCPC hay oCPM | `20001412`, `20001409`, `20001634` |
| Làm quen Ads Manager, chiến dịch đầu tiên, video hướng dẫn | `20001206`, `20001209`, `20001224` |
| Ai thấy quảng cáo, cá nhân hóa, xóa dữ liệu | `20001047` |
| Định dạng, ký tự, ảnh, CPM/CPC/chuyển đổi ở mức tổng quan | `20001207` |
| Đặt giá thầu thông minh, CPA/CPC mục tiêu, lịch API | `20001634` |
| Tối đa hóa kết quả còn được mô tả là mặc định | `20001425` |
| Ngân sách ngày, trần chi trong ngày và tuần, tối thiểu theo tiền tệ | `20001413`, `20001210` |
| Nhịp chi tổng ngân sách, cửa sổ 365/60 ngày | `20001515` |
| Thu tiền, ngưỡng, tạm giữ thẻ, hoàn tiền, JCT | `20001216` |
| Credit Business 50 USD | `20001633` |
| Quốc gia tự phục vụ, Việt Nam | `20001245` |
| Tạo tài khoản, 3 tên, giới hạn 10 tài khoản | `20001213` |
| Vai trò, SSO (kết nối Chính, chính sách Bắt buộc), SCIM, gỡ quyền | `20001273` |
| Chia sẻ tài khoản cho agency | `20001725` |
| Xác minh, ngành được phép, tên miền, khiếu nại và Yêu cầu xem xét | `20001534` |
| Crawler, OAI-AdsBot | `20001243` |
| Quảng cáo không chạy, phân phối ít, lỗi giao diện, đánh giá hiệu quả | `20001217`, `20001220`, `20001214` |
| Phạm vi tiếp cận, tần suất, mốc chốt chi tiêu, cửa sổ Insights API, doanh thu null và macro UTM | `20001214` |
| Pixel, CAPI, consent, cookie, nhiều Pixel, oppref, AAM, sự kiện không khớp | `20001409`, `20001604` |
| Điểm chất lượng sự kiện | `20001513` |
| So sánh chuyển đổi giữa Ads Manager, GA4, cửa hàng và CRM | `20001632`, `20001214`, `20001562` |
| GA4, Shopify, Cafe24, nền tảng web khác, HubSpot, MMP, đối tác đo lường | `20001562`, `20001523`, `20001748`, `20001749`, `20001522`, `20001372`, `20001416` |
| Đối tượng tùy chỉnh, quyền dùng dữ liệu, băm điện thoại khác CAPI, hệ số giá thầu | `20001346`, `20001634` |
| Nguồn cấp sản phẩm (feed), hạn của CSV/TXT, thay danh mục, địa lý và lọc hàng | `20001268`, đối chiếu `20001210` |
| Tác nhân doanh nghiệp | `20001524`, `20001651`, `20001735` |
| Tiện ích trong ChatGPT và Codex | `20001558` |
| Tải lên hàng loạt, schema | `20001218`, `20001209`, `20001215` |
| Đơn vị tiền, CPM, lịch UTC, giây và mili giây khi chuyển giữa Excel, API và tracking | `20001209`, `20001218`, `20001409`, `20001604` |
| Sửa chiến dịch, thêm nhóm, thay danh sách gợi ý | `20001215`, `20001218` |
| Tích hợp Ads API: khóa, giới hạn tần suất, bulk, giá thầu và ngân sách, nhắm mục tiêu, đối tượng, feed, Insights, lỗi | [07-api.md](07-api.md), rồi đặc tả của đúng thao tác trên [Tài liệu Ads API](https://developers.openai.com/ads/) |
| Sự kiện chuẩn và kiểu dữ liệu, Pixel (consent, CSP, cookie), thẻ ảnh, CAPI, chuẩn hóa và băm định danh | [07-api.md](07-api.md#đo-lường-chuyển-đổi), `20001409`, `20001604` |
