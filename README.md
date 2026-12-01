# nfl: lõi launcher Minecraft 1.21.1 + NeoForge 21.1.240-250

Bước 1 của launcher Android: phần logic viết bằng Rust, không dùng thư viện ngoài.
**Đây chưa phải ứng dụng Android và chưa chơi được game.**

## Đã có

- Chỉ nhận NeoForge 21.1.240 đến 21.1.250, đổi bản bằng một tham số.
- Quản lý mod: đọc `neoforge.mods.toml` và mod nhúng (jar-in-jar); báo thiếu phụ thuộc, sai
  phiên bản, trùng mod, xung đột, mod Fabric/Forge, thư viện máy tính; cài, tắt, bật.
- Ghép hồ sơ NeoForge với 1.21.1, liệt kê tệp cần tải, đối chiếu SHA-1.
- Dựng tham số Java (heap theo RAM máy, G1), có chỗ cắm lớp đồ hoạ Android.

## Chưa có

| Việc | Ghi chú |
|---|---|
| Ứng dụng Android (giao diện, tải tệp) | Bước tiếp theo |
| Java 21 cho Android | Starling đang tải Java 25 (`starling-account/src/java.rs`), cần bản 21. Chưa xác nhận có bản Java 21 cho ARM 32-bit dùng ổn |
| Khởi động JVM trong ứng dụng | Tham khảo `packaging/android/native/java_launcher.c` của Starling |
| LWJGL và bộ dịch OpenGL | Thành phần C/Java có sẵn của bên khác; quyết định độ mượt |

## Chơi offline

Mặc định `nfl command` dùng tài khoản **offline**: không cần Microsoft, không cần Mojang duyệt
App ID. UUID tính từ tên giống cách server `online-mode=false` tính, nên cùng tên là cùng nhân
vật trên server. Server cần `online-mode=false` và nên đặt `enforce-secure-profile=false`.
Skin sẽ không hiện. Server bật `online-mode=true` sẽ từ chối bạn.

## Giới hạn cần biết

- Chưa chạy với tệp Minecraft/NeoForge thật (môi trường viết mã không có mạng tới Mojang và
  NeoForged). Test dùng hồ sơ giả lập và JVM 21 thật.
- Chưa kiểm tra từng bản 240-250 có trên Maven của NeoForged.
- `mods check` chỉ đọc thông tin mod tự khai: không lỗi không có nghĩa là chạy được trên điện thoại.
- Mức heap và cờ G1 là giá trị khởi điểm, chưa đo trên điện thoại. Máy 32-bit: heap tối đa
  mặc định 1280 MB (`--heap MB` để đổi), nhiều khả năng không đủ cho modpack lớn.
- Chưa biên dịch thử cho `armv7-linux-androideabi` (môi trường này không cài target đó).

## Chạy thử trên máy tính

Cần Rust 1.90 trở lên. Test cần thêm Python 3 và JDK 21.

```sh
cargo test --release
cargo build --release
alias nfl=$PWD/target/release/nfl

nfl versions
nfl install 250 ./mc          # in địa chỉ trình cài và lệnh java cần chạy
# ... tải và chạy trình cài NeoForge như hướng dẫn ...
nfl plan 250 ./mc --pc | sh scripts/fetch.sh ./mc
nfl plan 250 ./mc --pc | sh scripts/fetch.sh ./mc    # lần hai: tài nguyên

nfl mods add 250 ./mc/instances/neoforge-21.1.250/mods ten-mod.jar
nfl mods check 250 ./mc/instances/neoforge-21.1.250/mods
nfl command 250 ./mc --name TenCuaBan   # xem tham số Java (offline)
```

`nfl command ... --run` chạy `java` với các tham số đó. Đăng nhập Microsoft chưa có: dùng tài khoản
thật thì tự đặt `NFL_TOKEN` và `--uuid`. Trên điện thoại, về lý thuyết `mods list/check/add` chạy được trong Termux
(`pkg install rust`), chưa thử.

## Mã nguồn

| Tệp | Việc |
|---|---|
| `src/mods.rs` | quản lý và kiểm tra mod |
| `src/launch.rs` | version JSON, tải tệp, tham số Java |
| `src/version.rs` | so phiên bản, dải NeoForge |
| `src/zip.rs`, `json.rs`, `toml.rs`, `sha1.rs` | bộ đọc tự viết (có thể thay bằng crate chuẩn sau này) |
