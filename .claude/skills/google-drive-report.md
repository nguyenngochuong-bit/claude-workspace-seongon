# google-drive-report

Kết nối Google Drive để đọc dữ liệu chiến dịch quảng cáo và tạo báo cáo hiệu suất tự động.

## Cách dùng

Cung cấp link Google Sheet hoặc tên file chứa dữ liệu chiến dịch. Skill sẽ:
1. Đọc dữ liệu từ Google Drive qua MCP
2. Phân tích các chỉ số: Chi tiêu, CTR, CPC, Lượt hiển thị, Chuyển đổi
3. Xuất báo cáo tóm tắt theo format chuẩn

## Đầu vào
```
File Google Sheet: [tên file hoặc link]
Kỳ báo cáo: [VD: Tháng 6/2026]
Kênh cần lọc: [Facebook / Google / TikTok / Tất cả]
```

## Đầu ra — Báo cáo hiệu suất

### Tóm tắt tổng quan
| Chỉ số | Giá trị | So sánh kỳ trước |
|--------|---------|-----------------|
| Tổng chi tiêu | | |
| Tổng lượt hiển thị | | |
| Tổng click | | |
| CTR trung bình | | |
| CPC trung bình | | |
| Tổng chuyển đổi | | |

### Phân tích theo kênh
Bảng so sánh hiệu suất Facebook / Google / TikTok.

### Top nhóm quảng cáo
- Top 3 nhóm chi tiêu cao nhất
- Top 3 nhóm CTR cao nhất
- Nhóm nào chưa đạt KPI (tiến độ < 60%)

### Khuyến nghị tối ưu
Dựa trên dữ liệu thực tế, đề xuất 3–5 action cụ thể.

---

## Kết nối MCP

Skill này sử dụng **Google Drive MCP** để đọc file trực tiếp từ Drive.

Lệnh MCP được dùng:
- `search_files` — tìm file theo tên
- `read_file_content` — đọc nội dung Google Sheet
- `get_file_metadata` — lấy thông tin file

Sau khi tạo báo cáo, có thể lưu lại vào Drive bằng `create_file`.
