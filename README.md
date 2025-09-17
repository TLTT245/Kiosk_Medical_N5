# Kiosk Y Tế - Hệ Thống Hỗ Trợ Tra Cứu Y Tế

Hệ thống kiosk y tế thông minh sử dụng AI để hỗ trợ tư vấn sơ bộ dựa trên triệu chứng của người dùng.

## Tính Năng

- ✅ Giao diện đa cấp: Chọn hệ cơ quan → Chọn triệu chứng → Xem kết quả
- ✅ Phân loại triệu chứng theo 20+ hệ cơ quan khác nhau
- ✅ Hỗ trợ AI dự đoán mức độ nghiêm trọng (Tự theo dõi, Chuyển tuyến, Nhập viện)
- ✅ Giao diện thân thiện, responsive trên mobile
- ✅ Lưu trữ lựa chọn người dùng với localStorage
- ✅ Hỗ trợ tiếng Việt đầy đủ

## Cấu Trúc Dự Án

```
kiosk-medical/
├── backend/
│   ├── app.py              # Flask API server
│   └── data/
│       └── benh_ly.json    # Dữ liệu triệu chứng
├── frontend/
│   ├── index.html          # Trang chủ
│   ├── categories.html     # Chọn hệ cơ quan
│   ├── subcategory.html    # Chọn triệu chứng
│   ├── recommendation.html # Xem lại lựa chọn
│   ├── result.html         # Kết quả AI
│   └── benh_ly.js          # JavaScript utilities
└AI_train/                  # PhoBERT model directory
    ├── config.json
    ├── tokenizer_config.json
    ├── special_tokens_map.json
    ├── added_tokens.json
    └── pytorch_model.bin
```

## Yêu Cầu Hệ Thống

### Python Dependencies
```bash
pip install flask flask-cors transformers torch
```

### Frontend
- Browser hỗ trợ ES6+ (Chrome, Firefox, Safari, Edge hiện đại)
- Bootstrap 5.3.0 (CDN)
- Tailwind CSS (CDN)

## Cài Đặt

### 1. Clone Repository
```bash
git clone <repository-url>
cd kiosk-medical
```

### 2. Cài Đặt Dependencies
```bash
pip install flask flask-cors transformers torch
```

### 3. Chuẩn Bị Model AI
- Model sử dụng PhoBERT (RoBERTa tiếng Việt) đã được fine-tune
- Đặt model trong thư mục `e:/KioskMedical/kiosk-health-test/` hoặc `AI_train/`
- Model cần các file:
  - `config.json`
  - `tokenizer_config.json`
  - `special_tokens_map.json`
  - `added_tokens.json`
  - `pytorch_model.bin` hoặc `model.safetensors`
- Cập nhật đường dẫn trong `app.py`:
```python
model_dir = "path/to/your/AI_train"  # hoặc kiosk-health-test
```

### 4. Khởi Động Server
```bash
cd backend
python app.py
```

Server sẽ chạy tại: http://localhost:5000

### 5. Truy Cập Ứng Dụng
Mở trình duyệt và truy cập: http://localhost:5000

## API Endpoints

### GET `/api/groups`
Trả về danh sách các hệ cơ quan
```json
{
  "groups": [
    {"group": "Toàn thân / Chung", "slug": "toan-than-chung"},
    {"group": "Hô hấp", "slug": "ho-hap"}
  ]
}
```

### GET `/api/symptoms/<slug>`
Trả về triệu chứng theo hệ cơ quan
```json
{
  "group": "Hô hấp",
  "symptoms": [
    {
      "triệu_chứng": "Ho khan",
      "mô_tả": "Ho không đờm"
    }
  ]
}
```

### POST `/predict`
Dự đoán mức độ nghiêm trọng
```json
// Request
{
  "symptoms": ["Sốt", "Ho khan", "Khó thở"]
}

// Response
{
  "result": "Chuyển tuyến"
}
```

## Quy Trình Sử Dụng

1. **Trang chủ**: Người dùng bấm "Bắt đầu"
2. **Chọn hệ cơ quan**: Chọn từ 20+ hệ cơ quan (Tim mạch, Hô hấp, Tiêu hóa...)
3. **Chọn triệu chứng**: Tick các triệu chứng phù hợp
4. **Xem lại**: Kiểm tra lại các lựa chọn, có thể xóa/sửa
5. **Kết quả AI**: Nhận tư vấn từ AI (Tự theo dõi/Chuyển tuyến/Nhập viện)

## Dữ Liệu

File `benh_ly.json` chứa:
- **Nhóm hệ cơ quan**: 20+ nhóm như "Tim mạch", "Hô hấp", "Tiêu hóa"...
- **Triệu chứng**: 300+ triệu chứng y tế thông dụng
- **Mô tả bổ sung**: Từ đồng nghĩa và giải thích chi tiết

## Model AI

Model sử dụng **PhoBERT** (RoBERTa tối ưu cho tiếng Việt) để phân loại:

### Thông Số Model
- **Architecture**: RobertaForSequenceClassification
- **Hidden size**: 768
- **Attention heads**: 12
- **Hidden layers**: 12  
- **Max position embeddings**: 258
- **Vocab size**: 64,001 tokens
- **Tokenizer**: PhobertTokenizer

### Chức Năng
- **Input**: Chuỗi triệu chứng (VD: "Sốt, ho khan, khó thở")  
- **Output**: 3 mức độ nghiêm trọng
  - `LABEL_0` (0): "Tự theo dõi" - Triệu chứng nhẹ
  - `LABEL_1` (1): "Chuyển tuyến" - Cần khám bác sĩ  
  - `LABEL_2` (2): "Nhập viện" - Nghiêm trọng

### Cấu Trúc Model Directory
```
AI_train/ (hoặc kiosk-health-test/)
├── config.json              # Cấu hình model
├── tokenizer_config.json    # Cấu hình tokenizer
├── special_tokens_map.json  # Token đặc biệt
├── added_tokens_json        # Token bổ sung
├── pytorch_model.bin        # Weights model (PyTorch)
└── tokenizer.json          # Tokenizer vocabulary (tùy chọn)
```

## Tối Ưu Hóa

### Hiện Tại
- Lưu trữ client-side với localStorage
- Bootstrap + Tailwind CSS responsive
- API RESTful đơn giản

### Kế Hoạch Mở Rộng
- [ ] Database PostgreSQL/MySQL thay thế JSON
- [ ] User authentication
- [ ] Lịch sử tra cứu
- [ ] Xuất báo cáo PDF
- [ ] Tích hợp payment gateway
- [ ] Multi-language support

## Lưu Ý Quan Trọng

⚠️ **DISCLAIMER**: Hệ thống chỉ mang tính chất tham khảo, không thay thế việc khám và điều trị y tế chuyên nghiệp. Luôn tham khảo ý kiến bác sĩ khi có vấn đề sức khỏe.

## Troubleshooting

### Lỗi CORS
```bash
# Đảm bảo CORS được enable trong app.py
CORS(app)
```

### Model không load được
```python
# Kiểm tra đường dẫn model trong app.py
model_dir = "AI_train"  # hoặc đường dẫn đến thư mục model
```

### Lỗi tokenizer
```bash
# Đảm bảo các file cấu hình tokenizer có đầy đủ:
# - tokenizer_config.json
# - special_tokens_map.json  
# - added_tokens.json
```

### Frontend không kết nối được backend
- Kiểm tra server chạy tại port 5000
- Kiểm tra firewall/antivirus
- Sử dụng fetch với full URL: `http://localhost:5000/api/groups`

## Đóng Góp

1. Fork repository
2. Tạo feature branch: `git checkout -b feature/new-feature`
3. Commit changes: `git commit -am 'Add new feature'`
4. Push branch: `git push origin feature/new-feature`
5. Tạo Pull Request

## License

MIT License - Xem file LICENSE để biết chi tiết.

## Liên Hệ

- Email: truongthinh2452004@gmail.com 
- GitHub: @TLTT-245

---

**Phiên bản**: 1.0.0  
**Cập nhật cuối**: 2025-01-17