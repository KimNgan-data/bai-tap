# Bài tập Data Engineer: Ingestion từ API

Script Python lấy dữ liệu từ API công khai, làm sạch và lưu thành Parquet (tầng bronze).

## Chức năng
- Gọi API có phân trang, timeout và retry (exponential backoff)
- Tách bản ghi lỗi ra `loi.json`
- Làm sạch bằng pandas (bỏ trùng, chuẩn hoá tiêu đề)
- Ghi Parquet theo ngày, chạy lại không bị trùng dữ liệu (idempotent)

## Cách chạy
pip install pandas requests pyarrow
python ingest.py

## Kết quả
File `data/bronze/posts_<ngày>.parquet`