# AA Phone Dongle

[🇬🇧 English](README.md) · 🇻🇳 **Tiếng Việt** · [🇨🇳 简体中文](README_zh.md)

Biến một chiếc điện thoại Android cũ thành **dongle Android Auto không dây** cho bất kỳ màn hình (head unit) ô tô nào vốn đã hỗ trợ Android Auto có dây.

> ⚠️ Ứng dụng đang trong giai đoạn thử nghiệm. Khả năng tương thích và tự động kết nối lại phụ thuộc nhiều vào cặp điện thoại và màn hình cụ thể của bạn.

## Ảnh chụp màn hình

[![Video hướng dẫn AA Phone Dongle](screenshots/aadongle_demo_vi_poster.webp)](screenshots/aadongle_demo_vi.mp4)

*Video hướng dẫn — từ cấp quyền, ghép đôi Bluetooth đến khi chiếu lên màn hình xe. Bấm vào ảnh để xem.*

## Cách hoạt động

```text
Điện thoại chính               Điện thoại cũ                   Màn hình ô tô
Android Auto          <-->    AA Phone Dongle          <-->    Android Auto có dây
                    Bluetooth + Wi-Fi                   USB
```

1. **Điện thoại cũ** luôn cắm vào cổng USB dữ liệu của xe và chạy AA Phone Dongle.
2. **Điện thoại chính** kết nối không dây tới nó và chạy phiên Android Auto thật — dẫn đường, nhạc và các ứng dụng được hỗ trợ.
3. **Bluetooth** thiết lập kết nối và tự động trao đổi thông tin hotspot Wi-Fi; **Wi-Fi** truyền luồng Android Auto; dongle chuyển tiếp luồng đó qua **USB** tới màn hình ô tô.

Chỉ cài AA Phone Dongle **trên điện thoại cũ**. Ứng dụng không thể thêm Android Auto cho màn hình vốn không hỗ trợ Android Auto có dây, và không hỗ trợ Apple CarPlay.

## Tính năng

- Cầu nối Android Auto không dây dựng từ một điện thoại Android cũ.
- Tự động ghép đôi Bluetooth và trao đổi thông tin đăng nhập Wi-Fi.
- Trạng thái kết nối trực tiếp: tên điện thoại đang kết nối (khi có) và hoạt động truyền dữ liệu gần đây.
- Hiển thị tên hotspot (SSID) hiện tại (không cần mật khẩu hay mã QR — thông tin được truyền qua Bluetooth).
- Tùy chọn **tự khởi động khi cắm USB**.
- Một chạm **Dừng dongle** / **Bật dongle**.
- **Tinh chỉnh hình ảnh** (fps, chu kỳ keyframe, độ phân giải tối đa) kèm đồng hồ đo độ trễ codec trực tiếp.
- **Tinh chỉnh âm thanh** cho nhạc — EQ bass/treble và nén tăng độ to, không tốn thêm băng thông.
- **Overlay bong bóng tốc độ** lấy dữ liệu từ HUD (VietMap hoặc GOFA), kèm cảnh báo khi vượt tốc độ (bíp, hoặc đọc bằng giọng nói qua app đồng hành **AADongle Audio**).
- **Chạy mọi app Android Auto đang phát triển** — hiển thị mọi app viết cho Android Auto, kể cả app đang phát triển, mà không cần đưa lên Google Play hay Internal Testing.
- **Giả lập xe luôn đỗ** để dùng app khi xe đang chạy (tắt một tính năng an toàn).
- Giao diện tiếng Anh, tiếng Việt và tiếng Trung giản thể, hiển thị phiên bản ứng dụng ở tiêu đề.

## Yêu cầu

| Thành phần | Yêu cầu |
| --- | --- |
| **Điện thoại làm dongle** | Android 8.0 trở lên (khuyến nghị Android 11+), Bluetooth, hỗ trợ phát hotspot Wi-Fi nội bộ, hỗ trợ USB accessory |
| **Điện thoại chính** | Hỗ trợ Android Auto không dây, đã thiết lập Android Auto |
| **Màn hình ô tô** | Android Auto có dây hoạt động, kết nối qua cổng USB dữ liệu |
| **Cáp USB** | Cáp hỗ trợ **truyền dữ liệu** (không phải loại chỉ sạc) |

> Phiên bản cài tối thiểu là **Android 8.0** (API 26), nhưng **khuyến nghị Android 11+**: trên Android 8–10 không có tính năng tự reset USB giữa các phiên (ADB nhúng / gỡ lỗi không dây), nên bạn phải cắm lại USB thủ công. Đã thử nghiệm: điện thoại dongle **Pixel 2 (Android 11)** — ổn định nhất — và **LG V20 (Android 9)** chạy được nhưng **kém ổn định hơn**, với điện thoại chính Pixel 8a. Đây không phải chứng nhận tương thích rộng rãi.

## Thiết lập lần đầu

### 1. Chuẩn bị hai điện thoại

1. Cài APK AA Phone Dongle lên **điện thoại cũ**.
2. Trên **điện thoại chính**, hoàn tất thiết lập Android Auto và bật Android Auto không dây nếu có tùy chọn này.
3. Bật Bluetooth và Wi-Fi trên cả hai điện thoại.
4. Giữ dữ liệu di động khả dụng trên **điện thoại chính** cho dẫn đường và nhạc trực tuyến — hotspot của dongle chỉ là mạng nội bộ, không có internet.

**Trên điện thoại chính, giữ Android Auto bật** — máy này chạy phiên chiếu.

### 2. Bật gỡ lỗi không dây (ADB) trên điện thoại dongle — khuyến nghị

Dongle ghép đôi với dịch vụ gỡ lỗi không dây của **chính điện thoại** để chạy một vài thao tác đặc quyền dưới quyền shell: **reset USB của màn hình giữa các phiên** (để Android Auto khởi động lại sạch sẽ) và **tắt Android Auto của chính điện thoại dongle**. Không cần Shizuku, không cần root.

Đây là **khuyến nghị nhưng không bắt buộc**. Nếu bỏ qua, hãy tắt tùy chọn ADB trong ứng dụng (khi đó nó chạy ở chế độ "không ADB") và tự cắm lại USB / khởi động lại màn hình giữa các phiên. Khi có ADB, các bước này diễn ra tự động.

Ghép đôi ngay từ chính điện thoại:

1. Trên điện thoại dongle, bật **Tùy chọn nhà phát triển** (Cài đặt → Giới thiệu điện thoại → nhấn **Số hiệu bản dựng (Build number)** 7 lần).
2. Kết nối điện thoại dongle vào **Wi-Fi** — gỡ lỗi không dây cần có kết nối Wi-Fi đang hoạt động mới bật được.
3. Cài đặt → Hệ thống → Tùy chọn nhà phát triển → bật **Gỡ lỗi không dây (Wireless debugging)**.
4. Trong **Hướng dẫn thiết lập** của AA Phone Dongle, tại bước **ADB (gỡ lỗi không dây)**, nhấn **Ghép đôi (Pair)**. Ứng dụng hiện thông báo *"Pair ADB for the dongle"* kèm ô nhập mã.
5. Quay lại **Gỡ lỗi không dây**, chọn **Ghép nối thiết bị bằng mã ghép nối (Pair device with pairing code)**. Android hiện một **mã 6 chữ số**.
6. Nhập mã đó vào thông báo của dongle. Khi báo **Đã ghép đôi (Paired)**, ứng dụng tự kết nối ADB.
7. Nếu sau đó bước này báo *"Đã ghép nhưng chưa kết nối"*, hãy đảm bảo Wi-Fi đang bật và **Gỡ lỗi không dây** đang bật, rồi nhấn **Kết nối lại (Reconnect)** (hoặc **Connect ADB** ở màn hình chính).

> **Cách khác — ghép đôi từ máy tính:** bật USB debugging, cắm điện thoại dongle vào máy tính và chạy lệnh `adb` mà ứng dụng hiển thị dưới bước ADB. Chỉ cần ghép đôi một lần; sau đó ứng dụng tự kết nối lại qua Wi-Fi.

Khi ADB đã kết nối, ứng dụng có thể tự tắt Android Auto của chính điện thoại dongle (bước **Android Auto off** cho một nút bấm một chạm). Không có ADB thì tự tắt thủ công: Cài đặt Android → Ứng dụng → Android Auto → **Tắt (Disable)** (tên menu thay đổi theo máy; chỉ đóng ứng dụng không tắt được nó).

### 3. Cấp quyền

1. Mở AA Phone Dongle và vào **Hướng dẫn thiết lập**.
2. Nhấn **Cấp quyền** và cho phép từng yêu cầu (thiết bị ở gần, Bluetooth, Wi-Fi/vị trí, thông báo — bộ quyền cụ thể tùy phiên bản Android).
3. Cho phép chạy nền nếu cài đặt pin của máy hạn chế ứng dụng.

### 4. Kết nối hai điện thoại qua Bluetooth — làm trước, bắt buộc

> **Điện thoại chính phải được ghép đôi *và đang kết nối* với điện thoại dongle qua Bluetooth trước khi tiếp tục.** Chỉ bật Bluetooth là chưa đủ, và việc ghép đôi với xe **không** thay thế bước này.

1. Trên điện thoại dongle, nhấn **Ghép đôi Bluetooth** ở màn hình chính và chấp nhận yêu cầu hiển thị.
2. Trên **điện thoại chính**, mở cài đặt Bluetooth, tìm thiết bị, chọn **tên Bluetooth của điện thoại dongle**.
3. Xác nhận mã ghép đôi trên cả hai máy. Nếu đã ghép đôi rồi, chỉ cần chọn điện thoại dongle trong danh sách đã lưu để kết nối lại.
4. Đảm bảo hai điện thoại đã thực sự **kết nối** trước khi chuyển sang kết nối với xe.
5. Quay lại hướng dẫn thiết lập, chọn có bật **Tự khởi động khi cắm USB** hay không, rồi nhấn **Hoàn tất và bật dongle**.

### 5. Kết nối với xe

1. Cắm điện thoại dongle vào **cổng USB Android Auto có dây** của màn hình bằng cáp dữ liệu.
2. Nếu Android hỏi mở ứng dụng nào hoặc xin quyền truy cập USB accessory, chọn AA Phone Dongle và cho phép.
3. Nếu dongle đang dừng, nhấn **Bật dongle**.
4. Chấp nhận các thông báo thiết lập Android Auto trên điện thoại chính hoặc màn hình.
5. Chờ Android Auto hiện trên màn hình. Ứng dụng hiển thị **Đang kết nối tới [tên điện thoại]** khi biết tên, và **Đang truyền dữ liệu** khi có lưu lượng.

Bình thường bạn không cần tự vào hotspot — thông tin được trao đổi qua Bluetooth. Android tự chọn SSID, mật khẩu và băng tần, và SSID có thể đổi giữa các phiên.

## Dùng hằng ngày

- Khi bật tự khởi động theo USB, chỉ cần cắm dongle vào xe và giữ Bluetooth/Wi-Fi bật trên điện thoại chính. Quyền và việc chạy nền vẫn phải khả dụng.
- Nhấn **Dừng dongle** để kết thúc phiên, rồi **Bật dongle** để chạy lại.
- Nếu màn hình không kết nối lại hoặc ứng dụng yêu cầu cắm lại USB, hãy rút và cắm lại cáp — ứng dụng không thể ép reset USB vật lý.
- **Đang truyền dữ liệu** nghĩa là có lưu lượng relay gần đây; nó không tự nó khẳng định màn hình đang hiển thị đúng.

## Hotspot thủ công (tùy chọn, cho 5 GHz / tên cố định)

Bình thường dongle tự bật hotspot, nhưng trên Android hotspot đó thường là **2.4 GHz** và SSID có thể đổi giữa các phiên. Để video mượt hơn, bạn có thể tự phát **hotspot 5 GHz** của mình. Bật **Hotspot thủ công** trong thẻ **"Kết nối"**:

1. Nhấn **SSID / mật khẩu hotspot** và nhập tên (SSID) cùng mật khẩu **ít nhất 8 ký tự**, rồi lưu.
2. Mở **Cài đặt → Điểm phát sóng (Hotspot)** của điện thoại và bật nó với **đúng tên và mật khẩu đó**. Chọn **băng tần 5 GHz** ở đó nếu máy bạn có.
3. Cài đặt áp dụng ở **phiên kế tiếp** — dongle chờ hotspot thủ công của bạn và kết nối điện thoại chính vào đó.

Tắt **Hotspot thủ công** để quay lại hotspot tự động.

> Vì sao cần thủ công: trên một số phiên bản Android, ứng dụng không thể tự bật hotspot với SSID tùy chọn hay ép 5 GHz, nên bạn tự tạo hotspot và dongle sẽ dùng nó.

## Tinh chỉnh hình ảnh & âm thanh

### Cài đặt hình ảnh

Mở mục **Cài đặt hình ảnh**. Thay đổi áp dụng ở **phiên kết nối kế tiếp**.

- **Khung hình/giây (fps)** — 30 (mặc định) hoặc 60. 60 mượt hơn nhưng nặng hơn nhiều; chỉ chọn trên điện thoại dongle mạnh.
- **Chu kỳ keyframe** — 1 / 2 (mặc định) / 4 giây. Ngắn thì phục hồi lỗi nhanh hơn; dài thì nét hơn.
- **Độ phân giải tối đa** — Tự động (theo màn hình) / 720p / 1080p. Hạ xuống để nhẹ tải trên máy yếu.
- **Độ trễ codec** — đồng hồ đo p50/p95 chỉ đọc, trực tiếp. p95 dưới ~33 ms nghĩa là máy theo kịp 30 fps. Chỉ hiện khi đang chạy phiên.

### Cài đặt âm thanh

Mở mục **Cài đặt âm thanh**. Phần này chỉ ảnh hưởng **nhạc/đa phương tiện** (giọng nói và âm hệ thống giữ nguyên) và không tốn thêm băng thông. Thay đổi áp dụng ngay.

- **Bass / Treble** — tăng giảm dải, −12…+12 dB. Tăng quá nhiều có thể méo tiếng; nên giữ vừa phải.
- **Tăng độ to (nén)** — Tắt / Thấp / Trung bình / Cao. Nén dải động để tăng độ to cảm nhận kèm bảo vệ chống méo. Mức cao hơn = to và đầy hơn nhưng "phập phồng" nhiều hơn.

## Overlay bong bóng tốc độ (HUD)

Dongle tích hợp HUD của **GOFA** và **VietMap**: vẽ bong bóng tốc độ lên màn hình chiếu, hiển thị tốc độ hiện tại, giới hạn tốc độ và cảnh báo camera, kèm **cảnh báo khi vượt quá giới hạn tốc độ**. Thiết lập trong mục **"Cài đặt overlay"**.

![Bong bóng tốc độ hiển thị đè lên video chiếu, hiện giới hạn tốc độ và tốc độ hiện tại](screenshots/speed-bubble.webp)

> **Cảnh báo vượt tốc bằng giọng nói:** để nghe thông báo bằng **giọng nói** (không chỉ tiếng bíp), hãy cài thêm ứng dụng đồng hành **AADongle Audio** trên **điện thoại chính**, **mở nó lên và để chạy nền**. Khi bạn vượt quá giới hạn tốc độ, app sẽ đọc lời cảnh báo (âm thanh đi qua điện thoại chính nên phát ra loa xe cùng luồng Android Auto). Nếu không cài / không mở app này, sẽ không có cảnh báo bằng giọng nói.

Ngoài HUD của Vietmap và GOFA, bạn cũng có thể dùng **HUD của Waze Mod** trên điện thoại chính làm nguồn dữ liệu cho bong bóng tốc độ — xem [Hướng dẫn kết nối WazeMod HUD](wazemod-hud_vi.md).

## Chạy app đang phát triển

Hiển thị **mọi app viết cho Android Auto, kể cả app đang phát triển** — không cần đưa lên Google Play hay Internal Testing trước. Tiện để thử app Android Auto của chính bạn trên màn hình xe thật.

## Giả lập xe luôn đỗ

Báo trạng thái không hạn chế/đang đỗ cho điện thoại, gỡ các hạn chế khi lái của Android Auto, nên các ứng dụng như YouTube gốc vẫn phát khi xe đang chạy. ⚠️ **Không dùng khi đang lái** — nó tắt một tính năng an toàn. Áp dụng ngay và lựa chọn được **ghi nhớ cho các lần sau**.

![YouTube gốc đang phát trên màn hình xe khi xe di chuyển, với "Giả lập xe luôn đỗ" đang bật](screenshots/youtube-always-parked.webp)

## Relay nguyên bản

**Relay nguyên bản** trong thẻ **Kết nối** là chế độ so sánh, chuyển nguyên byte luồng Android Auto giữa điện thoại và màn hình. Khi bật, **tất cả các cài đặt nâng cao sẽ không được áp dụng** — không mã hóa lại video, không EQ/tăng độ to âm thanh, và không overlay (bong bóng tốc độ). Chế độ này không được lưu và áp dụng ở phiên kế tiếp.

## Hạn chế hiện tại

- **Kết nối lại USB có thể chập chờn**, nhất là sau khi Dừng/Bật, rút cắm lại, hoặc bắt tay (handshake) đầu phiên chậm. Một số màn hình khởi động lại USB trong lúc hai máy còn đang kết nối.
- **Khả năng phục hồi USB hạn chế** — ứng dụng có thể thử lại phiên giao thức nhưng không thể ép màn hình nhận một kết nối vật lý mới. Có thể cần cắm lại cáp thủ công.
- **Cài đặt hotspot do hệ thống quản lý** — không đảm bảo SSID cố định hay băng tần Wi-Fi cụ thể, và một số ROM chặn truy cập thông tin mạng hotspot, có thể làm hỏng kết nối.
- **Ngắt kết nối đột ngột có thể khiến âm thanh bị kẹt hoặc rè** trên một số màn hình. Việc xử lý tắt đã cải thiện điều này nhưng chưa kiểm chứng trên mọi màn hình hay tình huống buộc dừng (force-stop).
- **Chỉ một phiên chiếu hoạt động** — không hỗ trợ chuyển mượt giữa nhiều điện thoại.
- Hạn chế chạy nền, nguồn điện, nhiệt độ và điều kiện sóng đều ảnh hưởng độ ổn định. Phiên dài và tương thích thiết bị rộng vẫn cần kiểm thử thêm.

## Khắc phục sự cố

| Triệu chứng | Thử cách sau |
| --- | --- |
| Màn hình không nhận dongle | Xác nhận Android Auto có dây hoạt động trên cổng USB đó, thử cáp dữ liệu khác, và chấp nhận quyền USB accessory. |
| Đã ghép Bluetooth nhưng không chiếu được | Kiểm tra Android Auto trên điện thoại chính, giữ Bluetooth/Wi-Fi bật, và đảm bảo đã cấp đủ quyền cho dongle. Nếu vẫn lỗi, hủy ghép đôi hai máy trên **cả hai** thiết bị rồi ghép đôi và kết nối lại. |
| Hai máy kết nối nhưng màn hình vẫn trống | Dừng dongle, cắm lại USB rồi bật lại. Báo cáo nếu lặp lại. |
| Màn hình liên tục kết nối lại lúc khởi động | Ghi lại trình tự và trạng thái — tương thích khởi động/kết nối lại là hạn chế đã biết. |
| Âm thanh kẹt hoặc rè sau khi ngắt | Nhấn **Dừng dongle**; nếu màn hình vẫn kẹt, rút USB trước khi bắt đầu phiên mới. |
| Tự khởi động không chạy | Mở ứng dụng, kiểm tra cài đặt tự khởi động theo USB, quyền và hạn chế chạy nền, rồi cắm lại USB. |
| ADB không ghép/kết nối được | Bật Wi-Fi và **Gỡ lỗi không dây**, mở lại bước ADB rồi nhấn **Ghép đôi**/**Kết nối lại**. Giữ hộp thoại "Pair device with pairing code" mở trong lúc nhập mã. |
| Bong bóng tốc độ không hiện | Kiểm tra đã **Bật HUD**, đã ghim thiết bị và đúng persona (VietMap/GOFA); mở ứng dụng dẫn đường để board kết nối trước nếu cần. |

Khi báo lỗi, hãy kèm: **model và phiên bản Android của cả hai điện thoại**, **model màn hình ô tô**, **phiên bản/kiểu bản dựng ứng dụng**, và **các bước chính xác** gây ra lỗi. Ghi rõ Android Auto có bị buộc dừng hay USB có bị rút không. Hãy xóa thông tin cá nhân và thông tin Wi-Fi khỏi mọi log bạn chia sẻ.

## Từ chối trách nhiệm

Đây là một dự án độc lập, không chính thức. Ứng dụng **không liên quan đến, không được chứng thực hay tài trợ bởi Google, VietMap hoặc GOFA**, và không quảng cáo hay quảng bá cho họ. Android Auto là thương hiệu của Google LLC; VietMap và GOFA là tên của các chủ sở hữu tương ứng. Các tên này chỉ dùng để mô tả khả năng tương thích.

---

Thực hiện bởi [@thucngv](https://github.com/thucngv) tại Hà Nội
