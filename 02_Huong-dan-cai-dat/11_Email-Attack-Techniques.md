Tốt. Bạn muốn **danh sách đầy đủ các kỹ thuật spam / tấn công qua email** để test Rspamd --- tôi sẽ liệt kê sạch, có giải thích, chỉ ra cách kiểm tra *an toàn* (không cung cấp payload độc hại hay hướng dẫn exploit chi tiết), và kèm cách test nhẹ nhàng mà bạn có thể chạy trong lab. Không bịa, không tường trình rỗng --- chỉ thực tế để bạn test bộ lọc.

**1) Những nhóm kỹ thuật tấn công qua mail (tóm tắt nhanh)**

1.  Bulk spam (spam hàng loạt, snowshoe, content farm)

2.  Content obfuscation (ẩn chữ, base64, chữ thay thế, hình ảnh chứa text)

3.  URL-based attacks (phishing, credential harvesting, shorteners, homograph)

4.  Spoofing / forged sender (From giả, Return-Path khác, forged HELO)

5.  Malware attachments (exe, office+macro, script, archive with exe) --- **không tạo mã độc**, chỉ mô phỏng.

6.  Social engineering / spearphish / BEC (targeted, impersonation)

7.  Header manipulation & relay abuse (open relay, forged Received, header injection)

8.  MIME tricks (HTML-only, multipart anomalies, content-type mismatch)

9.  Reputation attacks (botnet sending, blacklisted IP ranges, snowshoe)

10. Bounce/backscatter / list-unsubscribe abuse / unsubscribe scams

11. Attachmentless attacks (malicious links, image-based phishing, HTML form posts)

12. Evasion techniques (split URLs, URL encoding, mixed charsets, homoglyphs)

13. Rate/volume attacks (mail floods, sending floods to overwhelm filters)

14. Mailing list abuse / autoresponder exploitation

**2) Mỗi kỹ thuật --- mô tả, dấu hiệu, và cách test an toàn trong lab**

LƯU Ý: mục tiêu là **kiểm tra phòng thủ**, không phải tạo malware. Tất cả test phải chạy trong môi trường cô lập.

**A. Bulk spam / snowshoe**

- **Mô tả:** gửi số lượng lớn mail từ nhiều IP nhỏ (để tránh RBL), dùng tiêu đề generic.

- **Dấu hiệu:** nhiều message từ nhiều IP với cùng nội dung; high volume; RCPT quá nhiều.

- **Cách test an toàn:** trong lab, gửi hàng loạt email giống nhau từ nhiều VM/host giả lập (tăng tốc gửi) và xem Rspamd ghi nhận "bulk" / high volume / rate limit.

- **Cần quan sát trên Rspamd:** tăng điểm BAYES_SPAM, BULK, TOO_MANY_RECIPIENTS, RBL hits.

**B. Content obfuscation (base64, zero-width, homoglyph)**

- **Mô tả:** tránh chữ bị phát hiện bằng cách mã hoá (base64 body), thêm ký tự invisible, đổi chữ O -\> 0, dùng Unicode lookalikes.

- **Dấu hiệu:** mismatch giữa Content-Transfer-Encoding, nhiều ký tự lạ, text có nhiều ký tự không in.

- **Test an toàn:** tạo mail HTML có body mã base64 (không mã payload độc); mail có chữ "frеe" dùng ký tự Cyrillic 'е' để xem bộ lọc bắt được hay không.

- **Rspamd:** kiểm tra MIME_BASE64, OBFUSCATION, HOMOGRAPH (hoặc các symbol tương tự), HTML_MIMETYPE penalties.

**C. URL-based attacks / Phishing**

- **Mô tả:** mail chứa link tới trang đánh cắp thông tin; URL rút gọn, URL tái định tuyến, IDN homograph.

- **Dấu hiệu:** domain mới, URL shortener, redirect chains, mismatch anchor text / href.

- **Test an toàn:**

  - Dùng domain test bạn kiểm soát (ví dụ attacker.testlab.local) với landing page *không độc*, chỉ để check redirect.

  - Gửi mail chứa GTUBE? Không --- GTUBE cho spam test. Dùng link benign nhưng mô phỏng phishing anchor text "Click to verify your bank".

- **Rspamd:** URIBL, SURBL, SHORT_URL, PHISHING symbols; kiểm tra phần scoring cho URL.

**D. Spoofing / forged sender**

- **Mô tả:** giả header From để trông như nội bộ; forging Return-Path, mismatched HELO.

- **Dấu hiệu:** SPF fail, DKIM missing/fail, DMARC fail, Received header không khớp.

- **Test an toàn:** gửi mail từ máy bên ngoài và set From: someone@c1ne07.vn --- để Postfix/Rspamd kiểm tra SPF/DKIM/DMARC response. (Tốt nhất: cấu hình DNS SPF / DKIM cho domain và thử từ host không trong SPF để tạo SPF_FAIL.)

- **Rspamd:** SPF_FAIL, DKIM_FAIL/DKIM_VALID, DMARC_FAIL, FORGED_SENDER.

**E. Malware attachments (mô phỏng --- KHÔNG tạo mã độc)**

- **Mô tả:** tệp đính kèm độc (exe, macro doc).

- **Dấu hiệu:** attachment MIME type executable, Office with macros, double extension (file.pdf.exe), archive with nested exe.

- **Test an toàn:**

  - Đính kèm file **text** nhưng đổi tên extension (ví dụ safe.txt → safe.docx) hoặc tạo an empty DOCX (không macro).

  - Đính kèm EICAR (antivirus test) nếu bạn muốn kiểm tra AV pipeline (EICAR là chuỗi test an toàn).

  - Không bao giờ tạo macro độc hay exe.

- **Rspamd:** MIME_ATTACHED_EXECUTABLE, ATTACHMENT_TYPE, OLE_OBJECT (cho Office macros), BIG_ATTACHMENT symbols.

**F. Spearphishing / BEC (Business Email Compromise)**

- **Mô tả:** email nhắm mục tiêu, giả CEO, yêu cầu chuyển tiền, chứa social engineering rất thuyết phục.

- **Dấu hiệu:** tên hiển thị trùng, From không khớp DNS/SPF, urgent phrasing, requests for wire/credentials.

- **Test an toàn:** gửi email có nội dung "please transfer" giả mạo từ controlled account; kiểm tra policy (higher weight for impersonation).

- **Rspamd:** FORGED_SENDER, SUSPICIOUS_SUBJECT, SPAM_PHRASE hoặc Bayesian high.

**G. Header manipulation / open relay / relay abuse**

- **Mô tả:** attackers exploit misconfigured SMTP relays or inject fake Received headers.

- **Dấu hiệu:** unusual Received ordering, multiple relay hops, client IPs not matching HELO.

- **Test an toàn:** configure a Postfix instance to accept unauthenticated relays (only in lab!), send through it and see whether Rspamd penalizes. Better: verify Postfix not open relay.

**H. MIME tricks / HTML-only / image-only**

- **Mô tả:** email chỉ chứa image (hides text) or suspicious multipart where text and html mismatch.

- **Dấu hiệu:** HTML_ONLY, IMAGE_ONLY, mismatched Content-Type.

- **Test an toàn:** send HTML-only email or image-only email and see MIME_HTML_ONLY, HTML_IMAGE_ONLY penalties.

**I. Evasion: split URLs, encoded URLs, mixed chars**

- **Mô tả:** insert spaces, comments, percent-encoding, or split URL over multiple lines to confuse scanners.

- **Dấu hiệu:** URL contains %20, javascript:, multiple redirects, mismatched anchor text.

- **Test an toàn:** create emails with anchors that visually show bank.com but href points to your lab domain. Check how Rspamd scores SHORT_URL/MISMATCHED_LINK.

**J. Rate/volume & reputation attacks**

- **Mô tả:** massive send to trigger rate limits or bypass per-sender throttles.

- **Test an toàn:** simulate with multiple VM senders in lab, watch Rspamd/postfix rate limit modules and RBL triggers.

**3) Các test case cụ thể (an toàn) bạn có thể dùng ngay**

**Test 1 --- GTUBE (Spam test string)**

GTUBE là chuỗi test tiêu chuẩn để kích hoạt bộ lọc spam (an toàn).\
Tạo file gtube.eml với nội dung (thêm header hợp lệ minimal):

From: test@example.com

To: you@c1ne07.vn

Subject: GTUBE test

MIME-Version: 1.0

Content-Type: text/plain; charset=\"utf-8\"

Content-Transfer-Encoding: 7bit

XJS\*C4JDBQADN1.NSBN3\*2IDNEN\*GTUBE-STANDARD-ANTI-UBE-TEST-EMAIL\*C.34X

- Gửi bằng sendmail -t \< gtube.eml hoặc quét trực tiếp:

```bash
rspamc \< gtube.eml
```

- Kết quả mong muốn: Rspamd phải gắn flag/score rất cao (reject/add header).

**Test 2 --- HTML-only / image-only**

Tạo html_only.eml với body chỉ là \<html\>\<body\>\<img src=\"http://attacker.testlab/1.png\"\>\</body\>\</html\>. Quét bằng rspamc hoặc gửi qua Postfix. Quan sát HTML_ONLY, IMAGE_ONLY, SHORTURL nếu dùng image hotlink.

**Test 3 --- SPF fail simulation (an toàn)**

- **Cách:** cấu hình DNS domain c1ne07.vn với SPF chỉ cho phép 192.168.1.252. Từ host khác (không trong SPF), gửi mail with From user@c1ne07.vn.

- **Quan sát:** Rspamd should flag SPF_FAIL và tăng score.

**Test 4 --- DKIM missing/invalid**

- **Cách an toàn:** gửi mail whose DKIM header absent or signed with incorrect key (in lab, set wrong selector).

- **Quan sát:** DKIM_FAIL or DKIM_NOT_PRESENT, DMARC effects.

**Test 5 --- Attachment type (benign)**

- Đính kèm file readme.txt renamed readme.docx (no macro). Quét; kiểm tra ATTACHMENT_TYPE penalties.

- Nếu bạn muốn test AV chain: attach **EICAR** string in txt file to see AV detection (safe test string).

EICAR example (1 line):

X5O!P%@AP\[4\\PZX54(P\^)7CC)7}\$EICAR-STANDARD-ANTIVIRUS-TEST-FILE!\$H+H\*

- Lưu thành eicar.txt, attach, gửi. AV should flag it (if AV integrated).

**Test 6 --- URL mismatch anchor**

- Mail body: anchor text https://bank.example.com but href http://attacker.testlab/login.

- Quét → check MISMATCHED_LINK/PHISHING detection.

**Test 7 --- Homograph**

- Use display text paypal.com but replace \'a\' with Cyrillic; or create IDN domain and test. Check whether Rspamd raises suspicion (IDN/HOMOGRAPH).

**4) Các symbol / log Rspamd bạn nên chú ý (các symbol hay gặp)**

Note: tên symbol có thể khác phiên bản; sau khi test xem cụ thể trên UI/log.

- SPF_FAIL, SPF_PASS, SPF_SOFTFAIL

- DKIM_INVALID, DKIM_SIGNED, DKIM_VALID

- DMARC_FAIL

- BAYES_SPAM, BAYES_HAM, BAYES

- FORGED_SENDER / SPF_HELO_SOFTFAIL

- MIME_HTML_ONLY, HTML_IMAGE_ONLY, BIG_ATTACHMENT

- URIBL\_\*, SURBL\_\*, RBL\_\* (nhiều tên phụ thuộc feed)

- PHISHING, SHORT_URL, MISMATCHED_LINK

- GTUBE (nếu Rspamd có rule tương tự hoặc test signature)

- SSL_CERT_ISSUE (nếu URL uses HTTPS with bad cert and Rspamd checks)

- ATTACHMENT_EXE, OLE2_ATTACHMENT, OLE_MACRO (cho Office macro objects)

Kiểm tra logs:

```bash
sudo tail -f /var/log/rspamd/rspamd.log
```

\# hoặc xem headers của mail được phân phối để thấy X-Spam-Score và X-Spam-Action

**5) Các bước test workflow (gợi ý, an toàn, step-by-step ngắn)**

1.  Chuẩn bị môi trường lab: Postfix (DMZ), Rspamd (scan), DNS public giả lập.

2.  Tạo mẫu email .eml cho từng test case (GTUBE, html-only, url-mismatch\...).

3.  Quét trực tiếp bằng rspamc \< file.eml để kiểm tra logic Rspamd (không cần gửi qua Postfix để debug).

4.  Sau khi tune, gửi qua Postfix để kiểm tra end-to-end và xem header cuối cùng.

5.  Ghi lại các symbol và score, chỉnh local.d/actions.conf hoặc groups.conf tương ứng.

**6) Checklist khi tuning Rspamd**

- GTUBE test bị bắt (spam high).

- SPF/DKIM/DMARC được check và ảnh hưởng tới score.

- URL shortener / mismatch bị phát hiện.

- HTML-only/image-only bị penalize.

- Attachment types được phát hiện (exe/ole).

- Bayesian learning hoạt động (train ham/spam).

- RBL/SURBL hits hiển thị khi domain blocked.

- Logs hiển thị rspamd_proxy processed message cho mail gửi qua Postfix.

**7) Ghi nhớ các điều cần tránh (đạo đức & an toàn)**

- Không tạo hoặc lan truyền mã độc để test.

- Nếu muốn test attachment detection, dùng EICAR hoặc benign files (empty docx) --- không dùng macro payload.

- Test phishing chỉ với domain & landing page bạn sở hữu trong lab, không nhắm vào người thật ngoài lab.

Nếu bạn muốn, tôi có thể:

- Tạo cho bạn **bộ file .eml** sẵn (GTUBE, html-only, anchor mismatch, base64-obfuscated) để bạn copy vào lab và rspamc \< file.eml test ngay.

- Hoặc liệt kê chính xác **các symbol** output từng case (kèm ví dụ output rspamc) để bạn biết kiểm tra ở đâu.

Bạn muốn tôi tạo ngay bộ .eml test an toàn cho bạn không? Tôi có thể xuất ra 5 file test: GTUBE, HTML-only, URL-mismatch, SPF-fail template (header-only), và attachment-benign (EICAR). Tôi sẽ dọn sạch, không tạo mã độc.
