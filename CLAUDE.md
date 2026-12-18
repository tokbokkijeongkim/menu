# Menu flipbook – Tokbokki JeongKim

Menu điện tử dạng **sách lật** cho quán Tokbokki JeongKim (270 Lê Thanh Nghị, Đà Nẵng).
Khách mở trên điện thoại, vuốt để lật từng trang như sách thật.

- Web tĩnh thuần: **không build, không npm, không framework**. Sửa file là xong.
- Repo git: `origin` = `https://github.com/tokbokkijeongkim/menu.git` (tài khoản GitHub của quán), nhánh `main`, host bằng GitHub Pages.
- **Link menu công khai (đã/ sẽ khắc QR lên bàn gỗ): `https://tokbokkijeongkim.github.io/menu/`**
- Repo cũ `truyenle16398/menuJK` (remote `old-personal`) là bản thử nghiệm cũ, KHÔNG dùng nữa. Chỉ push lên `origin`.
- Luôn trả lời người dùng bằng **tiếng Việt có dấu**.

## Cấu trúc

```
menu/
├── CLAUDE.md
├── .gitignore              # bỏ .DS_Store, *.zip
├── index.html              # TOÀN BỘ giao diện + CSS + JS nằm trong 1 file
├── lib/page-flip.browser.js  # thư viện StPageFlip (đã minify, KHÔNG sửa)
└── assets/
    ├── trang_01.avif … trang_16.avif   # bộ ảnh chính (máy mới tải bộ này)
    ├── trang_01.webp … trang_16.webp   # bộ ảnh dự phòng (máy không đọc được AVIF)
    └── page-flip-01a.mp3               # tiếng lật trang
```

Chỉ có **một bản duy nhất** ở đây. Trước đây từng có thư mục `publish/` và file `menu-publish.zip` trùng lặp, nay đã gộp lại. **Không tạo lại bản copy hay file zip.**

## Ảnh: mỗi trang có 2 file (quan trọng nhất)

`index.html` kiểm tra một lần lúc mở trang xem trình duyệt có đọc được AVIF không, bằng một ảnh AVIF 1×1 nhúng sẵn dạng base64 ở cuối file:
- Đọc được (iOS 16 trở lên, Chrome/Android hiện nay) → tải `trang_XX.avif`.
- Không đọc được, hoặc kiểm tra quá 1.5 giây → tải `trang_XX.webp`.
- Hàm `setSrc(img, i)`: nếu một file `.avif` tải lỗi thì tự chuyển sang `.webp` cùng tên. Hàm này dùng cho trang lật, mục lục (lưới ảnh thu nhỏ) và chế độ phóng to.

**Quy tắc bắt buộc:** hai file của cùng một trang luôn phải tạo **cùng lúc, từ cùng một ảnh gốc**. Nếu chỉ thay `.webp` mà quên `.avif`, phần lớn khách sẽ thấy **menu cũ, giá cũ**, và trang không báo lỗi gì.

Thông số chuẩn (đã thử và người dùng đã duyệt, không tự ý đổi):

| | Thông số |
|---|---|
| Kích thước | rộng **1440px**, cao 2086px (tỉ lệ 1440:2086 ≈ 0.69) |
| AVIF | `avifenc -q 60 -s 4 -j 8 -y 420` |
| WebP | `cwebp -q 80 -m 6 -sharp_yuv` |

Kết quả tham khảo cho bộ 16 trang (12/2026): AVIF khoảng 1.80 MB, WebP khoảng 2.35 MB. Khi đã so ở độ phóng 100%, kể cả vùng chữ viết tay nhỏ nhất, không thấy khác biệt với ảnh gốc.

`-y 420` (người dùng duyệt 12/2026) giảm độ chi tiết màu, nhẹ hơn khoảng 8% so với mặc định 4:4:4. Khi so chữ cam nhỏ trên nền kem ở độ phóng 200% không thấy khác. Ảnh đầu vào là PNG thì `avifenc` mặc định dùng 4:4:4, nên luôn phải ghi rõ `-y 420`.

## Quy trình khi người dùng gửi ảnh menu mới

Người dùng có thể gửi PNG, JPG, WebP… và nói ảnh đó là trang mấy. Nếu không nói rõ trang nào thì **hỏi lại trước khi ghi đè**.

### 1. Chuẩn bị công cụ (chỉ lần đầu)
```bash
which cwebp avifenc dwebp || brew install webp libavif
```

### 2. Kiểm tra ảnh gốc
```bash
sips -g pixelWidth -g pixelHeight "<ảnh gốc>"
```
- Tỉ lệ rộng/cao phải gần **0.69** (1440:2086). Nếu lệch rõ thì **báo người dùng** trước khi làm: trang sẽ bị méo hoặc có viền, vì JS khoá cứng tỉ lệ ở hằng `W`/`H`.
- Ảnh rộng hơn 1440px thì thu về 1440. Ảnh nhỏ hơn thì **không phóng to**, chỉ báo người dùng là ảnh hơi nhỏ, phóng to đọc sẽ kém nét.

### 3. Tạo 2 file cho trang N
Làm trong thư mục nháp (scratchpad), không làm trong `assets/`:
```bash
N=05                                   # số trang, 2 chữ số
IN="<đường dẫn ảnh gốc>"
TMP="<scratchpad>/img"; mkdir -p "$TMP"
# Chuyển về PNG, thu về 1440px nếu lớn hơn (sips đọc được png/jpg/webp/heic)
W=$(sips -g pixelWidth "$IN" | awk '/pixelWidth/{print $2}')
if [ "$W" -gt 1440 ]; then sips -s format png --resampleWidth 1440 "$IN" --out "$TMP/trang_$N.png"
else sips -s format png "$IN" --out "$TMP/trang_$N.png"; fi
cwebp  -quiet -q 80 -m 6 -sharp_yuv "$TMP/trang_$N.png" -o "$TMP/trang_$N.webp"
avifenc -q 60 -s 4 -j 8 -y 420       "$TMP/trang_$N.png"    "$TMP/trang_$N.avif"
ls -la "$TMP"/trang_$N.*
```
Nếu ảnh gốc là PDF nhiều trang thì tách từng trang ra PNG trước (`sips` chỉ lấy trang đầu), hoặc nhờ người dùng xuất từng trang.

### 4. Kiểm tra chất lượng rồi mới chép vào `assets/`
- Dùng `avifdec` giải nén file `.avif` ra PNG, cắt cùng một vùng có **chữ nhỏ** ở cả ảnh gốc và bản AVIF bằng `sips -c <h> <w> --cropOffset <y> <x>`, rồi xem hai ảnh cạnh nhau. Chữ phải rõ như ảnh gốc.
- Đạt yêu cầu thì chép **cả hai file** vào `assets/` cùng lúc:
  ```bash
  cp "$TMP/trang_$N.avif" "$TMP/trang_$N.webp" /Users/truyen.le1/menu/assets/
  ```

### 5. Khi số trang thay đổi (thêm hoặc bớt trang)
Phải sửa đủ **2 chỗ** trong `index.html`:
- `const TOTAL = 16, …` trong `<script>`
- `aria-valuemax="16"` trên phần tử `#progress`

Thêm trang ở giữa thì đổi tên các file phía sau cho liên tục (`trang_01` … `trang_NN`, luôn 2 chữ số), và **đổi tên cả `.avif` lẫn `.webp`**. Bớt trang thì xoá cả hai file.

Nếu kích thước chuẩn của ảnh thay đổi (cả bộ menu làm lại với tỉ lệ khác) thì sửa `W = 1440, H = 2086` cho khớp.

### 6. Kiểm tra cuối
1. Mỗi trang có đủ 2 file:
   ```bash
   cd /Users/truyen.le1/menu/assets && for f in trang_*.webp; do [ -f "${f%.webp}.avif" ] || echo "THIẾU ${f%.webp}.avif"; done; for f in trang_*.avif; do [ -f "${f%.avif}.webp" ] || echo "THIẾU ${f%.avif}.webp"; done
   ```
2. Chạy thử trong Chrome headless, xem log server để biết trình duyệt tải file nào:
   ```bash
   cd /Users/truyen.le1/menu && (python3 -m http.server 8765 > "$TMP/srv.log" 2>&1 &); sleep 1
   "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --disable-gpu \
     --user-data-dir="$TMP/chrome" --window-size=390,844 --virtual-time-budget=5000 \
     --screenshot="$TMP/shot.png" http://localhost:8765/
   pkill -f "http.server 8765"; grep -o 'GET /assets[^ ]*' "$TMP/srv.log" | sort
   ```
   Kết quả đúng: chỉ thấy các file `.avif`, đủ số trang. Ảnh chụp ở chế độ headless bị lệch khung sang phải. Đây là lỗi riêng của headless, bản gốc cũng bị y hệt, **không phải bug**.
3. Báo người dùng dung lượng mới (`cat assets/*.avif | wc -c`, `cat assets/*.webp | wc -c`).

### 7. Commit / push
**Chỉ commit và push khi người dùng yêu cầu.** Push lên `origin` (xem mục Đăng nhập GitHub bên dưới). Khi commit thì đưa cả `.avif` và `.webp` của trang đã đổi vào cùng một commit. GitHub Pages cache khoảng 10 phút, nên khách có thể vẫn thấy ảnh cũ trong vài phút sau khi push.

## Những thứ khác trong `index.html` cần biết

- `<meta name="robots" content="noindex, nofollow">`: cố ý chặn Google index (menu gửi riêng cho khách). Giữ nguyên.
- Mở thẳng một trang bằng link: `…/#page/5`.
- Bố cục: điện thoại xem 1 trang; màn hình rộng (tỉ lệ > 1.2 và cạnh ngắn ≥ 500px) xem 2 trang cạnh nhau. Xem `layout()`.
- Cử chỉ lật đã được viết đè lên thư viện:
  - Hướng lật theo hướng vuốt.
  - Kéo khoảng 22% bề ngang trang là lật.
  - Có bù cho cú vuốt chéo hoặc vuốt nhanh.
  - Lật lùi ở chế độ 1 trang có hiệu ứng cuộn giấy (ghi đè `fc.stopMove` và `fc.flip`).
  
  Sửa phần này cần cẩn thận và thử trên điện thoại thật.
- Tiếng lật: Web Audio, có dự phòng bằng `new Audio()`. Chỉ phát được sau lần chạm đầu tiên (giới hạn của trình duyệt).
- Thanh trên: mục lục (lưới ảnh thu nhỏ), phóng to để đọc (pinch / double-tap / nút + −), toàn màn hình.
- Lần đầu mở có gợi ý "Vuốt ngang để lật trang", lưu trạng thái đã xem trong `localStorage` (`menuHintSeen`).
- Màu nền / theme: `#f8f0dc`, màu nhấn `#f26b21` (biến CSS trong `:root`).

## QR code & link cố định (KHÔNG ĐƯỢC PHÁ)

QR khắc trên bàn gỗ trỏ tới `https://tokbokkijeongkim.github.io/menu/`. Khắc rồi là **không sửa được**, nên:
- **Không** đổi tên tài khoản `tokbokkijeongkim`, **không** đổi tên / xoá / chuyển repo `menu`, **không** chuyển repo sang private, **không** tắt GitHub Pages.
- Nội dung menu (ảnh, giá, số trang) đổi thoải mái: sửa file → commit → push `origin main` → Pages tự cập nhật sau 1–2 phút (khách có thể thấy bản cũ thêm ~10 phút do cache).
- Tạo QR thì luôn dùng đúng link trên, mức sửa lỗi **H**, xuất SVG + PNG độ phân giải cao. Không bao giờ dùng link `truyenle16398.github.io`.
- Nếu sau này chuyển host (Cloudflare Pages, tên miền riêng…): **giữ repo này + Pages**, gắn tên miền riêng vào Pages của repo này (GitHub tự chuyển hướng github.io → tên miền), hoặc thay `index.html` bằng trang tự chuyển hướng tới host mới. Link github.io phải luôn còn sống.
- Kiểm tra sau mỗi lần push: `curl -sI https://tokbokkijeongkim.github.io/menu/assets/trang_01.avif` phải trả `200` và `content-type: image/avif`.

## Đăng nhập GitHub trên máy này
`gh` giữ 2 tài khoản: `tokbokkijeongkim` (quán) và `truyenle16398` (cá nhân). Push lên `origin` cần tài khoản quán đang active:
```bash
gh auth status                      # xem tài khoản nào đang active
gh auth switch -u tokbokkijeongkim  # trước khi push menu
gh auth switch -u truyenle16398     # trả lại tài khoản cá nhân sau khi xong
```
