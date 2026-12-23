# KIỂM TRA TOOL (VideoStarTool)

## 0. Build
- macOS/Linux/WSL có Theos: đứng trong thư mục source, chạy `make clean && make`.
- Hoặc dùng CI `.github/workflows/main.yml` (GitHub Actions macos-15) → tải artifact `ZZZZZZVideoStarTool.dylib`.

## 1. Cài & bật app
1. Inject dylib vào IPA VideoStar (TrollFools / Sideloadly / injector bạn dùng) hoặc copy vào `/Library/MobileSubstrate/DynamicLibraries/` nếu jailbreak.
2. Mở VideoStar → phải thấy splash + nút nổi góc trái.
3. Bấm nút nổi → sheet Key hiện ra (lần đầu).
4. Bấm **"Dùng Offline"** → menu mở được, không cần mạng, không cần Key.
5. Đóng/mở lại app → vẫn offline (đã lưu trong NSUserDefaults).
6. Muốn tắt offline: menu → CÀI ĐẶT → toggle "Offline (không cần Key)".

## 2. Không văng khi khởi động
- Mở app 3 lần liên tiếp, vào/thoát background vài lần → không văng.
- Nếu văng: Settings → Privacy & Security → Analytics & Improvements → Analytics Data → tìm `Video Star-...ips`, gửi phần stack trace có frame `ZZZZZZVideoStarTool`.

## 3. Chức năng trong menu
Test trong 1 project có ít nhất 3 phân cảnh:
1. **Auto nhập ảnh vào các lớp** – mở editor, chọn ảnh, các lớp được điền ảnh.
2. **Hiển thị code gần nhất** – quét 1 code, bấm ngay → đúng code đó; chạy batch nhiều code → hiện code cuối cùng nhập thật (không phải placeholder).
3. **Auto chia beat** – mở Review, chọn độ nhạy → chia đoạn theo beat.
4. **Auto nhập code + ảnh phân cảnh** – chọn nhiều QR, chạy qua nhiều phân cảnh.
5. **Auto nhập edit wall** – như trên với wall.
6. **Kho gói Preset**:
   - Tạo gói từ QR.
   - Bấm **Quét lớp** → mỗi code dừng lại: tự thêm ảnh/OVL/chữ/3D vào editor rồi bấm **Ghi & Tiếp**.
   - Mở lại gói → các entry OVL/text/3D đã được record.
   - Chạy gói → OVL/chữ/3D được áp lại đúng code, đúng lớp.
7. **Auto Bóng Cube / Viền / Shake** – tạo gói mini từ QR rồi chạy.

## 4. Các bug đã fix – cần xác nhận
- **Ảnh bị đơn sắc khi nhập nhanh**: nhập 10–20 ảnh liên tục vào các lớp → ảnh phải hiển thị đúng màu, không phải khối màu đơn sắc.
- **OVL ảnh bị stretch**: OVL không cùng tỉ lệ canvas → không bị kéo giãn (có viền trong suốt đúng tỉ lệ).
- **OVL video bị stretch**: lần chạy đầu có thể lâu (đang export bản fit); lần 2 phải nhanh vì dùng cache `fit_*.mov` trong `VideoStarTool_Packs/ovls`.
- **Code gần nhất báo sai**: quét code A, xem → A; quét code B, xem → B (không phải A).

## 5. Dữ liệu trên máy
```
Documents/
├── VideoStarTool_Packs/
│   ├── packs.json
│   ├── ovls/            (OVL gốc + bản fit video)
│   ├── qr_thumbs/
│   └── qr_preset_cache_v2/
├── VideoStarTool_CachedLastQR.png
└── VideoStarTool_CachedLastQR.plist
```
- Xoá `qr_preset_cache_v2/` nếu preset bị lỗi sau khi VideoStar update.
