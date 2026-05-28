**Hướng dẫn cài đặt BIND9**

1.  **Cài đặt dịch vụ BIND9**

**Cập nhật:**

```bash
apt update -y && apt upgrade -y
```

**Cài đặt BIND9**

```bash
apt install bind9 bind9utils bind9-doc
```

**Khởi động dịch vụ và kiếm tra tình trạng**

```bash
systemctl restart bind9
```

(hoặc named)

```bash
systemctl status bind9
```

2.  **Thiết lập tập tin "named.conf.options"**

**Vị trí: /etc/bind/named.conf.options**

```bash
cd /etc/bind
```

```bash
ls -alh
```

**Dùng nano để tùy chỉnh nội dung:**

```bash
nano /etc/bind/named.conf.options
```

**Thêm nội dung vào named.conf.options:**

*//Cho phép traffic trong mạng .10.0-255*

acl LAN {10.10.10.0/24;};

*//Thêm các options*

options {

directory "/var/cache/bind";

allow-query { localhost; LAN; };

forwarders { 1.1.1.1; };

recursion yes;

};

**Kiểm tra thiết lập, nếu không hiển thị tức là không lỗi cú pháp**

named-checkconf /etc/bind/named.conf.options

3.  **Thiết lập file "name.conf.local"**

```bash
cd /etc/bind
```

```bash
ls -alh
```

**Đường dẫn: /etc/bind/named.conf.local**

```bash
nano /etc/bind/named.conf.local
```

**Thêm nội dung tùy chỉnh cho named.conf.local**

zone "c1ne07.vn" {

type master;

file "/etc/bind/zones/c1ne07.vn";

};

zone "c1ne07.vn.rev" {

type master;

file "/etc/bind/zones/c1ne07.local.rev";

};

**Kiểm tra thiết lập, nếu không hiển thị tức là không lỗi cú pháp**

named-checkconf /etc/bind/named.conf.local

4.  **Thiết lập phân giải thuận "c1ne07.vn" (Forward DNS)**

**Tạo thư mục zone, sao chép "db.0"**

**#Vị trí là đang tài /etc/bind**

```bash
cd /etc/bind
```

**#Tạo thư mục zones**

```bash
sudo mkdir zones
```

```bash
ls -alh
```

```bash
cat db.0
```

> **#Sao chép tập tin "db.0" và chỉnh sửa thành "c1ne07.vn" khi chuyển vào "zones"**

```bash
cp db.0 zones/c1ne07.vn
```

**Kiểm tra:**

```bash
cd /etc/bind/zones
```

```bash
ls -alh
```

**Tùy chỉnh nội dung "c1ne07.vn"**

**#Thay thế phần đầu nội dung**

c1ne07.vn. root.c1ne07.local.

**#Thêm bản ghi của DNS Server**

@ IN NS bind.c1ne07.vn.

bind IN A 10.10.10.30

**#Thêm bản ghi của các client**

mx IN A 10.10.30.10

imap IN A 10.10.10.30

![](../assets/Cài đặt DNS Server BIND9_img001.png)

**Kiểm tra tập tin bằng "named-checkconf"**

named-checkzone c1ne07.vn c1ne07.vn

named-checkzone c1ne07.vn /etc/bind/zones/c1ne07.vn

5.  **Thiết lập phân giải nghịch "c1ne07.vn.rev" (Reverse DNS)**

#Vị trí hiện tại /etc/bind

```bash
cd /etc/bind
```

#Sao chép tập tin "db.255" vào "zones" và đổi tên

```bash
cp db.255 zones/c1ne07.vn.rev
```

```bash
cd zones
```

```bash
ls -alh
```

Tùy chỉnh nội dung "c1ne07.vn.rev"

#Thay thế phần đầu nội dung

c1ne07.vn. root.c1ne07.vn.

#Thêm bản ghi của DNS Server

@ IN NS bind.c1ne07.vn.

bind IN A 10.10.10.30

30 IN PTR bind.c1ne07.vn

#Thêm bản ghi của các Client

20 IN PTR imap.c1ne07.vn

30.10 IN PTR mx.c1ne07.vn

**Kiểm tra tập tin bằng "named-checkconf"**

named-checkzone c1ne07.vn.rev c1ne07.vn.rev

named-checkzone c1ne07.vn.rev /etc/bind/zones/c1ne07.vn.rev

6.  **Khởi động lại dịch vụ và kiểm tra**

```bash
systemctl restart named
```

(hoặc bind9)

Systemctl status named

(hoặc bind9)

Tùy chỉnh nameserver cho máy client trỏ về 10.10.10.30

Sử dụng nslookup

```bash
nslookup bind.c1ne07.local
```

**Hướng dẫn cấu hình BIND9 RPZ (Response Policy Zone)**

**Đầu tiên, chỉnh sửa file named.conf.options:**

```bash
cd /etc/bind
```

**Kiểm tra danh sách file**

```bash
ls -alh
```

**Chỉnh sửa file named.conf.options:**

```bash
nano /etc/bind/named.conf.options
```

> **Thêm các dòng sau vào ô Options {....} để kích hoạt vùng chính sách phản hồi RPZ. (Dòng đầu tiên là comment)**
>
> //enable response policy zone.
>
> response-policy {
>
> zone \"rpz.local\";
>
> };
>
> ![response-policy-zone-bind](../assets/Cài đặt DNS Server BIND9_img002.png)
>
> **Lưu và đóng file lại.**
>
> ls -alh

**Kiểm tra thiết lập, nếu không hiển thị tức là không lỗi cú pháp**

> named-checkconf /etc/bind/named.conf.options
>
> **Sau đó mở file named.conf.local file:**
>
> nano /etc/bind/named.conf.local
>
> **Thêm vùng RPZ vào file:**

zone \"rpz.local\" {

type master;

file \"/etc/bind/db.rpz.local\";

allow-query { localhost; };

allow-transfer { 12.34.56.78; };

};

**Chú ý:**

- Điều quan trọng là bạn phải sử dụng một đường dẫn tuyệt đối thay vì một tên tệp đơn giản trong chỉ thị tệp, nếu không BIND sẽ giả định tệp nằm trong /var/cache/bind/.

- Vùng RPZ chỉ nên cho phép truy vấn từ localhost. Bạn không cần thêm máy khách mạng cục bộ.

- Thay thế 12.34.56.78 bằng địa chỉ IP của trình phân giải DNS BIND phụ, được phép thực hiện chuyển vùng. Nếu chỉ có một trình phân giải DNS, bạn có thể sử dụng localhost như sau: allow-transfer { localhost; };

> **Lưu và đóng file lại.**

**Kiểm tra thiết lập, nếu không hiển thị tức là không lỗi cú pháp**

named-checkconf /etc/bind/named.conf.local

> **Sau đó, chúng ta sẽ tạo zone file. Thay vì tạo 1 zone file mới hoàn toàn thì ta sẽ dùng file mẫu có sẵn. Copy nội dung của db.empty vào 1 file mới và đổi tên thành db.rpz.local**
>
> sudo cp /etc/bind/db.empty /etc/bind/db.rpz.local
>
> **Sau đó chỉnh sửa file db.rpz.local**
>
> sudo nano /etc/bind/db.rpz.local
>
> **Không cần phải thay đổi nội dung trong file. Ta chỉ cần thêm bản ghi DNS tùy chỉnh của mình. Ví dụ: nếu bạn có máy chủ Nextcloud trên mạng cục bộ với địa chỉ IP 192.168.0.103, thì bạn thêm bản ghi DNS sau, vì vậy máy khách Nextcloud không phải truy cập Internet để kết nối với máy chủ Nextcloud.**
>
> nextcloud.your-domain.com      A   192.168.0.103
>
> **Nếu bạn không muốn nhân viên mình truy cập các trang web khiêu dâm như pornhub.com, hãy thêm dòng sau vào tệp này để chặn toàn bộ tên miền pornhub.com.**
>
> \*.pornhub.com          CNAME  .
>
> **Kiểm tra**
>
> sudo named-checkzone rpz.local /etc/bind/db.rpz.local
>
> **Save and close the file. It's recommended to use a separate log file for RPZ to better analyze the log. To configure, edit the BIND main configuration file.**
>
> sudo nano /etc/bind/named.conf
>
> **Add the following lines to the file.**
>
> logging {
>
> channel rpzlog {
>
> file \"/var/log/named/rpz.log\" versions unlimited size 100m;
>
> print-time yes;
>
> print-category yes;
>
> print-severity yes;
>
> severity info;
>
> };
>
> category rpz { rpzlog; };
>
> };
>
> **Save and close the file. Then create the /var/log/named/ directory and make bind as the owner.**
>
> sudo mkdir /var/log/named/
>
> sudo chown bind:bind /var/log/named/ -R
>
> **Next, run the following command to check if there are syntax errors in the main configuration file. A silent output indicates no errors are found.**
>
> sudo named-checkconf
>
> **Then check the syntax of the RPZ zone files.**
>
> sudo named-checkzone rpz /etc/bind/db.rpz.local
>
> **If no errors are found, then restart BIND9.**
>
> sudo systemctl restart bind9
>
> **Now you can run the dig command on the BIND server to see if RPZ is working. For example, query a DNS record of a domain name which is included in the response policy zone.**
>
> dig A nextcloud.your-domain.com \@127.0.0.1
>
> **You should see something like below in the command output, which indicates the DNS response was served from local RPZ.**
>
> ;; AUTHORITY SECTION:
>
> rpz.local 86400 IN NS localhost.
>
> **You can also check the BIND9 query log.**
>
> sudo tail /var/log/named/rpz.log
>
> **You would see something like below, meaning the response was served from local RPZ.**
>
> (example.com): rpz QNAME **Local-Data rewrite** example.com via example.com.rpz.local
>
> Nguồn: [Set Up Response Policy Zone (RPZ) in BIND Resolver on Debian/Ubuntu](https://www.linuxbabe.com/ubuntu/set-up-response-policy-zone-rpz-in-bind-resolver-on-debian-ubuntu)
