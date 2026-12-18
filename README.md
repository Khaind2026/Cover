# Flip6 CoverMain (Root + LSPosed) — Galaxy Z Flip 6 (One UI 6.1.1)

Dự án Android Studio (Kotlin) tích hợp **cả 3 tính năng** dành cho Galaxy Z Flip 6 đã root (màn hình chính hư):

1. **Cover Screen như Main Screen** (`CoverOverlayService` + `CoverNotificationListener`):
   - Thanh trạng thái mỏng (giờ, pin, số thông báo) gắn động lên màn Cover (720×748) qua `DisplayManager`.
   - Bảng Quick Panel kéo xuống (Home, Back, nhảy nhanh sang Main Ảo, xem trước thông báo).
   - Quick Tasks đọc từ `dumpsys activity recents` và mở thẳng mọi app lên màn Cover bằng `am start --display <coverDisplayId>`.
2. **Màn Main Ảo (`MirrorView` — `Display 0`)**:
   - Chụp thẳng màn chính bằng `su -c screencap -p -d <physicalDisplayId>` (không cần `MediaProjection`).
   - Map chạm/vuốt từ màn Cover về tọa độ gốc của màn chính (1080×2640) rồi bắn `su -c input -d 0 tap/swipe` — bấm xuyên được cả hộp thoại bảo mật **Cho phép gỡ lỗi USB**.
3. **LSPosed Module (`UsbDebugCoverHook`) + ADB Tools**:
   - Hook `com.android.systemui.usb.UsbDebuggingActivity` để tự động chuyển hộp thoại xác nhận gỡ lỗi USB gốc sang màn hình Cover.
   - Kèm nút bật **USB Debugging**, **Wireless ADB :5555**, **Tắt Auto Blocker**, và ô dán trực tiếp **`adbkey.pub`** của PC vào `/data/misc/adb/adb_keys` để bỏ qua popup hoàn toàn.

## Cách build & cài đặt

1. Giải nén thư mục `Flip6CoverMain` và mở bằng **Android Studio** (Gradle sync cần mạng).
2. Build APK: `Build → Build Bundle(s) / APK(s) → Build APK(s)` (hoặc `./gradlew assembleDebug`).
3. Cài APK lên Z Flip 6.
4. Cấp quyền **Root** trong Magisk / KernelSU / APatch khi mở app lần đầu.
5. Cấp quyền **Vẽ đè lên ứng dụng khác** (Overlay) và **Truy cập thông báo** (Notification Listener) cho `Flip6 CoverMain`.
6. **Kích hoạt module LSPosed** (nếu muốn chuyển thẳng popup gốc sang Cover):
   - Mở **LSPosed Manager → Modules → Flip6 CoverMain → Bật**.
   - Tick scope: **`android`** và **`com.android.systemui`**.
   - Khởi động lại System UI (hoặc reboot máy).

## Lưu ý cho Galaxy Z Flip 6 (One UI 6.1.1)

- Khi **gập kín máy**, hệ thống tắt nguồn màn chính (`Display 0`) nên `screencap` màn chính có thể trả về ảnh đen. Hãy mở hé/mở thẳng máy khi dùng tab **Main Ảo**.
- Để mở thẳng `Flip6 CoverMain` trên màn Cover, bật nó trong **Cài đặt → Tính năng nâng cao → Labs → Ứng dụng được phép trên màn hình ngoài** (hoặc **Good Lock → MultiStar**).
