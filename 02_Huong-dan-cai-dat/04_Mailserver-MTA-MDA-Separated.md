**HƯỚNG DẪN CÀI ĐẶT MAILSERVER (POSTFIX + DOVECOT)**

**QUÁ TRÌNH THỰC HIỆN**

1.  **CHUẨN BỊ MÁY ẢO MAIL SERVER UBUNTU SERVER (Postfix).**

> **IP: 10.10.30.10/24**

```bash
nano /etc/netplan/...
```

network:

version: 2

renderer: networkd

ethernets:

ens33:

dhcp4: no

addresses:

\- 10.10.30.10/24

routes:

\- to: default

via: 10.10.30.1

nameservers:

addresses: \[8.8.8.8\]

- **CẬP NHẬP hệ thống trên Ubuntu Ser**

**#dùng apt:**

> sudo apt update -y && sudo apt full-upgrade -y (có thể thêm --y để bỏ qua xác thực)

- **TÙY CHỈNH HOSTNAME cho máy**

**\# dùng lệnh hostnamectl :**

```bash
sudo hostnamectl set-hostname mx.c1ne07.vn (mình lấy cho domain luôn)
```

- **KHỞI ĐỘNG LẠI máy ảo ubuntu**

**\# dùng lệnh reboot:**

```bash
sudo reboot
```

2.  **CÀI ĐẶT VÀ CẤU HÌNH POSTFIX**

- **CÀI ĐẶT postfix và các thành phần**

**\# cài đặt bằng apt:**

```bash
sudo apt install postfix sasl2-bin
```

**\# chọn : NO CONFIGURATION**

> (do mình sẽ tự tùy chỉnh cấu hình nên mình sẽ chọn no configuration và dùng file config mặc định)

- **TẠO FILE CẤU HÌNH cho postfix**

**\# sao chép tập tin cấu hình mẫu**

```bash
cp /usr/share/postfix/main.cf.dist /etc/postfix/main.cf
```

**\# tùy chỉnh nội dung dùng nano**

```bash
sudo nano /etc/postfix/main.cf
```

 

- **TÙY CHỈNH NỘI DUNG cho tập tin main.cf**

> **\# Tùy chỉnh MAIL_OWNER (mail_owner hiểu như gán user để sử dụng cho postfix)**

mail_owner = postfix

**\# gán HOSTNAME và DOMAIN**

myhostname = mx.c1ne07.vn

mydomain = c1ne07.vn

(2 cái này giống nhau cũng được)

> **\# tùy chỉnh MYORIGIN (gán đối tượng tự động nếu như không khai báo hết cho user)**

myorigin = \$mydomain

**\# gán NETWORK_INTERFACE**

inet_interfaces = all

**\# gán MYDESTINATION (một nhóm vận chuyển local đối với email)**

mydestination = \$myhostname, localhost.\$mydomain, localhost, \$mydomain

> **\# gán LOCAL_RECIPIENT_MAPS (kiểm tra user của người nhận thuộc hệ thống)**

local_recipient_maps = unix:passwd.byname \$alias_maps

**\# gán network_style**

mynetworks_style = subnet

**\# gán DÃY MẠNG hoạt động của mình**

mynetworks = 127.0.0.0/8[, 10.10.10.0/24, 10.10.20.0/30, 10.10.30.0/24]{.underline}

 

**\# gán ALIAS_MAPS**

alias_maps = hash:/etc/aliases

alias_database = hash:/etc/aliases

**\# gán HỘP THƯ để chứa thư (ko có cài này thì ko có nhận thư được đâu)**

home_mailbox = Maildir/

**\# gán SMTP_BANNER**

smtpd_banner = \$myhostname ESMTP

**\# gán SENDMAIL_PATH (gán trình sử dụng)**

sendmail_path = /usr/sbin/postfix

**\# gán NEWALIASES_PATH (gán trình)**

newaliases_path = /usr/bin/newaliases

**\# gán MAILQ_PATH (gán trình sử dụng)**

mailq_path = /usr/bin/mailq

**\# gán SETGID_GROUP**

setgid_group = postdrop

**\# gán để không dùng các thiết lập**

#html_directory =

#manpage_directory =

#sample_directory =

#readme_directory =

**\# gán INET_PROTOCOLS (cái này mặc định rồi nên ko đổi cũng được)**

inet_protocols = ipv4

**- THÊM CÁC NỘI DUNG vào cuối**

**\# disable SMTP VRFY command**

disable_vrfy_command = yes

**\# require HELO command to sender hosts**

smtpd_helo_required = yes

**\# limit an email size**

**\# example below means 10M bytes limit**

message_size_limit = 10240000

**\# SMTP-Auth settings**

smtpd_sasl_type = dovecot

smtpd_sasl_path = inet:10.10.10.20:12345

smtpd_sasl_auth_enable = yes

smtpd_sasl_security_options = noanonymous

smtpd_sasl_local_domain = \$myhostname

smtpd_recipient_restrictions =

permit_mynetworks,

permit_sasl_authenticated,

reject_unauth_destination

virtual_transport = lmtp:inet:10.10.10.20:24

 

**- CẬP NHẬP ALIAS DATABASE**

**\# dùng lệnh:**

newaliases

> **#Kiểm tra kết nối giữa postfix và dovecot (cả 2 phải báo là succeeded! Hoặc 220)**

nc -vz 10.10.10.20 12345

nc -vz 10.10.10.20 24

**- KHỞI ĐỘNG LẠI dịch vụ**

\# khởi động lại dịch vụ

```bash
sudo systemctl restart postfix
```

\# kiểm tra tình trạng hoạt động

```bash
sudo systemctl status postfix
```

3.  **CÀI ĐẶT VÀ THIẾT LẬP DOVECOT**

- **CHUẨN BỊ MÁY ẢO MAIL SERVER (Postfix)**

```bash
nano /etc/netplan/...
```

network:

version: 2

renderer: networkd

ethernets:

ens33:

dhcp4: no

addresses:

\- 10.10.10.20/24

routes:

\- to: default

via: 10.10.20.1

nameservers:

addresses: \[8.8.8.8\]

- **CÀI ĐẶT dovecot bằng APT**

```bash
apt update -y && apt upgrade -y
```

**\# dùng apt để cài đặt :**

```bash
sudo apt -y install dovecot-core dovecot-pop3d dovecot-imapd
```

- **TÙY CHỈNH tập tin dovecot.conf**

**\# path:**

```bash
nano /etc/dovecot/dovecot.conf
```

**\# tìm gán thêm dòng**

listen = \*, ::

protocols = imap pop3 lmtp

**- TÙY CHỈNH tập tin 10-auth.conf**

**\# path:**

```bash
nano /etc/dovecot/conf.d/10-auth.conf
```

**\# thêm dòng**

disable_plaintext_auth = no

auth_mechanisms = plain login

 

\- TÙY CHỈNH tập tin 10-mail.conf

**\# path:**

```bash
nano /etc/dovecot/conf.d/10-mail.conf
```

**Khóa dòng:**

#mail_location = mbox:\~/mail:INBOX=/var/mail/%u

**\# thêm dòng**

mail_location = maildir:\~/Maildir

**- TÙY CHỈNH tập tin 10-master.conf**

**\# path:**

```bash
nano /etc/dovecot/conf.d/10-master.conf
```

**\# Khóa socket**

**\# Postfix smtp-auth**

#unix_listener /var/spool/postfix/private/auth {

#mode = 0666

#user = postfix

#group = postfix

#}

- **Thêm 2 block sau vào cuối file (đặt cùng cấp với các service khác):**

**\# Cho Postfix hỏi xác thực qua TCP (SASL)**

```bash
service auth {
```

inet_listener auth_external {

address = 0.0.0.0

port = 12345

}

}

**\# Cho Postfix chuyển mail vào Dovecot bằng LMTP qua TCP**

```bash
service lmtp {
```

inet_listener lmtp {

address = 0.0.0.0

port = 24

}

}

**#Khởi động lại**

```bash
sudo ufw allow 24/tcp
```

```bash
sudo ufw allow 12345/tcp
```

```bash
sudo systemctl restart dovecot
```

```bash
sudo systemctl status dovecot \--no-pager
```

```bash
sudo apt install -y dovecot-lmtpd dovecot-sieve (sau khi cài đặt)
```

- **Kiểm tra từ phía Postfix (máy 10.10.30.10)**

- Kiểm tra cổng **SASL**:

telnet 10.10.10.20 12345

\# hoặc

nc -vz 10.10.10.20 12345

- Kiểm tra cổng **LMTP**:

telnet 10.10.10.20 24

\# hoặc

nc -vz 10.10.10.20 24

Từ **Postfix (10.10.30.10)**:

telnet 10.10.10.20 12345

telnet 10.10.10.20 24

(Ctrl + \], quit để thoát)

- Set rule trên pfSense

| From | To | Port | Mục đích |
|---|---|---|---|
------------------ ------------------ -------------- -------------------------------------
| DMZ: 10.10.30.10 | LAN: 10.10.10.20 | TCP 12345 | Postfix hỏi Dovecot xác thực |
| DMZ: 10.10.30.10 | LAN: 10.10.10.20 | TCP 24 | Postfix đẩy mail vào Dovecot (LMTP) |

- Log cần xem khi có sự cố

- /var/log/dovecot.log hoặc /var/log/syslog

- Tìm các lỗi kiểu: auth: Fatal:, lmtp: Fatal:, bind() failed (port bị chiếm), Permission denied (nếu ông chưa comment socket cũ mà Postfix vẫn trỏ vào).

\- KHỞI ĐỘNG LẠI dịch vụ dovecot

```bash
sudo systemctl restart dovecot
```

```bash
sudo systemctl status dovecot
```

**4. CẤU HÌNH THÊM EMAIL ACCOUNT**

- **NỘI DUNG : sử dụng tài khoản USER của hệ thống cho tài khoản EMAIL**

```bash
cd /etc/dovecot
```

\- VD : tạo sythuong@seven.vn

\# tạo tài khoản : sythuong

adduser huynhsythuong

(cấu hình các thông tin cần thiết)

\- VD : tạo tuquyen@seven.vn

\# tạo tài khoản : tuquyen

adduser nguyentuquyen

(cấu hình các thông tin cần thiết)

\- VD : tạo quangminh@seven.vn

\# tạo tài khoản quangminh

adduser nguyenquangminh

(cấu hình các thông tin cần thiết)

**Kiểm tra user đã có trong hệ thống chưa**

```bash
cat /etc/passwd
```

**- CẬP NHẬP ALIAS bằng:**

newaliases

\- khởi động lại các dịch vụ postfix và dovecot

```bash
sudo systemctl restart dovecot
```

```bash
sudo systemctl restart postfix
```

```bash
sudo systemctl status dovecot
```

```bash
sudo systemctl status postfix
```

Kiểm tra user đã có trong hệ thống chưa

```bash
cat /etc/passwd
```

**5.5. CÀI ĐẶT THUNDERBIRD LÀM EMAIL CLIENT**

> \- Mình sẽ dùng THUNDERBIRD để làm EMAIL CLIENT (các bạn có thể dùng cái khác cũng được)

\- TÙY CHỈNH tập tin hosts (để phân giải)

**\# c:\\Windows\\System32\\Drivers\\etc\\hosts**

**\# thêm nội dung**

10.10.30.10 mx.seven.local

10.10.10.20 imap.seven.local

**#test**

Ping mx.seven.local

Ping imap.seven.local

**- CÀI ĐẶT THUNDERBIRD từ trang chủ**

**\# link : https:www.thunderbird.net/en-US/thunderbird/all/**

**\# chọn mục DOWNLOAD và cài đặt như một chương trình bình thường**

 

**- CẤU HÌNH thêm huynhsythuong@c1ne07.vn**

Nhập FULLNAME: thông tin tên

EMAIL ADDR: huynhsythuong@c1ne07.vn

PASSWORD: nhập pass của đã tạo trước đó

Chọn CONTINUES (nếu không tìm được thì vẫn tiếp tục bước phía dưới)

Chọn CONFIGURE MANUALLY

Hostname incoming: imap.c1ne07.vn

Port: 143

Chọn CONNECTION SECURITY là None

AUTHENTICATION METH là Password

Username sửa lại là huynhsythuong như đã cấu hình ở Dovecot

Hostname outgoing: mx.c1ne07.vn

Port: 25

Chọn CONNECTION SECURITY là None

AUTHENTICATION METH là Password

Username sửa lại là huynhsythuong như đã cấu hình ở Dovecot

(do mình chưa thiết lập SSL/TLS này nọ nên mặc định sẽ dùng thông thường)

Sau đó chọn re-test

> \- THỰC HIỆN TƯƠNG TỰ cho tài khoản <nguyenquangminh@c1ne07.vn> và nguyentuquyen@c1ne07.vn

 

\- Giờ thì có thể gửi MAIL qua lại giữa 3 tài khoản huynhsythuong, nguyenquangminh và nguyentuquyen

> LƯU Ý: nếu ko gửi được mail mà bị lỗi về alias thì bạn cứ nhập lại lệnh "newaliases" và khởi động lại dịch vụ postfix và dovecot

 

**5.6. CẤU HÌNH SSL/TLS CHO POSTFIX VÀ DOVECOT**

**- CÀI ĐẶT MKCERT**

\# cài đặt libnss3-tools:

```bash
sudo apt install libnss3-tools
```

\# cài đặt mkcert dạng binary file

```bash
curl -JLO https:dl.filippo.io/mkcert/latest?for=linux/amd64
```

```bash
chmod +x mkcert-v\*-linux-amd64
```

```bash
sudo cp mkcert-v\*-linux-amd64 /usr/local/bin/mkcert
```

\# tạo server.crt và private.key

> mkcert -cert-file server.crt -key-file private.key localhost 192.168.10.20 seven.local

```bash
sudo cp server.crt /home/thuong/
```

```bash
sudo chown thuong:thuong /home/thuong/server.crt
```

 

\- TÙY CHỈNH main.cf của postfix

\# path : nano /etc/postfix/main.cf

\# nội dung thêm vào cuối

smtpd_use_tls = yes

smtp_tls_mandatory_protocols = !SSLv2, !SSLv3

smtpd_tls_mandatory_protocols = !SSLv2, !SSLv3

smtpd_tls_cert_file = /root/server.crt

smtpd_tls_key_file = /root/private.key

smtpd_tls_session_cache_database = btree:\${data_directory}/smtpd_scache

 

\- TÙY CHỈNH tập tin master.cf

\# path : nano /etc/postfix/master.cf

\# line 19, 20, 22 : uncomment

submission inet n - y - - smtpd

-o syslog_name=postfix/submission

#-o smtpd_tls_security_level=encrypt

-o smtpd_sasl_auth_enable=yes

\# line 33-36 : uncomment

smtps inet n - y - - smtpd

-o syslog_name=postfix/smtps

-o smtpd_tls_wrappermode=yes

-o smtpd_sasl_auth_enable=yes

\- TÙY CHỈNH tập tin 10-ssl.conf

\# path : nano /etc/dovecot/conf.d/10-ssl.conf

\# thêm nội dung

ssl = yes

#ssl_cert = \</etc/dovecot/private/dovecot.pem

#ssl_key = \</etc/dovecot/private/dovecot.key

ssl_cert = \</root/server.crt

ssl_key = \</root/private.key

(lưu ý là có dấu \< trước path của cert và key)

```bash
systemctl restart postfix
```

```bash
systemctl restart dovecot
```

- Dùng Filezilla, chuyển file server.crt sang máy chứa thunderbird

Install cer

Local machine

Yes

Place all cer..

Trusted root cer...

Certi store

Next

done

\- TÙY CHỈNH lại anhkhoa@atuanlab.local

Chọn THUNDERBIRD SETTIGS

Tìm kiếm từ khóa : Config Editor

network.security.ports.banned.override chọn string và gán giá trị là 465

Tùy chỉnh cho SERVER SETTINGS (chọn STARTTL hay là SSL/TLS)

Tùy chỉnh cho OUTGOING SERVER (chọn STARTTL hay là SSL/TLS)

**[FIX CÁC LỖI NẾU GẶP]{.underline}**

> **[Lỗi 1:]{.underline} Sau khi cài đặt Thunderbird và đã đăng nhập vào các user. User 1 khi gửi mail cho user 2, thư đã được gửi đi nhưng user 2 lại không nhận được.**

Giả định IP như đang dùng:

- Postfix: mx.c1ne07.vn → 10.10.30.10

- Dovecot: imap.c1ne07.vn → 10.10.10.20

- User hệ thống: huynhsythuong, nguyenquangminh, nguyentuquyen

> Mục tiêu: ép Postfix **luôn** giao thư nội bộ cho Dovecot bằng **LMTP** (khỏi mập mờ local delivery).

**B1) Kiểm tra hàng đợi và log trên Postfix**

**Trên máy Postfix (10.10.30.10):**

\# Hàng đợi đang kẹt gì không

postqueue -p

\# Xem log mail gần nhất

```bash
sudo tail -n 100 /var/log/mail.log
```

\# nếu không có file này thì thử:

\# sudo journalctl -u postfix -n 100 \--no-pager

Ghi chú tình huống:

- Nếu thấy status=deferred kèm "Host not found" → domain sai, nhảy xuống B2.

- Nếu toàn local\[\...\] chứ không có lmtp\[\...\] → Postfix đang tự nhét mail vào Maildir, không qua Dovecot LMTP. Chuyển sang B3 để ép LMTP.

**B2) Đồng bộ domain cho Postfix**

Đảm bảo Postfix coi c1ne07.vn là **local domain**:

```bash
postconf myhostname mydomain mydestination \| sed \'s/\^/\>\> /\'
```

Kỳ vọng:

myhostname = mx.c1ne07.vn

mydomain = c1ne07.vn

mydestination = \$myhostname, localhost.\$mydomain, localhost, \$mydomain

Nếu sai, sửa ngay:

```bash
sudo postconf -e \"myhostname=mx.c1ne07.vn\"
```

```bash
sudo postconf -e \"mydomain=c1ne07.vn\"
```

> sudo postconf -e \"mydestination=\\\$myhostname, localhost.\\\$mydomain, localhost, \\\$mydomain\"

```bash
sudo systemctl reload postfix
```

**B3) Ép Postfix giao qua LMTP cho Dovecot**

> Mặc định nếu để virtual_transport = lmtp:\... nhưng với user hệ thống thì **điều đó không có tác dụng**. Ta phải set cho **local delivery**:

Trên Postfix, mở /etc/postfix/main.cf và sửa như sau:

\# 1) TẮT cơ chế Postfix tự viết vào \~/Maildir

\# (comment dòng này nếu nó đang tồn tại)

\# home_mailbox = Maildir/

\# 2) ÉP local delivery của domain nội bộ đi qua LMTP

local_transport = lmtp:inet:10.10.10.20:24

mailbox_transport = lmtp:inet:10.10.10.20:24

\# 3) Giữ nguyên phần SASL trỏ về Dovecot:

smtpd_sasl_type = dovecot

smtpd_sasl_path = inet:10.10.10.20:12345

Áp dụng:

```bash
sudo systemctl reload postfix
```

Kiểm tra lại log khi gửi thử: phải thấy dòng kiểu postfix/lmtp\[\...\] với status=sent.

**B4) Bật Dovecot map username cho user hệ thống**

> Nếu Thunderbird đăng nhập bằng **email đầy đủ** (huynhsythuong@c1ne07.vn) mà user hệ thống là huynhsythuong, thì Dovecot cần map %n:

Trên Dovecot (10.10.10.20), file /etc/dovecot/conf.d/10-auth.conf:

disable_plaintext_auth = no

auth_mechanisms = plain login

auth_username_format = %n (them)

Đảm bảo Dovecot nghe LMTP:

- /etc/dovecot/dovecot.conf có protocols = imap pop3 lmtp

- /etc/dovecot/conf.d/10-master.conf có block:

- service lmtp {

- inet_listener lmtp {

- address = 0.0.0.0

- port = 24

- }

- }

Khởi động lại:

```bash
sudo systemctl restart dovecot
```

```bash
sudo systemctl status dovecot \--no-pager
```

**B5) Kiểm tra LMTP thẳng vào user đích**

Từ máy Postfix, test LMTP thủ công:

telnet 10.10.10.20 24

\# gõ lệnh sau khi kết nối:

LHLO mx.c1ne07.vn

MAIL FROM:\<huynhsythuong@c1ne07.vn\>

RCPT TO:\<nguyenquangminh@c1ne07.vn\>

DATA

Subject: lmtp-test

hello minh

.

QUIT

Kỳ vọng: các bước đều trả 250 OK và sau dấu chấm có 250 2.0.0 \<msgid\> Saved.

Nếu bị 550 5.1.1 User unknown:

- Dovecot không tìm thấy user nguyenquangminh. Kiểm tra user có trong /etc/passwd trên máy Dovecot chưa.

- Nếu đang dùng mail_location = maildir:/mail/%d/%n mà ông lại không có folder theo domain → đổi về maildir:\~/Maildir cho gọn, hoặc tạo đúng cấu trúc.

**B6) Thunderbird cấu hình tối thiểu để test**

Trong lúc fix, đừng bật TLS để khỏi dính chứng chỉ:

- IMAP: imap.c1ne07.vn:143, Security None, Auth Normal Password, Username: nguyenquangminh

- SMTP: mx.c1ne07.vn:25, Security None, Auth Normal Password, Username: huynhsythuong

Sau khi mọi thứ chạy, hãy bật TLS cho đẹp đời.

**B7) pfSense rule xác nhận**

Đảm bảo từ DMZ sang LAN mở:

- TCP 12345 từ 10.10.30.10 đến 10.10.10.20 (SASL)

- TCP 24 từ 10.10.30.10 đến 10.10.10.20 (LMTP)

Nếu đang lọc quá tay, Dovecot sẽ không trả lời và Postfix sẽ deferred.

**B8) Gửi lại và đọc log đúng chỗ**

- Trên Postfix:

- tail -n 50 /var/log/mail.log

Tìm: postfix/smtpd, qmgr, rồi **quan trọng** là postfix/lmtp\[\...\] status=sent.

- Trên Dovecot:

- sudo tail -n 50 /var/log/dovecot.log \|\| sudo journalctl -u dovecot -n 50 \--no-pager

Tìm lmtp(\...) và Saved.
