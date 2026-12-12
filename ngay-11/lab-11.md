# Ghi chép Lab 11

> Người chạy ghi. Mỗi câu hai đến bốn câu văn, dùng số từ `ket-qua/`.

## Ba câu

- Tháng 3, PSI kinh nghiệm là **0.17**: mức cảnh báo phù hợp để điều tra chiến dịch tuyển tài xế mới vào nghề (`TD-02`). Tháng 4, PSI điểm bài kiểm tra tăng vọt lên **1.29** sau khi đổi sang đề B (`TD-03`); mức độ trôi lớn hơn và thay đổi không được báo cho chủ mô hình nên cần dừng.
- Tháng 6, nhật ký vận hành ghi ngưỡng **0.58**, nhưng sổ đăng ký vẫn ghi **0.50** và không có dòng đổi ngưỡng tương ứng trong nhật ký thay đổi; đây là lời giải thích cho đề xuất duyệt giảm dù PSI không tăng. Không có sổ đăng ký thì khó xác định ngưỡng nào đã được duyệt, phiên bản nào được phép chạy và liệu quyết định có thể tái hiện được.
- Sau Lab, tôi sẽ nâng ngưỡng cảnh báo DI giới tính từ **0.85 lên 0.90**: mốc kiểm định là 0.91, nên cảnh báo sớm hơn sẽ giúp điều tra khi chỉ số bắt đầu xấu đi thay vì đợi đến khi DI xuống thấp hơn.

## Nguồn đã kiểm lại

- `theo-doi.md`, `canh-bao.md`
- `nhat-ky-thay-doi.csv`, `nhat-ky-van-hanh.csv`, `so-mo-hinh.json`
- `scripts/tai_hien.py --thang T6`: đã chạy, 84 hồ sơ bị đề xuất khác đi (36 nữ, 48 nam). Sổ đăng ký đã qua cổng tới VAN_HANH bằng `dang_ky.py` (bước 2–4 bị cổng từ chối, bước 5–6 được duyệt).