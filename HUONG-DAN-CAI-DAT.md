# Hướng dẫn Jellyfin: Windows và iPhone

Cập nhật: 29/12/2026

Máy Windows của bạn giữ phim và phát đi. iPhone và máy của người xem cùng chỉ cần kết nối vào, không phải tải phim về trước.

![Sơ đồ: chỉ máy Windows giữ phim. iPhone ở nhà vào qua Wi-Fi, máy ở nơi khác vào qua Tailscale](huong-dan-anh/so-do-ket-noi.png)

Ở nhà, iPhone vào thẳng qua Wi-Fi. Từ nơi khác, mọi máy đi qua Tailscale nên router không phải mở cổng nào.

Làm lần lượt bốn việc, việc sau cần việc trước:

1. Cài máy chủ trên Windows và phát thử một phim.
2. Vào được bằng iPhone ở nhà.
3. Vào được từ xa qua Tailscale, rồi mời người xem cùng.
4. Tạo nhóm SyncPlay và xem chung.

Các phần phụ đề, giảm giật và lỗi thường gặp chỉ cần đọc khi bạn cần tới.

Các bước và tên nút trong Jellyfin dưới đây đã được chạy thử trên Jellyfin 12.4 bản Linux, giao diện web tiếng Việt, với hai và ba tài khoản xem cùng lúc. Bộ cài Windows, ứng dụng iPhone, Tailscale và HandBrake chưa được chạy thử, phần đó viết theo tài liệu và mã nguồn chính thức.

## Cài máy chủ trên Windows

Dùng bộ cài chính thức, bản ổn định hiện tại là [12.4](https://github.com/jellyfin/jellyfin/releases/tag/v12.4). Không cần tự biên dịch từ mã nguồn trên GitHub.

1. Tạo một thư mục phim, ví dụ `D:\Phim`. Mỗi phim nằm trong một thư mục riêng, tên thư mục và tên tệp giống nhau:

```
D:\Phim\Ten Phim (2019)\Ten Phim (2019).mp4
D:\Phim\Ten Phim (2019)\Ten Phim (2019).vi.srt
```

2. Mở [trang tải Jellyfin cho Windows](https://jellyfin.org/downloads/windows), chọn bản Stable và tải tệp `.exe`.
3. Chạy tệp đó và chọn **Basic Install (Recommended)**. Giữ nguyên các thư mục mặc định.
4. Nếu Windows hỏi về tường lửa, cho phép Jellyfin trên mạng riêng (Private).
5. Mở trình duyệt trên máy đó, vào `http://localhost:8096`.
6. Chọn **Tiếng Việt** ở mục ngôn ngữ hiển thị, bấm **Kế tiếp**.
7. Đặt tên đăng nhập và mật khẩu mạnh cho tài khoản quản trị.
8. Bấm **Thêm Thư Viện Phương Tiện**, chọn loại **Phim**. Bấm dấu **+** cạnh **Thư Mục**, chọn `D:\Phim`, rồi bấm **Đồng Ý** ở cả hai cửa sổ.
9. Chọn ngôn ngữ cho thông tin phim, ví dụ Vietnamese.
10. Giữ dấu chọn **Cho phép kết nối từ xa với máy chủ này**, bấm **Kế tiếp**, rồi **Hoàn tất**.
11. Đăng nhập và phát thử một phim.

Máy chủ chỉ hoạt động khi máy đang bật và bạn đã đăng nhập Windows:

- Vào **Settings > System > Power** của Windows và tắt chế độ tự ngủ khi cắm điện. Với laptop, đừng gập máy khi đang chiếu phim.
- Bấm chuột phải biểu tượng Jellyfin ở góc dưới bên phải màn hình và kiểm tra **Autostart** đang có dấu chọn, để Jellyfin tự chạy mỗi lần bạn đăng nhập.

## Dùng trên iPhone

Cài **Jellyfin Mobile** nếu muốn xem cùng người khác. Swiftfin hợp để xem một mình, vì mã nguồn hiện tại của ứng dụng này chưa có phần tham gia phòng SyncPlay.

| Ứng dụng | Xem cùng nhau | iOS tối thiểu | Nên dùng khi |
| --- | --- | --- | --- |
| [Jellyfin Mobile](https://apps.apple.com/us/app/jellyfin-mobile/id1480192618) | Có, qua giao diện web bên trong ứng dụng | 12.4 | Xem chung |
| [Swiftfin](https://apps.apple.com/us/app/swiftfin/id1604098728) | Chưa | 18.6 | Xem một mình, phim MKV |

1. Trên máy Windows, mở Command Prompt, gõ `ipconfig` và ghi lại dòng **IPv4 Address**, ví dụ `192.168.1.20`.
2. Cho iPhone vào cùng Wi-Fi với máy Windows.
3. Mở Jellyfin Mobile và nhập `http://192.168.1.20:8096`, thay bằng địa chỉ của bạn.
4. Nếu iPhone hỏi quyền truy cập mạng nội bộ, chọn cho phép.
5. Đăng nhập bằng tài khoản Jellyfin.

Trong cài đặt của Jellyfin Mobile, để tắt **Sử Dụng Trình Phát Video Gốc**. Đây là mặc định, và SyncPlay chỉ hỗ trợ trình phát web.

### Đăng nhập bằng mã, không cần gõ mật khẩu

Cách này tiện khi mật khẩu dài hoặc khi xem trên tivi:

1. Trên thiết bị mới, ở màn hình đăng nhập, bấm **Dùng kết nối nhanh**. Một mã 6 số hiện ra.
2. Trên máy đã đăng nhập, bấm hình đại diện ở góc phải và chọn **Kết Nối Nhanh**.
3. Nhập mã. Thiết bị mới tự đăng nhập sau vài giây.

Thiết bị mới sẽ vào cùng tài khoản với máy đã nhập mã. Người xem cùng nên có tài khoản riêng, vì vậy đừng nhập mã của họ từ tài khoản của bạn.

## Xem từ xa an toàn

Dùng Tailscale, một mạng riêng ảo, để máy ở nơi khác vào được Jellyfin. Đừng mở cổng 8096 trên router ra Internet, vì [tài liệu Jellyfin](https://jellyfin.org/docs/general/post-install/networking/) khuyên không làm vậy.

### Máy của bạn

1. Cài [Tailscale](https://tailscale.com/docs/install) trên máy Windows và đăng nhập.
2. Cài Tailscale trên iPhone, đăng nhập cùng tài khoản và bật kết nối.
3. Trong Tailscale, xem địa chỉ của máy Windows. Địa chỉ này bắt đầu bằng `100.`
4. Trong Jellyfin Mobile, thêm máy chủ `http://100.x.y.z:8096`, thay bằng địa chỉ vừa xem.

### Người xem cùng

1. Trong Jellyfin, vào **Trang tổng quan > Người dùng**, bấm **+** và tạo cho họ một tài khoản riêng, không có quyền quản trị.
2. Người đó tạo tài khoản Tailscale riêng và cài ứng dụng trên thiết bị của mình.
3. Bạn mở [trang quản lý máy](https://login.tailscale.com/admin/machines), bấm dấu ba chấm cạnh máy Windows và chọn **Share**.
4. Gửi lời mời qua email hoặc liên kết. Lời mời hết hạn sau 30 ngày nếu chưa dùng.
5. Người đó nhận lời mời, mở `http://100.x.y.z:8096` bằng trình duyệt hoặc ứng dụng Jellyfin, rồi đăng nhập bằng tài khoản ở bước 1. Họ dùng địa chỉ hiện trong Tailscale của họ, vì địa chỉ này đôi khi khác với bên bạn.

Chỉ chia sẻ máy với người bạn tin tưởng. Muốn thu hồi, mở lại **Share** của máy đó, bấm dấu ba chấm cạnh lời mời và chọn **Revoke invite**. Họ mất quyền vào ngay.

### Chỉ cho họ vào Jellyfin

Mặc định, lời mời cho họ kết nối tới mọi cổng của máy Windows, kể cả thư mục chia sẻ nếu bạn có bật. Bước này không bắt buộc, nhưng nên làm:

1. Mở [trang Access controls](https://login.tailscale.com/admin/acls) và chọn kiểu sửa JSON.
2. Chép toàn bộ nội dung cũ ra một tệp để dự phòng.
3. Tìm quy tắc cho phép tất cả, có `"src": ["*"]`. Nếu nó nằm trong mục `"grants"`, thay bằng hai quy tắc dưới đây.
4. Bấm lưu, rồi nhờ người kia thử mở Jellyfin.

```json
"grants": [
  { "src": ["autogroup:member"], "dst": ["*"], "ip": ["*"] },
  { "src": ["autogroup:shared"], "dst": ["*"], "ip": ["tcp:8096"] }
]
```

Dòng đầu giữ nguyên quyền cho các máy của bạn. Dòng sau chỉ cho người được mời vào cổng của Jellyfin. Nếu tài khoản của bạn còn dùng kiểu cũ, mục `"acls"`, thì xóa quy tắc cho phép tất cả trong mục đó và thêm mục `"grants"` trên. Phần này viết theo [tài liệu chia sẻ máy](https://tailscale.com/docs/features/sharing) và [cú pháp grants](https://tailscale.com/docs/reference/syntax/grants), chưa được chạy thử.

### Tin nhắn mẫu để gửi

Chép đoạn này, thay phần trong ngoặc vuông rồi gửi cho người xem cùng. Gửi mật khẩu bằng một tin riêng.

```
Mình mời bạn xem phim chung nhé. Bạn không phải tải phim về.
1. Cài Tailscale (tailscale.com/download) và tạo tài khoản.
2. Bấm vào lời mời này: [liên kết chia sẻ]
3. Bật Tailscale, mở trình duyệt và vào: http://[địa chỉ 100. của máy]:8096
4. Đăng nhập bằng tên: [tên tài khoản]
5. Tới giờ, bấm biểu tượng ba người ở góc trên và vào nhóm của mình.
```

## Xem cùng nhau bằng SyncPlay

SyncPlay giữ cho hai máy phát cùng một đoạn: một người dừng hoặc tua thì bên kia cũng theo. Trong giao diện tiếng Việt, nút này tên là **Đồng Bộ Phát**.

1. Hai người đăng nhập cùng máy chủ, mỗi người một tài khoản.
2. Người thứ nhất bấm biểu tượng ba người ở thanh trên cùng và chọn **Tạo một nhóm mới**.
3. Trên máy người thứ hai, biểu tượng đó hiện chấm xanh. Bấm vào, rồi bấm hình người có dấu cộng cạnh tên nhóm.
4. Khi cả hai đã vào nhóm, một người mở phim và bấm phát. Máy kia tự mở cùng phim.
5. Xem xong, bấm lại biểu tượng đó và chọn **Rời khỏi nhóm**.

![Hai ảnh chụp: menu Tạo một nhóm mới trên máy tính, và menu trên điện thoại có tên nhóm kèm nút hình người có dấu cộng](huong-dan-anh/dong-bo-phat.png)

Trái: người thứ nhất tạo nhóm trên máy tính. Phải: người thứ hai thấy nhóm trên điện thoại và bấm hình người có dấu cộng để vào.

Nếu không thấy nút, vào **Trang tổng quan > Người dùng**, chọn tài khoản đó và đặt **Quyền truy cập SyncPlay** thành cho phép tạo và tham gia nhóm.

SyncPlay không có trò chuyện, nên hãy gọi thoại bằng ứng dụng khác nếu muốn nói chuyện khi xem.

### Trước mỗi tối xem chung

- [ ] Máy Windows đang bật, đã cắm điện và không tự ngủ.
- [ ] Cả hai bên đã bật Tailscale.
- [ ] Phim có trong thư viện và phát thử được một phút.
- [ ] Phụ đề hiện đúng và khớp tiếng.
- [ ] Người ở xa phát thử không giật. Nếu giật, giảm **Chất lượng** trước khi vào nhóm.
- [ ] Đã mở cuộc gọi thoại nếu muốn nói chuyện. Đeo tai nghe để tiếng phim không lọt vào cuộc gọi.

### Chuyển sang phim khác

Giữ nguyên nhóm. Một người thoát ra, mở phim mới và bấm phát, các máy còn lại tự chuyển theo. Người thoát ra không làm phim của người khác dừng lại.

### Vào muộn hoặc bị rớt giữa phim

Người đang xem không phải làm gì. Người vào sau mở lại Jellyfin, bấm biểu tượng ba người và vào lại nhóm. Phim tự mở đúng đoạn đang chiếu, máy kia có thể dừng vài giây để chờ.

Sau đó, một người nên **tạm dừng rồi phát lại một lần**. Trong lần chạy thử, máy vào sau chậm khoảng 0,4 giây, và dừng rồi phát lại đưa hai máy về khớp nhau.

### Để hai máy tự khớp lại

Mặc định, SyncPlay không tự sửa khi một máy bị chậm. Lúc chạy thử, đổi **Chất lượng** giữa phim làm máy đó chậm hơn 3 giây và cứ thế chạy tiếp. Sau khi bật mục dưới đây, máy tự đuổi kịp trong vài giây:

1. Khi đang ở trong nhóm, bấm biểu tượng ba người và chọn **Cài đặt**.
2. Bật **Sửa lỗi đồng bộ hóa** rồi lưu.
3. Làm trên cả hai máy. Mỗi trình duyệt nhớ lựa chọn riêng.

Khi đuổi kịp, phim có thể nhảy đoạn hoặc chạy nhanh hơn trong chốc lát. Ghi chú trong mã nguồn nói cách tăng tốc này chưa ổn định trên Safari, nên nếu iPhone bị giật thì tắt đi và dùng cách tạm dừng rồi phát lại.

### Nếu chỉ một máy chạy phim

Lỗi này không xuất hiện khi chạy thử nhóm hai và ba người trên Jellyfin 12.4. Tuy vậy, [có người đã báo](https://github.com/jellyfin/jellyfin/issues/17351) ở vài bản gần đây. Nếu gặp, cập nhật lên bản mới nhất, rồi thử lần lượt:

1. Dừng phim vài giây rồi phát lại. Hai máy sẽ căn lại theo nhau.
2. Một người tạo nhóm, phát phim rồi tạm dừng. Người kia vào nhóm, sau đó mới phát tiếp.
3. Tải lại trang ở cả hai máy và tạo nhóm mới.

Các lần thử trên dùng nhiều trình duyệt trên cùng một máy. Sau khi tạm dừng rồi phát lại, các bên lệch nhau dưới 0,1 giây. Qua Internet, độ lệch có thể lớn hơn.

## Phụ đề

Dùng tệp `.srt` nếu có thể. Máy xem tự hiện loại phụ đề này, nên máy chủ không phải xử lý lại hình.

1. Đặt tệp phụ đề cạnh phim, tên giống hệt tên phim rồi thêm `.vi.srt` cho tiếng Việt.
2. Vào **Trang tổng quan** và bấm **Quét Tất Cả Các Thư Viện**.
3. Khi xem, bấm nút phụ đề trong trình phát và chọn tiếng Việt.
4. Nếu chữ chạy sớm hoặc muộn, bấm bánh răng, chọn **Phần bù phụ đề** và kéo tới khi khớp.

Tệp phụ đề đặt cạnh phim thường tự bật. Nếu phụ đề nằm sẵn trong tệp phim mà không tự hiện, bấm hình đại diện, vào **Cài đặt**, mục **Phụ đề**, rồi đặt **Ngôn ngữ phụ đề ưu tiên** là Vietnamese và **Chế độ phụ đề** là **Luôn Phát**. Mỗi tài khoản tự đặt phần này.

Phụ đề dạng ảnh, thường gặp trong tệp MKV chép từ đĩa Blu-ray (PGS) hoặc DVD (VobSub), có thể buộc máy chủ vẽ chữ vào từng khung hình. Việc này nặng nhất cho máy, nên hãy tìm bản `.srt` thay thế.

## Giảm giật lag

Tốc độ **tải lên** của mạng nhà bạn thường quyết định người ở xa xem có mượt không. Nó phải cao hơn rõ rệt so với tốc độ bit của phim, tức lượng dữ liệu phim cần mỗi giây.

### Tìm nguyên nhân trước

Khi phim đang giật, bấm bánh răng trong trình phát và chọn **Thông Tin Phát Lại**. Đọc chữ trong ngoặc ở dòng **Trình phát** và dòng **Lý do** nếu có:

| Bạn thấy | Nghĩa là | Nên làm |
| --- | --- | --- |
| Phát trực tiếp mà vẫn giật | Mạng không đủ nhanh cho tệp gốc | Giảm **Chất lượng** ở máy đang giật |
| Chuyển mã, lý do là tốc độ bit | Máy chủ đang nén lại cho vừa mạng | Bình thường. Nếu vẫn giật, chọn mức thấp hơn |
| Chuyển mã, lý do là mã hóa video không được hỗ trợ | Thiết bị không đọc được định dạng phim | Đổi phim sang MP4 trước, hoặc bật tăng tốc phần cứng |

![Bảng Thông Tin Phát Lại, dòng Trình phát ghi Chuyển mã, dòng Lý do ghi Tốc độ bit của video vượt quá giới hạn](huong-dan-anh/thong-tin-phat-lai.jpg)

Ví dụ: phim gốc 8 Mbps đang được nén còn khoảng 3 Mbps vì vượt giới hạn. Số 2.63x nghĩa là máy chủ nén nhanh hơn tốc độ xem, nên không gây giật.

### Đặt giới hạn cho người ở xa

Một bản 1080p thường nặng khoảng 5–10 Mbps. Nếu mạng nhà bạn tải lên chậm hơn, hãy để máy chủ tự nén:

1. Đo tốc độ tải lên của mạng nhà bạn.
2. Vào **Trang tổng quan > Phát lại > Luồng phát**.
3. Ở ô **Giới hạn tốc độ bit luồng phát qua Internet (Mbps)**, nhập khoảng 60% tốc độ vừa đo. Có hai người ở xa thì chia đôi.
4. Bấm **Lưu**.

Ví dụ, đo được 10 Mbps và có một người ở xa thì nhập `6`. Mức 60% là gợi ý để chừa chỗ cho việc khác, không phải con số chính thức. Giới hạn này áp dụng cho mọi máy vào bằng địa chỉ `100.` của Tailscale. Ở nhà, hãy vào bằng địa chỉ `192.168…` để không bị giới hạn.

![Trang Luồng phát trong Trang tổng quan, ô giới hạn tốc độ bit đang ghi 3](huong-dan-anh/gioi-han-toc-do.png)

Ô giới hạn nằm trong Phát lại > Luồng phát. Ảnh này đang đặt 3 Mbps để thử.

### Chuẩn bị phim trước

Cách này nhẹ nhất cho máy lúc xem, vì không còn phải chuyển mã:

1. Mở phim bằng [HandBrake](https://handbrake.fr/) và chọn mẫu **Fast 1080p30**. Mạng rất yếu thì chọn **Fast 720p30**.
2. Chuyển thành tệp MP4 và đặt vào đúng thư mục của phim, giữ nguyên tên phim.
3. Chuyển tệp gốc ra ngoài `D:\Phim`, để Jellyfin không chọn nhầm tệp nặng.
4. Quét lại thư viện.

Hai mẫu này tạo hình H.264 và tiếng AAC, loại mà cả iPhone lẫn trình duyệt đều phát thẳng được.

### Làm nhẹ đường truyền và máy chủ

- Cắm dây mạng cho máy Windows thay vì dùng Wi-Fi.
- Nếu máy phải chuyển mã, vào **Trang tổng quan > Phát lại > Chuyển mã** và bật [tăng tốc phần cứng](https://jellyfin.org/docs/general/post-install/transcoding/hardware-acceleration/): QSV cho Intel, NVENC cho NVIDIA, AMF cho AMD.
- Kiểm tra Tailscale có nối thẳng không. Mở Command Prompt, gõ `tailscale status` khi người kia đang xem. Chữ `direct` là nối thẳng. Chữ `relay` là đang đi vòng qua máy trung gian nên chậm hơn; bật UPnP hoặc NAT-PMP trên router thường giúp nối thẳng.

## Lỗi thường gặp

| Hiện tượng | Cách xử lý |
| --- | --- |
| iPhone không vào được ở nhà | Kiểm tra cùng Wi-Fi, đủ `http://` và `:8096`, rồi cho phép cổng TCP 8096 trong tường lửa Windows |
| Hôm trước vào được, hôm nay không | Địa chỉ `192.168…` có thể đã đổi. Gõ lại `ipconfig`, hoặc dùng luôn địa chỉ `100.` của Tailscale |
| Vào được ở nhà, không vào được từ xa | Bật Tailscale ở cả hai máy, dùng địa chỉ `100.` và kiểm tra tài khoản có được phép kết nối từ xa |
| Không vào được sau khi khởi động lại máy | Đăng nhập Windows và xem biểu tượng Jellyfin đã hiện ở góc phải chưa |
| Không thấy phim | Kiểm tra tên thư mục, rồi bấm **Quét Tất Cả Các Thư Viện** |
| Nhận nhầm phim hoặc sai ảnh bìa | Thêm năm phát hành vào tên thư mục, hoặc bấm dấu ba chấm ở phim và chọn **Nhận dạng** |
| Có hình nhưng không có tiếng | Thử trình duyệt khác. Tiếng DTS không phát thẳng được trong trình duyệt, nên máy chủ phải chuyển mã |
| Phim dừng liên tục khi xem chung | Một bên đang tải đệm: giảm **Chất lượng** ở bên đó |
| Mất kết nối giữa chừng | Kiểm tra máy Windows có tự ngủ không |
| Người xem cùng quên mật khẩu | Vào **Trang tổng quan > Người dùng**, mở tài khoản đó và đặt lại mật khẩu |

## Sao lưu và cập nhật

Sao lưu trước mỗi lần cập nhật. Sau khi lên bản mới, cách duy nhất để quay về bản cũ là khôi phục từ bản sao lưu.

1. Vào **Trang tổng quan > Sao lưu** và bấm **Tạo Sao Lưu**. Ổ đĩa cần trống ít nhất 5 GB.
2. Bấm chuột phải biểu tượng Jellyfin ở góc phải màn hình và thoát.
3. Tải bộ cài mới từ [trang tải Jellyfin](https://jellyfin.org/downloads/windows) và chạy đè lên bản cũ.
4. Mở lại Jellyfin và phát thử một phim.

Bản sao lưu giữ cài đặt, tài khoản và lịch sử xem, không gồm tệp phim. Hãy chép riêng thư mục phim nếu bạn sợ mất.

## Bản sao trên GitHub

Bản sao (fork) giữ mã nguồn máy chủ trong tài khoản của bạn, để đọc hoặc sửa. Nó không chạy Jellyfin và không cần cho việc xem phim.

1. Đăng nhập GitHub và mở [trang tạo fork](https://github.com/jellyfin/jellyfin/fork).
2. Chọn tài khoản của bạn ở mục **Owner** và bấm **Create fork**.
3. Khi muốn cập nhật theo bản gốc, mở bản sao và bấm **Sync fork**.

Bản fork của một kho công khai cũng công khai, nên đừng đưa mật khẩu hay thông tin riêng vào đó.

## Nguồn

- [Cài Jellyfin trên Windows](https://jellyfin.org/docs/general/installation/windows)
- [Đặt tên phim](https://jellyfin.org/docs/general/server/media/movies)
- [Jellyfin qua Tailscale](https://jellyfin.org/docs/general/post-install/networking/tailscale/)
- [Chia sẻ máy trong Tailscale](https://tailscale.com/docs/features/sharing)
- [Mã nguồn Swiftfin](https://github.com/jellyfin/Swiftfin), [Jellyfin Mobile cho iOS](https://github.com/jellyfin/jellyfin-ios) và [giao diện web](https://github.com/jellyfin/jellyfin-web), dùng để kiểm tra SyncPlay
