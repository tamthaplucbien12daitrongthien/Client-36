# Cổ Chân Nhân 2.3 — plugin Spigot/Paper (viết cho 1.20.4+, Java 17+)

> Không chạy trên server NeoForge/Forge/Fabric.

## Build ra file .jar
**Cách 1 – trên máy tính:** cài JDK 17+ và Maven, mở thư mục này rồi chạy `mvn package`.
File nằm ở `target/CoChanNhan-2.3.0.jar`.

**Cách 2 – không cần máy tính:** tạo một repository GitHub, tải toàn bộ thư mục lên
(giữ cả `.github/`), mở tab **Actions** → **Build plugin** → tải artifact `CoChanNhan-jar`.

Chép jar vào `plugins/` rồi khởi động lại server.

## Cách chơi
1. Admin phát đồ: `/gu admin giveitem <tên> nguyet_quang`, `/gu admin nguyenthach <tên> 16`
2. Cầm cổ, chuột phải lần 1 để **luyện hóa** (nhận chủ), các lần sau để **thi triển**.
3. Kiếm kinh nghiệm: `/gu tuluyen`, giết quái, Xá Lợi Cổ, lệnh từ script.
4. Chạm bình cảnh thì `/gu dotpha`. Đại cảnh có tỉ lệ thất bại và tốn Nguyên Thạch.
5. `/gu luuphai <id>` chọn chủ tu (+20% sát thương). Dùng cổ phái nào tích đạo ngân phái đó.
6. Sát chiêu: luyện hóa đủ cổ → `/gu hoc <id>` → **Shift + F** để tung.

Tư chất mặc định là Đinh (tối đa 2 chuyển). Đổi: `/gu admin tuchat <tên> JIA`.

## Cảnh giới lưu phái và bản mệnh cổ
- Dùng cổ, tung sát chiêu, luyện hóa cổ mới và tu luyện (chỉ phái chủ tu) đều tích điểm cho lưu phái.
- Phổ Thông → Chuẩn Đại Sư (300) → **Đại Sư (800)** → Chuẩn Tông Sư → Tông Sư → Đại Tông Sư. Mỗi bậc +5% sát thương.
- `/gu banmenh <id cổ>`: chọn bản mệnh cổ (+25% sát thương, giảm 20% tiêu hao). Chỉ đổi được lên cổ chuyển cao hơn.

## Thăng tiên (5 → 6 chuyển)
Cần: 5 chuyển Đỉnh Phong đầy kinh nghiệm, bản mệnh cổ 5 chuyển, 2 lưu phái đạt Đại Sư.
Xem bằng `/gu dieukien`, bắt đầu bằng `/gu dokiep`.

Người chơi vào khu 50×50 riêng (thế giới `ccn_thienkiep`), có vòng giới hạn, vượt 4 đợt:
Lôi Kiếp → Địa Tai → Tâm Ma Kiếp → Hạo Kiếp. Đòn chí mạng không làm chết hay rơi đồ, chỉ tính thất bại
(mất 50% kinh nghiệm, chờ 30 phút). Thoát game giữa chừng cũng là thất bại. Server tắt thì hủy, không phạt.

## Cổ Tiên (6 → 9 chuyển)
- **Không cần kinh nghiệm.** Mỗi lần vượt kiếp (`/gu dokiep`) lên 1 tiểu cảnh. Thành công thì chờ 60 phút;
  thất bại mất 50% tiên nguyên và chờ 30 phút. Kiếp mạnh dần theo chuyển.
- **Tiên nguyên thay hoàn toàn chân nguyên.** Không tự hồi, Nguyên Thạch không dùng được.
- Tiên khiếu sinh tiên nguyên mỗi giờ thực, kể cả khi thoát game (tối đa 24 giờ mỗi lần vắng):

| Phẩm chất | Tiên nguyên/giờ | Giáp Đẳng | Thập Tuyệt |
|---|---|---|---|
| Hạ Đẳng | 3–5 | 40% | 0% |
| Trung Đẳng | 6–9 | 35% | 0% |
| Thượng Đẳng | 10–13 | 20% | 30% |
| Siêu Đẳng | 15–20 | 5% | 70% |

- Mọi con số ở đây sửa trong `thienkiep.yml`.

### Các loại tiên nguyên
| Chuyển | Loại | Id dùng trong lệnh |
|---|---|---|
| 6 | Thanh Đề Tiên Nguyên | `thanh_de` |
| 7 | Hồng Táo Tiên Nguyên | `hong_tao` |
| 8 | Bạch Lệ Tiên Nguyên | `bach_le` |
| 9 | Hoàng Hạnh Tiên Nguyên | `hoang_hanh` |

- Tiên khiếu sinh ra loại ứng với chuyển hiện tại; loại cũ vẫn giữ lại.
- 1 viên bậc trên đáng giá 100 viên bậc dưới (tỉ lệ lấy theo mod cotienaddon). Bậc trên trả được cho cổ bậc dưới,
  tự động, sau khi đã dùng hết bậc dưới. Bậc dưới không trả được cho cổ bậc trên.
- Mới lên 7, 8, 9 chuyển thì chưa có loại mới; đợi đợt sản xuất kế tiếp.

### Tiêu hao
- **Cổ 1–5 chuyển:** 1 Thanh Đề đổi ra **1000 lượt** dùng, plugin tự đổi khi hết lượt.
  Sát chiêu và luyện hóa tính 2 lượt.
- **Cổ 6–9 chuyển:** 1 viên đúng loại của cổ mỗi lần dùng; sát chiêu và luyện hóa 2 viên.

## Cập nhật từ bản cũ
**Từ 2.2:** đổi tên hoặc xóa `thienkiep.yml` để có các mục mới. Số tiên nguyên đang có được tính vào loại
của chuyển hiện tại. Vật phẩm cổ đã phát giữ mô tả cũ.

Plugin không ghi đè file cấu hình đã có. Đổi tên (để giữ bản cũ) hoặc xóa `plugins/CoChanNhan/gu.yml`,
`killermoves.yml`, `paths.yml` rồi khởi động lại. `thienkiep.yml` được tạo mới. Dữ liệu người chơi giữ nguyên.

## Xem cổ và sát chiêu
`/gu listgu <lưu phái|trang>` và `/gu hoc <lưu phái|trang>`.
Hiệu ứng mới `VUNG`: `{loai: VUNG, sat-thuong: 10, ban-kinh: 4, tam: 16, lan: 5, hat: FLAME}`
đánh nhiều đợt tại điểm đang nhìn.

## Lệnh người chơi
`/gu info | tuluyen | dotpha | luuphai [id] | banmenh [cổ] | dieukien | dokiep | listgu [phái|trang] | dung <cổ> | hoc <chiêu> | chon <chiêu> | chieu <chiêu>`

## Lệnh admin / cho plugin khác (chạy được từ console)
| Lệnh | Tác dụng |
|---|---|
| `/gu admin exp <p> <số>` | cộng kinh nghiệm (dừng ở bình cảnh) |
| `/gu admin rank\|stage <p> <số>` | đặt chuyển / tiểu cảnh |
| `/gu admin essence <p> <số>` | cộng/trừ chân nguyên (Cổ Tiên: tiên nguyên) |
| `/gu admin tiennguyen <p> <số> [loại]` | cộng/trừ tiên nguyên (bỏ loại = loại của chuyển hiện tại) |
| `/gu admin tienkhieu <p> <ha\|trung\|thuong\|sieu>` | đặt phẩm chất tiên khiếu |
| `/gu admin taonghe <p> <phái> <điểm>` | cộng điểm cảnh giới lưu phái |
| `/gu admin banmenh <p> <cổ>` / `xoabanmenh <p>` | đặt / xóa bản mệnh cổ |
| `/gu admin dokiep <p>` / `huykiep <p>` | ép độ kiếp (từ 5 chuyển) / hủy |
| `/gu admin tuchat <p> <DING\|BING\|YI\|JIA\|THAP_TUYET>` | tư chất |
| `/gu admin thechat <p> <id>` | Thập Tuyệt Thể |
| `/gu admin luuphai <p> <id>` | đổi chủ tu |
| `/gu admin addgu\|learn <p> <id>` | cho cổ / sát chiêu |
| `/gu admin giveitem <p> <cổ> [số]` | phát item cổ |
| `/gu admin nguyenthach <p> <số>` | phát Nguyên Thạch |
| `/gu admin cast <p> <chiêu>` | ép tung sát chiêu, không tốn gì |
| `/gu admin reload` | nạp lại cấu hình |

## Nối với plugin khác
- **MythicMobs 5** – chép 3 thư mục trong `examples/MythicMobs/` vào `plugins/MythicMobs/`, rồi `/mm reload`.
  - Gọi skill Mythic từ cổ/sát chiêu: `{loai: MYTHIC, skill: TênSkill}`
  - Dùng item Mythic làm cổ: thêm `mythic-item: TênItem` vào gu.yml
  - Kinh nghiệm theo từng mob: `kinh-nghiem-giet-quai.mythicmobs` trong config.yml
- **Skript** – xem `examples/Skript/cochannhan.sk`. Chiều ngược lại: khai báo lệnh trong `su-kien` ở config.yml.
- **PlaceholderAPI** (scoreboard, tab, hologram...) – `%ccn_chuyen% %ccn_giai% %ccn_exp% %ccn_exp_can% %ccn_channguyen% %ccn_channguyen_max% %ccn_luuphai% %ccn_tuchat% %ccn_daongan_<id>% %ccn_canhgioi_<id>% %ccn_banmenh% %ccn_dokiep% %ccn_tiennguyen% %ccn_tienkhieu% %ccn_tiennguyen_thanh_de% (hong_tao, bach_le, hoang_hanh) %ccn_loaitiennguyen% %ccn_luotphamco%`
- **Plugin Java** – `GuZhenRenAPI` và sự kiện `CultivationExpGainEvent`, `BreakthroughEvent`, `GuUseEvent`.

## Thêm cổ mới (không cần build lại)
```yaml
hoa_cau:
  ten: "Hỏa Cầu Cổ"
  chuyen: 2
  luu-phai: viem
  vat-lieu: MAGMA_CREAM
  chan-nguyen: 15
  hoi-chieu: 6
  mo-ta: "Cầu lửa"
  hieu-ung:
    - {loai: TIA, sat-thuong: 9, tam: 16, hat: FLAME, chay: 4}
```
Sau khi sửa: `/gu admin reload`. Id viết không dấu, tránh `no`, `yes`, `on`, `off` (YAML hiểu thành đúng/sai).

## Khác bản cũ
- Dữ liệu người chơi được lưu ở `plugins/CoChanNhan/players/`.
- Lệnh đặt tu vi, thêm cổ giờ cần quyền `cochannhan.admin`.
- Cổ, sát chiêu, lưu phái nằm trong file YAML thay vì viết cứng. Tên dùng id không dấu.
- Nhiều cổ trong bản này được đặt ra để cân bằng lối chơi, không phải đều có trong nguyên tác.

## Nên thử trên server thử nghiệm trước
1. `/gu admin rank <tên> 5`, `stage <tên> 4`, `banmenh <tên> van_toan_niem`, `taonghe <tên> kiem 800`, `taonghe <tên> tri 800`.
2. `/gu admin dokiep <tên>`: kiểm tra khu 50×50, vòng giới hạn, 4 đợt, quay về chỗ cũ.
3. Thử thua (đứng yên chịu sét) và thử thoát game giữa chừng.
4. Sau khi thăng tiên: dùng một phàm cổ, xem có đổi 1 Thanh Đề thành 1000 lượt; `/gu info` xem lượt còn lại.
5. `/gu admin rank <tên> 7`, `tiennguyen <tên> 1 hong_tao`: dùng tiên cổ 6 chuyển khi đã hết Thanh Đề.
