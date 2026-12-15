# 01 — Quảng cáo ChatGPT

Nhóm mở đầu của danh mục, 8 bài.

## 01. Chia sẻ tài khoản với tổ chức khác

https://help.openai.com/vi-vn/articles/20001725-sharing-a-chatgpt-ads-account-with-another-organization

Tài khoản vẫn thuộc tổ chức sở hữu. Global Admin bên sở hữu gửi lời chia sẻ. Global Admin bên nhận chấp nhận rồi gán vai trò.

- Cần tên tài khoản, Tenant ID bên nhận (trường `tenant_id`, dạng `tenant_…`, lấy ở Admin Console → Edit tenant) và mức quyền: xem báo cáo hay quản lý chiến dịch. Chưa biết Global Admin bên mình thì xem Cài đặt → Người dùng → Sharing help nếu có.
- Chỉ chọn quyền đọc nếu muốn truy cập chỉ xem.
- Có thể đặt ngày hết hạn. Lời mời nằm ở Lời mời đang chờ cho đến khi bên nhận chấp nhận.
- Bên nhận gán Người xem để xem chiến dịch và báo cáo. Quản trị viên chỉ khi người đó cần sửa chiến dịch hoặc quyền, và các quyền được chia sẻ phải bao gồm những quyền đó.
- Người được gán đăng nhập bằng email công việc của tổ chức nhận.
- Nếu không gán được người dùng đầu tiên, liên hệ hỗ trợ OpenAI.

## 02. Chiến lược đặt giá thầu và cách tính phí

https://help.openai.com/vi-vn/articles/20001634-bidding-strategies-and-pricing-for-chatgpt-ads

Nhà quảng cáo đưa kết quả mong muốn và ngân sách hoặc chi phí mục tiêu. Hệ thống chỉnh giá thầu và phân phối. Giá phải trả vẫn là giá thầu thắng, với mọi chiến lược kể cả giá thầu tối đa cũ.

- Đặt giá thầu thông minh, trước là Tối đa hóa kết quả: không đặt CPA hay CPC trung bình.
- CPA mục tiêu: trung bình mỗi chuyển đổi, không phải trần từng phiên. Từ 09.11.2026 thay Giá thầu tối đa cho chiến dịch chuyển đổi mới muốn một mức chi phí.
- CPC mục tiêu: trung bình mỗi lượt nhấp, cho chiến dịch lượt nhấp mới từ 09.11.2026. Từng nhấp và trung bình thực tế đều có thể lệch mục tiêu.
- Giá thầu tối đa và CPC tối đa của chiến dịch hiện có ngừng trong tuần bắt đầu 04.01.2027. Lấy CPA hoặc CPC thực tế gần đây làm mục tiêu đầu, cùng kỳ báo cáo, có tính trễ chuyển đổi. Mục tiêu thấp hơn chi phí gần đây thường làm phân phối yếu.
- Ví dụ: chi 400 USD được 10 đơn thì CPA thực tế 40 USD. Đặt mục tiêu 20 USD không có nghĩa hệ thống mua được đơn với nửa giá.
- Chiến dịch chuyển đổi cần Pixel, CAPI, hoặc cả hai, và sự kiện thật đang vào nguồn đã nối. EQS cao không có nghĩa đủ tín hiệu để scale. Tín hiệu yếu có thể làm ngân sách không tiêu hết.
- Bài `20001634` minh họa **khi có hỗ trợ**: CPA mục tiêu 50 USD với hệ số 1,2 cho khách mới thành mục tiêu 60 USD cho phân khúc đó. Riêng [hướng dẫn đặt giá qua API](https://developers.openai.com/ads/bidding-and-budgets) chỉ dẫn dùng `custom_audience_bid_multipliers` với `fixed_bid`. Không tự ghép hệ số với `target_cpa`, `target_cpc` hay chiến lược tự động trong yêu cầu API.
- API: từ 18.11 đến 31.12.2026, khi tạo nhóm tiêu chuẩn đủ điều kiện hoặc đổi chiến lược trên tài khoản tham gia, gửi `max_bid_micros` có thể đặt **mục tiêu trung bình** dù ghi `fixed_bid`. Nhóm feed giữ giá cố định với yêu cầu kiểu cũ. Trường Max Bid và Max CPC được đánh dấu ngừng hỗ trợ từ **01.01.2027**; đây không phải mốc ngừng chiến lược trên Ads Manager nêu trên. Khi chủ động đặt mục tiêu, dùng `strategy` = `target_cpc` hoặc `target_cpa` và `target_micros`, không gửi `max_bid_micros`.
- Khi chỉ đổi số tiền, bài này còn mô tả cách gửi `max_bid_micros` và bỏ `strategy` cho cả hai kiểu. [Hướng dẫn chuyên về API](https://developers.openai.com/ads/bidding-and-budgets) phân biệt rõ hơn: giữ `billing_event_type` hiện tại; với giá cố định còn được hỗ trợ dùng cách trên, với mục tiêu thì gửi `strategy` bằng `target_strategy` hiện tại và số mới trong `target_micros`, không gửi `max_bid_micros`. Trước khi bật, đọc lại `bidding_config` trả về để xác nhận đúng chiến lược và số tiền.
- Trong API, Đặt giá thầu thông minh vẫn được mô tả dưới tên Maximize Results: `maximize_clicks` hoặc `maximize_conversions`, ngân sách ngày, tính phí theo nhấp, không gửi `max_bid_micros`. Với CPC/CPA mục tiêu, dùng ngân sách ngày trừ khi tài khoản hỗ trợ mục tiêu với ngân sách trọn đời.
- CPA mục tiêu không có nghĩa thu tiền theo chuyển đổi. Sự kiện tính phí là cài đặt riêng; xem bài 36 về tài khoản có oCPM.

## 03. Các quốc gia hỗ trợ

https://help.openai.com/vi-vn/articles/20001245-ads-manager-availability-by-country

Pháp nhân chạy quảng cáo và nhận hóa đơn phải ở quốc gia được đánh dấu có tự phục vụ. Tạo tài khoản không đồng nghĩa được tự chạy.

- Việt Nam: có hỗ trợ tự phục vụ tại thời điểm thu thập.
- Cùng danh sách còn Mỹ, Anh, Pháp, Đức, Nhật, Hàn, Úc, Canada, Singapore, Thái Lan, Indonesia, Ấn Độ và nhiều nước châu Mỹ Latin, châu Âu, Trung Đông. Danh sách đầy đủ nằm trên bài gốc; đối chiếu trước khi kết luận một nước.
- Nước ghi Sắp hỗ trợ hoặc không có trong bảng: đăng ký ở `ads.openai.com` để được báo khi mở, chưa được chạy trước.
- Thị trường châu Âu mới có thể bắt đầu qua đội ngũ Giải pháp quảng cáo OpenAI, đại lý hoặc đối tác công nghệ.
- Nhà quảng cáo lớn, nhu cầu phức tạp, liên hệ đội ngũ Quảng cáo OpenAI qua form trên bài.

## 04. Credit cho ChatGPT Business

https://help.openai.com/vi-vn/articles/20001633-claiming-ad-credits-for-your-chatgpt-business-workspace

- Tối đa 50 USD mỗi tháng, hoặc tương đương theo tiền của tài khoản quảng cáo. Ưu đãi đến hết 31.01.2027 hoặc khi hết suất.
- Workspace Business trả phí, mới hoặc cũ, địa chỉ thanh toán ở Mỹ, Anh, Đức hoặc Pháp. Chỉ owner thấy ưu đãi trong Quyền lợi.
- Mỗi workspace một tài khoản quảng cáo, mỗi tài khoản một workspace cho ưu đãi này. Tài khoản đang có ưu đãi đăng ký khác thì không chọn được cho đến khi ưu đãi đó hết. Liên kết xong thì không dùng ưu đãi đăng ký thường trên tài khoản đó trong thời gian ưu đãi Business.
- Credit bằng phí suất người dùng sau chiết khấu, trần 50 USD. Thuế và phí sử dụng không nằm trong cơ sở. Ví dụ trả 200 USD phí suất thì nhận 50 USD credit.
- Trả tháng: kỳ đầu tính tỷ lệ phần còn lại của tháng đã trả; các kỳ sau cộng vào ngày thanh toán sau khi thanh toán thành công. Trả năm: chia thành khoản tháng trong lúc gói và ưu đãi còn hiệu lực.
- Thêm suất trả phí có thể tăng credit tới trần. Xóa hoặc hạ cấp giảm các kỳ sau. Gán lại suất cho người khác không thêm credit. Hủy Business thì ngừng credit mới từ kỳ gia hạn sau. Lên Enterprise thì ngừng khi nâng cấp có hiệu lực.
- Mỗi khoản hết hạn 30 ngày sau ngày cấp, trả chi phí quảng cáo đủ điều kiện từ ngày cấp. Không hoàn chi phí cũ, không tiền mặt, không chuyển nhượng. Hết credit thì phần vượt bị tính phí.
- Nhận credit không bắt buộc mua quảng cáo trước, nhưng phải xong thanh toán trước khi chạy. Xem Thanh toán → Hoạt động → Khuyến mãi.

## 05. Quảng cáo và quyền riêng tư

https://help.openai.com/vi-vn/articles/20001047-ads-and-privacy-controls-in-chatgpt

- Có thể thấy quảng cáo: Free và Go đủ điều kiện ở khu vực đang thử. Không: Plus, Pro, Business, Enterprise, Edu, tài khoản được xác định dưới 18 tuổi, Trò chuyện tạm thời.
- Khi chưa đăng nhập, nếu có quảng cáo thì nội dung phải phù hợp mọi đối tượng. Quảng cáo dành cho người trưởng thành chỉ hiển thị với người đã đăng nhập và đủ điều kiện. Điều này không làm thay đổi danh mục nội dung bị cấm.
- Thử nghiệm tại Mỹ từ 09.02.2026, rồi mở dần Free và Go.
- Quảng cáo dưới câu trả lời, có nhãn. Đang thử nhiều hình ảnh trong lúc tạo ảnh; quảng cáo biến mất khi ảnh xong. Một khung có thể chứa một hoặc nhiều ảnh.
- Không đổi câu trả lời. Hệ thống quảng cáo tách khỏi mô hình. Không phải sự chứng thực của OpenAI.
- Không bán dữ liệu, không đưa cuộc trò chuyện, bộ nhớ, tên, email, IP, vị trí chính xác hay chủ đề sức khỏe và chính trị cho nhà quảng cáo. Nhà quảng cáo thấy báo cáo tổng hợp. Nhắn trực tiếp cho nhà quảng cáo thì họ chỉ thấy tin người dùng gửi cho họ.
- Ngôn ngữ quảng cáo có thể khác ngôn ngữ giao diện hoặc hội thoại. Hệ thống có thể xét vị trí, cài đặt ngôn ngữ và ngôn ngữ cuộc trò chuyện.
- Bật cá nhân hóa thì có thể dùng tương tác quảng cáo, hội thoại trước và bộ nhớ tùy cài đặt. Có thể tắt riêng Cuộc trò chuyện trước đây và bộ nhớ. Tắt cá nhân hóa vẫn có quảng cáo theo ngữ cảnh hiện tại, không dùng cuộc khác, lịch sử quảng cáo hay chủ đề để lựa chọn. EEA và Thụy Sĩ chưa có cá nhân hóa ở giai đoạn đầu.
- Xóa dữ liệu quảng cáo: ngừng dùng ngay, xóa khỏi máy chủ trong tối đa 30 ngày. Ẩn, báo cáo, xem, nhấp không vào bộ nhớ ChatGPT. Mặc định ChatGPT không thấy quảng cáo đang hiển thị. Chọn “Hỏi ChatGPT” mới chia sẻ quảng cáo đó vào cuộc trò chuyện; cuộc này có thể được tham chiếu sau nếu bật tham chiếu lịch sử.
- Không đặt quảng cáo cạnh nội dung sức khỏe cá nhân, sức khỏe tinh thần, chính trị. Quảng cáo chính trị không được phép. Ngành nhạy cảm chỉ khi đủ điều kiện chặt.
- Free có lối Không quảng cáo: ít tin nhắn hơn, mất một số công cụ như tạo ảnh hoặc nghiên cứu sâu. Go không có lối này trừ khi về Free. Plus và Pro vốn không có quảng cáo.
- Lời mời “Bạn mới bắt đầu với Quảng cáo ChatGPT?” trên Pro là lời mời chạy quảng cáo, không trừ tiền gói và không có nghĩa đang bị nhét quảng cáo vào cuộc trò chuyện.

## 06. Thiết lập tài khoản

https://help.openai.com/vi-vn/articles/20001213-setting-up-your-ads-manager-account

- Vào `ads.openai.com` bằng tài khoản OpenAI. Một người tạo tài khoản nhà quảng cáo rồi mời người khác. Doanh nghiệp đã có tài khoản thì xin admin mời, đừng tạo trùng.
- Hai lối: đưa URL để dựng quảng cáo và chiến dịch ngay trong đăng ký, hoặc bỏ qua và tạo sau. Quảng cáo gửi lúc đăng ký có thể chạy sau khi duyệt nếu thanh toán, tài khoản và lịch cho phép. Chưa muốn chi thì tạm dừng và kiểm tra trạng thái.
- Tên nhập lúc đăng ký điền cả Tên tài khoản, Tên thương hiệu và Tên pháp lý. Kiểm tra logo và sửa riêng từng tên ở Cài đặt → Chung. Đổi tên thương hiệu thì tạm dừng phân phối đến khi duyệt. Đổi tên pháp lý thì xét duyệt doanh nghiệp lại và có thể tạm dừng. Đổi tên tài khoản thì không.
- Quốc gia, tiền tệ, múi giờ không đổi sau khi tạo.
- Thanh toán thẻ: hồ sơ (tên doanh nghiệp, địa chỉ, email hóa đơn) và thẻ. Có khoản tạm giữ xác minh, tách khỏi phí quảng cáo. Hóa đơn trả sau có địa chỉ bên nhận hóa đơn và địa chỉ bên mua; có thể thêm email CC và số đơn đặt hàng.
- Vai trò mời trong tài khoản: Quản trị viên (toàn quyền), Thành viên (tạo và quản lý chiến dịch), Người xem (chỉ xem).
- Tách tài khoản cho từng nhà quảng cáo, dùng chung một đăng nhập để chuyển giữa các tài khoản được cấp quyền. Từ 10 tài khoản là thành viên thì không tự tạo thêm. Ví dụ 2 tài khoản tự tạo cộng 8 tài khoản đã tham gia qua lời mời là đủ 10. Vẫn nhận được lời mời mới.
- Tạo thêm: chọn tài khoản tự phục vụ thanh toán thẻ đủ điều kiện → menu tài khoản → Tạo tài khoản. Dưới 10 vẫn cần đúng quyền tổ chức. Tài khoản mới phải hoàn tất thanh toán, xác minh và xét duyệt áp dụng cho chính nó.
- Nếu thiết lập bị gián đoạn hoặc kẹt ở “đang tạo”, gửi `ads-support@openai.com` email đăng nhập, tên/ID tài khoản nếu có, số tài khoản đã tham gia, tổ chức, bước cuối, lỗi hoặc ảnh chụp và giờ kèm múi giờ. Không gửi mật khẩu hay thông tin thẻ.
- Tự phục vụ dùng điều khoản chuẩn. Hỗ trợ không điền form vendor hay ký hợp đồng riêng. Tài liệu bảo mật ở Cổng Thông tin Tin cậy.

## 07. Tổng quan cho nhà quảng cáo

https://help.openai.com/vi-vn/articles/20001207-chatgpt-ads-overview-for-advertisers

- Mỗi quảng cáo: tên nhà quảng cáo, logo, tiêu đề, mô tả, trang đích, ảnh.
- Tiêu đề tối đa 50, nên 16–24. Mô tả tối đa 100, nên 32–48.
- Kích thước đề xuất: ảnh vuông 1200×1200 cho dạng nhỏ gọn cạnh chữ, ảnh ngang 1200×675 cho dạng nổi bật đang mở dần. Băng chuyền tiêu chuẩn có 4–6 ảnh vuông, mọi ảnh và nút mở cùng trang đích. Quảng cáo nguồn cấp sản phẩm là loại riêng: một thẻ hoặc băng chuyền sản phẩm. Kiểm tra quy cách theo cách tải ảnh: Excel (bài 11), trực tiếp (bài 12), API (bài 39).
- Phân phối theo độ liên quan và kết quả dự kiến. Gợi ý ngữ cảnh ở nhóm quảng cáo định hướng ghép, không phải từ khóa và không bảo đảm cuộc trò chuyện cụ thể.
- Lượt xem: mua theo hiển thị. Lượt nhấp: tối ưu lưu lượng, thu theo nhấp hợp lệ. Lượt chuyển đổi: tối ưu một sự kiện chuẩn; oCPC vẫn thu theo nhấp hợp lệ, không thu theo chuyển đổi.
- Giá thầu thông minh tự chỉnh giá. Đủ điều kiện thì CPC mục tiêu cho nhấp, CPA mục tiêu cho chuyển đổi. Khi còn giá thủ công: CPM tối đa cho phạm vi tiếp cận, CPC tối đa cho lượt nhấp, gợi ý bắt đầu 3–5 USD/nhấp.
- Chỉ số: hiển thị, nhấp, chi tiêu, CTR, CPC trung bình, CPM trung bình, chuyển đổi. Hiển thị, nhấp, CTR khoảng 15 phút. Chi tiêu có thể trễ 7–8 giờ.
- UTM tĩnh trên URL được giữ khi người dùng nhấp. Crawler xét duyệt cũng vào URL có tham số; analytics có thể đếm đó là traffic trả phí nhưng không phải nhấp bị tính tiền.
- Cụm từ phủ định chỉ cho nhà quảng cáo đủ điều kiện, để giữ an toàn thương hiệu. Quảng cáo không đặt cạnh ngữ cảnh nhạy cảm.

## 08. Tổng quan Trình quản lý quảng cáo

https://help.openai.com/vi-vn/articles/20001206-ads-manager-beta-overview

Ads Manager là nơi tạo, chạy và xem chiến dịch. Còn beta.

- Tạo từng chiến dịch hoặc tải lên hàng loạt với loại được hỗ trợ. CSV trong Ads Manager chưa tạo được chiến dịch nguồn cấp sản phẩm.
- Bảng, biểu đồ, CSV cho hiển thị, nhấp, chi tiêu. Cùng độ trễ 15 phút và 7–8 giờ như bài tổng quan.
- Cài đặt tài khoản: thành viên, quyền, khóa API, thanh toán, nhật ký thay đổi.
- Quốc gia đủ điều kiện xem bài 03. Một số tính năng còn hạn chế.
