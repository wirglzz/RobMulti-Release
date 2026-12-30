# RobMulti

A Windows desktop app for running up to 6 Roblox sessions at the same time, each signed in to a different account.

![platform](https://img.shields.io/badge/platform-Windows%2010%2F11%20(x64)-blue) ![status](https://img.shields.io/badge/status-experimental-orange)

## Features

- Open up to **6 Roblox Player windows** at once, each one signed in to a different account.
- Each session runs in its **own isolated Windows user profile**, created and deleted automatically. Your main Roblox account and its saved login are never touched.
- RobMulti does not read, store, or transmit any password or cookie. Each session is a clean, blank sign-in.
- **RobMulti-Setting**: FPS cap, graphics quality, volume, camera, movement and mouse sensitivity, applied to new sessions.
- **RobUI**: theme, accent color, font and language (English / Vietnamese), all stored locally.
- In-memory console log only — nothing is written to disk when you close the app.
- Floating windows that shrink back down automatically; a warning appears before maximizing/fullscreen, since that tends to cause lag with several sessions running together.

## Requirements

- Windows 10 or 11, 64-bit.
- The official Roblox Player already installed.
- Administrator rights (needed to create and remove the temporary Windows profiles).

## Download

Grab the latest build from the [Releases](../../releases) page:

- `RobMulti.exe` — standalone build.
- `RobMulti-Portable.zip` — same app, with its settings folder next to the executable so you can carry it on a USB drive or move it between folders without losing your preferences.
- `RobMulti-source.zip` — the C# source, if you'd rather read or build it yourself.

## Running it

1. Extract the files you downloaded.
2. Run `RobMulti.exe` and accept the Administrator prompt.
3. Press **Execute** to open a new, blank Roblox sign-in window.
4. Log in or create an account, then join a game as usual.
5. Closing a session's window signs it out and removes its temporary profile.

### About the Windows security warning

This build isn't code-signed, so Windows SmartScreen will show an "Unknown publisher" warning the first time you run it. This is normal for any small, independently built Windows app — it isn't specific to RobMulti. Click **More info → Run anyway** to continue. If you don't trust a random binary (which is a reasonable instinct!), the source code is included so you — or anyone — can read it and build your own copy.

## Limitations and disclaimer

- Running multiple Roblox clients this way is **not an officially supported** Roblox feature. A future Roblox update may stop it from working.
- Using multiple accounts may be against Roblox's Terms of Service — that's between you and Roblox, and this tool doesn't change that.
- This project is provided as-is, with no warranty. Test with a secondary account first.

## License

Add the license you want this project to use here (for example, MIT) before publishing.

---

# RobMulti (Tiếng Việt)

Ứng dụng desktop cho Windows, cho phép chạy cùng lúc tối đa 6 phiên Roblox, mỗi phiên đăng nhập một tài khoản khác nhau.

## Tính năng

- Mở tối đa **6 cửa sổ Roblox Player** cùng lúc, mỗi cửa sổ đăng nhập một acc khác nhau.
- Mỗi phiên chạy trong **một Windows profile riêng biệt**, được tạo và xoá tự động. Acc Roblox chính và phiên đăng nhập đã lưu của bạn không hề bị đụng tới.
- RobMulti không đọc, không lưu, không gửi đi bất kỳ mật khẩu hay cookie nào. Mỗi phiên là một lượt đăng nhập hoàn toàn mới, sạch.
- **RobMulti-Setting**: giới hạn FPS, chất lượng đồ hoạ, âm lượng, camera, di chuyển và độ nhạy chuột, áp dụng cho các phiên mới.
- **RobUI**: chủ đề, màu nhấn, phông chữ và ngôn ngữ (Anh / Việt), tất cả lưu trên máy.
- Console/log chỉ tồn tại trong bộ nhớ — không ghi gì xuống đĩa khi tắt app.
- Cửa sổ nổi tự thu nhỏ lại; sẽ cảnh báo trước khi phóng to/toàn màn hình vì dễ gây lag khi chạy nhiều phiên cùng lúc.

## Yêu cầu

- Windows 10 hoặc 11, bản 64-bit.
- Đã cài sẵn Roblox Player chính thức.
- Quyền Administrator (để tạo và xoá các Windows profile tạm).

## Tải về

Vào mục [Releases](../../releases) để lấy bản mới nhất:

- `RobMulti.exe` — bản chạy độc lập.
- `RobMulti-Portable.zip` — cùng một app, nhưng thư mục cài đặt nằm cạnh file exe, mang theo bằng USB hoặc đổi chỗ thư mục mà không mất cấu hình.
- `RobMulti-source.zip` — mã nguồn C#, nếu bạn muốn tự đọc hoặc tự build.

## Cách chạy

1. Giải nén các file đã tải.
2. Mở `RobMulti.exe` và chấp nhận yêu cầu Administrator.
3. Bấm **Execute** để mở một cửa sổ Roblox mới, chưa đăng nhập.
4. Đăng nhập hoặc tạo acc, rồi vào game như bình thường.
5. Đóng cửa sổ của một phiên sẽ tự đăng xuất và xoá profile tạm của phiên đó.

### Về cảnh báo bảo mật của Windows

Bản build này chưa có chữ ký số, nên Windows SmartScreen sẽ hiện cảnh báo "Unknown publisher" ở lần chạy đầu tiên. Đây là chuyện bình thường với mọi app Windows nhỏ do cá nhân tự build, không phải riêng RobMulti. Bấm **More info → Run anyway** để tiếp tục. Nếu bạn không yên tâm với một file lạ (một bản năng hợp lý!), mã nguồn đã có sẵn để bạn — hoặc bất kỳ ai — tự đọc và tự build bản của riêng mình.

## Hạn chế và miễn trừ trách nhiệm

- Việc chạy nhiều Roblox client kiểu này **không phải tính năng được Roblox hỗ trợ chính thức**. Một bản cập nhật Roblox trong tương lai có thể khiến nó ngừng hoạt động.
- Dùng nhiều acc có thể vi phạm Điều khoản dịch vụ của Roblox — đó là việc giữa bạn và Roblox, công cụ này không thay đổi điều đó.
- Dự án được cung cấp nguyên trạng, không bảo hành. Hãy thử với acc phụ trước.

## Giấy phép

Thêm giấy phép bạn muốn dùng cho dự án này ở đây (ví dụ: MIT) trước khi đăng công khai.
