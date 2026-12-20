# h196a-immortal — OpenWrt riêng cho ZTE ZXHN H196A V9

Bản build OpenWrt riêng cho ZTE ZXHN H196A V9 (SoC Sanechips ZX279128S, Wi-Fi MT7603E 2.4 GHz + MT7613BE 5 GHz).
Tách từ `gianguyen14/h196a-openwrt` (commit `2c6ef39`, 19/12/2026) và **không còn đồng bộ với repo gốc**.

## Khác với bản gốc

- **Sửa 5 GHz:** MT7613BE chỉ chạy 5 GHz nhưng mt76 nạp nó qua nhánh MT7663 hai băng, nên radio1 hiện thêm 14 kênh 2.4 GHz.
  Device tree thêm `ieee80211-freq-limit = <5000000 6000000>` cho radio1 (`target/dts/zx279128s-zte-zxhn-h196a-v9.dts`).
- **Sửa client 5 GHz với AP 160 MHz:** MT7613BE chỉ hỗ trợ tối đa 80 MHz, nhưng driver mt7615 khai báo cả 160 MHz và
  80+80 MHz. Khi AP phát 160 MHz (thường ở kênh 100–128), client chọn 160 MHz và mọi gói xác thực đều hỏng
  (`authentication … timed out`). Bản vá `target/patches-mt76/911-*.patch` bỏ khai báo 160 MHz cho MT7663.
  Bản vá `910-*.patch` (không bật chế độ DFS khi chỉ chạy client) vẫn giữ.
- **Sửa Reboot làm máy tắt hẳn:** đoạn tắt WiFi khi khởi động lại (`901`) gỡ đăng ký mac80211 và bị treo trên máy
  V9.0.1. Bản vá `912-*.patch` chỉ dừng IRQ/worker/DMA; phần PCIe vẫn reset và ngắt nguồn chip WiFi trước khi khởi động lại.
- **Đèn trạng thái:** xanh lá sáng đứng khi có Internet (có default route), đỏ sáng đứng khi mất mạng, không nháy.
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
