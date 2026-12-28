# Hướng dẫn Jellyfin: Windows và iPhone

Cập nhật: 28/12/2026

Máy Windows của bạn giữ phim và phát đi. iPhone và máy của người xem cùng chỉ cần kết nối vào, không phải tải phim về trước.

## Cài máy chủ trên Windows

Dùng bộ cài chính thức, bản ổn định hiện tại là [12.4](https://github.com/jellyfin/jellyfin/releases/tag/v12.4). Không cần tự biên dịch từ mã nguồn trên GitHub.

1. Tạo một thư mục phim, ví dụ `D:\Phim`. Mỗi phim nằm trong một thư mục riêng, tên thư mục và tên tệp giống nhau:

```
D:\Phim\Ten Phim (2019)\Ten Phim (2019).mp4
D:\Phim\Ten Phim (2019)\Ten Phim (2019).vi.srt
```

2. Mở [trang tải Jellyfin cho Windows](https://jellyfin.org/downloads/windows), chọn bản Stable và tải tệp `.exe`.
3. Chạy tệp đó và giữ kiểu cài thông thường. Không chọn **Install as a Service**, vì kiểu này phải cấp quyền thư mục thủ công.
4. Nếu Windows hỏi về tường lửa, cho phép Jellyfin trên mạng riêng (Private).
5. Mở trình duyệt trên máy đó, vào `http://localhost:8096`.
6. Chọn ngôn ngữ, rồi tạo tài khoản quản trị với mật khẩu mạnh.
7. Thêm thư viện: chọn loại **Movies**, bấm **+** và chọn `D:\Phim`.
8. Ở bước mạng, bật cho phép kết nối từ xa. Nếu có mục tự động mở cổng (automatic port mapping), hãy tắt.
9. Đăng nhập và phát thử một phim.

Máy chủ chỉ hoạt động khi máy đang bật. Vào **Settings > System > Power** của Windows và tắt chế độ tự ngủ khi cắm điện.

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

Trong cài đặt của Jellyfin Mobile, để tắt trình phát video gốc (native video player). Đây là mặc định, và SyncPlay chỉ hỗ trợ trình phát web.

## Xem từ xa an toàn

Dùng Tailscale, một mạng riêng ảo, để máy ở nơi khác vào được Jellyfin. Đừng mở cổng 8096 trên router ra Internet, vì [tài liệu Jellyfin](https://jellyfin.org/docs/general/post-install/networking/) khuyên không làm vậy.

### Máy của bạn

1. Cài [Tailscale](https://tailscale.com/docs/install) trên máy Windows và đăng nhập.
2. Cài Tailscale trên iPhone, đăng nhập cùng tài khoản và bật kết nối.
3. Trong Tailscale, xem địa chỉ của máy Windows. Địa chỉ này bắt đầu bằng `100.`
4. Trong Jellyfin Mobile, thêm máy chủ `http://100.x.y.z:8096`, thay bằng địa chỉ vừa xem.

### Người xem cùng

1. Người đó tạo tài khoản Tailscale riêng và cài ứng dụng trên thiết bị của mình.
2. Bạn mở [trang quản lý máy](https://login.tailscale.com/admin/machines), bấm dấu ba chấm cạnh máy Windows và chọn **Share**.
3. Gửi lời mời qua email hoặc liên kết. Lời mời hết hạn sau 30 ngày nếu chưa dùng.
4. Người đó nhận lời mời, rồi mở `http://100.x.y.z:8096` bằng trình duyệt hoặc ứng dụng Jellyfin. Họ dùng địa chỉ hiện trong Tailscale của họ, vì địa chỉ này đôi khi khác với bên bạn.
5. Trong Jellyfin, vào **Trang tổng quan > Người dùng**, bấm **+** và tạo cho họ một tài khoản riêng, không có quyền quản trị.

Chỉ chia sẻ máy với người bạn tin tưởng. Lời mời cho họ kết nối tới máy Windows, không chỉ riêng Jellyfin. Bạn có thể thu hồi bất cứ lúc nào.

## Xem cùng nhau bằng SyncPlay

SyncPlay giữ cho hai máy phát cùng một đoạn: một người dừng hoặc tua thì bên kia cũng theo. Trong giao diện tiếng Việt, nút này tên là **Đồng Bộ Phát**.

1. Hai người đăng nhập cùng máy chủ, mỗi người một tài khoản.
2. Người thứ nhất bấm biểu tượng nhóm người ở thanh trên cùng và chọn **Tạo một nhóm mới**.
3. Người thứ hai bấm cùng biểu tượng đó và chọn nhóm vừa tạo.
4. Khi cả hai đã vào nhóm, một người mở phim và bấm phát.
5. Xem xong, bấm lại biểu tượng đó để rời nhóm.

Nếu không thấy nút, vào **Trang tổng quan > Người dùng**, chọn tài khoản đó và đặt **Quyền truy cập SyncPlay** thành cho phép tạo và tham gia nhóm.

SyncPlay không có trò chuyện, nên hãy gọi thoại bằng ứng dụng khác nếu muốn nói chuyện khi xem.

## Giảm giật lag

Tốc độ **tải lên** của mạng nhà bạn thường quyết định người ở xa xem có mượt không. Hãy đo tốc độ này và chọn phim có bitrate thấp hơn rõ rệt.

- Cắm dây mạng cho máy Windows thay vì dùng Wi-Fi.
- Ưu tiên phim MP4 dùng H.264 và AAC. Đa số thiết bị phát thẳng được loại này, nên máy chủ không phải chuyển mã.
- Phim 1080p thường cần khoảng 5–10 Mbps tải lên cho mỗi người xem từ xa. Đây là con số ước lượng.
- Nếu mạng yếu, giảm **Chất lượng** trong trình phát của người ở xa.
- Nếu máy phải chuyển mã, vào **Trang tổng quan > Phát lại > Chuyển mã** và bật [tăng tốc phần cứng](https://jellyfin.org/docs/general/post-install/transcoding/hardware-acceleration/): QSV cho Intel, NVENC cho NVIDIA, AMF cho AMD.

## Lỗi thường gặp

| Hiện tượng | Cách xử lý |
| --- | --- |
| iPhone không vào được ở nhà | Kiểm tra cùng Wi-Fi, đủ `http://` và `:8096`, rồi cho phép cổng TCP 8096 trong tường lửa Windows |
| Vào được ở nhà, không vào được từ xa | Bật Tailscale ở cả hai máy, dùng địa chỉ `100.` và kiểm tra tài khoản có được phép kết nối từ xa |
| Không thấy phim | Kiểm tra tên thư mục, rồi quét lại thư viện |
| Phim dừng liên tục khi xem chung | Một bên đang tải đệm: giảm chất lượng ở bên đó |
| Mất kết nối giữa chừng | Kiểm tra máy Windows có tự ngủ không |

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
