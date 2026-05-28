**PHẦN 1 (CHUẨN SOC)**

**RAW LOG INGESTION -- CHỈ RSPAMD**

Mục tiêu duy nhất: **log Rspamd xuất hiện trong archives.json**\
Chưa parse, chưa alert, chưa Discord.

**PHẦN 1.1 -- WAZUH MANAGER (10.10.20.10)**

**1.1.1 Kiểm tra service**

```bash
sudo systemctl status wazuh-manager \--no-pager
```

Phải là active (running).

**1.1.2 Bật archives (nếu đã làm rồi thì bỏ qua)**

```bash
sudo nano /var/ossec/etc/ossec.conf
```

Đảm bảo có:

\<global\>

\<jsonout_output\>yes\</jsonout_output\>

\<alerts_log\>yes\</alerts_log\>

\</global\>

\<analysisd\>

\<logall\>yes\</logall\>

\<logall_json\>yes\</logall_json\>

\</analysisd\>

Restart:

```bash
sudo systemctl restart wazuh-manager
```

Kiểm tra:

```bash
ls -lh /var/ossec/logs/archives/archives.json
```

**PHẦN 1.2 -- RSPAMD NODE (10.10.30.20)**

**1.2.1 Cài Wazuh Agent**

(Tự cài)

**PHẦN 1.3 -- KIỂM TRA AGENT (RẤT QUAN TRỌNG)**

```bash
sudo tail -n 50 /var/ossec/logs/ossec.log
```

❌ **KHÔNG được có**:

- Permission denied

- Cannot open file

- No such file

- Unable to connect to server

Nếu có → dán đúng dòng lỗi, tôi sửa ngay.

**PHẦN 1.4 -- TẠO EVENT THỬ (CHỦ ĐỘNG)**

**1.4.1 Gửi 1 mail bất kỳ qua hệ thống**

- PASS / ADD_HEADER / REJECT đều được

**1.4.2 Kiểm tra log Rspamd có dòng mới**

```bash
sudo tail -n 10 /var/log/rspamd/rspamd.log
```

```bash
sudo tail -n 5 /var/log/rspamd/phishlens_events.jsonl
```

**PHẦN 1.5 -- XÁC NHẬN LOG ĐÃ LÊN MANAGER**

⚠️ Làm **TRÊN WAZUH MANAGER -- 10.10.20.10**

```bash
grep -i rspamd /var/ossec/logs/archives/archives.json \| tail -n 5
```

```bash
grep -i phishlens /var/ossec/logs/archives/archives.json \| tail -n 5
```

👉 **CHỈ CẦN THẤY DÒNG LOG**\
Không cần đẹp, không cần parse.

**KẾT THÚC PHẦN 1 -- CHECKLIST CUỐI**

Bạn xác nhận giúp tôi:

- Wazuh agent **chỉ chạy trên Rspamd 10.10.30.20**

- archives.json tồn tại trên Wazuh 10.10.20.10

- Có log rspamd.log trong archives

- Có log phishlens_events.jsonl trong archives

- Không lỗi permission / connection

👉 Nếu **TẤT CẢ OK**, trả lời **đúng 1 từ**:

**OK**

Sau đó tôi sẽ sang **PHẦN 2 -- Decoder cho phishlens_events.jsonl (JSON, chưa rule, chưa alert)**.
