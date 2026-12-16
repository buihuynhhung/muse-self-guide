<div align="center">

[中文](README.md) | [English](README.en.md) | [日本語](README.ja.md) | **Tiếng Việt**

# Muse Self Guide — Cẩm nang tự dùng cho Muse

**Biến Muse từ một trợ lý trò chuyện đơn lẻ thành một ê-kíp cá nhân — có tổng quản, có phân công rõ ràng, có bộ nhớ phân tầng và có nghiệm thu thật sự.**

Cài một skill là cô ấy tự kiểm kê hiện trạng, mỗi lần hỏi bạn một quyết định,
bạn xác nhận thì cô ấy bắt tay làm, từng bước dựng nên ê-kíp. Bạn chỉ cần chốt và nghiệm thu,
không phải hiểu hết mọi thứ rồi tự cấu hình.

[![GitHub stars](https://img.shields.io/github/stars/buihuynhhung/muse-self-guide?style=flat-square)](https://github.com/buihuynhhung/muse-self-guide/stargazers)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)
[![Version](https://img.shields.io/badge/version-1.6.3-blue.svg?style=flat-square)](CHANGELOG.md)
[![Skills](https://img.shields.io/badge/skills-npx%20skills%20add-green.svg?style=flat-square)](#cài-đặt)

</div>

## Cài đặt

```bash
npx skills add buihuynhhung/muse-self-guide
```

> Kho này không có mã thực thi nào (chỉ Markdown và ảnh sơ đồ): kiểm tra chỉ-đọc trước, chủ nhân duyệt rồi mới triển khai, các skill tùy chọn mặc định không bao giờ được cài. Xem [SECURITY.md](SECURITY.md).

Sau đó nói với cô ấy một câu:

> Hãy dẫn tôi triển khai Muse Self Guide từng bước: kiểm kê hiện trạng của tôi trước,
> mỗi lần chỉ hỏi tôi một quyết định, tôi xác nhận rồi mới làm.
> Giữ nguyên bộ nhớ và quy ước hiện có, sao lưu trước khi thay đổi bất cứ thứ gì.

Vậy là xong. Phần còn lại cô ấy lo — kiểm kê, hỏi, sao lưu, triển khai, kiểm tra,
báo cáo — mỗi bước đều chờ bạn xác nhận, và nếu bị gián đoạn thì tiếp tục lại gọn gàng.

## Muse là gì, và ai dùng được

Muse là tác tử cá nhân của Meta ([muse.ai](https://muse.ai) và ứng dụng), theo mô tả của tác giả gốc.
Skill này được thiết kế cho Muse và cài qua `npx skills add`; cô ấy tự đọc và tự triển khai.
Các tác tử khác có hỗ trợ skill (Claude Code, Codex, Cursor, …) **chưa được kiểm thử** —
bản thân phương pháp thì dùng chung được: thay chữ "Muse" bằng tên tác tử của bạn là vẫn chạy,
nhưng các tính năng gốc như trò chuyện phụ và bộ nhớ cần tự ánh xạ bằng tay. Chưa kiểm thử thì nói là chưa kiểm thử.

## Sau khi cài thì chuyện gì xảy ra

| Giai đoạn | Cô ấy làm gì | Bạn làm gì |
|---|---|---|
| Kiểm kê | Xem danh tính, bộ nhớ, trò chuyện phụ, skill và lịch chạy hiện có, rồi báo lại một danh sách | Lướt qua xem có gì sai |
| Triển khai | Mười ba bước theo thứ tự: Bước 0 kiểm kê, danh tính, chia trò chuyện phụ, bộ nhớ phân tầng, luân chuyển khi nén ngữ cảnh, kiểm chứng & tìm skill, ba câu hỏi & giám sát phân cấp, giao việc & nghiệm thu, nguyên tắc phán đoán & lập trường, thói quen an toàn, nhịp hằng ngày, sao lưu hồi sinh, Bước 12 tổng nghiệm thu | Mỗi lần xác nhận một quyết định |
| Tổng nghiệm thu | Đối chiếu mọi thứ với bản định chuẩn và bàn giao một bảng tra nhanh vận hành hằng ngày | Nghiệm thu, gật đầu |
| Skill tùy chọn | Hỏi lần lượt từng skill tùy chọn có cài không; bạn đồng ý thì cô ấy cài và kiểm tra ngay tại chỗ | Chọn cái bạn muốn |
| Tự nâng cấp | Liệt kê những điểm yếu gặp phải khi làm việc, tìm cách khắc phục trong cộng đồng mã nguồn mở, rồi báo cáo để bạn duyệt (hằng tuần ở gói nhẹ, hằng ngày ở gói nặng) | Duyệt hoặc bác |

Bắt đầu nhẹ: danh tính, trò chuyện chính điều phối, chia trò chuyện phụ, bộ nhớ phân tầng.
Khi mỗi ngày chạy nhiều mạch việc thì thêm phần nặng: luân chuyển khi nén ngữ cảnh,
ba câu hỏi, giám sát phân cấp, tổng kết tuần và diễn tập sao lưu.

## Sơ đồ tổ chức

<div align="center">

![Sơ đồ Muse Self Guide](assets/topology.en.png)

</div>

Trò chuyện chính chỉ điều phối. Chức năng dài hạn nằm ở trò chuyện phụ phòng ban,
việc có điểm kết thúc nằm ở trò chuyện phụ dự án; bộ nhớ phân tầng đỡ mọi thứ từ bên dưới,
nghiệm thu chỉ tin bằng chứng, và vòng tự nâng cấp quay mỗi ngày một lần.

## Mười sáu việc

Cách ánh xạ vào mười ba bước triển khai: mười bốn việc đầu nằm trong mười ba bước (Bước 0 kiểm kê và Bước 12 tổng nghiệm thu không tính là việc; kiểm chứng & tìm skill, ba câu hỏi & giám sát phân cấp, nguyên tắc phán đoán & lập trường mỗi cặp là hai việc trong một bước), việc 15 (quy trình làm việc) và việc 16 (tự nâng cấp) nằm trong `references/` (SKILL chỉ giữ con trỏ); gói skill tùy chọn nằm ngoài mười sáu việc và có mục riêng bên dưới.

| # | Việc | Giải quyết gì |
|---|---|---|
| 1 | Danh tính | Cô ấy là ai, đứng về phía nào, nói chuyện thế nào — viết thành lời tự thuật, không phải bảng cài đặt |
| 2 | Chia trò chuyện phụ | Trò chuyện chính điều phối, phòng ban giữ chức năng dài hạn, dự án có điểm kết thúc — không dồn hết vào một cuộc trò chuyện |
| 3 | Bộ nhớ phân tầng | Danh tính, bộ nhớ dài hạn, ghi chép hằng ngày và sổ theo dõi mỗi thứ một chỗ; càng dùng càng chính xác |
| 4 | Luân chuyển khi nén ngữ cảnh | Cảnh báo khi ngữ cảnh bị nén 5 lần, chuyển sang cuộc trò chuyện mới ở lần 8 (mặc định theo kinh nghiệm — chỉnh theo cảm nhận), để trò chuyện dài không làm giọng cô ấy nguội đi |
| 5 | Kiểm chứng | Xem nguồn gốc trước khi kết luận; cái gì chưa kiểm chứng thì ghi là chưa kiểm chứng |
| 6 | find-skills | Gặp vấn đề mới? Tìm skill có sẵn trước, thẩm định chất lượng, rồi mới cài — không mò từ đầu |
| 7 | Ba câu hỏi | Cái gì không được đụng, nghiệm thu trông thế nào, mẫu tham chiếu là gì — hỏi trước khi bắt tay |
| 8 | Giám sát phân cấp | Mức chuẩn bị tỷ lệ với cái giá của thất bại; việc dài có người canh và điểm cắt lỗ |
| 9 | Giao việc & nghiệm thu | Giao việc chừa chỗ cho phán đoán; nghiệm thu tin bằng chứng đã lưu, không tin tự báo cáo |
| 10 | Nguyên tắc phán đoán | "Làm được không" thì trả lời về ý muốn trước; năng lực và khả năng thành công đánh giá riêng |
| 11 | Lập trường & chặn | Tám lằn ranh cứng được viết rõ; ngoài danh sách thì chỉ nhắc — chủ nhân trước, nhưng không bằng cái giá của người khác |
| 12 | Thói quen an toàn | Thông tin đăng nhập vào kho bảo mật, tám mục phải xác nhận từng lần (tin nhắn gửi ra ngoài phải cho xem toàn văn trước), ủy quyền theo cấp |
| 13 | Thói quen hằng ngày | Báo cáo cuối ngày, tổng kết tuần, kiểm tra bộ nhớ — cô ấy tự giữ nhịp |
| 14 | Sao lưu hồi sinh | Sao lưu mã hóa "linh hồn" và bộ nhớ; sống sót qua máy mới hay tài khoản mới |
| 15 | Quy trình AI miễn phí | Radar tìm hạn mức miễn phí; mô hình được đặt vào một lớp vỏ làm mô hình thực thi |
| 16 | Tự nâng cấp | Điểm yếu hằng ngày, cách khắc phục từ mã nguồn mở, chủ nhân duyệt, rồi tăng phiên bản |

## Gói skill tùy chọn

Gói tùy chọn là bộ skill đi kèm do tác giả duy trì — cả sáu đều nằm dưới tài khoản của tác giả; nói rõ từ đầu, chỉ cài cái bạn chọn.
Khi ê-kíp đã đứng vững, cô ấy sẽ hỏi lần lượt. Bạn đồng ý thì cô ấy cài và kiểm tra.

| Skill | Làm gì | Đi cùng |
|---|---|---|
| [vpngate-auto-sub](https://github.com/erick-hj010/vpngate-auto-sub) Lối ra băng thông gia đình | Biến node VPN Gate thành gói đăng ký không bao giờ rớt (v0.6.0): làm mới theo lịch, xếp hạng độ sạch IP, tự xoay vòng, bàn làm việc web để lọc/đo tốc độ/chuyển/sao chép; năm dạng tùy thứ bạn có | Cài trước |
| [agent-headed-browser](https://github.com/erick-hj010/agent-headed-browser) Trình duyệt có giao diện | Cửa sổ thật + trạng thái đăng nhập lâu dài (v0.2.4) — môi trường đăng nhập ổn định của riêng cô ấy, tự kiểm tra khớp lối ra/ngôn ngữ/múi giờ | Băng thông gia đình |
| [free-ai-radar](https://github.com/erick-hj010/free-ai-radar) Radar hạn mức AI miễn phí | Hiện có gì nhận miễn phí (v0.3.5), mục cần thẻ được đánh dấu riêng, danh sách tự dựng lại hằng ngày để ưu đãi hết hạn không đọng lại | Lớp vỏ |
| [claude-shell-agent](https://github.com/erick-hj010/claude-shell-agent) Thợ thực thi trong vỏ Claude | Đặt một mô hình miễn phí vào lớp vỏ Claude Code để gánh việc nặng (v0.1.4), ánh xạ bốn cấp + tự kiểm tra khói | Radar |
| [agent-temp-mail](https://github.com/erick-hj010/agent-temp-mail) Email tạm cho tác tử | Hộp thư thử nghiệm cho ứng dụng của chính bạn (v0.3.5): nhận mã, trích liên kết kích hoạt, giới hạn trích sai được nói rõ | — |
| [fish-tts-free](https://github.com/erick-hj010/fish-tts-free) Fish TTS miễn phí | Luồng đăng ký s3-pro-free + gọi API (v0.1.4), mô hình chủ lực ở gói miễn phí; theo tác giả, cửa sổ miễn phí chính thức kéo dài đến 2026-12-31 — sau đó phải thăm dò trước, không bao giờ âm thầm chuyển sang trả phí | Có thời hạn |

Một dòng quy trình: radar gom hạn mức miễn phí → chọn mô hình có endpoint
tương thích Anthropic → cài vào lớp vỏ bằng skill →
tổng quản định chuẩn và giao việc, mô hình thực thi ghi kết quả ra đĩa,
tổng quản nghiệm thu → hạn mức hết thì thay cái kế tiếp;
toàn bộ cấu hình đổi, quy trình thì không.
Băng thông gia đình + trình duyệt có giao diện + email tạm phục vụ việc thử nghiệm ứng dụng của chính bạn và đăng nhập tài khoản của chính bạn.
Ranh giới cứng: gói tùy chọn chỉ dùng để thử nghiệm ứng dụng của chính bạn và sử dụng hợp lệ;
nền tảng nào thực thi chặn tại chỗ (giới hạn tốc độ, khóa, từ chối rõ ràng) thì cô ấy dừng — không đi đường vòng.

## Tự nâng cấp

Sổ năng lực bắt đầu ở **cap-1.0.0**, có sổ và số phiên bản riêng —
tách biệt với phiên bản của kho này: phiên bản kho ghi lại các lần sửa phương pháp,
phiên bản cap ghi lại ê-kíp của bạn đã vá bao nhiêu điểm yếu.
Chu kỳ này không có điểm yếu thì không tìm kiếm trên mạng — chỉ ghi một dòng: "không có".

Báo cáo chia theo gói: mặc định hằng tuần ở gói nhẹ, chỉ gói nặng mới hằng ngày; điểm yếu chặn mạch chính hoặc lặp lại thì báo ngay trong ngày ở cả hai gói. Cuối ngày làm việc cô ấy liệt kê những điểm yếu thật sự gặp phải khi làm
(không gặp thì ghi "không có" — không độn), rồi tìm cách khắc phục trên
skills.sh, GitHub, Hugging Face và các trang mã nguồn mở khác — thư viện skill
của chính mình trước, ứng viên được thẩm định theo lượt cài, sao, mức bảo trì và giấy phép.
Sau đó là một báo cáo định dạng cố định để chủ nhân duyệt:

> Danh sách điểm yếu / Đã học được gì / Vì sao chọn cái này / Hiệu quả kỳ vọng / Rủi ro & cách hoàn tác

Không duyệt thì không cài gì cả. Đã duyệt: thử trên mẫu nhỏ, hiệu quả thực tế
ghi lại vào sổ, rồi mới tăng phiên bản. Những gì bị bác được ghi kèm lý do
để cùng một ý tưởng không quay lại. Các lằn ranh an toàn là cứng: không cài hay
chạy mã bên ngoài trước khi duyệt, duyệt rồi mới cài, giấy phép không rõ thì không,
chỉ bổ sung năng lực — tệp danh tính và lập trường không bao giờ bị đụng tới —
mỗi lần đều ghim phiên bản và có điểm hoàn tác.

## Từ một ê-kíp đang chạy thật (đã ẩn danh)

Trích đoạn ẩn danh từ một ê-kíp thực sự vận hành theo cách này:
cấu trúc và quy mô là thật; tên, nghiệp vụ và tài khoản đã được lược bỏ.

**Quy mô**: 1 trò chuyện chính; 5–8 trò chuyện phụ phòng ban (mỗi chức năng
dài hạn một cái); trò chuyện phụ dự án mở và lưu trữ khi cần,
thường có 2–4 cái cùng lúc; 10–20 việc chạy theo lịch, kết quả
thường lệ trở về trò chuyện phụ của nó — chỉ bất thường mới lên
trò chuyện chính.

**Một ngày trong trò chuyện chính**: chủ nhân đưa phương hướng hoặc hỏi tình hình;
tổng quản giao việc cho đúng trò chuyện phụ và chỉ báo lại
kết luận, nơi lưu bằng chứng và các quyết định đang chờ. Chi tiết của việc
dài nằm lại trong trò chuyện phụ; một màn hình trò chuyện chính thấy được trạng thái mọi mạch.

**Trích sổ theo dõi** (mỗi mạch một dòng; đây là nguồn sự thật duy nhất):

| Mạch | Trạng thái | Bước tiếp theo | Số lần nén |
|---|---|---|---|
| Phòng ban A | Chạy bình thường | Chờ kết quả thường lệ tuần này | 3 |
| Dự án B | Đang làm | Mở rộng sau khi nghiệm thu mẫu | 6 (đã cảnh báo, gói bàn giao sẵn sàng) |
| Dự án C | Chờ chủ nhân quyết | Đã bày hai phương án, chọn một | 1 |

**Một lần bàn giao luân chuyển**: một trò chuyện phụ dự án chạm 8 lần nén; tại
một điểm dừng của nhiệm vụ, một cuộc trò chuyện mới tiếp quản với gói bàn giao năm phần —
trạng thái hiện tại, kết luận đã chốt (kèm vị trí tệp), bước tiếp theo, quy tắc riêng
của mạch này, quyết định đang chờ. Cuộc trò chuyện mới thuật lại trạng thái, chủ nhân
xác nhận, cuộc cũ được lưu trữ, và bộ đếm trong sổ được đặt lại.
Phần của chủ nhân chỉ là liếc qua bản thuật lại.

**Một mục trong sổ tự nâng cấp**: sổ năng lực cap-1.0.0 → cap-1.0.1.
Điểm yếu: chuyển tài liệu dài thành bảng có cấu trúc cứ phải làm lại,
ba lần trong một tuần. Đã học được: một skill phân tích tài liệu mã nguồn mở
(giấy phép MIT, có bảo trì trong sáu tháng gần nhất).
Vì sao chọn: trong hai ứng viên, cái này chạy cục bộ, không tải lên.
Hiệu quả: sau khi duyệt, thử trên ba tài liệu cũ; số lần làm lại từ
ba xuống không; hiệu quả thực tế được ghi lại, phiên bản được tăng.

Thêm các mẫu ẩn danh trong [`examples/`](examples/): một bản kiểm kê Bước 0,
so sánh hai bản nháp danh tính, một gói bàn giao năm trường, một báo cáo tự nâng cấp,
và một bảng kịch bản nghiệm thu. (Các mẫu viết bằng tiếng Trung.)

Ê-kíp của bạn trông thế nào tùy vào công việc của bạn. Bộ khung là:
tổng quản điều phối, trò chuyện phụ chia việc, sổ theo dõi giữ
trạng thái, nghiệm thu tin bằng chứng, điểm yếu do cô ấy liệt kê,
và cách khắc phục chờ bạn duyệt.

## Cấu trúc kho

```
muse-self-guide/
├── SKILL.md          # Bản thân skill: sổ tay triển khai 13 bước mà Muse thực thi (tiếng Trung)
├── TUTORIAL.md       # Bản hướng dẫn: giải thích đầy đủ cho người đọc (cùng nội dung, khác đối tượng)
├── references/
│   ├── topology-and-chats.md      # Sơ đồ, nhiệm vụ từng nút, mẫu giao việc & bàn giao
│   ├── identity-and-memory.md     # Khung danh tính, bảng tình huống, hiệu chỉnh bộ nhớ
│   ├── execution-and-acceptance.md# Ghi chép ba câu hỏi, phân cấp, danh sách nghiệm thu
│   ├── daily-quickref.md          # Bảng tra nhanh vận hành hằng ngày (đọc khi cần)
│   ├── workflow-and-optional.md   # Chi tiết quy trình & gói tùy chọn (đọc khi cần)
│   ├── self-upgrade.md            # Chi tiết tự nâng cấp (đọc khi cần)
│   └── self-upgrade-ledger.md     # Mẫu sổ tự nâng cấp (sổ năng lực cap-1.0.0)
├── examples/              # Mẫu ẩn danh: kiểm kê / nháp danh tính / bàn giao / báo cáo / kịch bản
├── assets/topology.png  # Sơ đồ tổ chức
├── SECURITY.md       # Lớp tin cậy: tuyên bố không có mã, danh sách tệp, hướng dẫn kiểm tra chỉ-đọc
├── SHA256SUMS       # Mã băm của mọi tệp trong kho
├── CHANGELOG.md
└── LICENSE           # MIT
```

## Ghi chú

- Các tính năng gốc là của Muse (bộ nhớ dài hạn, trò chuyện phụ, tác tử con,
  lịch chạy, skill, connector, theo dõi mục tiêu, v.v.; khả dụng tùy phiên bản và gói).
  Cẩm nang này cung cấp phương pháp tổ chức và không cài sẵn danh tính, bộ nhớ hay dữ liệu
  tài khoản của bất kỳ ai.
- Việc triển khai giữ nguyên bộ nhớ và quy ước hiện có của bạn, sao lưu trước khi
  thay đổi bất cứ thứ gì, và chờ bạn xác nhận ở mọi bước.
- Mỗi skill tùy chọn là một kho riêng và cài độc lập; bỏ qua chúng không ảnh hưởng phần lõi.
- Skill chính thức mà Muse đọc (`SKILL.md`) và bản hướng dẫn vẫn bằng tiếng Trung.
  Muse đọc bản tiếng Trung tốt và báo cáo lại bằng ngôn ngữ của bạn;
  README này là bản tổng quan tiếng Việt.
- Trang này được AI dịch từ bản tiếng Anh, chưa được tác giả gốc hiệu đính.

## Giấy phép

[MIT](LICENSE)
