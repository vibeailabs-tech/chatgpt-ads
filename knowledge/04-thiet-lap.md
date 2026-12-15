# 04 — Thiết lập chiến dịch

## 26. Tối đa hóa kết quả

https://help.openai.com/vi-vn/articles/20001425-maximize-results-bid-strategy-in-ads-manager

Bài giá thầu `20001634` gọi cùng cơ chế này là Đặt giá thầu thông minh, tên mới của Tối đa hóa kết quả. Bài này vẫn dùng tên cũ.

- Hệ thống tự đặt giá để lấy nhiều kết quả hơn trong ngân sách, theo mục tiêu chiến dịch (nhấp hoặc chuyển đổi).
- Được mô tả là mặc định cho nhóm quảng cáo mới đủ điều kiện. Đổi trong mục Chiến lược giá thầu của nhóm.
- Không cam kết CPA, CPC hay ROAS. Muốn một mức trung bình thì chọn CPC mục tiêu (chiến dịch nhấp đủ điều kiện) hoặc CPA mục tiêu (chiến dịch chuyển đổi đủ điều kiện). Còn giá thủ công thì đặt giá tối đa.
- Các mức đó là mục tiêu trung bình, không phải trần bảo đảm.

## 27. Sự cố theo dõi chuyển đổi

https://help.openai.com/vi-vn/articles/20001604-troubleshooting-conversion-tracking-for-chatgpt-ads

Sự kiện là một hành động. Pixel gửi từ trình duyệt. CAPI gửi từ máy chủ và vẫn cần Pixel ID dù chưa cài Pixel trên web. Ads Manager gom vào một nguồn dữ liệu. Phân bổ quyết định quảng cáo nào được ghi. Khóa CAPI chỉ để trên máy chủ. Khóa CAPI khác khóa API nhà quảng cáo dùng cho thiết lập và báo cáo.

Đi lần lượt: hành động có bắn request không, request có được nhận không, đúng nguồn không, rồi mới hỏi vì sao báo cáo chiến dịch vẫn 0.

- Pixel tải được không có nghĩa đã gửi sự kiện mua hoặc lead. Một page view không phải một đơn. Thông báo “đã kích hoạt” của tag manager không chứng minh request đã đi. Kiểm thử trong Ads Manager → Lượt chuyển đổi → nguồn Pixel → Kiểm thử, tối đa 30 phút, cùng origin, không lan sang domain khác. Sự kiện kiểm thử vẫn vào dữ liệu thường. Thoát màn kiểm thử không tắt nhãn trên site.
- [CAPI](https://developers.openai.com/ads/conversions-api): `timestamp_ms` là thời điểm hành động gốc theo Unix mili giây. Không được cũ hơn 7 ngày hoặc đi trước giờ hiện tại quá 10 phút. Đây không phải hạn gửi trong 10 phút, cũng không phải cửa sổ phân bổ. Gửi lại cùng hành động thì giữ ID và thời điểm gốc.
- Tối đa 1.000 sự kiện mỗi lô CAPI. Một sự kiện không hợp lệ khiến cả lô thất bại. `validate_only: true` chỉ kiểm tra, không lưu. Với `action_source` = `web`, cần `source_url` có giao thức và tên máy chủ. CAPI không tự bắt `oppref`; gửi nguyên mã khi có. Kiểm tra `type` của sự kiện, `data.type` và đơn vị của `amount` theo bài 25.
- Được nhận không có nghĩa đã ghi cho một quảng cáo. Chuyển đổi phân bổ có thể 24–48 giờ. Đừng bắn lại với ID mới chỉ vì báo cáo chưa nhảy.
- Báo cáo 0 trong khi sự kiện vào: sai nguồn, sai tên sự kiện tùy chỉnh, chiến dịch chưa gắn đúng chuyển đổi trước hành động đang xét, hành động ngoài cửa sổ, hoặc đang xem sai cột và sai mốc ngày. Sửa xong kiểm tra bằng lưu lượng mới đủ điều kiện; sự kiện cũ từ cấu hình không khớp không được bổ sung hồi tố (bài 24). Sự kiện tùy chỉnh không làm mục tiêu tối ưu.
- Trùng Pixel và CAPI: cùng Pixel ID, tên sự kiện và ID (`event_id` trên Pixel, `id` trên CAPI). Với sự kiện tùy chỉnh, dùng cùng `custom_event_name`. Hệ thống giữ bản nhận đầu tiên, bỏ bản trùng đến sau; gửi lại không sửa được giá trị cũ.
- Shopify: kiểm tra app và Pixel đã nối trước khi thêm một tích hợp nữa. Tag tùy chỉnh và webhook có thể bắn trùng.
- `opt_out` liên quan cá nhân hóa, không chặn mọi yêu cầu đo lường. Kiểm tra sự đồng ý cho từng nguồn; không tự chuyển sang CAPI để bỏ qua lựa chọn của khách.
- EQS thấp hoặc trống không chứng minh tracking hỏng, cũng không nói có bao nhiêu chuyển đổi được ghi cho quảng cáo.
- Gọi hỗ trợ ngay, không chờ hết cửa sổ báo cáo, khi sự kiện đang vào bỗng mất không rõ lý do, sự kiện đúng tài liệu bị từ chối, hoặc CAPI lỗi liên tục sau khi đã kiểm tra. Xóa khóa, cookie và dữ liệu cá nhân khỏi log trước khi gửi.

## 28. Kiểm thử tác nhân doanh nghiệp

https://help.openai.com/vi-vn/articles/20001735-testing-a-business-agent-in-ads-manager

Tạo tác nhân trước (bài 33), rồi kiểm thử trước khi xuất bản.

- Phần Hướng dẫn quyết định cách trả lời. Chạy bộ có sẵn (Kiến thức về doanh nghiệp, Khám phá sản phẩm) hoặc CSV câu hỏi riêng.
- Kết quả CSV hai cột: `prompt` và `agent_reply`. Xem trước hoặc Kiểm thử trong ChatGPT để hỏi tiếp như khách.
- Có lớp chặn sẵn cho yêu cầu dữ liệu nhạy cảm, lời khuyên gây hại, và cam kết không có cơ sở. Vẫn phải tự kiểm tra giá, chính sách đổi trả và link.
- Sửa sự thật và link ở Thông tin doanh nghiệp. Sửa cách trả lời ở Hướng dẫn. Lưu rồi chạy lại đúng câu đó.
- Xuất bản xong, bật trò chuyện với tác nhân trên chiến dịch đủ điều kiện. Cài đặt chiến dịch vẫn quyết định phân phối.
- Khi đã chạy, Thông tin chuyên sâu (nếu có) cho thấy khách hỏi gì. Đưa câu đó vào đợt kiểm thử sau.

## 29. Google Analytics 4

https://help.openai.com/vi-vn/articles/20001562-connecting-google-analytics-4-to-ads-manager

Beta. Xin người quản lý tài khoản nếu cần truy cập sớm.

- Một tài khoản nhà quảng cáo, một kết nối, một property. Cần tài khoản Google ít nhất quyền Viewer trên property đó, và quyền của tổ chức cho OpenAI đọc dữ liệu. Không bỏ qua cảnh báo bảo mật Google. Workspace có thể chặn app bên thứ ba.
- OpenAI chỉ đọc. Nhập báo cáo tổng hợp: ngày, tên và số sự kiện, nguồn/phương tiện, tên chiến dịch, số sự kiện chính, doanh thu mua. Lần đầu lấy 30 ngày trọn đã qua theo múi giờ property, không gồm hôm nay. Sau đó cập nhật hằng ngày.
- Dùng để so phân bổ và tối ưu khi đủ điều kiện. Ngắt kết nối thì ngừng nhập mới; dữ liệu đã nhập vẫn còn.
- Map sự kiện GA4 sang sự kiện Ads Manager, ví dụ `generate_lead` sang tạo lead, `page_view` sang xem trang. Lưu map theo nghĩa thật của cách mình triển khai.
- Tổng trên nguồn dữ liệu là hoạt động cả property, mọi nguồn, không phải chuyển đổi hay ROAS của chiến dịch OpenAI. Cột Lượt chuyển đổi GA4 bật trong Tùy chỉnh cột → Sự kiện chuyển đổi.
- So với GA4 thì cùng property, ngày, múi giờ và bộ lọc.

## 30. Ngân sách hằng ngày và giới hạn

https://help.openai.com/vi-vn/articles/20001413-daily-budgets-and-spending-limits-for-chatgpt-ads

Ngân sách hằng ngày là mức trung bình muốn chi mỗi ngày trong 7 ngày. Tuần từ Chủ nhật đến hết thứ Bảy theo múi giờ tài khoản. Ngày ít chi thì phần dư dùng vào ngày sau trong cùng tuần.

- Trần một ngày: 2 lần ngân sách ngày. Đổi trong ngày thì lấy mức cao nhất đã có hiệu lực trong ngày đó rồi nhân 2. Ví dụ 100 USD lên 110 USD cùng ngày thì trần ngày có thể 220 USD.
- Trần 7 ngày: 7 lần. Đổi giữa tuần thì tính tỷ lệ từ lần đổi gần nhất đến 0 giờ Chủ nhật kế tiếp.
- Ví dụ 100 USD/ngày trong 7 ngày: trần cả kỳ 700 USD, từng ngày có thể trên hoặc dưới 100.
- Chiến dịch đang chạy tự chuyển sang cách hiểu trung bình này, không cần tạo lại. Số ngân sách không đổi. Chiến dịch không ngày kết thúc vẫn chịu hai trần khi đang hoạt động.
- Tối thiểu chuẩn tại Mỹ: 25 USD. Mức khác theo thị trường và tiền tệ, bảng nằm trong bài tạo chiến dịch.
- Với giá thầu cố định, ngân sách ngày không được thấp hơn giá thầu thực tế cao nhất của các nhóm chưa lưu trữ, kể cả nhóm tạm dừng, có tính điều chỉnh theo đối tượng. CPA mục tiêu và CPC mục tiêu cũng phải không cao hơn ngân sách ngày muốn đặt. Hạ giá hoặc hạ mục tiêu trước, rồi mới hạ ngân sách.
- Kiểm tra giá và mục tiêu không áp dụng cho Tối đa hóa kết quả khi không có chi phí mục tiêu, và không áp dụng cho ngân sách trọn đời. Tài khoản đối tác có thể khác.
- Hover icon cạnh Ngân sách để thấy trần ngày và trần tuần.

## 31. Tiện ích trong ChatGPT và Codex

https://help.openai.com/vi-vn/articles/20001558-using-the-ads-manager-plugin-in-chatgpt-and-codex

Trang tiếng Việt ghi là dịch máy. Tiện ích dùng các tài khoản Ads Manager mà người dùng đã nối có quyền.

Làm được: đọc cấu trúc, soạn và xem trước quảng cáo từ URL hoặc mô tả, tạo biến thể, thêm vào chiến dịch có sẵn hoặc tạo phần còn thiếu, tải nội dung đã duyệt, tạo chiến dịch từ feed đang hoạt động, sửa cài đặt được hỗ trợ, tạm dừng hoặc kích hoạt hoặc lưu trữ, thay ảnh, xem chỉ số và chuyển đổi, gợi ý, chẩn đoán phân phối, tạo tài khoản doanh nghiệp.

Xác nhận:

- Đọc, phân tích, chẩn đoán, khuyến nghị: không đổi tài khoản.
- Soạn và xem trước: chưa tải lên.
- Tạo hoặc sửa tài khoản, chiến dịch, nhóm, quảng cáo, logo, lời mời: xác nhận từng thao tác.
- Tạo tài khoản còn cần chấp nhận Điều khoản quảng cáo và Chính sách quyền riêng tư.

Giới hạn:

- Tối đa 50 quảng cáo tiêu chuẩn mới mỗi yêu cầu. Biến thể chung ảnh, vùng cắt và đích đã duyệt. Không tạo quảng cáo tác nhân.
- Mỗi nhóm feed chỉ một mẫu quảng cáo chưa lưu trữ.
- Hóa đơn, thẻ, thuế, danh tính pháp lý, khiếu nại: làm trong Ads Manager.
- Đánh giá định kỳ chỉ khuyến nghị, không tự sửa chiến dịch.
- Chẩn đoán sự kiện thô: 50 sự kiện mới nhất trong 15 phút vừa qua, không có giá trị nên không báo doanh thu hay ROAS.
- Không vượt xác minh, chính sách, điều kiện tài khoản, hay quyết định phân phối.
- Không nói khoảng ngày thì lấy bảy ngày trọn gần nhất theo múi giờ tài khoản. Nêu tên tài khoản hoặc chiến dịch thì khỏi cần ID nội bộ.

## 32. Shopify

https://help.openai.com/vi-vn/articles/20001523-setting-up-chatgpt-ads-for-shopify

Lúc thu thập: mọi khách Shopify tại Mỹ, sắp mở ở nơi Quảng cáo ChatGPT được hỗ trợ.

- Cài app Quảng cáo ChatGPT trong Shopify, chọn hoặc tạo tài khoản Ads Manager (tổ chức, tên, web, ngành, quốc gia, tiền tệ, múi giờ), chọn hoặc tạo OpenAI Pixel cho Shopify, rồi nối Pixel để gửi sự kiện thương mại đủ điều kiện.
- Đồng bộ tồn kho, catalog, cập nhật cửa hàng, và sự kiện qua Pixel đã nối.
- App có các chức năng chính. Ads Manager làm được việc app chưa làm, ví dụ ngân sách 28 USD thay vì bước 25 USD trong Shopify.
- Hiệu quả tổng trong tab Phân tích của Shopify. Chi tiết trong Ads Manager.
- Sản phẩm không hiện: đúng tài khoản, Công cụ → Nguồn cấp dữ liệu, số Đã tiếp nhận và Đã xử lý, sản phẩm đang bán, Pixel đã nối, trình duyệt Chrome hoặc Safari.
- Shopify tự gửi cập nhật, không cần tải tệp. “Chưa có lượt tải lên nào”, lời nhắc SFTP hoặc dấu gạch ngang ở Cập nhật lần cuối chưa chứng minh mất kết nối. Đã xử lý > 0 không xác nhận một thay đổi cụ thể đã đồng bộ.
- Nếu tên, giá hoặc tình trạng còn hàng vẫn cũ, gửi hỗ trợ ID mặt hàng hoặc biến thể, trường đã sửa, giá trị mong đợi, giờ sửa và múi giờ. Nhà cung cấp trong Shopify không tự điền vào Thương hiệu; kết nối lại không sửa được. Có thể lọc theo ID mặt hàng.
- Ngắt kết nối không xóa tài khoản hay chiến dịch. Chiến dịch phụ thuộc vào nguồn Shopify có thể tạm dừng hoặc ngừng cập nhật.

## 33. Thiết lập tác nhân doanh nghiệp

https://help.openai.com/vi-vn/articles/20001651-setting-up-a-business-agent-in-ads-manager

- Soạn Thông tin doanh nghiệp và Hướng dẫn. Có thể nhờ ChatGPT phác thảo rồi tự sửa. Tên và màu đầu trang xem ở Xem trước. Câu giới thiệu một câu. Có thể thêm câu mở đầu để khách bấm.
- Kiểm thử các câu dễ sai: gợi ý phương án đang bán, chính sách trả hàng đúng và có link, không bịa ngày ra mắt.
- Xuất bản không làm quảng cáo chạy. Bật trò chuyện với tác nhân trên chiến dịch đủ điều kiện. Tùy chọn này có ở chiến dịch như mục tiêu Lượt chuyển đổi khi đã chọn sự kiện chuyển đổi.
- Không thấy trình tạo: tài khoản chưa đủ điều kiện, xem bài 15.
- Chỉ dùng tác nhân tạo trong Trình quản lý quảng cáo hoặc Trung tâm doanh nghiệp. Muốn liên kết tác nhân từ Trung tâm doanh nghiệp, cần đủ điều kiện, xác minh doanh nghiệp đã duyệt và quyền quản trị cả hồ sơ lẫn tài khoản quảng cáo.
- Mỗi tài khoản quảng cáo nối một hồ sơ. Nếu hồ sơ chưa thuộc tổ chức nào, kết nối sẽ gán hồ sơ **vĩnh viễn** cho tổ chức sở hữu tài khoản quảng cáo. Đại lý cần xác nhận đúng tổ chức với khách trước khi nối. Chỉ thêm tài khoản khi có nút Kết nối tài khoản quảng cáo khác; nếu báo Sắp có thì giữ kết nối hiện tại.
- Nhà quảng cáo không nhận bản ghi từng cuộc trò chuyện. Thông tin chuyên sâu, nếu có, là xu hướng. Sau hơn 25 cuộc trò chuyện có thể xem sâu hơn các câu hay được hỏi.
- Không phí riêng cho cuộc trò chuyện hay từng tin. Quảng cáo dùng tác nhân tính theo cài đặt thanh toán của chiến dịch.
- Không gắn plugin riêng của doanh nghiệp vào tác nhân. Tiện ích Ads Manager có thể giúp soạn thông tin và hướng dẫn.

## 34. Cải tiến nội dung

https://help.openai.com/vi-vn/articles/20001614-creative-enhancements-for-chatgpt-ads

Khi bật, hệ thống có thể viết lại tiêu đề và mô tả, dịch sang ngôn ngữ khác, đổi cỡ ảnh cho khớp định dạng, hoặc đổi URL đích cho sát cuộc trò chuyện. Bản có thể chuẩn bị trước hoặc tạo lúc chạy. Không cần duyệt từng biến thể và không có preview từng bản.

- Từ 30.10.2026, tính năng bật mặc định cho chiến dịch tự phục vụ và BPO, cả chiến dịch mới và đang có. Không áp dụng tài khoản do đội bán hàng quản lý. Tắt hoặc đổi ở Quản lý cài đặt. Cài đặt của từng chiến dịch thắng mặc định tài khoản. Lựa chọn tắt từ trước được giữ.
- Nguồn của bản mới: cuộc trò chuyện hoặc mối quan tâm của người dùng, quảng cáo gốc, và nội dung trang đích. Giá, khuyến mãi, tồn kho trên trang phải đúng vì bản cải tiến bám đó.
- Chỉ số chiến dịch là hiệu quả tổng, không tách được phần do cải tiến nội dung tạo ra.
- Không đổi câu trả lời của ChatGPT. Quảng cáo vẫn tách và có nhãn.
- Ví dụ trên bài: tiêu đề “Thực phẩm tươi giao tận nhà” có thể thành “Thực phẩm cho bữa tối nấu nhanh trong tuần” khi cuộc trò chuyện đang nói về thực đơn ngày thường, với điều kiện trang đích có thông tin đó.

## 35. Tạo chiến dịch

https://help.openai.com/vi-vn/articles/20001210-creating-campaigns-for-chatgpt-ads

Một chiến dịch có tên, mục tiêu, sự kiện chuyển đổi nếu mục tiêu là chuyển đổi, ngân sách, ngày bắt đầu và kết thúc, quốc gia, nền tảng (không bắt buộc), đối tượng gồm hoặc loại (không bắt buộc).

- Lượt xem: trả cho mỗi 1.000 hiển thị, hợp khi muốn độ phủ. Lượt nhấp: trả cho nhấp hợp lệ, hợp khi muốn traffic. Chuyển đổi: xem bài 36.
- Ngân sách ngày hoặc tổng cả chiến dịch. Tổng kiểm soát trần chặt hơn. Chi tiết trần ngày và nhịp chi ở bài 30 và 41.
- Chiến dịch đầu tiên có thể chưa hiện ngày chạy trước khi xuất bản. Ngày có khi sửa sau và khi tạo chiến dịch sau. Đừng xuất bản chỉ để mở lịch: quảng cáo có thể chạy trước khi kịp đặt ngày.
- Ads Manager: ứng dụng Android, web trên Android, web máy tính, ứng dụng iOS, web trên iOS. Phân đoạn kết quả theo Nền tảng. [API nhắm mục tiêu](https://developers.openai.com/ads/campaign-targeting) chỉ dẫn ba nhóm `android_app`, `ios_app`, `web`; **`web` gồm cả trình duyệt trên điện thoại**. Khi tạo, bỏ qua nền tảng nghĩa là không giới hạn nền tảng. Khi sửa vị trí hoặc đối tượng, giữ đủ điều kiện muốn dùng vì danh sách mới có thể thay thế danh sách cũ.
- Muốn chạy ở một nước thì chọn đúng nước đó, không chỉ loại trừ vài nước khác. Với chiến dịch tiêu chuẩn, tìm tiểu bang, khu vực, thành phố, thị trường hoặc mã bưu chính khi có hỗ trợ. Danh sách đổi theo nước.
- **Hai bài khác nhau về nguồn cấp sản phẩm.** Bài tạo chiến dịch `20001210` (11.12.2026) vẫn liệt kê cả tiểu bang/khu vực, thị trường và mã bưu chính cho feed. Bài chuyên về feed `20001268` (15.12.2026, bài 37) mới hơn, quy định **chiến dịch feed mới chỉ nhắm và loại trừ ở cấp quốc gia**. Dùng bài 37 khi tạo mới; với chiến dịch cũ kiểm tra cài đặt thực tế.
- Tài khoản tự phục vụ mới có thể chỉ chạy trong quốc gia của tài khoản. Chọn nước khác không vượt giới hạn đó. Ads Manager có thể chặn xuất bản khi không còn vị trí đủ điều kiện. Lưu nháp không có nghĩa sẽ phân phối được.
- Đối tượng đưa vào phải có ít nhất 25.000 người khớp. Đối tượng loại trừ được nhỏ hơn. Nếu kết hợp cả hai, sau loại trừ vẫn phải còn ít nhất 25.000 người khớp (bài 23). Chiến dịch nhắm EEA hoặc Thụy Sĩ thì tránh đối tượng tùy chỉnh khi cá nhân hóa chưa có ở đó.
- Không đổi mục tiêu sau khi tạo. Sao chép phải đổi mục tiêu hoặc đổi cách tính phí được hỗ trợ (xem ngoại lệ giữ mục tiêu chuyển đổi ở bài 36). Muốn giữ nguyên cả hai thì tạo mới và nhập tay. Đổi loại ngân sách: xem bài 17, chỉ một chiều từ tổng sang ngày.
- Nên tách chiến dịch khi mục tiêu, khu vực hoặc danh mục khác hẳn. Trong một chiến dịch, nhiều nhóm để thử thông điệp.
- Ngân sách ngày tối thiểu theo tiền tệ của tài khoản. Mỹ 25 USD, đồng 120.000 VND. Bảng đủ nằm ở `00-khi-chay.md`.

## 36. Chiến dịch tối ưu chuyển đổi

https://help.openai.com/vi-vn/articles/20001412-creating-conversion-optimized-campaigns-in-ads-manager

- Cần Pixel và/hoặc CAPI, và ít nhất một sự kiện chuẩn được hỗ trợ. Sự kiện tùy chỉnh chưa làm mục tiêu tối ưu.
- Tính phí theo nhấp (oCPC): trả cho nhấp hợp lệ, tối ưu chuyển đổi sau nhấp. Tính phí theo hiển thị (oCPM) khi đủ điều kiện: trả cho hiển thị, có thể tối ưu cả chuyển đổi sau xem và sau nhấp. Không trả theo mỗi chuyển đổi. Đổi cửa sổ **báo cáo** ở bài 24 không đổi cách **tối ưu** này.
- Bảng [Bidding & Budgets](https://developers.openai.com/ads/bidding-and-budgets) chỉ liệt kê `click` cho chuyển đổi. Bài `20001412` và [đặc tả tạo nhóm](https://developers.openai.com/ads/reference/resources/ad_groups/methods/create_ad_group) nêu thêm `impression` với tài khoản đã bật oCPM. Khi tích hợp, theo đặc tả của thao tác và quyền thực tế: `bidding_config.billing_event_type` của nhóm phải khớp cách tính phí của chiến dịch.
- Một chiến dịch tối ưu đúng một sự kiện chuẩn. Muốn đổi sự kiện thì **tạo mới**. Không đổi cách tính phí tại chỗ. Riêng khi chuyển từ thu theo nhấp sang thu theo hiển thị, có thể sao chép chiến dịch chuyển đổi và chọn Lượt hiển thị cho bản sao. Kiểm tra lại cả loại ngân sách và số tiền trước khi bật.
- Chọn sự kiện xảy ra đủ thường để đánh giá. Kiểm tra nguồn sự kiện và cài đặt so khớp nâng cao tự động của Pixel web (bài 25). Chưa có mức giá thầu được khuyến nghị. Xem đủ khối lượng rồi mới sửa mạnh giá, ngân sách hoặc nội dung.
- Giá thầu tối đa, nếu còn, ảnh hưởng giá trả theo cơ chế giá thầu thắng, không phải một giá cố định mỗi chuyển đổi. Chi tiết ở FAQ bài gốc và bài 02.

## 37. Chiến dịch từ nguồn cấp sản phẩm

https://help.openai.com/vi-vn/articles/20001268-creating-campaigns-from-product-feeds-in-ads-manager

Một lần tải feed để chạy nhiều sản phẩm. Trong beta này, sản phẩm chỉ vào quảng cáo, không vào câu trả lời tự nhiên của ChatGPT.

- Feed phải đúng đặc tả. Quảng cáo hiện ảnh, tiêu đề, sao đánh giá, giá, giá khuyến mãi, thương hiệu.
- Công cụ → Nguồn cấp dữ liệu → Tạo nguồn cấp dữ liệu. Nhập hàng bằng CSV/TXT, URL HTTPS ổn định hoặc SFTP. Xử lý từ vài phút đến vài giờ. Xem Lịch sử tải lên, đối chiếu tên cột, trường bắt buộc và giá trị từng hàng kể cả khi lỗi nói về URL.
- **Riêng CSV/TXT:** nếu có tùy chọn Giữ sản phẩm không hết hạn thì mặc định bật. Hệ thống xử lý lại tệp mới nhất hằng ngày, không tự biết giá hay tồn kho ngoài tệp. Tắt tùy chọn thì sản phẩm hết hạn sau **14 ngày kể từ lần tải lên**. Giá hoặc tình trạng hàng thay đổi thì tải tệp mới.
- Feed tạo trong Ads Manager mặc định cho phép dùng sản phẩm để quảng cáo trừ khi đặt rõ `is_ads_eligible` là `false`. Khi tự chuẩn bị dữ liệu theo [đặc tả cho nhà phát triển](https://developers.openai.com/ads/product-feeds), đặt `true` cho hàng muốn xử lý; trang sản phẩm và ảnh cần URL HTTPS công khai. Quyền dùng cho quảng cáo không thay thế xét duyệt.
- **Thay toàn bộ danh mục** (`is_full_refresh`) là tùy chọn khác với giữ sản phẩm không hết hạn. Khi bật trên feed đủ điều kiện, mỗi lần tải toàn bộ phải có đủ hàng muốn giữ. Sản phẩm bị thiếu sẽ bị xóa trong vòng một ngày; tắt lại không khôi phục hàng đã xóa. Quy tắc này không áp dụng cho cập nhật từng phần qua Delta API.
- Kết nối nguồn cấp dữ liệu → Mặt hàng: Đã tiếp nhận, Đã xử lý, Không được phê duyệt và Sẵn sàng đếm **bản ghi chào bán**, không phải số sản phẩm duy nhất. Các tập có thể khác nhau, không lấy số này trừ số kia để suy ra số hàng thiếu. Đã duyệt chưa chắc đã sẵn sàng.
- Không được phê duyệt là số tổng hợp, không phải danh sách lý do từng mặt hàng. Hỗ trợ không kháng nghị hay duyệt tay từng mặt hàng bị từ chối do nội dung. Sửa danh mục nguồn. Lỗi xử lý, trạng thái không khớp hoặc quyết định về một quảng cáo hay tài khoản có quy trình riêng.
- Tạo chiến dịch → Nguồn cấp dữ liệu sản phẩm. Với chiến dịch feed mới, chỉ chọn hoặc loại trừ **quốc gia** (khác bài 35; [tài liệu nhắm mục tiêu](https://developers.openai.com/ads/campaign-targeting) cũng xác nhận). Bộ lọc ở nhóm quảng cáo chỉ chọn hàng: `ads_metadata.custom_label_0` bằng `WA` không giới hạn người xem ở Washington.
- Trong API, chọn `mode`, mục tiêu và `product_feed_id` ở **chiến dịch** trước khi tạo; không đổi ba lựa chọn này tại chỗ. Ở **nhóm**, `product_set` dùng cùng feed và có thể lọc sản phẩm. Kiểm tra số hàng khớp trước khi gửi. Bài này vẫn gọi chiến lược mặc định của nhóm đủ điều kiện là Tối đa hóa kết quả; bài `20001634` xác nhận tên mới là Đặt giá thầu thông minh.
- Tối đa một mẫu `product_ad_template` chưa lưu trữ mỗi nhóm. Ảnh và URL đích lấy từ mặt hàng được chọn. Hệ thống có thể chọn thẻ đơn hoặc băng chuyền nhiều sản phẩm đủ điều kiện. Xem trước không bảo đảm bố cục thật hay số sản phẩm sẽ hiện.
- CSV/TXT ở trên là tệp **sản phẩm**, không phải tệp tạo chiến dịch. Bài 08 nói CSV chưa tạo được chiến dịch feed. Khi nhập hàng loạt bằng Excel, dùng đúng mẫu Nguồn cấp dữ liệu sản phẩm hoặc Kết hợp nếu có (bài 42); không chọn Conversions cho feed trong luồng này (bài 11).
- Thẻ Sản phẩm chỉ báo cáo hàng đã có phân phối, có thể mất tới 7 giờ mới có dòng đầu. **Tình trạng hàng** là tồn kho, **Trạng thái** là kết quả xét duyệt. Dấu gạch ngang nghĩa là chưa có kết quả cho phiên bản hiện tại; Không khả dụng nghĩa là không tải được kết quả. Làm mới một lần, không kết luận bị từ chối hay tải lại chỉ vì hai nhãn này.

## 38. Tạo nhóm quảng cáo

https://help.openai.com/vi-vn/articles/20001211-creating-ad-groups-for-chatgpt-ads

Nhóm gom quảng cáo cùng một nhu cầu, danh mục hoặc thông điệp. Tách nhóm khi trang đích hoặc lời chào khác hẳn. Trong một nhóm có thể nhiều quảng cáo để thử cách nói.

- Một chiến dịch tối đa 10.000 nhóm. Hơn thì sang chiến dịch khác. Giới hạn 5.000 nhóm trên cả tài khoản nằm ở checklist bulk; giao diện có thể chặn ở mức thấp hơn.
- Gợi ý ngữ cảnh giúp chấm độ phù hợp. Không phải từ khóa khớp, không phải quy tắc nhắm, không bảo đảm một cuộc trò chuyện hay một đối tượng.

## 39. Tạo quảng cáo

https://help.openai.com/vi-vn/articles/20001212-creating-ads-in-ads-manager

- Nhiều biến thể khác góc, cùng một sản phẩm, giúp hệ thống tìm thêm chỗ phù hợp. Đừng lặp cùng một câu.
- Tiêu đề nói giá trị, ngắn, cụ thể. Mô tả thêm thông tin mới, không nhắc lại tiêu đề.
- Trang đích phải thể hiện đúng dịch vụ, sản phẩm hoặc bộ sưu tập được quảng cáo, không mặc định trang chủ. Bài này nêu cả hai bot; bài chuyên về crawler `20001243` mới hơn phân biệt OAI-AdsBot bắt buộc và OAI-SearchBot được khuyến nghị cho trang đích (bài 09).
- [Chính sách quảng cáo, mục 3](https://openai.com/policies/ad-policies/): URL quảng cáo và trang đích không được liên kết tới Instagram hoặc dẫn thẳng vào cuộc chat hay nhóm nhắn tin, kể cả qua chuyển hướng. Website doanh nghiệp công khai, xét duyệt được, có thể cho khách chọn nhắn tin để liên hệ.
- Quảng cáo tiêu chuẩn dùng một ảnh hoặc 4–6 ảnh vuông. Cả hai định dạng đều có một tiêu đề, một mô tả và một URL đích. Với nhiều ảnh, hiện chỉ có CTA “Tìm hiểu thêm”; mọi ảnh và nút đều mở cùng URL. Không áp quy tắc này cho băng chuyền tự tạo từ nguồn cấp sản phẩm (bài 37).
- Ảnh cần rõ, đơn giản và bổ trợ cho nội dung. Theo [chính sách nội dung và nhà quảng cáo, mục 2–3](https://openai.com/policies/ad-policies/), không giả giao diện hay giọng ChatGPT gây nhầm lẫn, ngụ ý OpenAI bảo chứng, dùng tài sản chưa có quyền hoặc đưa ra tuyên bố không có căn cứ.
- Tính năng **Bản nháp quảng cáo được đề xuất** của Ads Manager điền sẵn ảnh, tiêu đề và mô tả từ siêu dữ liệu website, không tự tạo chữ hay ảnh mới bằng AI. Đây là mô tả cách tính năng đó hoạt động, không phải lệnh cấm nhà quảng cáo dùng AI soạn nháp. Phân biệt với cải tiến nội dung khi phân phối (bài 34).
- Nội dung, ảnh và trang đích phải theo Chính sách quảng cáo. Gây hiểu nhầm hoặc không khớp trang đích thì có thể bị từ chối.

**Riêng quảng cáo tiêu chuẩn qua Ads API** ([hướng dẫn](https://developers.openai.com/ads/campaign-management), [tạo quảng cáo](https://developers.openai.com/ads/reference/resources/ads/methods/create_ad), [sửa quảng cáo](https://developers.openai.com/ads/reference/resources/ads/methods/update_ad)):

- Khi tạo `chat_card`, tiêu đề 3–50 ký tự; khi sửa, đặc tả `title` là 1–50. Mô tả tối đa 100. URL đích HTTP/HTTPS tối đa 2.048 ký tự. `query_string_template` cũng có giới hạn riêng 2.048 ký tự. Kiểm tra cả URL thực tế sau khi gắn tham số (bài 12).
- Ảnh quảng cáo tải qua API: JPEG, PNG hoặc WebP, tối thiểu 640×640 px. Đây không phải giới hạn ảnh của Excel (bài 11). [Biểu tượng tài khoản](https://developers.openai.com/ads/creative-assets) là tài sản riêng, `purpose` = `account_favicon`, tối thiểu 128×128 px.
- Ảnh đơn dùng `file_id`. Nhiều ảnh: tải riêng 4–6 ảnh vuông khác nhau cùng tài khoản, gửi `file_ids` theo thứ tự hiển thị, không kèm `file_id`, `image_crop`, `price` hay `business_agent_id`. Cần hỗ trợ nhiều ảnh; chỉ dùng giá thầu tự động nếu tài khoản hỗ trợ cả tổ hợp này.
- Khi sửa nội dung, gửi đủ `type`, `title`, `body`. Với băng chuyền, bỏ qua `file_ids` để giữ ảnh hoặc gửi cả danh sách thay thế. Hướng dẫn chung nói tạo mới khi chuyển từ một ảnh sang nhiều ảnh; đặc tả **Update Ad** cho phép chuyển trực tiếp nếu tài khoản, chiến dịch và nhóm đều hỗ trợ, kèm danh sách ảnh và `target_url`. Hai trang không ghi ngày sửa; ưu tiên đặc tả thao tác khi đã xác nhận điều kiện. Sửa nội dung sẽ bắt đầu lượt xét duyệt mới.

## 40. Viết gợi ý ngữ cảnh

https://help.openai.com/vi-vn/articles/20001521-writing-context-hints-for-chatgpt-ads

Mỗi gợi ý là một cụm tự nhiên, một ý. Có thể gồm cung cấp gì, cho ai, và khi nào, nhưng không bắt buộc đủ ba.

- Bổ sung điều chưa rõ trên quảng cáo và trang đích. Cụ thể một tính năng, một nhu cầu, một tình huống. Đúng với sản phẩm đang bán. Sửa khi giá, khuyến mãi, tồn kho hoặc vùng phục vụ đổi.
- Ví dụ hướng: giày chạy hằng ngày có đệm êm cho người mới chạy 5 km; thợ ống nước tại nhà ngoài giờ ở một thành phố với phí đến nơi đã nêu; phần mềm sổ sách cho nhà bán lẻ cần đối soát online và cửa hàng.
- Người dùng không cần nói đúng chữ trong gợi ý. Gợi ý cũng có thể mô tả sản phẩm nhóm đang quảng cáo để khoanh phạm vi, chứ không loại một người hay một cuộc trò chuyện.
- Viết theo nhóm, không viết một danh sách chung cho cả tài khoản. Khi tải lên, cả danh sách JSON là giá trị mới của nhóm đó.
- [Hướng dẫn nhắm mục tiêu qua API](https://developers.openai.com/ads/campaign-targeting): tối đa 2.000 gợi ý mỗi nhóm, **không phải số lượng khuyến nghị**. Bỏ qua `context_hints` để giữ nguyên, `[]` xóa hết. Muốn thêm một ý thì lấy danh sách hiện có, bổ sung, gửi đủ danh sách muốn giữ rồi kiểm tra lại.

## 41. Điều tiết chi tiêu

https://help.openai.com/vi-vn/articles/20001515-budget-pacing-for-chatgpt-ads-campaigns

Điều tiết dàn chi theo thời gian để chừa ngân sách cho lúc sau trong ngày hoặc trong chiến dịch. Không bảo đảm chi đều và không bảo đảm chi hết.

- Ngân sách ngày: chi tiết trần ở bài 30.
- Tổng ngân sách có ngày kết thúc: nhịp tính từ hiện tại đến ngày kết thúc, tối đa 365 ngày lịch. Không ngày kết thúc: cửa sổ 60 ngày. Nên đặt ngày kết thúc nếu muốn nhịp bám lịch thật. Ngày kết thúc là ngày cuối được phân phối, ngân sách có thể hết trước.
- Đổi tổng ngân sách hoặc ngày kết thúc thì tính lại nhịp. Tổng mới phải ít nhất bằng số đã chi. Đặt bằng đúng số đã chi thì phân phối dừng.
- Đổi chiến lược giá thầu không tắt điều tiết tổng ngân sách. Giá thấp vẫn có thể làm chi ít hơn ngân sách.
