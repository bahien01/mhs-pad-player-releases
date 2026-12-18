<p align="center">
  <img src="images/01-man-hinh-chinh.png" alt="MHS Pad Player - màn hình chính" width="900">
</p>

# MHS Pad Player

Phần mềm phát nhạc theo pad cho sự kiện trên Windows: mỗi pad một bài, bấm là phát. Cắt đầu / cuối và fade chính xác đến mili-giây, chia bài theo set nhạc, phát cả set tự chuyển bài, điều khiển bằng phím tắt và bộ điều khiển MIDI.

**[⬇ Tải MHS Pad Player bản mới nhất](https://github.com/bahien01/mhs-pad-player-releases/releases/latest/download/MHS_PAD_PLAYER_Setup.exe)** (bộ cài Windows 10 / 11, 64-bit) · [Mọi phiên bản](https://github.com/bahien01/mhs-pad-player-releases/releases)

> Repo này chỉ chứa các bản phát hành (bộ cài và thông tin cập nhật). Mã nguồn không ở đây.

## Điểm nổi bật

- **Bấm là phát**: fade vào 1 giây khi bắt đầu, fade ra 1 giây khi dừng, không có tiếng "bụp".
- **Phát chồng**: nhạc nền chạy tiếp trong khi phát thêm hiệu ứng, nhạc trao giải.
- **Set nhạc**: chia bài theo từng phần của chương trình. Chuyển set không làm dừng bài đang phát.
- **Phát cả set**: tự phát từ pad 1 đến hết, tự chuyển bài, bỏ qua pad trống; có nút **Bài tiếp**.
- **Cắt và fade chính xác**: zoom timeline tới mili-giây, nghe thử ra cổng âm thanh riêng (tai nghe).
- **Phím tắt và MIDI**: phím, MIDI note cho từng pad; fader MIDI cho âm lượng pad và âm lượng tổng.
- **An toàn khi chạy show**: rút card âm thanh thì loa im hẳn, không tự chuyển sang loa khác; cắm lại là phát được.
- **Cập nhật online**: có bản mới thì phần mềm báo, bấm một lần là tải, cài và mở lại.

## Cài đặt

Chạy `MHS_PAD_PLAYER_Setup.exe`. Phần mềm cài cho người dùng hiện tại, **không cần quyền Admin**. Khi cài có thể chọn tạo biểu tượng Desktop và mở file project `.mhsproj` bằng MHS Pad Player. Lần đầu mở, nhập mã bản quyền.

> **Cảnh báo "Windows protected your PC"**: bộ cài chưa có chữ ký số nên SmartScreen có thể hiện cảnh báo lần đầu. Bấm **More info → Run anyway**.

## Màn hình chính

| Nút | Tác dụng |
|---|---|
| **+ Thêm pad** | Thêm một pad trống vào set đang xem |
| **Phát chồng** | Bật: phát nhiều pad cùng lúc. Tắt: phát pad mới sẽ dừng pad đang phát |
| **Tự cắt lặng** | Bật: khi thêm bài, tự cắt đoạn im lặng đầu / cuối (−40 dB) |
| **Dừng tất cả** | Dừng mọi pad (fade 1 giây), hoặc phím `Esc` |
| **Thiết bị phát / MIDI** | Chọn card âm thanh và bộ điều khiển MIDI; thiết bị cắm sau tự hiện trong danh sách |
| **Âm lượng tổng** | Kéo hoặc lăn chuột; nút bàn phím bên cạnh: gán / xoá fader MIDI |

<p align="center"><img src="images/04-pad.png" alt="Pad đang phát viền xanh lá" width="700"></p>

- **Bấm vào pad** để phát, bấm lần nữa để dừng. Pad trống: bấm để chọn file, hoặc **kéo thả file nhạc** vào pad.
- Hàng nút trên pad: **Loop**, **Chỉnh sửa** (cắt / fade), **Phím tắt / MIDI**, **Xoá file**, **Xoá pad**.
- **Chuột phải lên pad → Đổi tên pad** để đặt tên dễ nhớ; để trống hoặc "Dùng lại tên file" để quay về tên file.
- Khung **Đang phát**: waveform, thời gian còn lại; **bấm lên waveform để tua**. Khi phát chồng, bấm "+N pad khác đang phát" để xem từng bài.

## Set nhạc và phát cả set

<p align="center"><img src="images/02-phat-ca-set.png" alt="Đang phát cả set: Bài 2/7, nút Bài tiếp" width="900"></p>

- **Bấm vào set** ở cột trái để chuyển; **bài đang phát vẫn chạy tiếp**. Nút **+** tạo set mới; **nhấn đúp** để đổi tên; **chuột phải** để nhân bản, chuyển lên / xuống, xoá.
- Phím tắt và MIDI note chỉ tác động lên pad của set đang xem, nên các set dùng chung được F1, F2…
- **Phát cả set**: nút ▶ tròn cạnh set, hoặc nút **Phát cả set** trên lưới pad. Phát từ pad 1 đến hết, bỏ qua pad trống / thiếu file, pad bật Loop chỉ phát một lần. **Bài tiếp** để chuyển ngay. Dừng bằng cách bấm lại nút, bấm pad đang phát hoặc `Esc`.
- Mở lại phần mềm sẽ về đúng set đang xem lần cuối.

## Chỉnh sửa bài: cắt, fade, nghe thử

<p align="center"><img src="images/05-chinh-sua.png" alt="Cửa sổ Chỉnh sửa: vùng cắt xám, vùng fade cam" width="900"></p>

- **Kéo vạch vàng** để cắt đầu / cuối, **kéo ô vuông nhỏ** để chỉnh fade (tối đa 30 giây), hoặc dùng bốn thanh trượt. Vùng **xám** là phần bị cắt, vùng **cam** là fade.
- Chỉnh tinh: lăn chuột trên thanh trượt (±50 ms, giữ `Ctrl` 5 ms, `Shift` 500 ms) hoặc lăn ngay trên vạch (bước theo mức zoom).
- **Zoom**: lăn chuột trên waveform, phím `+` `-` `0`; nút **Điểm đầu / Điểm cuối** (phím `1` / `2`) phóng to quanh điểm cắt. Cuộn bằng `Shift` + lăn chuột hoặc kéo vùng trống.
- **Tự cắt khoảng lặng** theo ngưỡng −40 đến −70 dB.
- **Nghe thử ra cổng riêng** (tai nghe) với âm lượng riêng: `Space` nghe / dừng, `Home` từ điểm đầu, `End` đoạn cuối, `←` `→` tua, `L` loop. Nghe thử dùng ngay giá trị đang chỉnh.
- **Lưu** (`Enter`) để áp dụng, **Huỷ** (`Esc`) để bỏ.

<p align="center"><img src="images/06-chinh-sua-zoom.png" alt="Zoom sâu quanh điểm cắt đầu" width="900"></p>

## Phím tắt và MIDI

<p align="center"><img src="images/08-phim-tat-midi.png" alt="Gán phím tắt và MIDI cho pad" width="420"> &nbsp; <img src="images/10-fader-midi.png" alt="Gán / xoá fader MIDI cho âm lượng tổng" width="360"></p>

- Nút bàn phím trên pad: gán **phím tắt**, **MIDI note** (phát / dừng) và **MIDI fader** (CC hoặc Pitch Bend, chỉnh âm lượng pad). Bấm **Nghe note / Nghe fader** rồi bấm hoặc gạt trên bộ điều khiển.
- Âm lượng tổng: nút bàn phím bên cạnh → **Gán fader MIDI…** hoặc **Xoá gán fader**.

## Thiết bị âm thanh

<p align="center"><img src="images/11-rut-card.png" alt="Card đã lưu chưa được cắm, loa đang im" width="900"></p>

- Thiết bị và bộ điều khiển MIDI cắm vào sau khi mở phần mềm **tự hiện** trong danh sách.
- **Rút card đang dùng: loa im hẳn**, không bao giờ chuyển nhạc sang loa khác. **Cắm lại là tự kết nối.**
- Nếu chọn "Mặc định (Windows)", phần mềm phát theo loa mặc định của Windows; khi chạy show nên chọn đích danh card.

## Project

<p align="center"><img src="images/09-menu-project.png" alt="Menu Project" width="460"></p>

- File `.mhsproj` lưu toàn bộ: set nhạc, pad, cắt / fade, tên pad, phím tắt, MIDI, thiết bị, âm lượng.
- Nút trên cùng cột trái: **Project mới**, **Mở project…**, **Lưu project** (`Ctrl+S`), **Lưu project thành…**. Tiêu đề cửa sổ có dấu **•** khi còn thay đổi chưa lưu.
- Mở project khác hoặc tạo mới sẽ dừng các bài đang phát. Nhấn đúp file `.mhsproj` để mở.

## Cập nhật

<p align="center"><img src="images/12-thanh-cap-nhat.png" alt="Thanh báo có phiên bản mới" width="900"></p>

Có bản mới, phần mềm báo ở đầu cửa sổ. **Xem và cập nhật → Cập nhật ngay**: phần mềm tải bộ cài, kiểm tra toàn vẹn, tự đóng, cài và mở lại. Không bao giờ tự cài; khi đang phát nhạc nút cập nhật bị khoá. Kiểm tra bằng tay: **Project → Kiểm tra cập nhật**. Pad, set nhạc, project và bản quyền được giữ nguyên.

## Bảng phím tắt

| Phím | Tác dụng |
|---|---|
| Phím đã gán cho pad | Phát / dừng pad (trong set đang xem) |
| `Esc` | Dừng tất cả · Huỷ (cửa sổ Chỉnh sửa, hộp thoại) |
| `Ctrl+S` | Lưu project |
| `Space` · `Home` · `End` | Nghe thử / dừng · từ điểm đầu · đoạn cuối (cửa sổ Chỉnh sửa) |
| `←` `→` | Tua khi nghe thử (`Shift` 5 s, `Ctrl` 0,1 s) |
| `L` | Loop khi nghe thử |
| `+` `-` `0` · `1` `2` | Zoom vào / ra / cả bài · phóng to quanh điểm cắt đầu / cuối |
| `Enter` | Lưu (cửa sổ Chỉnh sửa) |

## Thông tin thêm

- Hệ điều hành: Windows 10 / 11, 64-bit.
- Định dạng nhạc: MP3, WAV, FLAC, OGG, M4A / AAC, AIFF (chưa hỗ trợ WMA).
- Dữ liệu (pad, set, bản quyền): `%APPDATA%\MHS_PAD_PLAYER`, giữ nguyên khi cập nhật hay gỡ cài đặt.
- Bộ cài khoảng 7 MB; khi chạy dùng khoảng 55 MB RAM.
