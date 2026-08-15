# Firebase App (Core) — UPM mirror

Mirror của package `com.google.firebase.app` để dùng qua Unity Package Manager bằng Git URL.
Nhánh `main` chỉ chứa file này; mỗi phiên bản/nền tảng nằm trên một nhánh riêng.

## ⚠️ Bắt buộc: cài Git LFS

Repo này dùng Git LFS. **Máy nào không có `git-lfs`, Unity sẽ import file pointer rỗng mà không báo lỗi gì.**

```bash
git lfs install
```

Áp dụng cho cả máy dev lẫn máy CI.

## Cài đặt

Thêm vào `Packages/manifest.json` — chọn **một** nhánh:

```json
"com.google.firebase.app": "https://github.com/danieluakdgkld7stsni5-blip/Firebase-app.git#mobile-12.10.1"
```

## Các nhánh có sẵn

| Nhánh | Editor | Build target | Kích thước |
|---|---|---|---|
| `android-12.10.1` | Windows | Android | ~53 MB |
| `ios-12.10.1` | Windows | iOS | ~59 MB |
| `mobile-12.10.1` | Windows | Android + iOS | ~81 MB |

## Đã lược bỏ so với tarball gốc

Để giảm dung lượng, các binary sau **không** có trong mọi nhánh:

| File | Dùng cho | Kích thước |
|---|---|---|
| `FirebaseCppApp-12_10_1.bundle` | Editor trên **macOS** | 181 MB |
| `FirebaseCppApp-12_10_1.so` | Editor trên **Linux** | 116 MB |
| `Plugins/tvOS/libFirebaseCppApp.a` | build **tvOS** | 29 MB |

Hệ quả: **mở project bằng Unity Editor trên macOS hoặc Linux sẽ lỗi `DllNotFoundException`
khi vào Play mode.** Nếu cần, dựng thêm nhánh `full-12.10.1` từ tarball gốc.

## Phụ thuộc

Package này khai báo `com.google.external-dependency-manager` 1.2.186. UPM **không** tự resolve
được dependency của một git package, nên phải khai báo EDM trực tiếp trong `manifest.json`:

```json
"com.google.external-dependency-manager": "https://github.com/danieluakdgkld7stsni5-blip/Google-Dependency.git#1.2.188"
```

## Nguồn

Giải nén từ `com.google.firebase.app-12.10.1.tgz` — tarball chính thức của Google
(https://developers.google.com/unity/packages), nội dung không sửa đổi ngoài việc lược bớt file nêu trên.
