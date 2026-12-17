# Khi chạy Quảng cáo ChatGPT

Mở file này lúc làm việc trong Trình quản lý quảng cáo (`ads.openai.com`). Xem [bản đồ](00-ban-do.md) để tra theo việc, [mục lục](muc-luc.md) để xem nguồn và lần đối chiếu gần nhất. Sản phẩm còn beta: trước khi dùng một con số hoặc ngày hiệu lực để chi tiền, mở lại bài gốc.

## Trước khi bật chiến dịch

Quảng cáo chỉ chạy khi đủ các cửa sau. Xong một cửa không có nghĩa các cửa kia xong.

1. Pháp nhân nhận hóa đơn ở quốc gia có tự phục vụ. Việt Nam có. Vẫn phải kiểm tra tài khoản được phân phối ở đâu. Quốc gia, tiền tệ và múi giờ khóa sau khi tạo tài khoản.
2. Thanh toán đã xong. Thẻ tự phục vụ: hồ sơ pháp lý rồi thêm thẻ. Có thể bị tạm giữ một khoản để xác minh thẻ; đó không phải phí quảng cáo.
3. Tên thương hiệu hiện cạnh quảng cáo. Đổi tên này thì dừng phân phối đến khi duyệt. Đổi tên pháp lý thì xét duyệt doanh nghiệp lại và có thể dừng. Đổi tên tài khoản thì không.
4. OAI-AdsBot phải đọc được nội dung thật tại URL quảng cáo sau chuyển hướng, không CAPTCHA, không bắt đăng nhập. HTTP 200 chưa đủ. Cho cả OAI-SearchBot vào: bài crawler ghi là khuyến nghị, bài tạo quảng cáo ghi không được chặn cả hai bot (bài 09, 41). Với feed kiểm tra cả URL ảnh. Sửa crawler không tự làm quảng cáo được duyệt.
5. Nếu tối ưu chuyển đổi: có quyền chia sẻ dữ liệu, đã gắn đúng sự kiện chuẩn và Pixel hoặc API Chuyển đổi đang nhận sự kiện thật, không chỉ “đã cài”.

Chưa muốn chi thì bỏ qua bước nhập URL tạo quảng cáo khi đăng ký. Nếu đã gửi, tạm dừng và kiểm tra trạng thái. Quảng cáo có thể chạy ngay sau khi được duyệt.

## Chọn cách mua

| Mục tiêu | Hệ thống tối ưu | Bạn trả cho |
|---|---|---|
| Lượt xem | Độ phủ | Mỗi nghìn lượt hiển thị |
| Lượt nhấp | Lưu lượng | Mỗi lượt nhấp hợp lệ |
| Lượt chuyển đổi | Một sự kiện chuẩn đã chọn | Lượt nhấp (oCPC) hoặc lượt hiển thị (oCPM) nếu tài khoản được bật; không trả theo mỗi chuyển đổi |

Không đổi mục tiêu, sự kiện tối ưu hay cách tính phí tại chỗ. Đổi mục tiêu hoặc sự kiện thì tạo mới. Sự kiện tùy chỉnh không được làm mục tiêu tối ưu. Có thể sao chép chiến dịch chuyển đổi để đổi từ thu theo nhấp sang thu theo hiển thị; kiểm tra lại loại ngân sách và số tiền trên bản sao. Muốn giữ cả mục tiêu lẫn cách tính phí thì tạo tay.

## Đặt giá

Đưa kết quả và ngân sách hoặc một mức chi phí trung bình. Giá phải trả vẫn là giá thắng đấu giá.

- Chưa có số liệu riêng: Đặt giá thầu thông minh (tên mới của Tối đa hóa kết quả). Hệ thống tìm nhiều kết quả trong ngân sách. Không cam kết CPA, CPC hay ROAS.
- Đã biết chi phí chuyển đổi chấp nhận được: CPA mục tiêu. Đây là trung bình, không phải trần. Một số đơn đắt hơn, một số rẻ hơn.
- Đã biết chi phí mỗi nhấp chấp nhận được: CPC mục tiêu. Cùng kiểu trung bình, không phải trần.
- CPA hoặc CPC mục tiêu thấp hơn chi phí gần đây thường làm chiến dịch yếu hoặc không tiêu hết ngân sách.
- Hệ số theo đối tượng không giới hạn ai được xem. Bài 02 nêu cách áp dụng lên mục tiêu nếu có hỗ trợ; hướng dẫn API chỉ dùng hệ số với `fixed_bid`.
- Phân biệt hai mốc: API ngừng hỗ trợ trường Max Bid và Max CPC từ 01.01.2027; chiến lược Giá thầu tối đa cho chuyển đổi và CPC tối đa cho lượt nhấp trên Ads Manager ngừng trong tuần bắt đầu 04.01.2027. Đối chiếu bài 02 trước khi chuyển.

Với mục tiêu chuyển đổi, oCPC tối ưu sau nhấp; oCPM có thể tối ưu cả sau xem và sau nhấp. Đổi cửa sổ báo cáo không đổi cách tối ưu hoặc cách thu tiền (bài 24, 38).

## Ngân sách nghĩa là gì

Ngân sách hằng ngày là mức trung bình trong tuần Chủ nhật–thứ Bảy theo múi giờ tài khoản.

- Một ngày có thể chi tới 2 lần mức đã đặt. Đổi ngân sách trong ngày thì lấy mức cao nhất trong ngày đó rồi nhân 2.
- Cả tuần không quá 7 lần. Đổi giữa tuần thì trần 7 ngày tính từ lần đổi gần nhất đến 0 giờ Chủ nhật kế tiếp.
- Tối thiểu tại Mỹ là 25 USD. Tài khoản tính bằng đồng là 120.000 VND/ngày. Bảng đủ loại tiền ở cuối file.
- Với giá thầu cố định, ngân sách ngày không được thấp hơn giá thầu thực tế cao nhất của các nhóm chưa lưu trữ, kể cả nhóm đang tạm dừng. CPA mục tiêu và CPC mục tiêu cũng không được cao hơn ngân sách ngày muốn đặt. Hạ giá trước, rồi mới hạ ngân sách. Quy tắc này không áp dụng cho Đặt giá thầu thông minh khi không có chi phí mục tiêu, và không áp dụng cho ngân sách trọn đời.

Tổng ngân sách là trần cả đời chiến dịch. Nhịp chi tính đến ngày kết thúc, tối đa 365 ngày; không có ngày kết thúc thì cửa sổ 60 ngày. Ngày kết thúc không bảo đảm còn tiền đến hôm đó. Chuyển được từ tổng sang ngân sách ngày, không chuyển ngược. Tổng mới phải ít nhất bằng số đã chi.

Ngưỡng thanh toán thẻ là lúc bị trừ tiền, không phải ngân sách và không phải trần chi tiêu. Tạm dừng có thể vẫn còn hiển thị tới 24 giờ; chi phí trong khoảng đó vẫn tính.

Chiến dịch đầu có thể chưa hiện lịch trước khi xuất bản. Đừng bấm xuất bản chỉ để mở lịch: quảng cáo có thể chạy trước khi kịp đặt ngày.

## Nhắm ở đâu và ai thấy

Quảng cáo có thể hiện cho Free và Go ở khu vực đang thử. Khi chưa đăng nhập, nếu có quảng cáo thì chỉ là nội dung phù hợp mọi đối tượng. Không hiện cho Plus, Pro, Business, Enterprise, Edu, tài khoản được xác định dưới 18 tuổi, Trò chuyện tạm thời hoặc cuộc trò chuyện về sức khỏe cá nhân, sức khỏe tinh thần hay chính trị. Quảng cáo không đổi câu trả lời của ChatGPT.

Trên Ads Manager có ứng dụng Android, web trên Android, web máy tính, ứng dụng iOS, web trên iOS. Trong API, `web` gộp cả máy tính và trình duyệt di động (bài 37).

Muốn chỉ một nước thì chọn đúng nước đó. Tài khoản tự phục vụ mới có thể chỉ phân phối trong quốc gia của tài khoản dù đã chọn nước khác.

- Chiến dịch tiêu chuẩn: tìm thêm tiểu bang/khu vực, thành phố, thị trường hoặc mã bưu chính nếu có hỗ trợ.
- **Chiến dịch nguồn cấp sản phẩm mới: chỉ nhắm và loại trừ theo quốc gia.** Bài chuyên về feed `20001268` mới hơn bài tạo chiến dịch `20001210` vẫn liệt kê địa bàn nhỏ hơn. Nhãn và bộ lọc sản phẩm không giới hạn nơi người xem ở.

Đối tượng tùy chỉnh: chỉ dùng dữ liệu bên thứ nhất có quyền dùng cho quảng cáo, không lấy danh sách từ môi giới (bài 23). Có thể bao gồm và loại trừ các nhóm khác nhau ở chiến dịch. Bao gồm hoặc điều chỉnh giá thầu cần ít nhất 25.000 người khớp; dưới mức đó chỉ dùng để loại trừ. Nếu kết hợp, sau loại trừ vẫn phải còn ít nhất 25.000 người khớp. Với EEA hoặc Thụy Sĩ, tránh đối tượng tùy chỉnh khi chưa có cá nhân hóa.

Gợi ý ngữ cảnh ở nhóm quảng cáo mô tả tình huống sản phẩm hợp, không phải từ khóa và không bảo đảm một cuộc trò chuyện. Khi sửa hàng loạt, danh sách gửi lên thay cả danh sách cũ, không được gộp thêm.

## Làm quảng cáo

- Tiêu đề tối đa 50 ký tự, nên 16–24, mở bằng lợi ích. Mô tả tối đa 100, nên 32–48, thêm thông tin mới chứ không lặp tiêu đề.
- Kích thước đề xuất: ảnh vuông 1:1 ở 1200×1200 px cho dạng cạnh chữ; ảnh ngang 16:9 ở 1200×675 px cho dạng nổi bật nếu tài khoản đã có. Băng chuyền tiêu chuẩn: 4–6 ảnh vuông, một tiêu đề, một mô tả, chung một trang đích và nút “Tìm hiểu thêm” (bài 07, 41). Định dạng nhiều hình ảnh đang là beta công khai, có cho chiến dịch tiêu chuẩn ở cả ba mục tiêu.
- Excel: URL mở thẳng ảnh PNG hoặc JPG vuông không quá 1200×1200. Ads API: ảnh quảng cáo JPEG, PNG hoặc WebP tối thiểu 640×640 px; khi tạo `chat_card`, tiêu đề ít nhất 3 ký tự, URL đích tối đa 2.048 ký tự (bài 41). Không ghép các giới hạn của hai cách tải.
- Trang đích công khai, thể hiện đúng sản phẩm hoặc dịch vụ, giá, khuyến mãi và tồn kho. Không dẫn tới Instagram hay thẳng vào cuộc chat/nhóm nhắn tin, kể cả qua chuyển hướng. Website doanh nghiệp có thể cho khách chọn nhắn tin (bài 41).
- Thử link trong trình duyệt tích hợp của ứng dụng ChatGPT trên iOS: dùng Chia sẻ để sao chép URL đầy đủ rồi mới kiểm tra UTM, vì phần hiển thị chỉ có tên máy chủ (bài 41).
- Nếu là bên trung gian chuyển khách cho nhà cung cấp khác, nêu rõ vai trò và việc bên khác cung cấp dịch vụ trước khi thu thông tin cá nhân (bài 13).
- Từ 30.10.2026, cải tiến nội dung bật mặc định với chiến dịch tự phục vụ và BPO, cả chiến dịch mới và đang chạy. Không áp dụng tài khoản do đội bán hàng quản lý. Hệ thống có thể viết lại tiêu đề, mô tả, dịch sang ngôn ngữ khác, đổi cỡ ảnh, hoặc đổi URL đích. Không có bản xem trước từng biến thể. Tắt ở cấp tài khoản hoặc từng chiến dịch; cài đặt chiến dịch thắng mặc định tài khoản. Lựa chọn tắt từ trước được giữ.
- Trước khi giao mẫu, rà chuẩn nền của chính sách ([06-chinh-sach.md](06-chinh-sach.md)): mọi lời hứa có căn cứ trên trang đích; không phóng đại kết quả, không so sánh hay chứng thực không kiểm chứng được; không từ tục kể cả trong tên sản phẩm; không giả giao diện hay giọng ChatGPT, không ngụ ý OpenAI bảo chứng. Vi phạm chuẩn nền thì bị cấm dù ngành hàng được phép.
- Cụm từ phủ định chỉ có với nhà quảng cáo đủ điều kiện.

## Nếu dùng nguồn cấp sản phẩm

- Nhập sản phẩm qua CSV/TXT khác với nhập chiến dịch bằng Excel. Với CSV/TXT, nếu có **Giữ sản phẩm không hết hạn** thì mặc định bật, xử lý lại tệp mới nhất mỗi ngày. Tắt thì sản phẩm hết hạn sau 14 ngày kể từ khi tải lên. Dù bật vẫn cần tệp mới khi đổi giá hoặc tồn kho.
- Trước khi tải lại toàn bộ, kiểm tra có bật **thay toàn bộ danh mục** hay không. Khi bật, sản phẩm thiếu trong lần tải toàn bộ tiếp theo có thể bị xóa trong vòng một ngày (bài 39).
- Trước khi chạy, xem số sản phẩm khớp bộ lọc ở bước tạo nhóm. Sau khi chạy mới xem thẻ Sản phẩm. Ở cột Trạng thái, dấu gạch ngang là chưa có kết quả xét duyệt, Không khả dụng là chưa tải được kết quả. Không tự kết luận bị từ chối (bài 39).
- Cửa hàng Shopify (hiện chỉ khách tại Mỹ, bài 33) và Cafe24 (người bán Hàn Quốc, cửa hàng tiếng Hàn dùng KRW, bài 32) tự đồng bộ danh mục, không cần tải tệp. Với Cafe24: nối cửa hàng chưa bật đo lường, phải bấm Lưu ở cài đặt đo lường; tài khoản quảng cáo chỉ nối lại được với đúng cửa hàng ban đầu; **ngắt kết nối không dừng quảng cáo đang chạy**, nên tạm dừng trước.

## Đọc số sau khi bật

| Số | Thường cập nhật | Cách hiểu khi đang chạy |
|---|---|---|
| Hiển thị, nhấp, CTR | Khoảng 15 phút | Có nhấp mà chi tiêu còn 0 là bình thường trong vài giờ |
| Chi tiêu, CPC, CPM | Chi tiêu trễ khoảng 7–8 giờ | CPC và CPM chờ chi tiêu được chốt |
| Chuyển đổi đã ghi cho quảng cáo | Khoảng 24–48 giờ | Sự kiện đã vào Pixel chưa có nghĩa đã được ghi cho chiến dịch |
| Hàng sản phẩm của feed | Tới khoảng 7 giờ sau khi bắt đầu chạy | Thẻ Sản phẩm trống trước khi có phân phối là bình thường |

Trước khi tăng ngân sách vì thấy chi ít, di chuột vào tiêu đề cột **Chi tiêu** để xem số ước tính và mốc chốt theo múi giờ tài khoản nếu có. Báo cáo sản phẩm hoặc phân đoạn có thể không hiện mốc này.

Phạm vi tiếp cận ước tính số người khác nhau trong kỳ. Tần suất ước tính số lần xem trung bình mỗi người. Không cộng phạm vi tiếp cận các chiến dịch để suy ra số người duy nhất.

Cửa sổ báo cáo sau nhấp: 7, 14 hoặc 30 ngày. Sau xem: tắt hoặc 1 ngày. Nếu cả nhấp và hiển thị đều đủ điều kiện, ghi cho nhấp. Đổi cửa sổ chỉ đổi báo cáo, không đổi tối ưu, giá thầu hay cách thu tiền.

Cột Lượt chuyển đổi mặc định theo ngày **nhấp hoặc hiển thị** được ghi công, không phải ngày mua. Muốn đối soát ngày mua, vào Chỉnh sửa cột → Sự kiện chuyển đổi → Lượt chuyển đổi (theo thời gian chuyển đổi). Doanh thu và ROAS từ đơn chỉ tính `order_created` đã được ghi cho quảng cáo.

Ads Manager, Shopify và GA4 lệch là việc thường nếu khác cửa sổ, múi giờ hoặc cách ghi nhận. Đừng kết luận tracking hỏng chỉ vì tổng không khớp. Cửa hàng có thể đếm mọi đơn, Ads Manager chỉ đếm chuyển đổi được ghi cho quảng cáo. Doanh thu lệch thì kiểm tra tiền tệ, giá trị đơn, giảm giá, hoàn tiền và đơn hủy (bài 21).

Đối soát API: nếu không truyền tham số, Insights tính 30 ngày sau nhấp và 1 ngày sau xem. Chỉ đổi khoảng sau nhấp không tắt sau xem. Giá trị `null` không phải 0 (bài 24). Nếu doanh thu sai nhiều lần, kiểm tra `amount` theo đơn vị nhỏ nhất của tiền tệ, không phải micros dùng cho ngân sách (bài 25, 44).

## Sửa khi đang chạy

- Sửa ngân sách, chữ, ảnh, tạm dừng: menu ba chấm → Chỉnh sửa.
- Sửa nhiều quảng cáo: Xuất để chỉnh sửa, rồi tải lên. Giữ ID của thứ đang sửa. Thêm mới thì điền ID cha và để trống ID con.
- Không đổi mục tiêu tại chỗ.
- Đổi giá thầu không tắt cơ chế dàn ngân sách. Giá thấp vẫn có thể làm chiến dịch chi ít.
- Chiến dịch mới, không có lỗi trên màn hình, 0 lượt hiển thị: đợi ít nhất 24 giờ rồi mới báo sự cố.

## Khi không chạy

Xem theo thứ tự: chưa duyệt, tài khoản chưa xác minh hoặc vừa bị yêu cầu xác minh bổ sung sau một ngưỡng chi tiêu, thanh toán lỗi, hết ngân sách hoặc hết trần tuần, qua ngày kết thúc, vừa đổi tên thương hiệu hoặc tên pháp lý, URL đích quá dài, giá hoặc tín hiệu chuyển đổi quá yếu, tài khoản mới chỉ được chạy trong nước của tài khoản.

Thanh toán thất bại có thể chuyển mọi thứ sang Không phân phối. Trả hóa đơn xong chưa chắc chạy lại. Đổi thẻ không có nghĩa hóa đơn nợ đã được trả.

Bị từ chối: đọc lý do trên quảng cáo, sửa cho khớp chính sách và trang đích, gửi lại. Cho rằng bị từ chối nhầm thì dùng tùy chọn khiếu nại hoặc Yêu cầu xem xét trong Ads Manager khi có (bài 13). Một số ngành chỉ được ở Mỹ hoặc chỉ với nhà quảng cáo đã được duyệt sẵn. Bảng ngành nằm ở `02-ho-tro.md`; chính sách đầy đủ ở `06-chinh-sach.md`.

Chuyển đổi vẫn 0 dù Pixel có sự kiện: kiểm tra nguồn, loại và tên sự kiện, thời điểm gắn với chiến dịch và `oppref` qua các bước chuyển hướng. Sửa cấu hình không khớp rồi thử với lưu lượng mới, không chờ bổ sung hồi tố. Cùng một đơn gửi từ trình duyệt và máy chủ phải cùng Pixel ID, tên và ID sự kiện để gỡ trùng. Không gửi lại với ID mới chỉ vì báo cáo chưa nhảy.

## Ngân sách hằng ngày tối thiểu

| Tiền tệ | Tối thiểu | Tiền tệ | Tối thiểu |
|---|---|---|---|
| AED | 65 | NGN | 3.250 |
| AUD | 25 | NOK | 160 |
| BRL | 40 | NZD | 25 |
| CAD | 25 | PEN | 13 |
| CHF | 20 | PHP | 300 |
| CLP | 3.750 | PKR | 2.100 |
| COP | 10.000 | PLN | 65 |
| CZK | 350 | QAR | 60 |
| DKK | 110 | RON | 80 |
| EUR | 15 | SAR | 50 |
| GBP | 15 | SEK | 175 |
| HUF | 5.500 | SGD | 25 |
| IDR | 90.000 | THB | 205 |
| ILS | 60 | TWD | 360 |
| INR | 725 | USD | 25 |
| JPY | 2.500 | VND | 120.000 |
| KRW | 25.000 | ZAR | 83 |
| KZT | 1.375 | | |
| MXN | 150 | | |
| MYR | 35 | | |
