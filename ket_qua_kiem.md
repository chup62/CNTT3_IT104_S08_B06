# Phiếu kết quả kiểm

Họ tên: ...
Lớp: ...
Trình duyệt và phiên bản (chrome://version hoặc edge://version): Microsoft Edge 159.0.0.0

| Việc kiểm | Kết quả bạn thấy |
|---|---|
| `python kiem_tra.py` (số mục đạt) | 95/95 mục đạt |
| Trình kiểm W3C, tệp `index.html` (số lỗi, số cảnh báo) | Chưa kiểm được: máy không truy cập được dịch vụ W3C (HTTP 403/CloudFront) |
| Trình kiểm CSS của W3C, tệp `css/style.css` (số lỗi) | Chưa kiểm được: máy không truy cập được dịch vụ W3C (HTTP 403/trang chặn truy cập) |
| Hình hộp trong ngăn Computed của thẻ đèn K1 ở 390 px (bề rộng, đệm, viền) | Bề rộng 336 px; đệm 20 px mỗi bên; viền 1 px mỗi bên; `box-sizing: border-box` |
| Bề rộng thẻ khi tạm tắt dòng `box-sizing: border-box` của quy tắc `*` ở 390 px; trang có cuộn ngang không | Thẻ rộng 378 px; `documentElement.scrollWidth` tăng từ 390 lên 397 px, nên xuất hiện cuộn ngang |
| Nhãn "SALE 30%" của đèn K1: cách mép trên và mép phải thẻ bao nhiêu px | Cách mép trên khoảng 13 px (tính cả viền), cách mép phải 13 px |
| Nhãn khi tạm tắt `position: relative` của `.product-card`: nhãn chạy tới đâu | Nhãn chuyển từ điểm tựa thẻ sang khung chứa trang/gốc ban đầu; ở phép đo, nhãn ở trên khoảng 12 px và trái khoảng 282 px |
| Cuộn xuống đèn S3 ở 390 px: phần đầu trang ở đâu, có thẻ nào đè lên không | Header vẫn giữ `top: 0`, cao 87,78 px; thẻ S3 bắt đầu ngay dưới mép dưới header, không có thẻ nào che header |
| Tương phản chữ nhãn "SALE 30%" và chữ giá bán (tỷ lệ DevTools ghi) | Nhãn: 6,57 : 1 (trắng trên `#b42318`); giá bán: 6,57 : 1 (`#b42318` trên nền trắng) |
| Rendered Fonts của tên đèn K1 và của câu mô tả (tên phông) | Tên đèn K1: Quicksand; câu mô tả: Noto Sans |
| Chế độ thiết bị 390 px và bề rộng 1280 px: có phải cuộn ngang không | Không; 390 px: `scrollWidth` 375 px; 1280 px: `scrollWidth` 1265 px, đều không vượt chiều rộng cửa sổ |
