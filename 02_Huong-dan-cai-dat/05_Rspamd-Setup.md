**Cài đặt Rspamd**

Tài liệu tham khảo: [Quick start \| Rspamd Documentation](https://docs.rspamd.com/tutorials/quickstart/?utm_source=chatgpt.com)

**Rspamd quick start**

**Rspamd là gì?**

Rspamd là daemon lọc spam tích hợp vào MTA (ở đây là Postfix). Nó dùng:

- Bayesian (machine learning)

- DNSBL/RBL

- Fuzzy hashing

- Regex

- SPF, DKIM, DMARC

**Hiểu cấu trúc cấu hình Rspamd**

- **Modules**: các bài test sinh ra **symbol** (ví dụ FORGED_SENDER).

- **Scores/Weights**: điểm cho từng symbol, cộng vào tổng điểm spam.

- **Actions**: ngưỡng điểm để greylist, add header, reject.

- **Workers**: tiến trình scan, web UI, proxy.

- **General options**: timeout, DNS, v.v.

Lưu ý cấu trúc thư mục:

- local.d/ thêm/ghi đè nhẹ giá trị mặc định.

- override.d/ thay thế hoàn toàn mặc định.

- Có thể chỉnh runtime bằng **web UI**.

- **Không** sửa trực tiếp file gốc trong /etc/rspamd/. Chỉ dùng local.d/ hoặc override.d/.

**Yêu cầu trước khi cài**

- MTA đang chạy (ở đây dùng Postfix).

- Quyền root.

- Domain đã cấu hình cho email.

- Biết cơ bản Linux CLI.

- Gợi ý hiệu năng: có resolver DNS nội bộ sẽ tốt hơn.

**Bước 1: Cài Rspamd (Ubuntu/Debian)**

**1) Thêm repository Rspamd**

```bash
curl https://rspamd.com/apt-stable/gpg.key \| sudo apt-key add -
```

> echo \"deb https://rspamd.com/apt-stable/ \$(lsb_release -cs) main\" \| sudo tee /etc/apt/sources.list.d/rspamd.list
>
> **Giải thích**: thêm khóa GPG và nguồn apt-stable đúng cho bản Ubuntu/Debian hiện tại.

**2) Cập nhật và cài đặt**

```bash
sudo apt update
```

```bash
sudo apt install rspamd
```

**Giải thích**: tải gói rspamd từ repo vừa thêm.

**3) Khởi động và bật tự động**

```bash
sudo systemctl start rspamd
```

```bash
sudo systemctl enable rspamd
```

```bash
sudo systemctl status rspamd
```

**Giải thích**: đảm bảo service chạy và auto-start khi reboot.

**Bước 2: Cấu hình cơ bản Rspamd**

**1) Đặt ngưỡng hành động (actions)**

**Mở file:**

```bash
sudo nano /etc/rspamd/local.d/actions.conf
```

**Dán nội dung:**

\# Basic action thresholds

reject = 15; \# Reject obvious spam

add_header = 6; \# Add spam headers

greylist = 4; \# Temporary delay suspicious mail

> **Giải thích**: dưới 4 chỉ ghi nhận, từ 4 greylist, từ 6 thêm header cảnh báo, từ 15 thì reject.

**2) Khai báo Redis cho Rspamd**

**Mở file:**

```bash
sudo nano /etc/rspamd/local.d/redis.conf
```

**Dán:**

\# Redis connection for statistics and caching

servers = \"127.0.0.1:6379\";

**Giải thích**: Rspamd dùng Redis để cache, thống kê, học Bayes.

**3) Đặt mật khẩu cho web controller**

**Tạo hash:**

```bash
rspamadm pw
```

**Nhập:**

**ví dụ:** thuongpassword

**Copy chuỗi hash in ra, rồi mở:**

```bash
sudo nano /etc/rspamd/local.d/worker-controller.inc
```

**Dán, thay bằng hash của bạn:**

#Thêm IP để có thể truy cập vào webUI

bind_socket = \"10.10.30.20:11334\";

\# Replace with your generated password

password = \"\$2\$your_generated_password_here\";

**Giải thích**: mật khẩu này dùng để đăng nhập web UI trên cổng 11334.

**4) Restart Rspamd**

```bash
sudo systemctl restart rspamd
```

**Bước 3: Cài và cấu hình Redis**

**1) Cài, khởi động, bật tự động**

```bash
sudo apt install redis-server
```

```bash
sudo systemctl start redis-server
```

```bash
sudo systemctl enable redis-server
```

**2) Bảo mật và giới hạn bộ nhớ**

**Chỉnh file:**

```bash
sudo nano /etc/redis/redis.conf
```

**Sửa/đảm bảo các dòng:**

\# Bind only to localhost for security

bind 127.0.0.1 ::1

\# Set memory limit

maxmemory 500mb

maxmemory-policy volatile-ttl

> **Giải thích**: chỉ lắng nghe local, tránh lộ Redis ra mạng; giới hạn RAM và chính sách thu hồi key theo TTL.

**3) Restart Redis**

```bash
sudo systemctl restart redis-server
```

**Bước 4: Tích hợp với Postfix (milter)**

**1) Thêm milter Rspamd vào Postfix**

**Trên Postfix, Mở:**

```bash
sudo nano /etc/postfix/main.cf
```

> **Thêm/đảm bảo có, thay localhost bằng IP của máy Rspamd, ví dụ 10.10.30.20:**

\# Enable Rspamd milter

#smtpd_milters = inet:localhost:11332

smtpd_milters = inet:10.10.30.20:11332

milter_default_action = accept

milter_protocol = 6

> **Giải thích**: Postfix gửi mail qua milter ở localhost:11332 để Rspamd quét. Nếu Rspamd chết, accept để không chặn toàn bộ email.

**2) Bật proxy worker ở Rspamd cho milter**

**Mở:**

> **Mặc định Rspamd chỉ lắng nghe localhost. Bạn phải sửa để lắng nghe IP mạng nội bộ.**

```bash
sudo nano /etc/rspamd/local.d/worker-proxy.inc
```

**Dán**:

\# Enable milter mode for Postfix integration

bind_socket = \"10.10.30.50:11332\";

milter = yes;

timeout = 120s;

upstream \"local\" {

default = yes;

self_scan = yes;

}

**Giải thích**: bật chế độ milter, định nghĩa upstream local để Rspamd tự scan.

> **Rspamd cần cho phép máy Postfix truy cập worker này. Thêm vào file**
>
> **nano /etc/rspamd/local.d/options.inc:**

\# Allow Postfix host to connect

milter_headers = true;

trusted_ips = \[\"127.0.0.1\", \"10.10.30.10\"\];

**3) Restart dịch vụ**

```bash
sudo systemctl restart rspamd
```

```bash
sudo systemctl restart postfix
```

**Bước 5: Kiểm tra hoạt động**

**1) Kiểm tra service**

```bash
sudo systemctl status rspamd
```

**2) Test quét tin nhắn**

```bash
echo \"Test message\" \| rspamc
```

**Giải thích**: rspamc gửi nội dung vào Rspamd để nhận kết quả điểm và symbol.

**3) Theo dõi log**

```bash
sudo tail -f /var/log/rspamd/rspamd.log
```

**4) Truy cập web UI**

- Trình duyệt mở: <http://your-server:11334>

- ví dụ: http://10.10.30.20:11334

- Đăng nhập bằng mật khẩu đã đặt.

> **Giải thích**: xem dashboard, thống kê, chỉnh nhanh config.

**Bước 6: Bật học Bayes (Bayesian Learning)**

**Mở**:

```bash
sudo nano /etc/rspamd/local.d/classifier-bayes.conf
```

**Dán:**

\# Configure Bayes classifier to use Redis

servers = \"127.0.0.1:6379\";

backend = \"redis\";

\# Auto-learning thresholds

autolearn = true;

min_learns = 200; \# Minimum learned messages before classification

> **Giải thích**: dùng Redis làm backend; bật autolearn; đủ 200 mẫu rồi mới phân loại bằng Bayes.

**Các tác vụ cấu hình thường gặp**

**A) Siết ngưỡng điểm**

Mở:

```bash
sudo nano /etc/rspamd/local.d/actions.conf
```

Chỉnh:

\# Lower thresholds for stricter filtering

reject = 12; \# Was 15 - reject obvious spam

add_header = 5; \# Was 6 - add spam headers

greylist = 3; \# Was 4 - temporary delay suspicious mail

**Giải thích**: giảm ngưỡng để nghiêm hơn.

**B) Tùy chỉnh điểm cho symbol cụ thể**

Mở:

```bash
sudo nano /etc/rspamd/local.d/groups.conf
```

Dán:

symbols = {

\"BAYES_SPAM\" = {

score = 5.5; \# Increase Bayes spam weight

}

\"SPF_FAIL\" = {

score = 2.0; \# Reduce SPF failure penalty

}

}

**Giải thích**: tăng/giảm trọng số của từng symbol theo hành vi mail thật.

**C) Whitelist domain tin cậy**

1.  Khai báo multimap:

```bash
sudo nano /etc/rspamd/local.d/multimap.conf
```

Dán:

WHITELIST_SENDER_DOMAIN {

type = \"from\";

map = \"/etc/rspamd/whitelist_domains.map\";

score = -10.0;

description = \"Trusted sender domains\";

}

2.  Tạo danh sách:

```bash
sudo nano /etc/rspamd/whitelist_domains.map
```

Dán:

example.com

trusted-partner.org

**Giải thích**: mail từ các domain này được trừ điểm mạnh để tránh false positive.

**D) Dùng trình hướng dẫn cấu hình**

```bash
sudo rspamadm configwizard
```

**Giải thích**: wizard tương tác giúp cấu hình Redis, mật khẩu controller, DKIM signing, cài đặt cơ bản.

**Cách dùng Rspamd**

**Công cụ dòng lệnh**

rspamc:

\# Quét file email định dạng .eml

```bash
rspamc message.eml
```

\# Huấn luyện Bayes

```bash
rspamc learn_spam spam_message.eml
```

```bash
rspamc learn_ham good_message.eml
```

\# Xem thống kê

```bash
rspamc stat
```

rspamadm:

\# Kiểm tra hợp lệ cấu hình

```bash
sudo rspamadm configtest
```

\# Xem trợ giúp cấu hình theo khóa

```bash
sudo rspamadm confighelp -k classifier
```

\# Tạo DKIM key (ví dụ)

```bash
rspamadm dkim_keygen -s mail -d example.com
```

**Tự động học qua email client**

Tạo Sieve script:

```bash
nano \~/.dovecot.sieve
```

Dán:

require \[\"fileinto\"\];

if header :is \"X-Spam\" \"Yes\" {

fileinto \"Junk\";

}

**Giải thích**: mail bị đánh dấu spam sẽ tự vào thư mục Junk, hỗ trợ quy trình học.

**Cách tính điểm trong Rspamd**

- Tổng điểm = cộng các **symbol_weight**.

- Mỗi symbol có:

  - Trọng số tĩnh (config, ví dụ 3.0)

  - Hệ số runtime (ví dụ 0.5)

  - Đóng góp cuối = tĩnh × runtime (3.0 × 0.5 = 1.5)

**Nhóm symbol thường gặp (đặt tên theo hướng dẫn)**

- policies_group.conf: SPF/DKIM/DMARC

- rbl_group.conf: DNSBL

- statistics_group.conf: Bayes

- headers_group.conf: phân tích header

- phishing_group.conf: phân tích URL/nội dung

**Khắc phục sự cố**

**Rspamd không khởi động**

```bash
sudo systemctl status rspamd
```

```bash
sudo journalctl -u rspamd -f
```

```bash
sudo rspamadm configtest
```

**Không vào được web UI**

- Kiểm tra firewall.

- Xác nhận đã đặt mật khẩu controller.

- Cổng 11334 có mở nội bộ.

**Mail không được quét**

- Kiểm tra cấu hình milter của Postfix trong main.cf.

- Xem worker proxy Rspamd có chạy cổng 11332.

- Xem log mail:

```bash
sudo tail -f /var/log/mail.log
```

**Độ chính xác thấp**

- Huấn luyện Bayes với thêm mẫu spam/ham.

- Điều chỉnh điểm symbol.

- Theo dõi tiến trình học trong web UI.

**Log quan trọng**

- Rspamd: /var/log/rspamd/rspamd.log

- Mail system: /var/log/mail.log

- Redis: /var/log/redis/redis-server.log

**Bước tiếp theo (theo đúng hướng dẫn)**

- Bật auto-learning với Dovecot Sieve.

- Theo dõi và tinh chỉnh điểm theo mẫu mail của bạn.

- Cấu hình DKIM signing cho outbound mail.

- Đặt chứng chỉ TLS đúng.

**Tối ưu hiệu năng**

- Nhiều instance Redis.

- Bật neural networks.

- Rate limiting chống bão spam.

- Cân nhắc module IP reputation.

**Chủ đề nâng cao**

- Dành cho người đã quen, đào sâu thêm khi cần.

**\**

**Cấu hình để không bị tình huống bypass nội bộ**

Khi thực hiện lab sẽ gặp 1 số vấn đề về việc rspamd nhận diện mạng là nội bộ hay bên ngoài. Lý do là vì cấu hình mặc định của rspamd khá "tốt bụng".

Khi thử xem log bằng lệnh: tail -f /var/log/rspamd/rspamd.log thì sẽ hiển thị các dòng tương tự thế này:

> *greylist.lua:242: skip greylisting for local networks and/or authorized users*

*dkim_symbol_callback: skip DKIM checks for local networks and authorized users*

*spf.lua:189: skip SPF checks for local networks and authorized users*

*dmarc.lua:366: skip DMARC checks as either SPF or DKIM were not checked*

*\...*

*ip: 192.168.1.x*

Tức là Rspamd rõ ràng coi kết nối này là "local network / authorized user", nên nó bỏ qua SPF, DKIM, DMARC, greylist

Như phần lưu ý ở phần đầu khi cài đặt rspamd, thì chúng ta sẽ không sửa trực tiếp trong file gốc trong /etc/rspamd/. Chỉ dùng local.d/ hoặc override.d/.

Để kiểm tra mạng bạn cần kiểm tra có nằm trong vùng nội bộ của rspamd không dùng lệnh:

```bash
sudo rspamadm configdump options \| grep -A5 local_addrs
```

Kết quả ví dụ:

Bao gồm 192.168.0.0/16, nên khi đứng từ máy trong mạng ví dụ 192.168.1.25 gửi mail vào server 192.168.1.252 (server mail) test thì gần như rspamd sẽ để cho bypass tất cả.

![](../assets/Cài đặt và cấu hình Rspamd_img001.png)

**Hướng dẫn override cấu hình default:**

Bước 1: Đến đường dẫn của rspamd

```bash
cd /etc/rspamd/override.d
```

```bash
ls -alh
```

```bash
nano options.inc
```

Dán file cấu hình này vào:

\# Ghi đè hoàn toàn danh sách mạng nội bộ cho Rspamd

local_addrs = \[

\"127.0.0.0/8\",

\"10.10.10.0/24\",

\"10.10.20.0/24\",

\"10.10.30.0/24\"

\];

trusted_networks = \[

\"127.0.0.0/8\",

\"10.10.10.0/24\",

\"10.10.20.0/24\",

\"10.10.30.0/24\"

\];

#Đảm bảo không gồm 192.168.0.0/16 nữa

Khởi động lại:

```bash
sudo systemctl restart rspamd
```

```bash
sudo systemctl status rspamd
```

Sau đó, kiểm tra lại danh sách nội bộ xem rspamd đã cập nhật chưa:

```bash
sudo rspamadm configdump options \| grep -A5 local_addrs
```

Kết quả mong muốn:

![](../assets/Cài đặt và cấu hình Rspamd_img002.png)

Gửi thử lại từ máy 192.168.1.x bên ngoài rồi xem lại log bằng lệnh

```bash
sudo tail -f /var/log/rspamd/rspamd.log
```

