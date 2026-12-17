# 02 — Hỗ trợ và tài nguyên

## 09. Cho phép crawler vào trang đích

https://help.openai.com/vi-vn/articles/20001243-allowing-openai-web-crawlers-to-access-your-ad-landing-pages

Crawler kiểm tra an toàn trang đã gửi và có thể dùng nội dung trang để chọn lúc hiện quảng cáo.

- Bắt buộc cho OAI-AdsBot vào trang đích. Nên cho cả OAI-SearchBot. Bài tạo quảng cáo `20001212` (sửa 17.12.2026) vẫn ghi trang đích không được chặn cả hai bot; bài chuyên về crawler `20001243` (15.12.2026) tách rõ: OAI-AdsBot là bắt buộc để xét duyệt, OAI-SearchBot là khuyến nghị. Cho cả hai vào thì đáp ứng cả hai bài. Riêng nguồn cấp sản phẩm, cho OAI-SearchBot vào cả URL ảnh; 403 trên máy chủ ảnh có thể chặn xử lý feed.
- Kiểm tra URL đầy đủ kể cả tham số, theo hết redirect, trên nhiều thiết bị và vị trí. Trang chủ mở được không chứng minh link quảng cáo mở được.
- `robots.txt` chưa đủ. WAF, CDN, chống bot, CAPTCHA, đăng nhập, kiểm tra trình duyệt bằng JavaScript và quy tắc theo vị trí địa lý đều có thể chặn. Kiểm tra từng máy chủ trong chuỗi chuyển hướng, kể cả subdomain và đích của bên thứ ba. Crawler phải thấy nội dung thật, không chỉ HTTP 200. Khi bị từ chối, dùng thời điểm và ID của yêu cầu lỗi (nếu có) để tìm sự kiện tương ứng trong log.
- 403: xem máy chủ bị chặn, thường là subdomain sau redirect. 404: sửa đích. 429: nới rate limit hoặc chia đợt tải lên. Trang trống hoặc trang login: crawler chưa lấy được nội dung.
- Sau khi đổi trang, link theo dõi, chuyển hướng, hosting hoặc cấu hình bảo mật, kiểm tra lại đúng URL và nội dung cuối. Nếu có nhiều quảng cáo thì thử vài URL đại diện trước. Trạng thái không tự cập nhật thì gửi lại để xét duyệt; sửa crawler không bảo đảm được duyệt.
- Nếu vẫn lỗi sau khi gửi lại, cung cấp cho hỗ trợ tài khoản và ID quảng cáo, URL đã nhập và URL cuối, lỗi hoặc ảnh chụp, thời điểm kèm múi giờ, các thay đổi đã làm và lúc thực hiện.
- Đừng allowlist IP thấy trong log một lúc. Dùng [tài liệu crawler hiện hành](https://developers.openai.com/api/docs/bots), user-agent, bot đã xác minh, và danh sách công bố: `https://openai.com/adsbot.json`, `https://openai.com/searchbot.json`. OAI-AdsBot đã được Cloudflare xác minh.
- User-agent đầy đủ theo tài liệu crawler: `Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko); compatible; OAI-AdsBot/1.0; +https://openai.com/adsbot`. OAI-AdsBot chỉ vào các trang được gửi làm quảng cáo, và dữ liệu nó thu không dùng để huấn luyện mô hình. GPTBot là bot riêng, thu thập nội dung có thể dùng để huấn luyện. Suy ra từ tài liệu đó (không phải câu chữ của OpenAI): website đang chặn GPTBot vẫn có thể cho OAI-AdsBot vào, và cần kiểm tra quy tắc chặn không gộp chung mọi bot của OpenAI.
- Hỗ trợ không bỏ qua bước crawler bằng tay. Ưu tiên trang web mở được. Link store, deep link, file, trang cần app hoặc đăng nhập thường không đủ để xét duyệt.

## 10. Câu hỏi thường gặp cho nhà quảng cáo

https://help.openai.com/vi-vn/articles/20001220-chatgpt-ads-faq-for-advertisers

- Beta, đang mở tự đăng ký sau pilot từ tháng 2 đến hết tháng 4. Đã có tạo chiến dịch, thanh toán, quyền, báo cáo, đo chuyển đổi và giá thầu CPC. Tính năng khác mở từ từ; email tài khoản nhận thông báo.
- Chưa có benchmark theo ngành hay loại chiến dịch. Với chiến dịch chuyển đổi, mục tiêu là kết quả chứ không phải tiêu hết ngân sách. Phân phối và chi tiêu có thể nhảy khi mô hình đổi.
- Không phân phối thì xem: chưa duyệt hoặc trạng thái Không phân phối, tài khoản chưa xác minh, hết ngân sách, qua ngày kết thúc, lỗi thanh toán.
- Muốn tăng phân phối: bài gốc chỉ dẫn rà lại cách dựng chiến dịch, nhóm và quảng cáo theo các bài 37, 40, 41, không nêu mẹo riêng.
- Ngân sách ngày là trung bình. Trần công bố: gấp đôi trong một ngày theo múi giờ tài khoản, gấp bảy trong tuần Chủ nhật–thứ Bảy, tính tỷ lệ khi đổi ngân sách. Tổng ngân sách là trần cả đời chiến dịch.
- Tài khoản trả hóa đơn có thể đặt trần chi tiêu ngày của cả tài khoản ở Thanh toán → Giới hạn tài khoản. Reset nửa đêm theo múi giờ tài khoản, hiệu lực từ ngày hôm sau và giữ đến khi bị xóa hoặc đến ngày kết thúc đã đặt. Không chồng lên giới hạn theo khoảng ngày, không điều tiết hay chia tiền giữa các chiến dịch. Ngân sách từng chiến dịch vẫn áp dụng.

## 11. Checklist schema tải lên hàng loạt

https://help.openai.com/vi-vn/articles/20001218-schema-checklist-for-bulk-campaign-uploads-in-ads-manager

Ba tab vẫn tên `campaigns`, `ad groups`, `ads`. Không đổi header, không merge ô. Giữ hàng tên cột; có thể thêm hàng ghi chú phía trên nó, và xóa hoặc dời hàng hướng dẫn, hàng mẫu. Hàng hướng dẫn mẫu bị bỏ qua khi validate.

- Mục tiêu: Views, Clicks, hoặc Conversions. Chuyển đổi cần tài khoản đã bật conversion bidding và đúng một conversion event setting ID, dạng mảng JSON. Feed sản phẩm không dùng Conversions trong bulk upload.
- Trong Excel, ngày bắt đầu và kết thúc `YYYY-MM-DD` đều tính từ 00:00:00 UTC đầu ngày đó. Ví dụ của OpenAI: để chạy hết 10.10 theo UTC, đặt ngày kết thúc `2026-10-11`. Mốc dừng này là **07:00 ngày 11.10 ở Việt Nam**, không phải nửa đêm giờ Việt Nam. Kiểm tra lại lịch đã nhập nếu cần dừng đúng giờ địa phương.
- Quốc gia dạng JSON. Gợi ý ngữ cảnh dạng `["hint1", "hint2"]`. Khi cập nhật, danh sách trong file là toàn bộ giá trị mới, không gộp với danh sách cũ.
- Tên chiến dịch và nhóm phải khớp tuyệt đối giữa các tab, không trùng. Mỗi hàng một đối tượng.
- Tài khoản tối đa 5.000 chiến dịch, 5.000 nhóm, 5.000 quảng cáo.
- Tiêu đề nên 16–24, tối đa 50. Mô tả nên 32–48, tối đa 100.
- Ảnh: URL công khai mở thẳng file, PNG hoặc JPG, vuông, không quá 1200×1200. Host được Google Drive, S3, CloudFront, hoặc domain/CDN của nhà quảng cáo. Link cần login, preview, hoặc chặn crawler thì fail.
- Hàng có ID thì cập nhật đối tượng đó. Hàng con mới: điền ID cha, để trống ID của đối tượng mới. Nên Xuất để chỉnh sửa trước khi sửa, tránh ID cũ và hàng trùng.

## 12. Khắc phục sự cố Trình quản lý quảng cáo

https://help.openai.com/vi-vn/articles/20001217-troubleshooting-ads-manager

- Không vào được: đúng email OpenAI, đúng tổ chức, đã nhận lời mời, đúng vai trò. Thành viên không có nghĩa là Quản trị viên. Global Admin hoặc Ad Admin tạo tài khoản đầu tiên. Bài này ghi “Vai trò trực tiếp”; bài quyền truy cập `20001273` mới hơn nêu cả hai tên thẻ, xem bài 14.
- Mất quyền trong lúc chiến dịch đang chạy: đừng giả định chiến dịch đã dừng. Nhờ người còn quyền tạm dừng. Không ai vào được thì mail hỗ trợ và nói rõ muốn tạm dừng chiến dịch nào. Gửi ticket không có nghĩa đã dừng.
- Đăng ký bị gián đoạn, tài khoản đã được tạo nhưng không vào được: mail `ads-support@openai.com` kèm tên tổ chức và ID tài khoản nếu có **trước khi** đăng ký lại. Giới hạn 10 tài khoản và điều kiện tạo thêm ở bài 06.
- Lỗi upload: đọc từng hàng. Upload có thể tạo một phần. Gửi lại hàng đã thành công với `ad_id` trống sẽ tạo quảng cáo mới và dễ trùng. `ad_group_id` phải trỏ đúng nhóm.
- Feed sản phẩm tải lỗi với thông báo chung: so giá trị từng hàng với [đặc tả tệp sản phẩm](https://developers.openai.com/commerce/specs/file-upload/products), tìm trường bắt buộc bị thiếu, tên trường sai hoặc giá trị sai định dạng. Kiểm tra nội dung tệp kể cả khi lỗi nhắc tới URL lưu trữ (bài 39).
- Ảnh từ máy: PNG hoặc JPG, nên vuông, Ads Manager gợi ý crop, không cần URL. Băng chuyền: 4–6 ảnh 1:1. Bulk thì mới cần URL.
- Từ chối quảng cáo: hover trạng thái Không phân phối. Sửa rồi gửi lại, hoặc khiếu nại nếu cho là nhầm. Nguyên nhân hay gặp: nội dung hoặc trang đích trái chính sách, hoặc trang chặn user-agent hay IP của OpenAI.
- Chiến dịch mới, chưa có lỗi rõ, 0 hiển thị: đợi ít nhất 24 giờ rồi mới báo. URL đích quá dài, kể cả query, có thể làm một quảng cáo đã duyệt không chạy trong khi quảng cáo khác của chiến dịch vẫn chạy.
- Với chiến dịch chuyển đổi, đặt giá theo chuyển đổi đã chọn chứ không theo lượt nhấp. Giá thầu đề xuất là ước tính; cảnh báo **Giá thầu thấp** dựa trên kết quả đấu giá quan sát được, nên hai thông tin có thể khác nhau. Tăng giá không bảo đảm có phân phối.
- Vẫn 0 hiển thị sau ít nhất 24 giờ dù đã kiểm tra hết: gửi hỗ trợ ID tài khoản quảng cáo, ID chiến dịch và ngày khởi chạy.
- Đổi tên thương hiệu dừng phân phối đến khi duyệt. Đổi tên pháp lý mở lại xét duyệt doanh nghiệp. Đổi tên tài khoản thì không.
- Hết trần tuần của ngân sách ngày có thể ngừng những ngày còn lại. Ngân sách trọn đời bật điều tiết có thể chậm nếu đang chi nhanh hơn tiến độ. Đổi ngân sách hoặc ngày kết thúc thì tính lại; mức chi tối thiểu mỗi ngày có thể làm nhịp thực tế ngắn hơn.
- Tài khoản tự phục vụ mới có thể chỉ phân phối trong nước của tài khoản dù đã chọn nước khác.
- Chọn tất cả nước rồi loại trừ một ít vẫn chạy ở nước chưa loại. Muốn chỉ Mỹ thì chọn riêng Mỹ. Đổi nhắm mục tiêu không đổi nơi quảng cáo đã phân phối trước đó.
- Thẻ Sản phẩm không liệt kê mọi SKU đã tải. Trống trước khi có phân phối là bình thường. Sau khi chạy, hàng sản phẩm có thể tới 7 giờ mới hiện.
- Hóa đơn có thể gồm chi tiêu chưa kịp lên dashboard vì trễ 7–8 giờ. Thu khi đạt ngưỡng hoặc cuối tháng với số dư còn lại. Khoản thu chưa rõ: gửi ID tài khoản, ID hóa đơn hoặc khoản thu, số tiền và tiền tệ; lệch báo cáo thì thêm ID chiến dịch, khoảng ngày và múi giờ đã so. Che thông tin nhạy cảm trong ảnh chụp và tệp xuất.

## 13. Xác minh, chính sách, tên miền

https://help.openai.com/vi-vn/articles/20001534-troubleshooting-onboarding-and-policy-issues-in-ads-manager

Xác minh tài khoản, duyệt tài khoản, duyệt quảng cáo và phân phối là bốn cửa riêng. Xong một cửa không có nghĩa các cửa kia xong.

- Xác minh fail: không kiểm được danh tính, sở hữu hoặc liên kết thương hiệu. Chờ xử lý không đồng nghĩa đang được người xem. Chỉ gửi giấy tờ qua form xác minh, không gửi mật khẩu hay thẻ trong mail hỗ trợ.
- Một số tài khoản tự phục vụ chạy được trước khi bị yêu cầu xác minh thêm, nếu quảng cáo đã duyệt và thanh toán, ngân sách, lịch đều ổn. Chi phí phát sinh trong lúc đó. Tài khoản có thể bị yêu cầu xác minh bổ sung sau khi đạt một ngưỡng chi tiêu; ngưỡng này có thể khác nhau và có thể thay đổi, tách khỏi ngân sách và ngưỡng thu tiền, và không phải credit miễn phí. Khi đã bị yêu cầu, phân phối có thể bị hạn chế đến khi xác minh được duyệt. Chưa muốn chạy thì tự tạm dừng: bước xác minh chưa xong không giữ chiến dịch ở trạng thái dừng.
- Trang đích trên domain khác có thể đòi tài khoản đã xác minh trước khi lưu quảng cáo. Bấm Thử lại có thể tốn một lượt xác minh. Chỉ bấm Lưu không chạy lại xác minh đã fail. Thông báo yêu cầu quản trị viên thì nhờ admin tài khoản hoàn tất; có nút Liên hệ hỗ trợ thì dùng nút đó.
- Duyệt quảng cáo xong vẫn có thể không được phân phối ở nước đã chọn vì hạn chế ngành theo quốc gia. Doanh nghiệp đã đăng ký hoặc có giấy phép không mặc nhiên đủ điều kiện ở mọi danh mục hay thị trường.
- Tên miền không khớp danh tính nhà quảng cáo thì không được duyệt cho tài khoản. Kiểm tra thông tin nhà quảng cáo khớp tên miền rồi khiếu nại qua link trong email quyết định.
- Lối khiếu nại theo loại quyết định: tài khoản bị từ chối thì dùng link trong email quyết định, không thấy email thì dùng [biểu mẫu khiếu nại tài khoản](https://openai.com/form/appeal/). Một quảng cáo bị từ chối hoặc bị hạn chế theo quốc gia thì dùng tùy chọn khiếu nại hoặc **Yêu cầu xem xét** trong Ads Manager hay trong thông báo từ chối, khi có. Đừng gửi khiếu nại trùng cho cùng một quyết định. Không mở được lối nào thì mail `ads-support@openai.com` kèm ID tài khoản và quyết định muốn khiếu nại.

**Đối chiếu [Chính sách quảng cáo OpenAI](https://openai.com/policies/ad-policies/) (v1.8, cập nhật 09.12.2026) cùng bài này:**

- URL doanh nghiệp khi đăng ký và trang đích quảng cáo đều phải cho phép xét duyệt, thể hiện rõ doanh nghiệp và dịch vụ. Không dẫn tới Instagram hoặc thẳng vào cuộc chat hay nhóm nhắn tin, kể cả qua chuyển hướng. Website doanh nghiệp có thể có tùy chọn liên hệ bằng tin nhắn.
- Nếu thu khách hàng tiềm năng để chuyển cho nhà cung cấp khác, phải nêu rõ, nổi bật vai trò trung gian và việc bên khác cung cấp sản phẩm hoặc dịch vụ **trước khi thu thông tin cá nhân**. Không tự nhận là đơn vị cung cấp.
- Không quảng cáo một vị trí tuyển dụng hoặc một căn nhà cho thuê, rao bán cụ thể. Có thể dẫn tới nền tảng đăng tin nếu cả mẫu quảng cáo lẫn trang đích không đề cập tin cụ thể.

**Điều kiện ngành theo bảng của bài `20001534` (bài sửa 17.12.2026; đã so lại từng dòng, bảng không đổi so với bản tóm tắt trước).** Dùng bảng chuyên đề này để tra theo quốc gia, đồng thời áp dụng yêu cầu về nội dung, giấy phép và phê duyệt của chính sách. Chính sách v1.8 đặt một số nhóm ghi Được phép dưới đây vào diện phải được OpenAI duyệt trước; xem [chỗ hai nguồn chưa khớp](06-chinh-sach.md#chỗ-chính-sách-và-help-center-chưa-khớp) và áp điều kiện chặt hơn. “Được phép” không bảo đảm qua xét duyệt. Một số hạng chỉ mở cho nhà quảng cáo đã được chọn và không nhận đơn mới.

Sức khỏe, không được ở mọi nơi: thuốc không kê đơn và que thử thai, telehealth, thuốc kê đơn, nhà thuốc online, thủ thuật thử nghiệm, sức khỏe tình dục, sản phẩm rủi ro cao. Mỹ được, nơi khác không: nâng cao nhận thức bệnh (không vận động chính sách), thẩm mỹ ít xâm lấn, thiết bị và app tiêu dùng, thực phẩm bổ sung, sản phẩm kinh nguyệt và thai sản. Phần mềm y tế: được cả hai phía. Bảo hiểm sức khỏe, bệnh viện cấp cứu, xét nghiệm: chỉ nhà quảng cáo đã duyệt tại Mỹ, không ở nơi khác.

Tài chính. Phần mềm tài chính: được cả hai. Cải thiện tín dụng, hỗ trợ giảm nợ, tái cấp vốn vay sinh viên tư, ứng lương đã kiếm, vay đến ngày lĩnh lương: không ở mọi nơi. Tài khoản tiền gửi: Mỹ được, nơi khác chỉ nhà quảng cáo đã duyệt. Thẻ, đầu tư, thế chấp: chỉ nhà quảng cáo đã duyệt ở cả hai. Bảo hiểm không phải sức khỏe, vay và thuê ô tô: Mỹ được, nơi khác đã duyệt. Vay cá nhân, mua trước trả sau, thanh toán, hoạch định tài chính, theo dõi tín dụng, tiền mã hóa: chỉ đã duyệt tại Mỹ, không ở nơi khác.

Pháp lý: dịch vụ pháp lý chỉ ở Mỹ, nhà quảng cáo phải có giấy hành nghề luật tại Mỹ. Phân biệt với tài liệu giáo dục pháp luật không chào bán dịch vụ, có thể được phép theo mục 2 của chính sách.

## 14. Đăng nhập và quyền truy cập

https://help.openai.com/vi-vn/articles/20001273-managing-sign-in-and-account-access-for-ads-manager

Cần cả cách đăng nhập được phép và vai trò trên đúng tài khoản quảng cáo. Thuộc tenant, có SSO, hay có trong thư mục đồng bộ không tự mở Ads Manager. Vai trò workspace ChatGPT hoặc tổ chức API không phải vai trò quảng cáo.

- Global Admin (tenant): miền, IdP, chính sách đăng nhập, thư mục; có thể tạo tài khoản quảng cáo đủ điều kiện.
- Ad Admin (tenant): tạo tài khoản quảng cáo đủ điều kiện. Không quản lý danh tính cả tenant và không tự vào các tài khoản đã có.
- Admin tài khoản: quản lý một tài khoản và quyền người dùng. Luôn phải còn ít nhất một admin hiệu lực.
- Thành viên: sửa tài nguyên quảng cáo, không đủ quyền quản trị tài khoản.
- Người xem: chỉ xem.

Cấp quyền trong một tài khoản: Admin Console → đúng tenant → chọn tài khoản quảng cáo → Người dùng & nhóm (nếu có) → gán Quản trị viên, Thành viên hoặc Người xem, riêng cho từng tài khoản người đó cần. Không tìm thấy người đó thì xác nhận họ đã được mời hoặc đồng bộ. Lời mời vào workspace ChatGPT không cấp quyền quảng cáo.

Gán Ad Admin: Admin Console → đúng tenant → Cài đặt chung → Người dùng & nhóm → Người dùng → hồ sơ → Quyền truy cập & vai trò hoặc Vai trò trực tiếp. Chọn quyền cấp tenant, chọn Cloud Console nếu được hỏi sản phẩm, rồi Quản trị viên Quảng cáo. Chưa có tài khoản đầu tiên thì có thể chưa thấy vai trò cấp tài khoản. Không thấy Quản trị viên Quảng cáo thì kiểm tra đúng tenant và đã chọn Cloud Console, rồi nhờ Global Admin hoặc nhóm phụ trách tài khoản OpenAI kiểm tra điều kiện dùng Quảng cáo. Muốn tạo thêm tài khoản, dùng menu trong Ads Manager (bài 06): liên kết thiết lập trực tiếp có thể mở lại tài khoản hiện có nếu đang có phiên Ads Manager.

Trong một tài khoản, quyền cao nhất thắng: Admin, rồi Thành viên, rồi Người xem, kể cả quyền đến từ nhóm. Xóa vai trò trực tiếp không hạ quyền nếu nhóm vẫn cấp vai trò cao hơn.

SSO Quảng cáo cấu hình riêng tại Admin Console → Cài đặt chung → Quyền truy cập → Cài đặt SSO cho Quảng cáo, không ăn theo SSO sản phẩm khác. Tenant có nhiều kết nối SSO đang hoạt động thì Quảng cáo dùng kết nối đánh dấu **Chính**; người đăng nhập không chọn được nhà cung cấp khác.

- **Bắt buộc:** SSO là cách đăng nhập, nhưng người đã đăng nhập sẵn có thể vẫn vào được tài khoản quảng cáo mà không phải đăng nhập lại qua SSO. Đừng coi chính sách này là bảo đảm mọi phiên đều đi qua SSO.
- **Không bắt buộc:** người đủ điều kiện dùng IdP đã cấu hình hoặc cách đăng nhập khác được phép.
- **Tắt:** không dùng SSO cho sản phẩm hoặc tài nguyên đã chọn.

Trong thời gian thử nên để Không bắt buộc. Chọn Bắt buộc hoặc Tắt chỉ sau khi xác nhận người dùng vào được tài khoản và admin có lối khôi phục. MFA và conditional access đặt ở IdP.

SCIM dùng một thư mục cho cả tenant, kể cả tenant chỉ dùng quảng cáo nếu đủ điều kiện. Vẫn phải cấp quyền từng tài khoản. Ở mục Quyền truy cập sản phẩm của nhóm, chọn tài khoản và lưu. Nhóm bắt đầu ở vai trò Thành viên; admin có thể đổi vai trò nhóm trong tài khoản. Quản lý thành viên nhóm đồng bộ ở nhà cung cấp danh tính (IdP), không thêm tay trong Admin Console.

Đổi email chính qua SCIM: cả miền cũ và mới phải được xác minh cho tenant sở hữu thư mục. Cập nhật đúng người dùng hiện có ở IdP và ánh xạ SSO. Người dùng sẽ phải đăng nhập lại bằng email mới. Nếu địa chỉ mới đã gắn với tài khoản khác hoặc thay đổi không vào đúng tài khoản, nhờ quản trị viên thư mục liên hệ hỗ trợ.

Trước khi xóa admin duy nhất, gán admin khác. Khi gỡ quyền một người, xem cả vai trò trực tiếp lẫn các nhóm (đồng bộ hoặc quản lý tay) đang cấp quyền: xóa một đường chưa chắc xóa đường kia. Thành viên nhóm đồng bộ sửa ở IdP. Xong thì xác nhận quyền còn lại của người đó trên từng tài khoản.

## 15. Tác nhân được tài trợ

https://help.openai.com/vi-vn/articles/20001524-sponsored-agents-in-chatgpt-ads

Người dùng bắt đầu cuộc trò chuyện với đại diện AI của doanh nghiệp từ một quảng cáo, để hỏi về sản phẩm hoặc dịch vụ.

- Chỉ tài khoản đủ điều kiện. Kiểm tra bằng cách chọn đúng tài khoản rồi tìm Tác nhân doanh nghiệp trên thanh bên.
- Có thể thấy định dạng này trong ChatGPT dù tài khoản của mình chưa được dùng.
- Không thấy mục đó thì hỏi đại diện OpenAI hoặc hỗ trợ Ads Manager.
- Cách tạo, kiểm thử và gắn vào chiến dịch nằm ở bài 35 và 28.

## 16. Tính phí và thanh toán

https://help.openai.com/vi-vn/articles/20001216-billing-and-payments-for-chatgpt-ads

Phải xong thanh toán thì chiến dịch mới phân phối. Thẻ tự phục vụ: hồ sơ pháp lý rồi thêm thẻ. Tạm giữ xác minh theo quốc gia và theo tiền của tài khoản; không phải phí quảng cáo; ngân hàng có thể hiện tới 8 ngày hoặc hơn. Trạng thái tạm giữ xem ở Thanh toán → Hoạt động: Đang có hiệu lực, Đã hủy hoặc Hết hạn, Đã thu tiền.

- Trả sau. Lượt xem thu theo hiển thị (CPM). Lượt nhấp thu theo nhấp (CPC). Chuyển đổi tối ưu một sự kiện chuẩn; nhà quảng cáo đủ điều kiện chọn oCPC hoặc oCPM. Không thu theo mỗi chuyển đổi.
- Ngân sách ngày: trung bình bảy ngày, một ngày có thể tới gấp đôi, bảy ngày không quá bảy lần. Tổng ngân sách: trần cả chiến dịch, có điều tiết. Đổi được từ tổng sang ngày, không đổi ngược.
- Ngưỡng thanh toán là lúc thẻ bị trừ cho chi tiêu chưa thu, không phải ngân sách. Nhà quảng cáo mới thường bắt đầu ngưỡng thấp; hệ thống có thể tăng sau các lần trả thành công. Ví dụ minh họa USD, không bảo đảm mọi tài khoản: hai hóa đơn 25 USD rồi ngưỡng lên 50, hai hóa đơn 50 rồi lên 100, hai hóa đơn 100 rồi lên 200. Thuế có thể làm số trừ thẻ cao hơn ngưỡng. Hai lần trừ cùng số tiền thường là hai hóa đơn ngưỡng kế tiếp, không phải thu trùng.
- Cuối tháng thu nốt số dư dù chưa tới ngưỡng. Có biên nhận email. Hỗ trợ không sửa ngưỡng tay. Fail, tranh chấp, chargeback có thể dừng việc nâng ngưỡng.
- Fail thanh toán: quảng cáo có thể chuyển Không phân phối đến khi hóa đơn nợ được trả. Đổi thẻ hoặc thấy tạm giữ không có nghĩa đã trả. Trả xong cũng chưa chắc chạy lại nếu còn cửa khác.
- Ấn Độ: hóa đơn ngưỡng đủ điều kiện có Thanh toán ngay (PayNow) trong Ads Manager, gồm bước xác thực Stripe. Lưu ủy quyền không bằng đã trả.
- Trần chi tiêu ngày của cả tài khoản chỉ cho tài khoản trả hóa đơn, không cho thẻ tự phục vụ. Không phải ngưỡng thu tiền.
- Không đổi quốc gia, tiền tệ, múi giờ. Thẻ nước khác với nước pháp nhân có thể bị từ chối. Không đổi pháp nhân trên tài khoản thẻ tự phục vụ. Sửa chính tả cùng pháp nhân thì nhờ hỗ trợ; hóa đơn đã ra không đổi. Đại lý trả hộ bằng thẻ không trở thành bên đứng tên hóa đơn.
- Xóa thẻ dự phòng được nếu có nút. Thẻ chính: đặt thẻ khác làm chính rồi xóa. Muốn gỡ thẻ mà không tự xóa được thì phải xác nhận vô hiệu hóa tài khoản, dừng chiến dịch và trả hết dư nợ.
- Mã số thuế sửa trong hồ sơ, áp dụng hóa đơn sau. Hóa đơn Quảng cáo ChatGPT cho nhà quảng cáo lập hóa đơn tại Nhật hiện không tính JCT, khác hóa đơn OpenAI nói chung. OpenAI không tư vấn thuế.
- Chi tiêu hợp lệ đã phân phối thường không hoàn vì đổi ý, bỏ qua cảnh báo, hoặc ít lead hơn kỳ vọng. Nghi lỗi kỹ thuật, tính sai hoặc giao dịch trái phép thì gửi bằng chứng; riêng việc đã phân phối không chứng minh khoản phí đúng.
- Chân hóa đơn ngưỡng là kỳ ước tính theo UTC, ngày đầu và cuối có thể là một phần ngày. Dashboard theo ngày lịch có thể lệch hai đầu kỳ.
- Sau khi tạm dừng, hiển thị và chi phí vẫn có thể phát sinh tới 24 giờ.
- Ưu đãi hiện trên màn hình không có nghĩa đã nhận credit. Hỗ trợ không gia hạn cửa sổ chi tiêu của promo tự phục vụ. Credit không hoàn phần chi đã dùng để đủ điều kiện. Số dư 0 không phân biệt được chưa cấp, đã dùng hay đã hết hạn.
