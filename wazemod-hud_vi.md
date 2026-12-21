# Dùng HUD của Waze Mod làm nguồn bong bóng tốc độ

[⬅ Quay lại README](README_vi.md)

Ngoài HUD của VietMap/GOFA, bạn có thể dùng chính **Waze Mod** trên điện thoại chính làm nguồn dữ liệu cho **bong bóng tốc độ**. Waze Mod có sẵn một HUD và có thể gửi dữ liệu HUD (tốc độ hiện tại, giới hạn tốc độ, camera…) tới một thiết bị khác — ở đây ta trỏ thiết bị đó về **chính điện thoại dongle** (ví dụ Pixel 2). Dongle nhận dữ liệu này và vẽ bong bóng tốc độ lên màn hình chiếu.

> **Yêu cầu:** cài **Waze Mod** trên điện thoại chính, và dongle (ví dụ Pixel 2) đã **ghép đôi Bluetooth** với điện thoại chính (bước ghép đôi Bluetooth ở [README](README_vi.md#4-k%E1%BA%BFt-n%E1%BB%91i-hai-%C4%91i%E1%BB%87n-tho%E1%BA%A1i-qua-bluetooth--l%C3%A0m-tr%C6%B0%E1%BB%9Bc-b%E1%BA%AFt-bu%E1%BB%99c)). Trên dongle, bật **HUD** trong mục **Cài đặt overlay** của AA Phone Dongle để dongle sẵn sàng nhận dữ liệu HUD.

## Các bước

### 1. Mở cài đặt Waze Mod

Trong Waze Mod, vào **Cài đặt**, rồi chọn **Cài đặt Mod** ở trên cùng.

![Màn hình Cài đặt của Waze Mod, mục "Cài đặt Mod" ở trên cùng](screenshots/wazemod-1-settings.webp)

### 2. Mở "Kết nối với thiết bị"

Trong **Cài đặt Waze Mod**, chọn mục **Kết nối với thiết bị**.

![Menu Cài đặt Waze Mod với mục "Kết nối với thiết bị"](screenshots/wazemod-2-menu.webp)

### 3. Chọn HUD WazeMod và thiết bị

Ở màn hình **Kết nối với thiết bị**:

1. Chọn chế độ **HUD WazeMod** (ở trên cùng, không chọn Wi-Fi hay USB Serial).
2. Để **Transport** ở **Tự động**.
3. Bật **Bật HUD WazeMod**.
4. Nhấn **Chọn thiết bị**.

![Màn hình Kết nối với thiết bị: HUD WazeMod, Transport Tự động, Chọn thiết bị Pixel 2](screenshots/wazemod-3-connect.webp)

### 4. Chọn chính điện thoại dongle

Trong danh sách thiết bị, chọn **chính điện thoại dongle** (ví dụ **Pixel 2**) — máy đang cắm vào xe và chạy AA Phone Dongle.

![Màn hình Chọn thiết bị HUD, chọn Pixel 2 làm thiết bị HUD](screenshots/wazemod-4-pick-device.webp)

Khi trạng thái báo đã kết nối, Waze Mod bắt đầu gửi dữ liệu HUD tới dongle, và **bong bóng tốc độ** sẽ xuất hiện trên màn hình chiếu khi đang dẫn đường.

## Khắc phục sự cố

- **Báo "Mất kết nối" / tự thử lại:** kiểm tra dongle và điện thoại chính đã **ghép đôi và đang kết nối Bluetooth**, hai máy ở gần nhau, và đã **bật HUD** trong AA Phone Dongle. Nhấn **Kết nối lại**.
- **Bong bóng không hiện:** đảm bảo trong AA Phone Dongle đã **Bật HUD** (mục Cài đặt overlay) và đang có một phiên chiếu chạy; đang dẫn đường trong Waze Mod để có dữ liệu tốc độ.
- **Không thấy dongle trong danh sách:** mở lại danh sách thiết bị đã ghép đôi, hoặc ghép đôi lại Bluetooth giữa hai máy.
