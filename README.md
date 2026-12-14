# Link Badminton Club – Quản lý buổi cầu lông

Ứng dụng web (PWA) để quản lý sân, người chơi và số set cho buổi cầu lông.
Không cần máy chủ hay cơ sở dữ liệu: toàn bộ dữ liệu lưu trên trình duyệt của từng điện thoại.

## Cấu trúc thư mục

| File | Vai trò |
|------|---------|
| `index.html` | Toàn bộ giao diện và logic app |
| `manifest.json` | Thông tin để cài app lên màn hình chính |
| `sw.js` | Cho phép mở app khi mất mạng |
| `logo.png` | Logo hiển thị trong app |
| `icon-192.png`, `icon-512.png` | Icon khi cài lên điện thoại |

Không cần build. Netlify chỉ cần phục vụ các file tĩnh này.

## 1. Đưa code lên GitHub

**Cách A – dùng giao diện web (không cần cài gì):**
1. Vào github.com, đăng nhập, bấm **New** để tạo repository. Đặt tên, ví dụ `link-bc`. Chọn Private nếu không muốn công khai. Không tick "Add a README".
2. Trong repo vừa tạo, bấm **uploading an existing file**.
3. Kéo cả 6 file trong thư mục `cau-long` vào, bấm **Commit changes**.

**Cách B – dùng Git trên máy tính:**
```bash
cd cau-long
git init
git add .
git commit -m "Phiên bản đầu"
git branch -M main
git remote add origin https://github.com/TEN_BAN/link-bc.git
git push -u origin main
```
Lưu ý: GitHub không nhận mật khẩu khi push. Dùng Personal Access Token (GitHub → Settings → Developer settings → Tokens) hoặc GitHub CLI (`gh auth login`).

## 2. Đưa lên Netlify

1. Vào app.netlify.com, đăng nhập bằng GitHub.
2. Bấm **Add new project → Import an existing project → GitHub**.
3. Cấp quyền cho Netlify truy cập repo `link-bc` khi được hỏi, rồi chọn repo này.
4. Điền cấu hình:
   - **Build command:** để trống
   - **Publish directory:** `.` (dấu chấm)
5. Bấm **Deploy**. Sau vài chục giây Netlify cấp đường link dạng `https://ten-ban.netlify.app`.

Từ giờ, mỗi khi bạn push code mới lên GitHub, Netlify tự động cập nhật trang web.

## 3. Cài lên điện thoại

- **Android (Chrome):** mở link → menu ⋮ → **Cài đặt ứng dụng**.
- **iPhone (Safari):** mở link → nút chia sẻ → **Thêm vào Màn hình chính**.

## 4. Cập nhật code

1. Sửa file trong máy hoặc trên GitHub.
2. Push lên GitHub (hoặc upload lại file trên web).
3. Đợi Netlify deploy xong (xem tab **Deploys** trên Netlify).
4. Trên điện thoại: đóng app, mở lại 2 lần để nhận bản mới.

## Lưu ý quan trọng

- **Dữ liệu buổi chơi không nằm trong GitHub hay Netlify.** Nó nằm trên từng điện thoại. Hãy dùng **Xuất dữ liệu** ở tab Người chơi để sao lưu định kỳ.
- Khi cập nhật code, dữ liệu trên máy vẫn được giữ, không cần làm lại.
- Muốn xóa hết dữ liệu trên một máy: xóa app đã cài, hoặc xóa dữ liệu trang trong cài đặt trình duyệt (làm sau khi đã xuất dữ liệu).
