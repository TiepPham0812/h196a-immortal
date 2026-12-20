# h196a-immortal — OpenWrt riêng cho ZTE ZXHN H196A V9

Bản build OpenWrt riêng cho ZTE ZXHN H196A V9 (SoC Sanechips ZX279128S, Wi-Fi MT7603E 2.4 GHz + MT7613BE 5 GHz).
Tách từ `gianguyen14/h196a-openwrt` (commit `2c6ef39`, 19/12/2026) và **không còn đồng bộ với repo gốc**.

## Khác với bản gốc

- **Sửa 5 GHz:** MT7613BE chỉ chạy 5 GHz nhưng mt76 nạp nó qua nhánh MT7663 hai băng, nên radio1 hiện thêm 14 kênh 2.4 GHz.
  Device tree thêm `ieee80211-freq-limit = <5000000 6000000>` cho radio1 (`target/dts/zx279128s-zte-zxhn-h196a-v9.dts`).
- **Sửa client 5 GHz trên kênh DFS (52–144):** driver mt7615 báo firmware chế độ DFS cả khi chỉ chạy client,
  firmware MT7663 chặn phát nên client không xác thực được. Bản vá `target/patches-mt76/910-*.patch` chỉ bật chế độ DFS
  khi có interface AP/mesh/IBSS đang phát beacon.
- **Firmware client cho chip 5 GHz (MT7663):** thêm `kmod-mt7663-firmware-sta` (`mt7663pr2h.bin` + `mt7663_n9_v3.bin`).
  Driver ưu tiên firmware này; firmware AP cũ vẫn có sẵn. Muốn quay lại firmware AP: thêm dòng
  `mt7615_common prefer_offload_fw=0` vào `/etc/modules.d/mt7615-common` rồi khởi động lại.
- **Cấu hình mặc định** (`target/base-files/etc/uci-defaults/98-h196a-local`, chạy ở lần khởi động đầu):
  LAN `192.168.41.1/24`, hostname `H196A`, múi giờ Asia/Ho Chi Minh, Country Code Wi-Fi `VN`.
- **Tự đăng Release:** mỗi lần build trên nhánh `main` thành công, GitHub Actions tạo một Release `build-N` chứa
  `factory.bin`, `sysupgrade.bin` và `sha256sums.txt`.
- Bỏ các workflow kiểm thử của repo gốc (viết cho repo dùng git SHA-256).

## Nạp

| Máy đang chạy | File | Nạp ở đâu |
|---|---|---|
| Firmware ZTE gốc (Brazil `V9.0.0P3_ZT196`, C3–C13…) | `*-squashfs-factory.bin` | Web ZTE → Management & Diagnosis → System Management → Software Upgrade |
| OpenWrt | `*-squashfs-sysupgrade.bin` | LuCI → System → Backup / Flash Firmware |

**Bản này dùng OpenWrt lâu dài: đã tắt chế độ chạy thử 15 phút** (image có sẵn `/etc/h196a-trial-committed`), nên máy không
tự quay về firmware ZTE nữa. Slot firmware ZTE gốc (`peer_slot`) vẫn được giữ nguyên làm dự phòng; muốn quay về thì chạy
tay `zte-return-to-stock --confirm-erase` qua SSH. Nếu OpenWrt lên mà không vào được mạng: giữ nút Reset khi khởi động đến khi
đèn đỏ nháy nhanh (Failsafe), rồi SSH vào 192.168.1.1. Chi tiết: `docs/FLASHING.md`.

**Không bao giờ chọn "Force upgrade"** khi LuCI báo image check failed. Kiểm tra lại đúng file `.bin` (không phải file `.zip`).

## Build

Push lên `main` (thay đổi trong `target/**`) hoặc chạy tay workflow **H196A V9 full OpenWrt build check** trong tab Actions.
Mỗi lần build mất khoảng 1–1,5 giờ.

Tài liệu gốc của dự án: `docs/UPSTREAM-README.md`. Giấy phép: GPL-2.0 (xem `LICENSE`).
