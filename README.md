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

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/f5feb734-9876-4fc7-8a90-f9ae66552110" />


**Screen2:**

<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/190e31c4-9f3a-4a92-bde5-0ae78a0fa72d" />


**Screen3:**

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/2fc7dc5b-bb70-4e4a-86bf-e927c231bd5f" />


### 2.2. Các block chính

- Screen1: `Button1.Click` → `open another screen "Screen3"`; `Button2.Click` → `open another screen "Screen2"`.
- Screen2: `Button1.Click` → `close screen`.
- Screen3: `Button1.Click` → `set Label1.Text to join("Tổng =", TextBox1.Text + TextBox2.Text)`; `Button2.Click` → `close screen`.

**Blocks Screen1:**

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/42281ce4-54f9-4cad-92e2-ed2eea0bc7ec" />


**Blocks Screen3:**

<img width="1907" height="1032" alt="image" src="https://github.com/user-attachments/assets/159dbf6b-19e6-4da7-9d8e-c3c00f51ccd8" />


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

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/495f6a41-38ff-4f5c-a9e4-84002bc04f41" />


## 5. Cài đặt và chạy

### 5.1. Máy ảo (LDPlayer)
1. Cài LDPlayer trên Windows.
2. Cài `BaiToanCong.apk` vào LDPlayer (nút Cài APK hoặc phím tắt Ctrl + 3).
3. Mở ứng dụng BaiToanCong trên màn hình chính, bấm qua lại giữa 3 màn hình.
4. Màn hình 3: nhập hai số, bấm "giải" để xem kết quả.

**Biểu tượng app sau khi cài:**

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/69dddcd0-5cae-4fee-86d1-5af3058eeb1b" />

**Màn hình 1:**

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/05a9f79c-99b2-42c9-970d-e4d0e1aeb67c" />


**Màn hình 2 (thông tin tác giả):**

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/bee5e437-1926-4391-adf1-60a59d14eea6" />


**Màn hình 3 (nhập số và kết quả):**

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/c128e126-cf9e-4425-bf74-5c0d245ccd00" />


## 6. Đánh giá

| STT | Nội dung kiểm tra | Kết quả | Nhận xét |
|---|---|---|---|
| 1 | Chuyển giữa 3 màn hình (Screen1, Screen2, Screen3) | Đạt | Các nút mở và quay lại hoạt động đúng |
| 2 | Hiển thị thông tin tác giả (Screen2) | Đạt | Hiện đủ họ tên, MSSV, lớp, trường |
| 3 | Tính tổng hai số (nhập 5 và 4, bấm "giải") | Đạt | Kết quả `Tổng =9` (đúng) |
| 4 | Ô nhập chỉ nhận số | Đạt | Đã bật NumbersOnly cho hai ô nhập |
| 5 | Hiển thị kết quả | Đạt | Kết quả hiện đúng trên Label |
| 6 | Trường hợp để trống ô nhập | Không đạt | Nhập số a, để trống số b rồi bấm "giải" thì app báo lỗi `Bad arguments to +` và dừng |

**Hướng cải thiện:** kiểm tra ô nhập trống trước khi tính và hiện thông báo "Vui lòng nhập đủ hai số"; mở rộng thêm phép trừ, nhân, chia.

**Hướng cải thiện:** thêm dấu cách sau chữ "Tổng =", thông báo khi nhập thiếu số, mở rộng thêm phép trừ, nhân, chia.
## 7. Cấu trúc repo

```
BaiToanCong/
├── README.md
└── BaiToanCong.apk   (file cài đặt Android)
```
