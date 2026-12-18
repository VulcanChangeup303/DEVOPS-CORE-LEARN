Cài nginx và mariadb trên Kali (chỉ có card host-only) thông qua Ubuntu làm router (host-only + NAT).

# 1. Yêu cầu

- 2 VM VMware : Kali (A) và Ubuntu live-server (B).

- Kali chỉ có 1 card host-only, không có internet trực tiếp.

- Ubuntu có 2 card: host-only (chung với Kali) và NAT (ra internet).

- Cấu hình forward để Kali đi qua Ubuntu ra internet, cài nginx và mariadb.

- Biết mở/chặn IP và port bằng iptables.

# 2. Về mô hình

```text
Kali (eth0) --host-only-- Ubuntu ens33 | Ubuntu ens37 --NAT-- Internet
192.168.244.128          192.168.244.129   192.168.211.133 (gw 192.168.211.2)
```

| **Máy** | **Card** | **IP**                 | **Vai trò**                    |
|---------|----------|------------------------|--------------------------------|
| Ubuntu  | ens33    | 192.168.244.129        | Host-only, là gateway của Kali |
| Ubuntu  | ens37    | 192.168.211.133        | NAT, đường ra internet         |
| Kali    | eth0     | 192.168.244.128 (DHCP) | Host-only, IP có thể đổi       |

**Lưu ý:** Card nào có default via ... dev \<card\> trong ip route là card NAT.

# 3. Các bước thực hiện

## Bước 1. Ubuntu: bật forward và NAT

```bash
# Lưu rule tự động
sudo apt install iptables-persistent -y
sudo netfilter-persistent save
# NAT: dải host-only đi ra card NAT
sudo iptables -t nat -A POSTROUTING -s 192.168.244.0/24 -o ens37 -j MASQUERADE
# Cho phép đi qua (chèn lên đầu để đứng trên rule của Docker)
sudo iptables -I FORWARD 1 -i ens33 -o ens37 -j ACCEPT
sudo iptables -I FORWARD 2 -i ens37 -o ens33 -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
# Lưu
sudo apt install -y iptables-persistent
sudo netfilter-persistent save
```

Ubuntu phải tự ra internet được trước: ip route có default via 192.168.211.2 dev ens37 và ping 8.8.8.8 thành công.

## Bước 2. Kali: đặt gateway và DNS

```bash
sudo ip link set eth1 down # nếu có card thừa cùng dải
sudo ip route add default via 192.168.244.129 dev eth0
echo "nameserver 8.8.8.8" | sudo tee /etc/resolv.conf
```

## Bước 3. Kali: kiểm tra từng tầng

```bash
ping -c2 192.168.244.129 # 1. tới Ubuntu
ip route # 2. phải có default via 192.168.244.129
ping -c2 8.8.8.8 # 3. ra internet
ping -c2 google.com # 4. DNS
```

## Bước 4. Kali: cài nginx và mariadb

```bash
sudo apt update
sudo apt install -y nginx mariadb-server
sudo systemctl enable --now nginx mariadb
```

Kali không có gói mysql, thử với mariadb-server.
![Tải thành công nginx](install_nginx_success.png)

*Tải thành công trả về kết quả này*

## Kiểm tra rule đã có chưa

```bash
sudo iptables -L FORWARD -n -v --line-numbers
sudo iptables -t nat -L POSTROUTING -n -v --line-numbers
sudo iptables -C FORWARD -i ens33 -o ens37 -j ACCEPT && echo CO || echo KHONG
```

# 5. Lỗi đã gặp và cách fix

## Lỗi 1. Ping được Ubuntu nhưng ping 8.8.8.8 báo Network is unreachable
![Kali ping được Ubuntu (192.168.244.129)](kali_ping_ubuntu.png)

*Kali ping được Ubuntu (192.168.244.129)*

![Ping 8.8.8.8 thất bại](ping_fail.png)

*Ping 8.8.8.8 thất bại*

![ip route của Kali: không có dòng default](thieu_gateway.png)

*ip route của Kali: không có dòng default*

**Nguyên nhân:** Kali không có default gateway (DHCP host-only không cấp gateway).

**Fix:** thêm route mặc định trỏ về IP host-only của Ubuntu. Gateway phải cùng dải với Kali, không dùng IP card NAT 192.168.211.x.

## Bảng tóm tắt các lỗi

| **Triệu chứng**                  | **Nguyên nhân**                          | **Cách fix**                                                             |
|----------------------------------|------------------------------------------|--------------------------------------------------------------------------|
| Kali không ping được Ubuntu      | Hai VM khác VMnet                        | VMware \> Network Adapter, chọn cùng một VMnet host-only                 |
| Route trùng, ping chập chờn      | Kali có 2 card cùng dải                  | sudo ip link set eth1 down                                               |
| IP Kali tự đổi (.170 thành .128) | DHCP cấp IP động                         | Dùng cả dải /24 trong rule, hoặc đặt IP tĩnh                             |
| Ra ngoài nhưng không có phản hồi | Thiếu MASQUERADE hoặc sai card -o        | Thêm MASQUERADE với -o ens37                                             |
| Rule chặn không có tác dụng      | Rule chặn nằm dưới ACCEPT                | Chèn bằng -I FORWARD 1, không dùng -A                                    |
| Mất rule sau reboot              | Chưa lưu                                 | netfilter-persistent save                                                |
| Temporary failure resolving      | Thiếu DNS (ping IP được, ping tên không) | echo "nameserver 8.8.8.8" \| sudo tee /etc/resolv.conf                   |
| Ign khi cài đặt nginx            | Danh sách gói cũ (Kali rolling)          | apt update, hoặc apt update --fix-missing                                |
| Unable to locate package mysql   | Kali không có gói mysql                  | apt install mariadb-server                                               |

## Các bước tìm lỗi để tìm hướng xử lý

```bash
# Kali
ping -c2 192.168.244.129 # lỗi: kiểm tra xem đúng dải mạng chưa
ip route # thiếu default: thêm gateway
ping -c2 8.8.8.8 # lỗi: xem Ubuntu (forward, NAT)
ping -c2 google.com # lỗi: thêm DNS
```


# 6. Kiến thức cần nhớ

| **Tình huống**                   | **Chain**         | **Ghi chú**               |
|----------------------------------|-------------------|---------------------------|
| Ai đó SSH vào Ubuntu             | INPUT             | Đi vào chính máy          |
| Ubuntu tự apt update             | OUTPUT            | Đi ra từ chính máy        |
| Kali đi xuyên Ubuntu ra internet | FORWARD           | Chặn Kali phải viết ở đây |
| Đổi IP nguồn khi ra ngoài        | nat / POSTROUTING | SNAT, MASQUERADE          |
| Chuyển port vào máy khác         | nat / PREROUTING  | DNAT                      |

- **Thứ tự:** iptables khớp từ trên xuống, gặp rule khớp là dừng. Rule chặn chèn bằng -I, rule cho phép thêm bằng -A.

- **Hai chiều:** cho phép đi ra thì phải có rule ESTABLISHED,RELATED cho chiều về.

- **Policy DROP đặt sau cùng** để không tự khóa SSH.

- **MASQUERADE và SNAT:** cùng đổi IP nguồn. SNAT ghi cứng IP, MASQUERADE tự lấy IP hiện tại của card nên dùng cho IP động (DHCP).

