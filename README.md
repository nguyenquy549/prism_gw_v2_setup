# Cài đặt PRISM Gateway V2

Tài liệu này ghi lại cấu hình trong dự án. Cấu hình thực tế trên Raspberry Pi có thể khác nếu đã thay đổi sau khi cài.

## 1. Cài các thành phần cơ bản

Trên Raspberry Pi, mở terminal tại thư mục gốc của dự án và chạy:

```bash
bash full_install.sh
```

Script cài các thư viện hệ thống, Mosquitto, Paho MQTT và sao chép cấu hình serial. Script này không cài Node-RED hoặc cấu hình network. Trong quá trình cài có thể cần xác nhận các câu hỏi của `apt`.

Lưu ý: script cài Mosquitto gọi `mosquitto -v` ở chế độ chạy tiền cảnh. Nếu bước này không tự kết thúc, cần kiểm tra trước khi tiếp tục; không mặc định rằng các bước phía sau đã chạy xong.

## 2. Cài Node-RED

Cài khi Raspberry Pi còn kết nối Internet:

```bash
bash Production/node-red/install.sh
```

Script cài Nginx và Node-RED, chép `Production/node-red/settings.js` sang thư mục `.node-red`, bật dịch vụ và cấu hình Nginx. Nếu có user hệ điều hành `admin`, script chép cấu hình vào `/home/admin/.node-red/settings.js`. Việc sao chép này ghi đè cấu hình tài khoản vừa tạo trong trình cài Node-RED.

File flow `Production/node-red/prism_gw_nodered_flow_v1.0.0..json` có trong dự án nhưng script không tự import file này. Có thể import thủ công trong Node-RED nếu cần.

### Tài khoản cấu hình trong dự án

| Giao diện | Username | Password | Quyền |
| --- | --- | --- | --- |
| Node-RED editor, cổng 1880 | `admin` | `corehaus@2026` | Toàn quyền |
| Node-RED editor, cổng 1880 | `dev` | `corehaus@2026` | Toàn quyền |
| Dashboard `/ui` | `admin` | `Aa123456` | Truy cập HTTP dashboard |

Không cấu hình tài khoản `operation`. Đây là tài khoản Node-RED, không phải tài khoản Linux hoặc SSH.

Sau khi network hoạt động, có thể truy cập editor tại `http://192.168.21.1:1880/` và dashboard tại `http://192.168.21.1/ui`. Nếu truy cập qua mạng khác, thay địa chỉ IP bằng IP thực tế của Raspberry Pi, ví dụ `http://192.168.137.105/ui`. Dashboard yêu cầu flow và các node cần thiết đã được cài và triển khai.

### Cập nhật cấu hình lên Raspberry Pi đã cài

Chạy trong Command Prompt trên Windows, từ thư mục gốc dự án:

```cmd
scp Production\node-red\settings.js admin@192.168.21.1:/home/admin/.node-red/settings.js
ssh admin@192.168.21.1 "sudo systemctl restart nodered"
```

Nhập mật khẩu SSH của user Linux `admin` khi được hỏi. Các lệnh trên giả định Node-RED service sử dụng `/home/admin/.node-red/settings.js`; nếu service dùng user hoặc thư mục khác, cần cập nhật đúng file mà service sử dụng.

## 3. Cấu hình network

Chạy sau khi đã cài Node-RED. Chuẩn bị màn hình và bàn phím hoặc cách truy cập trực tiếp vì script thay đổi cấu hình mạng và có thể làm mất kết nối SSH:

```bash
cd Production/network
bash network_install.sh
```

Phải chạy từ thư mục `Production/network` vì script dùng đường dẫn tương đối. Script dừng NetworkManager và `dhcpcd`, đồng thời mask `wpa_supplicant`.

### Cấu hình trong dự án

| Thành phần | Giá trị |
| --- | --- |
| Wi-Fi SSID | `PRISM-GW` |
| Wi-Fi password | `Aa123456` |
| Wi-Fi | WPA2, 2.4 GHz, kênh 7 |
| `eth0` | `192.168.22.12/24`, gateway `192.168.22.1` |
| Bridge `br0` | `192.168.21.1/24`, nối `eth1` và `wlan0-ap` |
| DHCP | `192.168.21.100`–`192.168.21.200`, thời hạn 12 giờ |
| DNS cấp cho client | `8.8.8.8`, `8.8.4.4` |

Script giả định thiết bị có các interface `eth0`, `eth1` và `wlan0`. Cấu hình IP forwarding và NAT trong `rc.local` nhằm cho client truy cập mạng ngoài qua `eth0`; cần kiểm tra thực tế sau khi cài.

Để đổi tên hoặc mật khẩu Wi-Fi trước khi cài, sửa `ssid` và `wpa_passphrase` trong `Production/network/hostapd.conf`. Kiểm tra tên đang cấu hình trên Pi:

```bash
grep '^ssid=' /etc/hostapd/hostapd.conf
```

## 4. Khi SSH báo host key đã thay đổi

Nếu đã cài lại Pi hoặc xác minh được nguyên nhân thay đổi host key, trên Windows xóa key cũ của địa chỉ đó:

```cmd
ssh-keygen -R 192.168.21.1
ssh admin@192.168.21.1
```

Trước khi chấp nhận key mới, xác minh fingerprint trực tiếp trên Pi:

```bash
sudo ssh-keygen -lf /etc/ssh/ssh_host_rsa_key.pub
```

## Bảo mật

README này chứa mật khẩu dạng rõ. Chỉ lưu và chia sẻ tài liệu trong phạm vi được phép; đổi mật khẩu nếu tài liệu đã bị lộ. Mật khẩu trong `settings.js` được lưu dưới dạng bcrypt hash.
