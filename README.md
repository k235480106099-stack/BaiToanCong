# BÁO CÁO BÀI TẬP VỀ NHÀ: MIT APP INVENTOR

- **Sinh viên:** Phạm Thanh Sơn
- **MSSV:** K235480106099
- **Lớp:** K59KTP
- **Trường:** Đại học Kỹ thuật Công nghiệp – Đại học Thái Nguyên
- **Ứng dụng:** BaiToanCong (cộng hai số)

---

## 1. Hiểu biết về MIT App Inventor

MIT App Inventor là công cụ lập trình trực quan chạy trên web (ai2.appinventor.mit.edu), dùng để tạo ứng dụng Android bằng cách kéo thả, không cần viết code truyền thống.

- **Designer:** thiết kế giao diện (nút, nhãn, ô nhập liệu...).
- **Blocks:** lập trình logic bằng các khối lệnh ghép lại như xếp hình.
- **Kiểm thử:** dùng MIT AI2 Companion trên điện thoại hoặc trình giả lập.
- **Xuất ứng dụng:** tạo file **APK** để cài đặt hoặc mã **QR** để tải về điện thoại.
- Phù hợp cho người mới học lập trình, làm ứng dụng nhanh.

## 2. Mô tả ứng dụng

Bài toán: **nhập hai số a và b, tính tổng a + b**. Ứng dụng gồm 3 màn hình:

| Màn hình | Chức năng |
|---|---|
| Screen1 | Thông báo bài toán, có 2 nút: "Vào giải toán" và "Xem thông tin tác giả" |
| Screen2 | Hiển thị thông tin tác giả (họ tên, MSSV, lớp, trường), nút "Quay lại" |
| Screen3 | Nhập hai số (chỉ nhận số), nút "giải", hiển thị kết quả, nút "quay lại" |

### 2.1. Giao diện thiết kế (Designer)

**Screen1:**

(CHÈN ẢNH: Designer Screen1)

**Screen2:**

(CHÈN ẢNH: Designer Screen2)

**Screen3:**

(CHÈN ẢNH: Designer Screen3)

### 2.2. Các block chính

- Screen1: `Button1.Click` → `open another screen "Screen3"`; `Button2.Click` → `open another screen "Screen2"`.
- Screen2: `Button1.Click` → `close screen`.
- Screen3: `Button1.Click` → `set Label1.Text to join("Tổng =", TextBox1.Text + TextBox2.Text)`; `Button2.Click` → `close screen`.

**Blocks Screen1:**

(CHÈN ẢNH: Blocks Screen1)

**Blocks Screen3:**

(CHÈN ẢNH: Blocks Screen3)

## 3. Hướng dẫn cho người khác (3 bước)

1. Vào ai2.appinventor.mit.edu, đăng nhập Google, chọn **Start new project**.
2. **Designer:** kéo thả Label, Button, TextBox; **Blocks:** ghép khối lệnh.
3. **Build → Android App (.apk)** để tải file cài đặt.

Công cụ dễ dùng vì chỉ cần kéo thả và ghép khối, không cần gõ code.

## 4. Kết quả: file APK và QR

- Menu **Build → Android App (.apk)** tạo file `BaiToanCong.apk` (khoảng 3,6 MB), có trong repo này.
- Menu **Build → Android App (QR code)** tạo mã QR; quét bằng điện thoại Android để tải và cài trực tiếp.
- File APK dùng để cài vào máy ảo hoặc điện thoại Android thật.

**File APK sau khi tải về:**

(CHÈN ẢNH: khung tải file APK)

**Mã QR:**

(CHÈN ẢNH: mã QR)

## 5. Cài đặt và chạy

### 5.1. Máy ảo (LDPlayer)
1. Cài LDPlayer trên Windows.
2. Cài `BaiToanCong.apk` vào LDPlayer (nút Cài APK hoặc phím tắt Ctrl + 3).
3. Mở ứng dụng BaiToanCong trên màn hình chính, bấm qua lại giữa 3 màn hình.
4. Màn hình 3: nhập hai số, bấm "giải" để xem kết quả.

**Biểu tượng app sau khi cài:**

(CHÈN ẢNH: app trong LDPlayer)

**Màn hình 1:**

(CHÈN ẢNH: màn hình 1 chạy trên máy ảo)

**Màn hình 2 (thông tin tác giả):**

(CHÈN ẢNH: màn hình 2 chạy trên máy ảo)

**Màn hình 3 (nhập số và kết quả):**

(CHÈN ẢNH: màn hình 3 chạy trên máy ảo)

### 5.2. Điện thoại Android thật
Tác giả không có điện thoại Android nên sử dụng máy ảo LDPlayer để thay thế. Trên điện thoại thật, copy APK sang máy (hoặc quét QR), bật cài đặt từ nguồn không xác định rồi cài.

## 6. Đánh giá

- Ứng dụng chạy ổn định trên máy ảo, chuyển qua lại giữa 3 màn hình đúng.
- Ví dụ kiểm thử: nhập 5 và 4, bấm "giải", kết quả `Tổng =9` (đúng).
- Hạn chế: chữ "Tổng =" và kết quả dính nhau do thiếu dấu cách; chưa kiểm tra trường hợp để trống ô nhập.
- Hướng cải thiện: thêm dấu cách, thông báo khi nhập thiếu, mở rộng thêm phép trừ, nhân, chia.

## 7. Cấu trúc repo

```
BaiToanCong/
├── README.md
├── BaiToanCong.aia   (file nguồn MIT App Inventor)
└── BaiToanCong.apk   (file cài đặt Android)
```
