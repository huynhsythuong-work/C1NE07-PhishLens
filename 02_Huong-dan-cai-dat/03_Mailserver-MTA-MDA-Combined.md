**HƯỚNG DẪN CÀI ĐẶT MAILSERVER**

**QUÁ TRÌNH THỰC HIỆN**

1.  **CHUẨN BỊ MÁY ẢO MAIL SERVER (Postfix)**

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

- **CẬP NHẬP hệ thống trên Ubuntu Ser 22.04**

#dùng apt :

```bash
sudo apt update && sudo apt full-upgrade (có thể thêm --y để bỏ qua xác thực)
```

- **TÙY CHỈNH cho tài khoản root**

\# thay pass (hay gán) :

```bash
sudo passwd
```

\# dùng root :

su --

- **TÙY CHỈNH HOSTNAME cho máy**

\# dùng lệnh hostnamectl :

```bash
sudo hostnamectl set-hostname mail.seven.vn (mình lấy cho domain luôn)
```

- **KHỞI ĐỘNG LẠI máy ảo ubuntu**

\# dùng lệnh reboot :

```bash
sudo reboot
```

2.  **CÀI ĐẶT VÀ CẤU HÌNH POSTFIX**

- **CÀI ĐẶT postfix và các thành phần**

\# cài đặt bằng apt :

```bash
sudo apt install postfix sasl2-bin
```

\# chọn : NO CONFIGURATION

(do mình sẽ tự tùy chỉnh cấu hình nên mình sẽ chọn no configuration và dùng file config mặc định)

- **TẠO FILE CẤU HÌNH cho postfix**

\# sao chép tập tin cấu hình mẫu

```bash
cp /usr/share/postfix/main.cf.dist /etc/postfix/main.cf
```

\# tùy chỉnh nội dung dùng nano

```bash
sudo nano /etc/postfix/main.cf
```

 

- **TÙY CHỈNH NỘI DUNG cho tập tin main.cf**

\# Tùy chỉnh MAIL_OWNER (mail_owner hiểu như gán user để sử dụng cho postfix)

mail_owner = postfix

\# gán HOSTNAME và DOMAIN

myhostname = seven.local

mydomain = seven.local

(2 cái này giống nhau cũng được)

\# tùy chỉnh MYORIGIN (gán đối tượng tự động nếu như không khai báo hết cho user)

myorigin = \$mydomain

\# gán NETWORK_INTERFACE

inet_interfaces = all

\# gán MYDESTINATION (một nhóm vận chuyển local đối với email)

mydestination = \$myhostname, localhost.\$mydomain, localhost, \$mydomain

\# gán LOCAL_RECIPIENT_MAPS (kiểm tra user của người nhận thuộc hệ thống)

local_recipient_maps = unix:passwd.byname \$alias_maps

\# gán network_style

mynetworks_style = subnet

\# gán DÃY MẠNG hoạt động của mình

mynetworks = 127.0.0.0/8, 192.168.10.0/24

 

\# gán ALIAS_MAPS và

alias_maps = hash:/etc/aliases

alias_database = hash:/etc/aliases

\# gán HỘP THƯ để chứa thư (ko có cài này thì ko có nhận thư được đâu)

home_mailbox = Maildir/

\# gán SMTP_BANNER

smtpd_banner = \$myhostname ESMTP

\# gán SENDMAIL_PATH (gán trình sử dụng)

sendmail_path = /usr/sbin/postfix

\# gán NEWALIASES_PATH (gán trình)

newaliases_path = /usr/bin/newaliases

\# gán MAILQ_PATH (gán trình sử dụng)

mailq_path = /usr/bin/mailq

\# gán SETGID_GROUP

setgid_group = postdrop

\# gán để không dùng các thiết lập

#html_directory =

#manpage_directory =

#sample_directory =

#readme_directory =

\# gán INET_PROTOCOLS (cái này mặc định rồi nên ko đổi cũng được)

inet_protocols = ipv4

\- THÊM CÁC NỘI DUNG vào cuối

\# disable SMTP VRFY command

disable_vrfy_command = yes

\# require HELO command to sender hosts

smtpd_helo_required = yes

\# limit an email size

\# example below means 10M bytes limit

message_size_limit = 10240000

\# SMTP-Auth settings

smtpd_sasl_type = dovecot

smtpd_sasl_path = private/auth

smtpd_sasl_auth_enable = yes

smtpd_sasl_security_options = noanonymous

smtpd_sasl_local_domain = \$myhostname

smtpd_recipient_restrictions =

permit_mynetworks,

permit_sasl_authenticated,

reject_unauth_destination

 

\- CẬP NHẬP ALIAS DATABASE

\# dùng lệnh : newaliases

\- KHỞI ĐỘNG LẠI dịch vụ

\# khởi động lại dịch vụ

```bash
sudo systemctl restart postfix
```

\# kiểm tra tình trạng hoạt động

```bash
sudo systemctl status postfix
```

**3. CÀI ĐẶT VÀ THIẾT LẬP DOVECOT**

\- CÀI ĐẶT dovecot bằng APT

\# dùng apt để cài đặt : sudo apt -y install dovecot-core dovecot-pop3d dovecot-imapd

\- TÙY CHỈNH tập tin dovecot.conf

\# path :nano /etc/dovecot/dovecot.conf

\# gán thêm dòng

listen = \*, ::

\- TÙY CHỈNH tập tin 10-auth.conf

\# path : nano /etc/dovecot/conf.d/10-auth.conf

\# thêm dòng

disable_plaintext_auth = no

auth_mechanisms = plain login

 

\- TÙY CHỈNH tập tin 10-mail.conf

\# path : nano /etc/dovecot/conf.d/10-mail.conf

Khóa dòng: #mail_location = mbox:\~/mail:INBOX=/var/mail/%u

\# thêm dòng

mail_location = maildir:\~/Maildir

\- TÙY CHỈNH tập tin 10-master.conf

\# path : nano /etc/dovecot/conf.d/10-master.conf

\# thêm nội dung

\# Postfix smtp-auth

unix_listener /var/spool/postfix/private/auth {

mode = 0666

user = postfix

group = postfix

}

\- KHỞI ĐỘNG LẠI dịch vụ dovecot

```bash
sudo systemctl restart dovecot
```

```bash
sudo systemctl status dovecot
```

5.4. CẤU HÌNH THÊM EMAIL ACCOUNT

\- NỘI DUNG : sử dụng tài khoản USER của hệ thống cho tài khoản EMAIL

Cd /etc/dovecot

\- VD : tạo sythuong@seven.local

\# tạo tài khoản : sythuong

adduser sythuong

(cấu hình các thông tin cần thiết)

\- VD : tạo tuquyen@seven.local

\# tạo tài khoản : tuquyen

adduser tuquyen

(cấu hình các thông tin cần thiết)

\- VD : tạo quangminh@seven.local

\# tạo tài khoản quangminh

adduser quangminh

(cấu hình các thông tin cần thiết)

\- CẬP NHẬP ALIAS bằng : newaliases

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

kiem tra user co trong he thong

```bash
cat /etc/passwd
```

5.5. CAI ĐẶT THUNDERBIRD LÀM EMAIL CLIENT

\- Mình sẽ dùng THUNDERBIRD để làm EMAIL CLIENT (các bạn có thể dùng cái khác cũng được)

\- TÙY CHỈNH tập tin hosts (để phân giải)

\# c:\\Windows\\System32\\Drivers\\etc\\hosts

\# thêm nội dung

192.168.10.20 atua.local

\- CÀI ĐẶT THUNDERBIRD từ trang chủ

\# link : https:www.thunderbird.net/en-US/thunderbird/all/

\# chọn mục DOWNLOAD và cài đặt như một chương trình bình thường

 

\- CẤU HÌNH thêm anhkhoa@atuanlab.local

Nhập FULLNAME : thông tin tên

EMAIL ADDR : anhkhoa@atuanlab.local

PASSWORD : nhập pass của anhkhoa

Chọn CONTINUES

Chọn CONFIGURE MANUALLY

Chọn CONNECTION SECURITY là None

AUTHENTICATION METH là Password

(do mình chưa thiết lập SSL/TLS này nọ nên mặc định sẽ dùng thông thường)

\- THỰC HIỆN TƯƠNG TỰ cho tài khoản minhngoc@atuanlab.local

 

\- Giờ thì có thể gửi MAIL qua lại giữa 2 tài khoản anhkhoa và minhngoc

LƯU Ý : nếu ko gửi được mail mà bị lỗi về alias thì bạn cứ nhập lại lệnh "newaliases" và khởi động lại dịch vụ postfix và dovecot

 

5.6. CẤU HÌNH SSL/TLS CHO POSTFIX VÀ DOVECOT

\- CÀI ĐẶT MKCERT

\# cài đặt libnss3-tools :

```bash
sudo apt install libnss3-tools
```

\# cài đặt mkcert dạng binary file

```bash
curl -JLO https://dl.filippo.io/mkcert/latest?for=linux/amd64
```

```bash
chmod +x mkcert-v\*-linux-amd64
```

```bash
sudo cp mkcert-v\*-linux-amd64 /usr/local/bin/mkcert
```

\# tạo server.crt và private.key file chứa khóa công khai và riêng tư

mkcert -cert-file server.crt -key-file private.key localhost 10.10.10.10 c1ne07.vn

```bash
sudo cp server.crt /home/thuong/
```

```bash
sudo chown thuong:thuong /home/thuong/server.crt
```

 

\- TÙY CHỈNH main.cf của postfix

\# path :

```bash
nano /etc/postfix/main.cf
```

\# nội dung thêm vào cuối

smtpd_use_tls = yes

smtp_tls_mandatory_protocols = !SSLv2, !SSLv3

smtpd_tls_mandatory_protocols = !SSLv2, !SSLv3

smtpd_tls_cert_file = /root/server.crt

smtpd_tls_key_file = /root/private.key

smtpd_tls_session_cache_database = btree:\${data_directory}/smtpd_scache

 

\- TÙY CHỈNH tập tin master.cf

\# path :

```bash
nano /etc/postfix/master.cf
```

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

\# path :

\#

\# thêm nội dung

ssl = yes

#ssl_cert = \</etc/dovecot/private/dovecot.pem

#ssl_key = \</etc/dovecot/private/dovecot.key

thêm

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

Tùy chỉnh cho manage certi -\> SERVER SETTINGS (chọn STARTTL hay là SSL/TLS)

Tùy chỉnh cho OUTGOING SERVER (chọn STARTTL hay là SSL/TLS)
