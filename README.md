# Dự án kiểm thử tự động nopCommerce — Nhóm 04

## 1. Tổng quan dự án

Dự án kiểm thử giao diện end-to-end cho **nopCommerce**, tập trung vào các chức năng của cửa hàng trực tuyến và trang quản trị. Các kịch bản được viết bằng JavaScript với Playwright Test, chạy trên Chromium và kiểm tra các luồng như tìm kiếm, thêm/sửa/xóa dữ liệu, xác thực biểu mẫu, đăng nhập và giỏ hàng.

Mã kiểm thử được tổ chức theo thành viên trong thư mục `Automation Testing Project - Group 04`. Repo cũng giữ một số script và test cũ ở thư mục gốc; chúng được ghi chú riêng trong phần [Cấu trúc thư mục](#5-cấu-trúc-thư-mục).

## 2. Website được kiểm thử

- **Ứng dụng:** nopCommerce (giao diện cửa hàng và khu vực quản trị `/Admin`).
- **Môi trường chạy:** website nopCommerce phải được cài đặt, khởi động và truy cập được từ máy chạy test. Nên dùng dữ liệu demo/test; một số kịch bản có thể tạo, sửa hoặc xóa dữ liệu.
- **Địa chỉ:** tùy cấu hình cục bộ, ví dụ `http://localhost:8080`. Một số script cũ có giá trị mặc định khác nhau (`localhost`, cổng `80`, `8080` hoặc `8081`); hãy kiểm tra cấu hình của script nếu website không dùng địa chỉ tương ứng.

## 3. Thành viên và phạm vi kiểm thử

| MSSV | Thành viên | Phạm vi chính | Thư mục test chính |
|---|---|---|---|
| 23130018 | Lâm Gia Bảo | Blog, diễn đàn, tin tức, chủ đề | `Automation Testing Project - Group 04/23130018_LamGiaBao/` |
| 23130085 | Hồ Thanh Hải | Sản phẩm, danh mục, nhà sản xuất | `Automation Testing Project - Group 04/23130085_HoThanhHai/` |
| 23130092 | Ngô Anh Hào | Giỏ hàng, quốc gia, tài khoản email | `Automation Testing Project - Group 04/23130092_NgoAnhHao/` |
| 23130193 | Nguyễn Quang Minh | Đơn hàng, giảm giá, tiếp thị liên kết, bản tin | `Automation Testing Project - Group 04/23130193_NguyenQuangMinh/` |
| 23130385 | Phan Ngọc Vinh | Khách hàng, vai trò khách hàng, nhật ký hoạt động | `Automation Testing Project - Group 04/23130385_PhanNgocVinh/` |

## 4. Công nghệ và công cụ

- **JavaScript** và **Node.js/npm**: ngôn ngữ và môi trường chạy.
- **Playwright Test (`@playwright/test`)**: tự động hóa trình duyệt, tổ chức và chạy test.
- **Chromium**: trình duyệt được dùng cho các kịch bản.
- **dotenv**: nạp biến môi trường trong một số helper/script.
- **Excel**: các workbook `Group04_*.xlsx` lưu test case/tài liệu kiểm thử.
- **HTML report, screenshots, video và trace của Playwright**: xem kết quả và hỗ trợ phân tích lỗi.

## 5. Cấu trúc thư mục

```text
Group4_Test/
├── README.md
├── Automation Testing Project - Group 04/
│   ├── 23130018_LamGiaBao/       # blog, forums, news, topics và helper
│   ├── 23130085_HoThanhHai/      # categories, manufacturers, products và helper
│   ├── 23130092_NgoAnhHao/       # cart, country, email
│   ├── 23130193_NguyenQuangMinh/ # affiliates, discounts, newsletter, orders
│   └── 23130385_PhanNgocVinh/    # activity log, customer roles, customers
├── 23130092_NgoAnhHao/           # một bản test Hào khác đang được lưu ở thư mục gốc
├── 23130018_LamGiaBao_ASM7.js    # script ASM7 cũ
├── 23130085_HoThanhHai_ASM7.js   # script ASM7 cũ
├── 23130193_NguyenQuangMinh_ASM7.js
├── 23130385_PhanNgocVinh_ASM7.js
├── Group04_*.xlsx                # workbook test case
├── Envidence - Group04/          # ảnh minh chứng có sẵn
├── Test Report - Group 04.html   # báo cáo HTML tĩnh có sẵn
├── playwright-report/            # báo cáo Playwright được tạo sau khi chạy
└── test-results/                 # artifacts của lượt chạy test
```

Repo hiện chưa có `package.json` hoặc `playwright.config.js`. Vì vậy các lệnh `npm test`/`npm run ...` trong tài liệu cũ không được định nghĩa. Thực hiện phần cài đặt dưới đây một lần trước khi chạy test.

## 6. Cài đặt và cấu hình

### 6.1. Yêu cầu

- Node.js bản LTS và npm.
- Website nopCommerce đang chạy, có dữ liệu phù hợp với test.
- Tài khoản Admin hợp lệ.

### 6.2. Cài dependencies và Chromium

Mở terminal tại thư mục chứa README này:

```powershell
npm init -y
npm install --save-dev @playwright/test dotenv
npx playwright install chromium
```

`npm init -y` tạo `package.json` cho môi trường làm việc này; repo hiện chưa cung cấp manifest hoặc lockfile dependency. Nếu đã cài dependencies, không cần chạy lại bước cài đặt.

### 6.3. Tạo cấu hình Playwright

Tạo file `playwright.config.js` ở thư mục gốc của repo với nội dung sau. Cấu hình cung cấp `baseURL` cho các test dùng đường dẫn tương đối, chạy tuần tự để hạn chế xung đột dữ liệu, đồng thời lưu report và artifacts khi test thất bại.

```js
require('dotenv').config();
const { defineConfig } = require('@playwright/test');

module.exports = defineConfig({
  testDir: '.',
  workers: 1,
  reporter: [
    ['list'],
    ['html', { outputFolder: 'playwright-report', open: 'never' }]
  ],
  use: {
    baseURL: process.env.BASE_URL || 'http://localhost:8080',
    browserName: 'chromium',
    screenshot: 'only-on-failure',
    video: 'retain-on-failure',
    trace: 'retain-on-failure'
  }
});
```

### 6.4. Cấu hình địa chỉ website và tài khoản

Có thể khai báo biến môi trường trong PowerShell trước khi chạy test:

```powershell
$env:BASE_URL = "http://localhost:8080"
$env:ADMIN_EMAIL = "admin@yourstore.com"
$env:ADMIN_PASSWORD = "<mat-khau-admin>"
```

Hoặc tạo file `.env` tại thư mục gốc:

```env
BASE_URL=http://localhost:8080
ADMIN_EMAIL=admin@yourstore.com
ADMIN_PASSWORD=<mat-khau-admin>
RUN_MUTATING_TESTS=true
```

Không commit mật khẩu hoặc file `.env` lên Git. Hãy đảm bảo `.env` được loại trừ trong `.gitignore` của môi trường làm việc. Một số script cũ có giá trị mặc định hoặc URL được khai báo trực tiếp trong file; các biến môi trường không nhất thiết thay thế được những giá trị hard-code đó.

> **Cẩn trọng với dữ liệu:** `RUN_MUTATING_TESTS=false` chỉ bỏ qua một số test tạo/sửa/xóa trong nhóm script có hỗ trợ biến này; không đảm bảo tắt thao tác ghi ở mọi test. Chỉ chạy trên môi trường kiểm thử và dữ liệu có thể khôi phục.

## 7. Chạy test scripts theo thành viên

Chạy các lệnh từ thư mục gốc repo. Đường dẫn trong lệnh cần đặt trong dấu nháy vì tên thư mục có dấu cách.

```powershell
# Lâm Gia Bảo
npx playwright test "Automation Testing Project - Group 04/23130018_LamGiaBao" --workers=1

# Hồ Thanh Hải
npx playwright test "Automation Testing Project - Group 04/23130085_HoThanhHai" --workers=1

# Ngô Anh Hào — bộ test trong thư mục dự án chính
npx playwright test "Automation Testing Project - Group 04/23130092_NgoAnhHao" --workers=1

# Nguyễn Quang Minh
npx playwright test "Automation Testing Project - Group 04/23130193_NguyenQuangMinh" --workers=1

# Phan Ngọc Vinh
npx playwright test "Automation Testing Project - Group 04/23130385_PhanNgocVinh" --workers=1
```

Chạy một file cụ thể, ví dụ:

```powershell
npx playwright test "Automation Testing Project - Group 04/23130085_HoThanhHai/categories.spec.js" --workers=1
```

Thư mục `23130092_NgoAnhHao/` ở gốc repo chứa một bản test riêng/khác của Hào. Có thể chạy riêng bản đó bằng:

```powershell
npx playwright test "23130092_NgoAnhHao" --workers=1
```

Các file `*_ASM7.js` ở gốc là script cũ và không khớp mẫu tên test mặc định (`*.spec.js` hoặc `*.test.js`), nên không được Playwright tự động đưa vào lệnh chạy toàn bộ. Bộ test chính để chạy theo thành viên là các file trong `Automation Testing Project - Group 04/`.

## 8. Chạy toàn bộ Test Suite

Chạy toàn bộ test có tên theo mẫu Playwright (`*.spec.js` và `*.test.js`) trong repo:

```powershell
npx playwright test --workers=1
```

Lệnh trên bao gồm cả bản test Hào ở thư mục gốc và bản trong `Automation Testing Project - Group 04/`. Nếu chỉ muốn chạy bộ test chính được chia theo thành viên:

```powershell
npx playwright test "Automation Testing Project - Group 04" --workers=1
```

Có thể mở Playwright UI để chọn test và theo dõi trình duyệt:

```powershell
npx playwright test "Automation Testing Project - Group 04" --ui
```

## 9. Xem Test Reports và Screenshots

- **Report của lượt chạy mới nhất:** sau khi chạy test, mở report tương tác bằng:
  ```powershell
  npx playwright show-report
  ```
  Report HTML được tạo tại `playwright-report/`. File report được tạo khi có cấu hình reporter `html` như ở phần cài đặt.
- **Screenshots, video và trace:** khi test thất bại, cấu hình mẫu lưu artifacts trong `test-results/`. Mở report để xem attachments; trace có thể mở bằng:
  ```powershell
  npx playwright show-trace "test-results/<ten-thu-muc-test>/trace.zip"
  ```
- **Ảnh minh chứng có sẵn:** xem thư mục [`Envidence - Group04`](<./Envidence - Group04/>).
- **Báo cáo HTML có sẵn trong repo:** mở [Test Report - Group 04.html](<./Test Report - Group 04.html>) trong trình duyệt. Đây là báo cáo đã lưu sẵn, không tự cập nhật theo lần chạy mới.

Thư mục `playwright-report/` và `test-results/` được tạo/cập nhật khi chạy test; hãy sao lưu artifacts cần giữ trước khi lượt chạy tiếp theo thay thế chúng.
