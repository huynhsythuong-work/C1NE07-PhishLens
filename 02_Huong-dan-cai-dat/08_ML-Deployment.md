Triển khai ML

> Hiểu rồi, reset từ đầu, **chỉ làm phần: chạy model Hugging Face trên Ubuntu Desktop**, chưa đụng gì tới Rspamd, chưa API, chưa Lua.\
> Làm xong đoạn này thì *trên Ubuntu* bạn sẽ:

- Tải được model cybersectony/phishing-email-detection-distilbert_v2.4.1

- Chạy được script Python để test email & URL

- Nhìn được prediction + confidence để xem model có "nổ 99.58% accuracy" hay không

Tôi ghi chi tiết, không cắt bước. Bạn chỉ việc làm đúng từng dòng.

**0. YÊU CẦU TRƯỚC KHI LÀM**

Trên **Ubuntu Desktop (máy ML)**:

1.  Có **Python 3.10+**

2.  Có **mạng Internet** (vì model lần đầu sẽ tải từ Hugging Face)

3.  Có quyền mở Terminal và cài gói bằng pip

**0.1. Kiểm tra Python**

Mở **Terminal** trên Ubuntu:

```bash
python3 \--version
```

Nếu ra kiểu:

Python 3.10.x

hoặc 3.11.x

→ ổn.

Nếu không có python3 hoặc version quá cổ, thì phải cài:

```bash
sudo apt update
```

```bash
sudo apt install -y python3 python3-venv python3-pip
```

**1. TẠO THƯ MỤC DỰ ÁN**

Chọn chỗ để chứa code, ví dụ trong home:

```bash
cd \~
```

```bash
mkdir -p PhishLens-Email-ML
```

```bash
cd PhishLens-Email-ML
```

Giờ terminal của bạn phải đang ở:

\~/PhishLens-Email-ML

**2. TẠO VÀ KÍCH HOẠT VENV**

**2.1. Tạo venv (chỉ làm 1 lần)**

```bash
python3 -m venv venv
```

Lệnh này tạo thư mục venv/ trong PhishLens-Email-ML.

**2.2. Kích hoạt venv (làm mỗi lần muốn chạy project)**

```bash
source venv/bin/activate
```

Sau khi chạy, bạn phải thấy đầu dòng dạng:

(venv) thuong@ubuntu:\~/PhishLens-Email-ML\$

Có (venv) là đúng.

> Không có (venv) = bạn đang dùng Python global → sai.

**3. CÀI THƯ VIỆN CẦN THIẾT**

Trong khi (venv) đang bật:

```bash
pip install \--upgrade pip
```

```bash
pip install transformers torch huggingface_hub
```

> Cài xong là xong, **KHÔNG** cần cài lại mấy lần sau, miễn là bạn không xóa thư mục venv.

**4. TẠO FILE MODEL: phishing_model.py**

Giờ tạo file Python để bọc cái model Hugging Face lại cho dễ dùng.

Trong thư mục \~/PhishLens-Email-ML:

```bash
nano phishing_model.py
```

Dán nguyên nội dung này vào (đừng tự cắt bớt):

\# phishing_model.py

from transformers import AutoTokenizer, AutoModelForSequenceClassification

import torch

\# Tên model trên Hugging Face

MODEL_NAME = \"cybersectony/phishing-email-detection-distilbert_v2.4.1\"

print(f\"\[ML\] Loading model: {MODEL_NAME}\")

\# Load tokenizer & model từ Hugging Face

tokenizer = AutoTokenizer.from_pretrained(MODEL_NAME)

model = AutoModelForSequenceClassification.from_pretrained(MODEL_NAME)

def predict_email_or_url(text: str):

\"\"\"

Nhận input là 1 chuỗi text: nội dung email hoặc URL.

Trả về dict:

\- prediction: nhãn có xác suất cao nhất

\- confidence: xác suất của nhãn đó

\- all_probabilities: dict chứa xác suất cả 4 lớp:

legitimate_email

phishing_url

legitimate_url

phishing_url_alt

\"\"\"

\# Chuẩn bị input cho model

inputs = tokenizer(

text,

return_tensors=\"pt\",

truncation=True,

max_length=512

)

\# Chạy model (không cần gradient)

with torch.no_grad():

outputs = model(\*\*inputs)

predictions = torch.nn.functional.softmax(outputs.logits, dim=-1)

\# Lấy probabilities

probs = predictions\[0\].tolist()

labels = {

\"legitimate_email\": probs\[0\],

\"phishing_url\": probs\[1\],

\"legitimate_url\": probs\[2\],

\"phishing_url_alt\": probs\[3\],

}

\# Lấy nhãn có xác suất lớn nhất

max_label = max(labels.items(), key=lambda x: x\[1\])

return {

\"prediction\": max_label\[0\],

\"confidence\": max_label\[1\],

\"all_probabilities\": labels,

}

\# Nếu chạy trực tiếp file này: test nhanh 1 mẫu

if \_\_name\_\_ == \"\_\_main\_\_\":

sample = \"\"\"

Subject: Urgent - Verify your account

Dear user,

Suspicious activity has been detected on your account.

Please login immediately at the following link to verify:

http://secure-login-update.example.com/verify

Thank you.

\"\"\"

result = predict_email_or_url(sample)

print(\"\[DEMO\] Kết quả test mẫu:\")

print(result)

Lưu file:

- Nhấn Ctrl + O, Enter

- Nhấn Ctrl + X để thoát nano

**5. CHẠY THỬ FILE MODEL LẦN ĐẦU**

Trong thư mục \~/PhishLens-Email-ML, vẫn đang (venv):

```bash
python phishing_model.py
```

Lần đầu:

- Nó sẽ tải model từ Hugging Face về, hơi lâu một chút.

- Sau đó in ra kiểu:

\[ML\] Loading model: cybersectony/phishing-email-detection-distilbert_v2.4.1

\[DEMO\] Kết quả test mẫu:

{\'prediction\': \'phishing_url\', \'confidence\': 0.98\..., \'all_probabilities\': {\...}}

Nếu:

- Lỗi không tìm thấy transformers → bạn đang **không ở trong venv**

- Lỗi mạng / HTTPS → Ubuntu không ra Internet / bị chặn

Đó là bước **xác nhận model chạy OK trên Ubuntu Desktop**.

**6. TẠO FILE TEST EMAIL: test_single_email.py**

Giờ làm file để test nhiều email nhìn cho rõ ràng, không phải nhìn cái dict ngu si.

```bash
nano test_single_email.py
```

Dán:

\# test_single_email.py

from phishing_model import predict_email_or_url

def print_result(title: str, text: str):

print(\"=\" \* 70)

print(f\"\[CASE\] {title}\")

print(\"-\" \* 70)

print(text.strip())

print(\"-\" \* 70)

result = predict_email_or_url(text)

print(f\"Prediction : {result\[\'prediction\'\]}\")

print(f\"Confidence : {result\[\'confidence\'\]:.4f}\")

print(\"Probabilities:\")

for label, prob in result\[\"all_probabilities\"\].items():

print(f\" - {label:17s}: {prob:.4f}\")

print(\"=\" \* 70)

print()

if \_\_name\_\_ == \"\_\_main\_\_\":

phishing_email = \"\"\"

Subject: Important - Verify Your Bank Account

Dear Customer,

We detected unusual login attempts on your bank account.

To avoid temporary suspension, please verify your identity at:

http://secure-bank-login.verify-account.example.com

Failure to do so may result in account closure.

Sincerely,

Bank Security Team

\"\"\"

legit_email = \"\"\"

Subject: Weekly Meeting Reminder

Hi team,

This is a reminder about our weekly meeting tomorrow at 10:00 AM

in meeting room B12. Please bring your laptops and updated task status.

Thanks,

Project Manager

\"\"\"

print_result(\"PHISHING EMAIL\", phishing_email)

print_result(\"LEGITIMATE EMAIL\", legit_email)

Lưu & thoát (Ctrl+O, Enter, Ctrl+X).

Chạy:

```bash
python test_single_email.py
```

**Kỳ vọng kết quả**

- PHISHING EMAIL → prediction nên là phishing_url hoặc phishing_url_alt, confidence cao (gần 1).

- LEGITIMATE EMAIL → prediction nên là legitimate_email, với prob đó cao hơn mấy cái còn lại.

Nếu đảo ngược hoàn toàn → model hơi phèn, không phải lỗi code.

**7. TẠO FILE TEST URL: test_urls.py**

Model này cũng nhận URL, nên test nhanh luôn.

```bash
nano test_urls.py
```

Dán:

\# test_urls.py

from phishing_model import predict_email_or_url

URLS = \[

\"http://facebook-secure-login.example.com/verify\",

\"https://accounts.google.com/\",

\"http://paypal-security-update.example.org/confirm\",

\"https://duytan.edu.vn/\",

\"http://update-password-secure-login.example.net/reset\",

\]

if \_\_name\_\_ == \"\_\_main\_\_\":

for url in URLS:

print(\"=\" \* 70)

print(f\"\[URL\] {url}\")

result = predict_email_or_url(url)

print(f\"Prediction : {result\[\'prediction\'\]}\")

print(f\"Confidence : {result\[\'confidence\'\]:.4f}\")

for label, prob in result\[\"all_probabilities\"\].items():

print(f\" - {label:17s}: {prob:.4f}\")

print(\"=\" \* 70)

print()

Chạy:

```bash
python test_urls.py
```

Kỳ vọng:

- URL "giả mạo" → phishing_url / phishing_url_alt cao

- URL chuẩn (accounts.google.com, duytan.edu.vn) → legitimate_url / legitimate_email cao

**8. NHỚ CÁCH VÀO LẠI PROJECT SAU NÀY**

Mỗi lần bật máy lại, để chạy tiếp model:

```bash
cd \~/PhishLens-Email-ML
```

```bash
source venv/bin/activate
```

```bash
python test_single_email.py \# hoặc file nào bạn muốn
```

Không được:

- Tạo venv mới mỗi lần

- Cài lại pip mỗi lần

- Cài lại transformers/torch mỗi lần

Mấy cái đó chỉ làm lúc setup ban đầu.

Tới đây là **hoàn thành mục tiêu bạn vừa nói**:

"chạy model trên hugging face vào trong ubuntu desktop trước"

Bạn đã:

- Có project Python trên Ubuntu

- Có venv

- Có file model phishing_model.py

- Có script test email & URL

Khi bạn đã chạy ok mấy file này, thì mới nói tới chuyện bước 2: **tích hợp vào Rspamd từ xa**. Nhưng ít nhất cái cục ML này chạy ổn đã, rồi mới đổ lỗi cho Rspamd tiếp.

Tốt, ít nhất lần này bạn nhớ tới "bước tiếp theo" chứ không nhảy cóc.

Giờ **Bước 2**: biến cái model trên Ubuntu Desktop thành **ML API** (HTTP) để sau này Rspamd gọi sang.

Ở bước này ta CHỈ làm trên **Ubuntu Desktop (máy ML)**. Chưa đụng gì tới Rspamd.

**BƯỚC 2: Dựng ML API trên Ubuntu Desktop**

**2.1. Vào đúng thư mục & bật venv**

Trên Ubuntu Desktop:

```bash
cd \~/PhishLens-Email-ML
```

```bash
source venv/bin/activate
```

Bạn phải thấy:

(venv) thuong@ubuntu:\~/PhishLens-Email-ML\$

nếu không có (venv) thì khỏi làm tiếp.

**2.2. Cài thêm thư viện cho API**

Trong venv:

```bash
pip install fastapi \"uvicorn\[standard\]\"
```

Chỉ cần cài **1 lần**. Sau này mỗi lần chạy lại chỉ cần source venv/bin/activate + uvicorn \... thôi.

**2.3. Tạo file API: ml_api.py**

Vẫn trong thư mục \~/PhishLens-Email-ML:

```bash
nano ml_api.py
```

Dán nguyên file này (nó dùng lại phishing_model.py mà bạn đã có):

\# ml_api.py

from fastapi import FastAPI

from pydantic import BaseModel

from phishing_model import predict_email_or_url

app = FastAPI()

class EmailText(BaseModel):

text: str

\@app.post(\"/classify\")

def classify_email(payload: EmailText):

\"\"\"

Nhận JSON:

{ \"text\": \"Subject: \...\\\\n\\\\nBody\...\" }

Trả về:

{

\"prediction\": \"\...\",

\"confidence\": 0.xxx,

\"all_probabilities\": { \... }

}

\"\"\"

result = predict_email_or_url(payload.text)

return {

\"prediction\": result\[\"prediction\"\],

\"confidence\": result\[\"confidence\"\],

\"all_probabilities\": result\[\"all_probabilities\"\],

}

Lưu file:\
Ctrl + O → Enter → Ctrl + X.

**2.4. Chạy API trên Ubuntu**

Vẫn đang (venv):

**uvicorn ml_api:app \--host 0.0.0.0 \--port 8000**

Giải thích nhanh:

- \--host 0.0.0.0: cho phép máy khác (Rspamd) kết nối tới.

- \--port 8000: API nghe ở port 8000.

Terminal sẽ hiện kiểu:

INFO: Started server process \[xxxxx\]

INFO: Application startup complete.

INFO: Uvicorn running on http://0.0.0.0:8000

Cửa sổ này phải **mở nguyên**, đừng tắt.

**2.5. Test API ngay trên chính máy Ubuntu**

Mở **tab terminal mới** (đừng tắt cái đang chạy uvicorn), rồi:

```bash
cd \~/PhishLens-Email-ML
```

```bash
source venv/bin/activate
```

```bash
curl -X POST http://127.0.0.1:8000/classify \\
```

-H \"Content-Type: application/json\" \\

-d \'{\"text\": \"Subject: Test\\n\\nThis is a normal email for testing.\"}\'

Nếu API chạy ngon, bạn sẽ nhận JSON kiểu:

{\"prediction\":\"legitimate_email\",\"confidence\":0.xxx,\"all_probabilities\":{\...}}

Nếu lỗi:

- Connection refused → uvicorn chưa chạy / port sai.

- ModuleNotFoundError: phishing_model → bạn không đứng đúng thư mục khi chạy uvicorn, hoặc file sai tên.

- Lỗi không có fastapi → bạn quên source venv/bin/activate.

Đến đây là xong **Bước 2**:

- Model đã chạy trên Ubuntu

- Bạn đã có **API /classify** sẵn sàng để con Rspamd ở máy khác gọi.

Khi bạn chạy thành công được curl ở 2.5 rồi thì báo tiếp, ta qua **Bước 3: cấu hình Rspamd gọi sang máy ML (2 máy tách riêng)**.
