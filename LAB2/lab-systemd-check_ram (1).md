# Lab: Dịch vụ giám sát tài nguyên hệ thống với systemd

## 1. Mô hình

Một máy chủ Linux chạy dịch vụ `check_ram`. Dịch vụ do systemd quản lý, cứ mỗi 10 giây ghi mức dùng CPU, RAM, Disk vào journal.

## 2. Các bước thực hiện

### Bước 1: Viết script đo tài nguyên

Tạo file `/usr/local/bin/check_ram.sh`:

```bash
#!/bin/bash

while true; do
    echo "===== $(date '+%Y-%m-%d %H:%M:%S') ====="
    echo "--- CPU / Load average ---"
    uptime
    top -bn1 | grep "Cpu(s)"
    echo "--- RAM ---"
    free -h
    echo "--- Disk ---"
    df -h /
    echo
    sleep 10
done
```

Cấp quyền thực thi và chạy thử bằng tay trước:

```bash
sudo chmod +x /usr/local/bin/check_ram.sh
/usr/local/bin/check_ram.sh     
```

### Bước 2: Viết file `.service`

Unit file là bản khai báo để systemd biết: chạy lệnh gì, chạy lúc nào, lỗi thì xử lý ra sao.

- `Type=simple`: Tiến trình chạy foreground, systemd theo dõi trực tiếp
- `ExecStart`: Lệnh khởi chạy (bắt buộc dùng đường dẫn tuyệt đối, phải đúng tên script)
- `Restart=on-failure`: Tự chạy lại khi bị kill hoặc thoát với mã lỗi
- `RestartSec=3`: Chờ 3 giây rồi mới chạy lại
- `User=nobody`: Chạy bằng quyền thấp, vì script chỉ đọc thông tin hệ thống
- `WantedBy=multi-user.target`: Điều kiện để `enable` hoạt động (tự chạy khi boot)

Tạo file `/etc/systemd/system/check_ram.service`:

```ini
[Unit]
Description=Dich vu kiem tra tai nguyen he thong dang su dung (CPU, RAM, Disk)
After=multi-user.target

[Service]
Type=simple
ExecStart=/usr/local/bin/check_ram.sh
Restart=on-failure
RestartSec=3
User=nobody

[Install]
WantedBy=multi-user.target
```

### Bước 3: Quản trị dịch vụ bằng systemctl

`systemctl` là công cụ điều khiển vòng đời dịch vụ. 

- `daemon-reload`: Nạp lại file unit
- `start` / `stop` / `restart`: Điều khiển tức thời
- `enable` / `disable`: Bật/tắt tự chạy khi boot
- `status`: Xem trạng thái và vài dòng log cuối
- `mask`: Chặn hẳn, không cho start

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now check_ram    
systemctl status check_ram
sudo systemctl restart check_ram
sudo systemctl stop check_ram
sudo systemctl disable check_ram
```

## 3. Các bước kiểm tra

| # | Kiểm tra | Lệnh | Kết quả mong đợi |
|---|---|---|---|
| 1 | Cú pháp file unit | `systemd-analyze verify /etc/systemd/system/check_ram.service` | Không báo lỗi |
| 2 | Dịch vụ đang chạy | `systemctl is-active check_ram` | `active` |
| 3 | Bật khi boot | `systemctl is-enabled check_ram` | `enabled` |
| 4 | Có log định kỳ | `journalctl -u check_ram -n 20` | Mỗi dòng log có dạng `tên-máy check_ram.sh[PID]: ...`, gồm các mục CPU, RAM (`Mem`, `Swap`), Disk (`/dev/sda2 ... /`), lặp lại mỗi 10 giây |
| 5 | Theo dõi realtime | `journalctl -u check_ram -f` | Cứ 10 giây xuất hiện thêm một khối mới |
| 6 | Tự phục hồi | `sudo kill -9 $(systemctl show -p MainPID --value check_ram)` rồi `systemctl status check_ram` | PID mới, log có `Scheduled restart job` |
| 7 | Dừng dịch vụ | `sudo systemctl stop check_ram` rồi `journalctl -u check_ram -n 5` | `is-active` = `inactive`. Log hiện `Stopping check_ram.service`, `Deactivated successfully.`, `Stopped check_ram.service` và dòng `Consumed ... CPU time` (tổng CPU và RAM đã dùng), sau đó không còn log mới |
| 8 | Thấy tải CPU tăng | `timeout 20 sh -c 'while :; do :; done' &` rồi `journalctl -u check_ram -f` | Dòng `%Cpu(s)` có `us` tăng rõ rệt trong khối log kế tiếp |
| 9 | Sống sau reboot | `sudo reboot`, đăng nhập lại, `systemctl is-active check_ram` | `active` |

Dòng cần thấy trong `status` là `Active: active (running)`.

## 4. Kết luận

### 4.1. Kiến thức nắm được

- Quan hệ giữa script, unit file và systemd: script làm việc, unit khai báo, systemd giám sát.
- Phân biệt `start` với `enable`: 
    + `start` khởi chạy ngay trong phiên đó
    + `enable` khởi chạy sao khi khởi động lại hệ thống
- Phân biệt `stop` với `disable`:
    + `stop` dừng ngay tiến trình đang chạy
    + `disable` giống như với enable phải chờ khởi động lại hệ thống mới dừng tiến trình
- `Restart=on-failure` giúp dịch vụ tự phục hồi khi process của service bị kill.

### 4.2. Khó khăn

- Tên script trong `ExecStart` phải khớp tuyệt đối với file thật, sai một chữ là dịch vụ không chạy.
- Sửa `.service` xong nhưng hành vi không đổi vì quên nạp lại cấu hình.
- Quên cấp quyền cho file `.sh` dẫn tới lỗi status=203/EXEC

### 4.3. Lỗi gặp phải và cách fix

| Lỗi | Nguyên nhân | Cách fix |
|---|---|---|
| `status=203/EXEC` | `ExecStart` trỏ tới `monitor.sh` nhưng script thật là `check_ram.sh`; hoặc thiếu quyền `x` | Sửa `ExecStart` cho đúng tên, `chmod +x` |
| Sửa unit không có tác dụng | Chưa nạp lại cấu hình | `systemctl daemon-reload` rồi `restart` |
| `Unit check_ram.service not found` | File đặt sai thư mục hoặc sai tên | Đặt đúng `/etc/systemd/system/` |
| Dịch vụ `failed` liên tục | Lỗi trong script | `journalctl -u check_ram -xe` |

### 4.4. Bài học rút ra

- Chạy tay test file `.sh` trước rồi mới đưa vào file unit. Khi lỗi sẽ biết lỗi ở đâu.
- Tên và đường dẫn giữa script và unit file phải đối chiếu lại sau mỗi lần đổi tên.
- Gặp vấn đề dùng `journalctl -u name_service.service -f` để xem thử vấn đề là gì và từng bước xử lý.
