# 🎄 Noel 2026 – Trang đăng ký chọn team (Arup HCMC)

Trang web cho phép **nhiều người đăng ký cùng lúc** vào 15 đội (mỗi đội 5–10 người), xem danh sách cập nhật trực tiếp, chọn đội trưởng, rời/đổi đội và xuất CSV cho BTC.

## Kiến trúc

```
Người dùng (PC / điện thoại)
        │  mở link
        ▼
GitHub Pages  ── index.html (giao diện, công khai)
        │  gửi/nhận dữ liệu (fetch)
        ▼
Google Apps Script  ── Code.gs (xử lý, có khóa chống đăng ký trùng/quá 10 người)
        │
        ▼
Google Sheet "Members"  (dữ liệu dùng chung, BTC xem trực tiếp)
```

> **Vì sao cần Google Sheet?** GitHub Pages chỉ chứa trang tĩnh, không lưu được dữ liệu dùng chung. Nếu chỉ up `index.html`, mỗi người sẽ thấy dữ liệu riêng trên máy mình (chế độ DEMO).

| File | Đặt ở đâu | Công khai? |
|---|---|---|
| `index.html` | GitHub (repo public) | Có – **không** chứa mã BTC |
| `Code.gs` | Google Apps Script | Không – chứa mã BTC |
| `README.md` | GitHub (tùy chọn) | Có |

---

## Bước 1 – Tạo backend Google Sheet (≈10 phút)

1. Vào https://sheets.google.com → tạo **Blank spreadsheet**, đặt tên `Noel2026 – Team Registration`.
2. Menu **Extensions → Apps Script**.
3. Xóa hết code mặc định trong `Code.gs`, dán toàn bộ nội dung file `Code.gs` vào.
4. Sửa phần `CONFIG` ở đầu file:
   - `ADMIN_KEY`: đổi thành mã BTC riêng, ví dụ `CPT-Noel-8392`.
   - `DEADLINE`: hạn chốt team (mặc định `2026-12-18T23:59:00+07:00`).
   - `TEAMS`: đổi tên đội nếu muốn (giữ đúng định dạng `'Tên đội',`).
5. Bấm 💾 **Save**.
6. Chọn hàm `setup` trên thanh công cụ → **Run** → **Review permissions** → chọn tài khoản → **Advanced → Go to … (unsafe) → Allow**.
   - Kết quả: Sheet có tab `Members` với các cột tiêu đề.
7. **Deploy → New deployment** → bấm ⚙️ chọn **Web app**:
   - Description: `Noel2026 v1`
   - Execute as: **Me**
   - Who has access: **Anyone**
   - Bấm **Deploy** → copy **Web app URL** (dạng `https://script.google.com/macros/s/AKfy.../exec`).
8. Kiểm tra: dán URL vào trình duyệt → thấy dòng JSON bắt đầu bằng `{"ok":true,...` là thành công.

## Bước 2 – Gắn URL vào index.html

Mở `index.html` bằng Notepad / VS Code, tìm dòng:

```js
API_URL: '',
```

sửa thành:

```js
API_URL: 'https://script.google.com/macros/s/AKfy.../exec',
```

Lưu file. Mở thử `index.html` bằng trình duyệt: góc trên hiển thị **● Trực tuyến – dữ liệu dùng chung** là đúng.

## Bước 3 – Đưa lên GitHub Pages (≈5 phút)

1. Đăng nhập https://github.com (tạo tài khoản nếu chưa có).
2. Góc trên phải **+ → New repository**:
   - Repository name: `noel2026-team`
   - Chọn **Public** (GitHub Pages miễn phí yêu cầu repo public)
   - Bấm **Create repository**.
3. Trong repo vừa tạo, bấm **uploading an existing file** (hoặc **Add file → Upload files**).
4. Kéo thả `index.html` (và `README.md` nếu muốn). **Không** upload `Code.gs`.
5. Bấm **Commit changes**.
6. Vào **Settings → Pages**:
   - Source: **Deploy from a branch**
   - Branch: **main** · Folder: **/ (root)** → **Save**.
7. Chờ 1–2 phút, tải lại trang Settings → Pages sẽ hiện link:
   `https://<tên-tài-khoản>.github.io/noel2026-team/`
8. Mở link, đăng ký thử 1 tên → kiểm tra Google Sheet có thêm dòng mới → xóa dòng test.

## Bước 4 – Chia sẻ cho mọi người

- Gửi link GitHub Pages qua Teams/Email. Có thể tạo QR code từ link để dán ở văn phòng.
- Trang **responsive**: dùng tốt trên điện thoại, tablet, laptop.
- Nhiều người dùng cùng lúc: mỗi lượt đăng ký được xử lý tuần tự (LockService) nên **không bao giờ vượt 10 người/đội** và không trùng tên giữa các đội. Danh sách tự làm mới mỗi 20 giây.

### Hướng dẫn ngắn cho người tham gia (copy gửi kèm link)

1. Mở link → chọn đội → nhập **Họ tên** và **mã PIN 4–6 số** tự đặt → **Tham gia**.
2. Muốn làm đội trưởng: tick **Tôi muốn làm đội trưởng** (nếu đội chưa có).
3. Muốn đổi đội: mở mục **Rời đội / đổi đội**, nhập tên + PIN → rời đội, rồi đăng ký đội mới.
4. Hạn chốt: **18/12/2026**.

## Bước 5 – Dành cho BTC

- Mở mục **🔐 Dành cho BTC** → nhập `ADMIN_KEY` → mỗi thành viên có nút **★** (đặt đội trưởng) và **✕** (xóa).
- **⬇ Xuất CSV**: tải danh sách đội, thành viên, đội trưởng, trạng thái để tạo sub channel Teams.
- Có thể sửa trực tiếp trong Google Sheet (cột `Đội trưởng` nhập `TRUE`/`FALSE`).
- Sau hạn chốt, người dùng không tự thay đổi được; BTC vẫn chỉnh được.

## Cập nhật sau này

| Muốn thay đổi | Làm gì |
|---|---|
| Giao diện (`index.html`) | Vào repo GitHub → bấm file → ✏️ Edit → Commit. Hoặc upload đè file mới. Chờ 1–2 phút. |
| Logic / tên đội / hạn chốt (`Code.gs`) | Sửa trong Apps Script → **Deploy → Manage deployments → ✏️ → Version: New version → Deploy**. URL giữ nguyên. |

## Xử lý sự cố

| Hiện tượng | Cách xử lý |
|---|---|
| Hiện “DEMO – dữ liệu chỉ lưu trên máy này” | Chưa điền `API_URL` trong `index.html`. |
| “Không tải được dữ liệu” | Kiểm tra URL kết thúc bằng `/exec`; deployment để **Who has access: Anyone**. |
| Sửa `Code.gs` nhưng không thấy thay đổi | Chưa deploy **New version** (xem bảng trên). |
| Link GitHub Pages báo 404 | Chờ thêm vài phút; file phải tên đúng `index.html` và nằm ở thư mục gốc repo. |
| Quên PIN | Báo BTC xóa bằng chế độ BTC, sau đó đăng ký lại. |

## Lưu ý bảo mật

- Trang chỉ lưu **họ tên, đội, PIN đã mã hóa** – không thu email hay thông tin cá nhân khác.
- Link là công khai với ai có link; không đưa thông tin nội bộ nhạy cảm lên repo.
- Nên xác nhận với IT/BTC nếu văn phòng có quy định về dùng GitHub/Google cho hoạt động nội bộ.
