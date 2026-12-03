[README.md](https://github.com/user-attachments/files/35818676/README.md)
# Neftion

Neftion là công cụ gán phím (key remapper) cho macOS trên Apple Silicon. Ứng dụng ghi trực tiếp
`UserKeyMapping` xuống tầng IOHID của hệ thống nên phím được đổi **trước khi** macOS phiên dịch sự kiện:
độ trễ thực tế ~0 ms, không cần kext, không cài driver, không chạy tiến trình nền can thiệp sự kiện.

- Bundle ID: `com.neteko.neftion`
- Phiên bản: **1.0.0**
- Nền tảng: macOS 26.0 trở lên, Apple Silicon **M2 trở lên** (arm64)

Cam kết không thu thập thông tin người dùng

---

## Tính năng

| Tab | Chức năng |
|---|---|
| **Hàng F1–F12** | Chọn hàng phím F1–F12 dùng chức năng Media (độ sáng, âm lượng, Mission Control…) hay phím chuẩn F1–F12. Đồng bộ hai chiều với tuỳ chọn *Use F1, F2… as standard function keys* của macOS; đổi trong System Settings thì Neftion cập nhật ngay. |
| **Theo app** | Luật riêng cho từng ứng dụng: nhận diện theo bundle ID, đường dẫn, tiến trình Wine/CrossOver, cửa sổ game; cho phép đổi hàng F cho từng app và đảo ⌘ ⇄ ⌥ khi chơi game (phím cạnh Space thành Alt). Có ưu tiên luật và xem trước app đang chạy. |
| **Phím rời** | Quản lý bàn phím ngoài: nhận diện bàn phím Apple, bàn phím PC, receiver 2.4G…; cờ **ép phím PC** (đảo Alt ⇄ Win, cụm PC SysRq/ScrollLock/Pause) áp cho cả thiết bị khai báo nhầm là bàn phím Apple; cấu hình riêng theo từng thiết bị; ánh xạ Fn; tự nhận lại khi rút/cắm. |
| **Đổi phím** | Gán 1-1 phím nguồn → phím đích, phạm vi *mọi bàn phím / chỉ bàn phím rời / chỉ bàn phím trong máy*. Caps Lock có thể gán thành một tổ hợp phím (⌘W, ⌘C…). |
| **Vô hiệu hoá** | Tắt hẳn một phím ở tầng driver: sự kiện bị huỷ trước khi sinh ra, không còn key-repeat, không còn tiếng "tách". |

Ngoài ra:

- **Sao lưu / khôi phục** toàn bộ cấu hình ra JSON (định dạng v2, tương thích bản v1).
- **Khôi phục gốc** (emergency reset) trả mọi bàn phím về trạng thái nguyên bản của macOS, có thể kèm xoá toàn bộ luật.
- **Khởi động cùng máy** qua `SMAppService`, chạy dạng menu bar (`LSUIElement`), không chiếm Dock.
- Tự đồng bộ lại khi thiết bị **hotplug**, khi app chuyển foreground, khi macOS wake, khi đổi cấu hình hệ thống.

---

## Cơ chế hoạt động

1. Ứng dụng tạo `IOHIDEventSystemClient` và liệt kê các service bàn phím / consumer control.
2. Mỗi service được đọc baseline (`UserKeyMapping` hiện có) rồi ghi hợp nhất với luật của người dùng
   qua `IOHIDServiceClientSetProperty(kIOHIDUserKeyUsageMapKey, …)`.
3. Baseline được lưu theo **registry ID** và theo **boot session UUID**, nên khi app thoát hoặc máy reboot,
   cấu hình gốc được trả lại chính xác; dữ liệu phiên cũ của lần boot trước bị bỏ.
4. Khi rút/cắm thiết bị, `IOServiceAddMatchingNotification` báo sự kiện; app tạo **client HID mới cho mỗi lần quét**
   (client cũ chốt danh sách service tại thời điểm khởi tạo) và thử đồng bộ lại ở các mốc 100 / 500 / 1500 ms
   để bắt kịp thời điểm kernel công bố thiết bị.

`UserKeyMapping` là API không chính thức của IOHID (private framework). Cách tiếp cận này không cần
quyền Trợ năng cho phím bổ trợ và F-key, nhưng phụ thuộc hành vi của `IOHIDKeyboardFilter` trên từng bản macOS.

---

## Yêu cầu hệ thống

- macOS **26.0** trở lên.
- Apple Silicon **M2 / M3 / M4…** (arm64). Trên máy không đạt yêu cầu, app hiện cảnh báo và cho phép tiếp tục có ý thức.
- **Touch Bar không được hỗ trợ** (service Touch Bar/DFR bị loại khỏi danh sách thiết bị).

## Quyền cần cấp

| Quyền | Dùng cho | Ghi chú |
|---|---|---|
| **Giám sát đầu vào** (Input Monitoring) | Gán/đổi các phím chữ, số, ký tự, phím ISO (§±) | Phím bổ trợ (Shift, Caps Lock, Ctrl, Opt, Cmd, Fn), F1–F12, Esc, Enter, Space và phím media **không** cần quyền. |
| **Trợ năng** (Accessibility) | Gán Caps Lock thành **tổ hợp** nhiều phím | Không áp dụng trong ô mật khẩu (Secure Input). Gán Caps Lock thành một phím đơn thì không cần. |
| **Mục đăng nhập** (Login Items) | Khởi động cùng máy | Bật trong tab Hàng F1–F12 › Hệ thống & Sao lưu. |

---

## Cài đặt

1. Mở `Neftion.dmg`, kéo **Neftion** vào thư mục **Applications**.
2. Mở Neftion lần đầu. App chạy ở menu bar; bấm icon để mở cửa sổ cấu hình.
3. Cấp các quyền cần thiết khi app nhắc (Giám sát đầu vào / Trợ năng), rồi quay lại app.

Ứng dụng được ký **ad-hoc** và bật Hardened Runtime; nếu Gatekeeper chặn lần mở đầu, chuột phải vào app → **Open**.

## Build từ mã nguồn

Yêu cầu: Xcode 16+ (đường dẫn `/Applications/Xcode.app`), macOS 26 SDK, Apple Silicon.

```bash
./build.sh            # build Release + tạo Neftion.dmg + chạy bộ kiểm thử
./build.sh --no-test  # bỏ bước chạy kiểm thử
```

Kết quả:

- `build/Neftion.app` — app bundle
- `Neftion.dmg` — ảnh đĩa phân phối (layout Finder, nền, kéo-vào-Applications)
- `build/verify_neftion` — harness kiểm thử

## Cấu trúc dự án

```
Neftion/
├── App/
│   ├── NeftionApp.swift        # entry point, cảnh báo phần cứng, menu bar
│   ├── BridgingHeader.h
│   ├── Info.plist              # LSUIElement, min macOS 26.0
│   ├── Neftion.entitlements
│   ├── Core/
│   │   ├── HIDKeyRemapper.{h,mm}   # IOHID client, UserKeyMapping, hotplug, baseline
│   │   └── AppDetector.{h,mm}      # nhận diện app foreground, Wine/CrossOver, game
│   ├── Model/                  # AppState, KeyboardProfile, KeyCatalog, Brand…
│   ├── Views/                  # 5 tab cấu hình + menu bar + key capture
│   └── Resources/AppIcon.icns
├── Tests/verify_neftion.swift  # harness kiểm thử tích hợp
├── Neftion.xcodeproj/
├── build.sh                    # build + DMG + test
└── project.yml                 # cấu hình XcodeGen
```

## Kiểm thử

`Tests/verify_neftion.swift` chạy như một chương trình độc lập và kiểm tra:

- hằng số HID, nhận diện phần cứng M2+;
- logic hàng F kép, cổng Caps Lock đơn phím;
- gán 1-1, định tuyến consumer, đảo ⌘/⌥ theo game;
- trừ baseline an toàn, phát hiện xung đột modifier hệ thống;
- profile bàn phím ngoài, độ ưu tiên luật theo app;
- nhận diện app (Wine, Steam, bundle đặc biệt);
- mã hoá/giải mã cấu hình, tương thích v1, sao lưu v2;
- liệt kê IOHID trực tiếp, áp/khôi phục mapping an toàn, Caps Lock delay;
- vòng đời hotplug và các kiểm tra phím Caps Lock tổ hợp.

## Giới hạn đã biết

- Không hỗ trợ Touch Bar.
- `UserKeyMapping` là API riêng của Apple; bản macOS tương lai có thể thay đổi hành vi.
- Tổ hợp phím gán cho Caps Lock không hoạt động trong ô mật khẩu (Secure Input).
- Ứng dụng chỉ chạy arm64; không có bản Intel.

---

## Giấy phép

**Mã nguồn đóng (closed-source).** Bản quyền © 2026 Neteko. Bảo lưu mọi quyền.

Mã nguồn, tài nguyên và bản build trong gói này là tài sản riêng. Không được sao chép, chỉnh sửa,
phân phối lại, công bố công khai hoặc tạo sản phẩm phái sinh khi chưa có sự đồng ý bằng văn bản của
chủ sở hữu. Người dùng cuối được phép cài đặt và sử dụng ứng dụng đã build sẵn cho mục đích cá nhân.
