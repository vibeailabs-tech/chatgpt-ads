# ChatGPT Ads — Bộ kiến thức thực hành bằng tiếng Việt

Tra cứu cách chạy quảng cáo trên ChatGPT, từ lúc viết mẫu đầu tiên đến khi cần giải thích vì sao có lượt nhấp nhưng chưa ghi nhận đơn hàng. Bạn có thể đọc trực tiếp trên GitHub hoặc mở kho tài liệu trong một trợ lý AI để soạn, kiểm tra và chỉnh sửa quảng cáo theo nguồn OpenAI.

**[Sổ vận hành](knowledge/00-khi-chay.md)** · **[Tra theo câu hỏi](knowledge/00-ban-do.md#câu-hỏi-này-mở-bài-nào)** · **[Mục lục 45 bài](knowledge/muc-luc.md)** · **[Dùng với AI](#dùng-với-ai)** · **[Cập nhật kiến thức](#cập-nhật-kiến-thức)**

> Đây là bộ tài liệu tổng hợp độc lập, không phải tài liệu chính thức của OpenAI. Kho chỉ chứa Markdown và hướng dẫn cho AI, không tự kết nối tài khoản, đăng quảng cáo hay chi tiền. Đúng quy cách không đồng nghĩa được OpenAI phê duyệt.

## Bắt đầu từ việc bạn đang làm

| Bạn cần làm gì? | Mở ngay |
|---|---|
| Chuẩn bị chiến dịch đầu tiên | [Điều kiện trước khi bật](knowledge/00-khi-chay.md#trước-khi-bật-chiến-dịch) · [Các bước khởi chạy](knowledge/05-trien-khai.md#44-khởi-chạy-chiến-dịch) |
| Chọn mục tiêu, giá thầu và ngân sách | [Chọn cách mua](knowledge/00-khi-chay.md#chọn-cách-mua) · [Chiến lược giá thầu](knowledge/01-tong-quan.md#02-chiến-lược-đặt-giá-thầu-và-cách-tính-phí) · [Trần chi tiêu](knowledge/04-thiet-lap.md#30-ngân-sách-hằng-ngày-và-giới-hạn) |
| Viết tiêu đề, mô tả, thiết kế ảnh hoặc băng chuyền | [Quy cách nhanh](knowledge/00-khi-chay.md#làm-quảng-cáo) · [Tạo quảng cáo trong Ads Manager và qua API](knowledge/04-thiet-lap.md#41-tạo-quảng-cáo) |
| Chia nhóm theo nhu cầu khách hàng | [Tạo nhóm](knowledge/04-thiet-lap.md#40-tạo-nhóm-quảng-cáo) · [Viết gợi ý ngữ cảnh](knowledge/04-thiet-lap.md#42-viết-gợi-ý-ngữ-cảnh) |
| Kiểm tra mẫu có đúng chính sách không | [Chính sách quảng cáo: chuẩn nền, nhóm không cho phép và hạn chế](knowledge/06-chinh-sach.md) |
| Kiểm tra trang đích hoặc xử lý quảng cáo bị từ chối | [Quyền truy cập của crawler](knowledge/02-ho-tro.md#09-cho-phép-crawler-vào-trang-đích) · [Xác minh, chính sách và tên miền](knowledge/02-ho-tro.md#13-xác-minh-chính-sách-tên-miền) |
| Quảng cáo nhiều sản phẩm hoặc nhập bằng Excel | [Nguồn cấp sản phẩm](knowledge/04-thiet-lap.md#39-chiến-dịch-từ-nguồn-cấp-sản-phẩm) · [Kiểm tra tệp tải lên hàng loạt](knowledge/02-ho-tro.md#11-checklist-schema-tải-lên-hàng-loạt) |
| Thiết lập Pixel, API Chuyển đổi (CAPI) hoặc GA4 | [Đo chuyển đổi](knowledge/03-toi-uu.md#25-đo-lường-chuyển-đổi) · [Kết nối GA4](knowledge/04-thiet-lap.md#29-google-analytics-4) |
| Pixel có sự kiện nhưng báo cáo vẫn là 0 | [Chẩn đoán từng bước](knowledge/04-thiet-lap.md#27-sự-cố-theo-dõi-chuyển-đổi) · [Đọc báo cáo và cửa sổ phân bổ](knowledge/03-toi-uu.md#24-đo-hiệu-quả-trong-ads-manager) |

**Muốn tìm căn cứ gốc?** Mở [bản đồ](knowledge/00-ban-do.md#câu-hỏi-này-mở-bài-nào), lấy mã bài rồi tìm mã đó trong [mục lục](knowledge/muc-luc.md). Ví dụ, `20001521` dẫn tới [hướng dẫn viết context hints của OpenAI](https://help.openai.com/vi-vn/articles/20001521-writing-context-hints-for-chatgpt-ads). Số `42` là thứ tự trong bộ tài liệu; khi thứ tự thay đổi, hãy tra theo mã trong URL.

## Dùng với AI

### Mở dự án

Nếu chỉ đọc trên GitHub, bạn không cần cài gì. Để AI đọc được các tệp cùng lúc, tải toàn bộ kho bằng **Code → Download ZIP** rồi giải nén, hoặc dùng Git:

```bash
git clone https://github.com/vibeailabs-tech/chatgpt-ads.git
cd chatgpt-ads
```

Mở **thư mục gốc** `chatgpt-ads` trong công cụ AI, không chỉ mở `knowledge/`. Giữ cả thư mục ẩn `.agents/`. Bạn không cần khóa Ads API để tra cứu hoặc viết bản nháp.

### Với Devin CLI

Nếu đã cài Devin CLI, chạy `devin` từ thư mục gốc. Devin đọc [AGENTS.md](AGENTS.md) khi bắt đầu phiên và có thể tự gọi [skill `chatgpt-ads`](.agents/skills/chatgpt-ads/SKILL.md) khi yêu cầu phù hợp. Bạn có thể hỏi bằng tiếng Việt như bình thường hoặc gọi trực tiếp trong ô chat:

```text
/chatgpt-ads Viết hai mẫu quảng cáo từ trang dịch vụ này: [URL].
Mỗi mẫu khai thác một nhu cầu khác nhau. Đếm ký tự và chỉ ra
lời hứa nào chưa có căn cứ trên trang. Chỉ làm bản nháp.
```

Để thử xem AI có tra đúng nguồn, hãy hỏi: **“Tôi muốn viết context hints. Hãy chỉ ra hai bài cần đọc và giải thích tại sao.”** Câu trả lời nên dẫn đến bài tạo nhóm `20001211` và bài viết gợi ý `20001521`, thay vì chỉ đưa ra danh sách từ khóa.

### Với công cụ AI khác

Nếu công cụ không tự đọc hướng dẫn dự án, hãy cấp quyền đọc thư mục hoặc đính kèm các tệp liên quan rồi dùng lời nhắc sau. Chỉ gửi đường dẫn trên máy sẽ không giúp một ứng dụng chat từ xa đọc được tệp.

```text
Đọc AGENTS.md và knowledge/quy-trinh-ai.md trước khi làm.
Tra sổ vận hành, bản đồ và mục lục để đọc đúng bài chuyên đề.
Yêu cầu của tôi: [mô tả công việc và đầu ra mong muốn].
Tách yêu cầu bắt buộc của OpenAI, khuyến nghị và đề xuất của bạn.
Nêu nguồn cho kết luận quan trọng và phần chưa thể kiểm chứng.
```

Nếu AI không có quyền duyệt web, nó vẫn có thể làm nháp từ bản lưu. Hãy yêu cầu AI ghi rõ giới hạn này thay vì xác nhận rằng chính sách, giá hoặc tính năng vẫn còn hiệu lực.

## Ví dụ từ đề bài đến bản nháp

**Đề bài giả định**

> Xưởng mình mở lớp gốm cuối tuần cho người mới. Lớp có sẵn đất và dụng cụ. Mỗi người tự nặn một chiếc cốc và chọn màu men. Viết hai mẫu quảng cáo tiếng Việt và một gợi ý ngữ cảnh dùng chung cho nhóm này. Chưa có trang đích.

**Hai mẫu chữ**

| Góc tiếp cận | Tiêu đề | Ký tự | Mô tả | Ký tự |
|---|---|---:|---|---:|
| Người chưa từng học | Lớp gốm cho người mới | 21 | Tự nặn cốc rồi chọn màu men bạn thích. | 38 |
| Tìm hoạt động cuối tuần | Thử làm gốm cuối tuần | 21 | Có sẵn đất và dụng cụ cho người mới. | 36 |

**Gợi ý ngữ cảnh (context hint):** “Một nhóm bạn đang tìm hoạt động thủ công để cùng thử vào cuối tuần mà không phải mua dụng cụ trước.”

Gợi ý này mô tả tình huống khách hàng có thể cần dịch vụ. Nó không đặt lịch phân phối và cũng không buộc hệ thống chỉ hiển thị quảng cáo vào cuối tuần.

**Cách kiểm tra kết quả**

- **Bắt buộc:** theo [tổng quan dành cho nhà quảng cáo](https://help.openai.com/vi-vn/articles/20001207-chatgpt-ads-overview-for-advertisers), tiêu đề tối đa 50 ký tự, mô tả tối đa 100. Số đếm trên gồm khoảng trắng và dấu câu, sau khi chuẩn hóa tiếng Việt về NFC.
- **OpenAI khuyến nghị:** tiêu đề 16–24 ký tự và mô tả 32–48. Cả hai mẫu đều nằm trong khoảng này. Vượt khoảng khuyến nghị chưa phải là vượt giới hạn.
- **Đề xuất thử nghiệm:** so sánh hai lý do đăng ký lớp. Số lượng hai mẫu là lựa chọn của người viết, không phải yêu cầu của OpenAI.
- **Chưa xác minh:** chưa có ảnh, URL hay thông tin về tài khoản. Không thể kết luận quảng cáo sẵn sàng chạy. Đề bài cũng không nói khách được mang cốc về ngay trong ngày, nên bản nháp không hứa điều đó.

Xem thêm [quy trình kiểm tra đầu ra](knowledge/quy-trinh-ai.md), bao gồm cách đối chiếu nội dung với trang đích và cách phân biệt ảnh đã xuất với ý tưởng thiết kế.

## Mẫu yêu cầu cho công việc thực tế

Thay phần trong ngoặc vuông bằng thông tin bạn có. Với chiến dịch thật, hãy nêu thị trường, đơn vị tiền tệ, mục tiêu kinh doanh và cách khách hoàn tất hành động. Nếu chưa biết một thông số, yêu cầu AI ghi rõ giả định.

| Công việc | Yêu cầu có thể dùng ngay |
|---|---|
| Lập chiến dịch | Từ [URL], đề xuất chiến dịch tại [thị trường] để nhận yêu cầu tư vấn. So sánh tối ưu nhấp với tối ưu chuyển đổi khi chưa có dữ liệu Pixel. Tách ngân sách thử khỏi mức tối thiểu chính thức. |
| Thiết kế | Lên bố cục băng chuyền cho [sản phẩm]. Nêu vai trò từng ảnh, chi tiết cần nhìn rõ trên điện thoại và trang đích chung. Đánh dấu ảnh nào cần tài sản thật từ thương hiệu. |
| Rà soát trước khi chạy | Đối chiếu [mẫu quảng cáo] với [URL]. Chỉ ra từng lời hứa chưa có bằng chứng, lỗi bắt buộc sửa và điểm nên tối ưu. Đề xuất câu thay thế. |
| Đo lường | Khách đi từ [trang dịch vụ] sang [biểu mẫu]. Lập kế hoạch giữ UTM, ghi nhận lúc gửi thành công và tránh đếm trùng giữa Pixel và CAPI. Không gửi sự kiện thật. |
| Phân tích | So sánh [hai báo cáo đã ẩn dữ liệu cá nhân]. Kiểm tra kỳ báo cáo, múi giờ, ngày ghi nhận và cửa sổ phân bổ trước khi kết luận vì sao số đơn lệch nhau. |

## Cấu trúc bộ kiến thức

[AGENTS.md](AGENTS.md) định hướng cách làm việc trong dự án. [Skill](.agents/skills/chatgpt-ads/SKILL.md) gọi [quy trình AI](knowledge/quy-trinh-ai.md). Cả hai đều dùng chung thư mục `knowledge/`, nên khi cập nhật nội dung không cần sao chép tài liệu vào skill.

Ba tệp dẫn đường là [sổ vận hành](knowledge/00-khi-chay.md) để kiểm tra nhanh, [bản đồ](knowledge/00-ban-do.md) để tìm bài phù hợp và [mục lục](knowledge/muc-luc.md) để mở nguồn gốc. Nội dung chi tiết nằm trong bảy tệp chuyên đề:

| Chuyên đề | Bài | Nội dung |
|---|---|---|
| [01 · Tổng quan](knowledge/01-tong-quan.md) | 01–08 | Tài khoản, thị trường, định dạng, quyền riêng tư, giá thầu và cách tính phí |
| [02 · Hỗ trợ](knowledge/02-ho-tro.md) | 09–16 | Crawler, xác minh, chính sách ngành, phân quyền, thanh toán và lỗi phân phối |
| [03 · Quản lý và tối ưu](knowledge/03-toi-uu.md) | 17–25 | Đối tượng, đối tác đo lường, chất lượng sự kiện, báo cáo và chuyển đổi |
| [04 · Thiết lập](knowledge/04-thiet-lap.md) | 26–43 | Chiến dịch, nhóm, quảng cáo, ngân sách, nguồn cấp, GA4, Shopify, Cafe24 và tác nhân doanh nghiệp |
| [05 · Triển khai](knowledge/05-trien-khai.md) | 44–45 | Khởi chạy, nhập Excel, kiểm tra đơn vị tiền và thời gian khi dùng API |
| [06 · Chính sách quảng cáo](knowledge/06-chinh-sach.md) | Ngoài danh mục | Ngữ cảnh không đặt quảng cáo, chuẩn nền của mẫu, nhóm không cho phép và hạn chế, yêu cầu với nhà quảng cáo, cách xét duyệt |
| [07 · Ads API và đo lường](knowledge/07-api.md) | Ngoài danh mục | Quy ước API, giá thầu và ngân sách, nhắm mục tiêu, Pixel, thẻ ảnh, CAPI, sự kiện chuẩn, feed, Insights, xử lý sự cố |

## Cập nhật kiến thức

**Lấy phiên bản đã đăng trên GitHub:** nếu bạn dùng Git và đang ở nhánh `main` của bản đã clone, chạy `git pull --ff-only`. Lệnh này lấy thay đổi từ kho, không rà soát tài liệu OpenAI.

**Đối chiếu lại với OpenAI:** dùng AI có quyền đọc web và quyền sửa tệp nếu muốn lưu thay đổi. Đây là yêu cầu trong ô chat, không phải lệnh terminal.

| Mục đích | Nói với AI |
|---|---|
| Chỉ xem có gì mới | “Kiểm tra knowledge ChatGPT Ads với nguồn chính thức. Báo cáo khác biệt, chưa sửa tệp.” |
| Cập nhật toàn bộ | “Cập nhật knowledge ChatGPT Ads.” |
| Cập nhật một chủ đề | “Chỉ cập nhật quy cách ảnh. So sánh Ads Manager, Excel và Ads API. Ghi rõ nguồn và phần chưa xác minh.” |

Khi cập nhật, đối chiếu theo **mã bài và nội dung**, kể cả khi URL không đổi. Sửa phần chuyên đề trước (kể cả `06-chinh-sach.md` khi chính sách có phiên bản mới và `07-api.md` khi tài liệu Developers đổi), sau đó đồng bộ sổ vận hành, bản đồ và mục lục. Ghi ngày, phạm vi kiểm tra, mốc sửa từng bài và điểm chưa thống nhất vào [mục lục](knowledge/muc-luc.md). Phân biệt thay đổi thật từ OpenAI với thông tin đã có nhưng bản tóm tắt còn thiếu.

Kho không có lịch tự cập nhật. Sửa tệp trên máy cũng không tự đưa thay đổi lên GitHub.

## Nguồn và đóng góp

- [OpenAI Help Center bằng tiếng Việt](https://help.openai.com/vi-vn/collections/20001223-chatgpt-ads): cách sử dụng Ads Manager, điều kiện tài khoản và xử lý sự cố.
- [OpenAI Ad Policies](https://openai.com/policies/ad-policies/): nội dung, thương hiệu, trang đích và ngành được phép quảng cáo.
- [OpenAI Developers — Ads](https://developers.openai.com/ads/): trường dữ liệu, đơn vị, giới hạn và hành vi của từng thao tác API.

Trước khi quyết định chi tiền, kiểm tra bài gốc và tùy chọn thực tế trong [Ads Manager](https://ads.openai.com/). Nếu hai nguồn khác nhau, ghi rõ phạm vi, ngày sửa nếu có và lý do chọn nguồn phù hợp. Ví dụ, quy cách ảnh khi nhập Excel không tự động áp dụng cho API.

Nếu thấy thông tin đã cũ, hãy [mở issue](https://github.com/vibeailabs-tech/chatgpt-ads/issues) hoặc gửi pull request kèm mã bài, liên kết chính thức, ngày kiểm tra và nội dung cần sửa. **Đây là kho công khai:** không đưa khóa API, thông tin thanh toán, danh sách khách hàng hay báo cáo chưa ẩn dữ liệu riêng vào tệp, ảnh chụp hoặc issue.
