# Bài tập Data Engineer: Ingestion từ API

Script Python lấy dữ liệu từ API công khai, làm sạch và lưu thành Parquet (tầng bronze).

## Chức năng
- Gọi API có phân trang, timeout và retry (exponential backoff)
- Tách bản ghi lỗi ra `loi.json`
- Làm sạch bằng pandas (bỏ trùng, chuẩn hoá tiêu đề)
- Ghi Parquet theo ngày, chạy lại không bị trùng dữ liệu (idempotent)
## Yeu cau
- Python 3.10 tro len
- Ket noi internet (de goi API)

## Cách chạy
```bash
pip install -r requirements.txt
python src/ingest.py
```
## Kết quả
File `data/bronze/posts_<ngày>.parquet`