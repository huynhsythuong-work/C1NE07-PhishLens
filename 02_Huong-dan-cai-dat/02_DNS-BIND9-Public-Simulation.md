**Hướng dẫn cài đặt BIND9 Public DNS authoritative giả lập**

> **Đầu tiên mạng của máy DNS phải trùng với mạng nội bộ modem (tức là giả lập Internet bên ngoài) vì vậy nên sẽ để card mạng của DNS public này là bridge với card wifi để trùng dải địa chỉ.**
>
> **Với cài đặt DNS public giả lập hiện tại sẽ có địa chỉ là 192.168.1.90. Và DNS của client bên ngoài trỏ về 192.168.1.90 và tắt ipv6.**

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

*// Cho phép truy vấn từ mạng LAN*

*acl LAN { 192.168.1.0/24; 10.10.10.0/24; };*

*options {*

*directory \"/var/cache/bind\";*

*allow-query { localhost; LAN; };*

*recursion yes;*

*// DNS forwarder ra Internet thật (nếu cần)*

*forwarders { 1.1.1.1; 8.8.8.8; };*

*dnssec-validation auto;*

*listen-on { any; };*

*listen-on-v6 { none; };*

*};*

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

zone \"c1ne07.vn\" {

type master;

file \"/etc/bind/zones/db.c1ne07.vn\";

};

zone \"1.168.192.in-addr.arpa\" {

type master;

file \"/etc/bind/zones/db.192.168.1.rev\";

};

**Kiểm tra thiết lập, nếu không hiển thị tức là không lỗi cú pháp**

named-checkconf /etc/bind/named.conf.local

4.  **Thiết lập phân giải thuận "c1ne07.vn" (Forward DNS)**

**Tạo thư mục zone, sao chép "db.0"**

**#Vị trí là đang tại /etc/bind**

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
cp db.0 zones/db.c1ne07.vn
```

**Kiểm tra:**

```bash
cd /etc/bind/zones
```

```bash
ls -alh
```

**Tùy chỉnh nội dung "c1ne07.vn"**

```bash
nano db.c1ne07.vn
```

**#Thay thế bằng nội dung:**

\$TTL 3600

@ IN SOA ns1.c1ne07.vn. root.c1ne07.vn. (

2025101501 ; Serial

3600 ; Refresh

1800 ; Retry

1209600 ; Expire

3600 ) ; Minimum

IN NS ns1.c1ne07.vn.

ns1 IN A 192.168.1.90

mx IN A 192.168.1.252

@ IN MX 10 mx.c1ne07.vn.

**Kiểm tra tập tin bằng "named-checkconf"**

named-checkzone c1ne07.vn db.c1ne07.vn

named-checkzone c1ne07.vn /etc/bind/zones/db.c1ne07.vn

5.  **Thiết lập phân giải nghịch "c1ne07.vn.rev" (Reverse DNS)**

**#Vị trí hiện tại /etc/bind/zones**

```bash
cd /etc/bind/zones
```

```bash
nano db.192.168.1.rev
```

**Tùy chỉnh nội dung "db.192.168.1.rev"**

**#Thay thế nội dung**

\$TTL 3600

@ IN SOA ns1.c1ne07.vn. root.c1ne07.vn. (

2025101501 ; Serial

3600

1800

1209600

3600 )

IN NS ns1.c1ne07.vn.

90 IN PTR ns1.c1ne07.vn.

252 IN PTR mx.c1ne07.vn.

**Kiểm tra tập tin bằng "named-checkconf"**

named-checkzone 192.168.1.rev db.192.168.1.rev

named-checkzone 192.168.1.rev /etc/bind/zones/db.192.168.1.rev

6.  **Khởi động lại dịch vụ và kiểm tra**

```bash
systemctl restart named
```

(hoặc bind9)

Systemctl status named

(hoặc bind9)

**Trỏ máy Internet giải lập về DNS Public giả lập**

> Trên máy window 192.168.1.x (máy giả lập ngoài internet), đặt DNS = 192.168.1.90 và tắt chế độ ipv6, vì window luôn ưu tiên ipv6 trước

**Sử dụng nslookup**

```bash
nslookup mx.c1ne07.vn
```

**Kết quả:**

**Name:** mx.c1ne07.vn

**Address:** 192.168.1.252 (địa chỉ WAN của hệ thống)

> **Tiếp theo là cấu hình NAT trên Pfsense để có thể NAT tới DMZ chứa MTA Postfix**
>
> Vào **pfSense → Firewall → NAT → Port Forward →** Add:

- **Interface:** WAN

- **Protocol:** TCP

- **Destination:** WAN Address (192.168.1.252)

- **Destination** Port: 25

- **Redirect target IP:** 10.10.30.10

- **Redirect target port:** 25

- **Description:** "SMTP từ WAN → Postfix DMZ"

> Tick "Add associated filter rule".
>
> **Save →** Apply Changes.
>
> **Kiểm tra lại Rule Firewall**
>
> Vào **Firewall → Rules → WAN**. Đảm bảo có rule **Allow TCP 25** tới DMZ. Nếu chưa có thì thêm thủ công:

- Action: Pass

- Interface: WAN

- Protocol: TCP

- Source: any

- Destination: WAN address

- Destination port: 25

**Kết nối thử từ máy Client ngoài Internet giả lập:**

- Nhấn **Start** → gõ "Windows Features"

- Chọn **Turn Windows features on or off**

- Kéo xuống → tick vào ô **Telnet Client**

- Nhấn **OK** → đợi vài giây để Windows cài

> **Kết nối đến mail server MX của domain c1ne07.vn ở IP WAN giả 192.168.1.252 (qua NAT vào DMZ):**
>
> telnet mx.c1ne07.vn 25
>
> hoặc
>
> telnet 192.168.1.252 25
>
> **Nếu thành công, bạn sẽ thấy màn chào Postfix kiểu:**
>
> 220 mx.c1ne07.vn ESMTP
>
> **Gửi mail test thủ công (SMTP)**
>
> **Gõ từng dòng theo đúng thứ tự (sau mỗi dòng nhấn Enter):**
>
> EHLO test.client
>
> MAIL FROM:\<noob@company.vn\>
>
> RCPT TO:\<huynhsythuong@c1ne07.vn\>
>
> DATA
>
> From: noob@company.vn
>
> To: huynhsythuong@c1ne07.vn
>
> Subject: Test telnet SMTP từ Windows
>
> Xin chào, đây là thư test gửi trực tiếp bằng Telnet qua pfSense NAT vào Postfix.
>
> .
>
> QUIT
>
> **Nếu muốn thoát giữa chừng:**

- Nhấn Ctrl + \] → hiện prompt Microsoft Telnet\>

- Gõ quit → Enter

> **Thành công thì mail sẽ được gửi vào hộp thư của huynhsythuong@c1ne07.vn\**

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
> ![response-policy-zone-bind](../assets/Cài đặt DNS Server BIND9 giả lập public_img001.png)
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
