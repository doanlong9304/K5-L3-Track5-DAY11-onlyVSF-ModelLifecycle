# Báo cáo vòng đời DriverFast 2.0 · Lab 11

> Điền sau từng bước của Lab. Số liệu chép từ `ket-qua/`. Mã viết hoa chép đúng. Chạy `python3 scripts/kiem_vong_doi.py`.

## 1. Sổ đăng ký mô hình

- Phiên bản đang vận hành: DriverFast 2.0; nhật ký vận hành ghi bản 2.0 đến T6, với ngưỡng 0.58. **8 ký tự đầu mã băm:** không có trong các tài liệu được cung cấp. Danh mục chỉ mô tả EV-NK là nơi lưu mã băm, không có bản ghi sổ đăng ký cụ thể.
- Lần chuyển giai đoạn bị cổng từ chối, và vì sao: không xác định được. Nhật ký thay đổi không ghi lần chuyển nào bị từ chối hay lý do từ chối.
- Ai duyệt đưa vào vận hành, dựa trên bằng chứng nào: `UB_AI` duyệt thay đổi `TD-01` đưa DriverFast 2.0 vào vận hành ở T0. G4 quy định bằng chứng triển khai là `EV-GS` và `EV-CN`, nhưng nhật ký không ghi rõ hai bằng chứng này đã được dùng làm căn cứ cho `TD-01`.

## 2. Sáu tháng giám sát

- Tháng đầu tiên chạm ngưỡng dừng: T4 — PSI đầu vào 1.29, tỷ lệ khớp 0.57 và lệch tỷ lệ duyệt 0.32.
- Nguyên nhân ở tháng 4: TD-03 — đổi bộ đề kiểm tra sang đề B nhưng không báo cho chủ mô hình; PSI của điểm bài kiểm tra tăng lên 1.29.
- Nhóm bị ảnh hưởng ở tháng 5: ứng viên nữ, đặc biệt nhóm ít kinh nghiệm. Tỷ lệ nữ có tối đa 2 năm kinh nghiệm là 0.77, so với 0.20 ở nam; tỷ lệ đề xuất duyệt là 0.47 ở nữ và 0.56 ở nam, DI giới tính 0.83. TD-05 ghi nhận chiến dịch nhận hồ sơ nữ mới vào nghề.

## 3. Điều tra tháng 6

- **So với tháng 5, đầu vào có trôi thêm không (PSI hai tháng):** Không tăng thêm đáng kể. PSI lớn nhất giảm nhẹ từ **0.18 ở T5** xuống **0.17 ở T6**; cả hai tháng đều ở mức cảnh báo. Đặc trưng kinh nghiệm là 0.18 → 0.17.
- **Nguyên nhân tìm thấy bằng `tai_hien.py --thang T6`:** Không thể chạy script vì môi trường không có Python. Đối chiếu theo logic của script cho thấy cả 800 dòng T6 dùng DriverFast 2.0 chưa được duyệt vào vận hành; nhật ký ghi ngưỡng **0.58**, trong khi sổ đăng ký ghi **0.50**, và không có dòng thay đổi ngưỡng tương ứng. Mã băm mô hình và điểm tính lại khớp.
- **Số hồ sơ bị đề xuất khác đi, và nhóm nào chịu nhiều hơn:** **84/800 hồ sơ** sẽ có đề xuất khác nếu áp dụng ngưỡng đã đăng ký 0.50 thay cho 0.58: **36 nữ, 48 nam**. Xét tỷ lệ trong từng nhóm, nữ bị ảnh hưởng nhiều hơn: **13.4%** hồ sơ nữ so với **9.0%** hồ sơ nam.
- **Thay đổi này lẽ ra phải qua ai, và phải ghi ở đâu:** `RR_AI` duyệt nếu là thay đổi nhỏ; nếu được xác định là thay đổi lớn ở hệ thống cấp 3 thì cần `UB_AI` duyệt. Ghi quyết định và căn cứ vào `nhat-ky-thay-doi.csv` với loại `NGUONG`, cập nhật ngưỡng cùng lịch sử phê duyệt trong `ket-qua/so-mo-hinh.json`, và tiếp tục ghi ngưỡng thực dùng trong `nhat-ky-van-hanh.csv`. Hiện tại T6 chưa có vết phê duyệt ngưỡng 0.58.

## 4. Giám sát của con người

- **Kiểu giám sát:** `TRONG_VONG` — nhân viên xem đề xuất và quyết định cuối vì đây là quyết định tuyển dụng ảnh hưởng trực tiếp đến ứng viên.
- **Ai được đảo đề xuất:** `VH` — nhân viên tuyển dụng.
- **Ai được dừng mô hình, trong bao lâu:** `CHU_HT` được tạm dừng; `RR_AI` được yêu cầu tạm dừng; `UB_AI` quyết định ngừng dùng. Tạm dừng **ngay khi chạm ngưỡng dừng**; báo Ủy ban trong vòng **2 ngày làm việc** theo hành động đã ghi.
- **Tỷ lệ đảo đề xuất:** T1 **0.29 (29%)**; T4 **0.43 (43%)**. Tỷ lệ tăng 14 điểm phần trăm, cho thấy nhân viên và mô hình bất đồng nhiều hơn; cần điều tra, không tự nó chứng minh bên nào đúng.
- **Tiêu chí huấn luyện lại và ngừng dùng:** Huấn luyện lại khi trôi kéo dài, đã rõ nguyên nhân và có nhãn mới. Phiên bản mới phải đi lại qua các cổng cần thiết. Ngừng dùng nếu mục đích không còn phù hợp, dữ liệu không còn được phép sử dụng, hoặc không thể khắc phục trong ngưỡng.

## 5. Đề xuất cho Ủy ban

- **Đề xuất:** `TAM_DUNG` — DI giới tính T6 là **0.62**, dưới ngưỡng dừng **0.80**; đồng thời ngưỡng **0.58** chưa có phê duyệt tương ứng trong nhật ký, và sổ đăng ký chưa ghi duyệt vận hành.

- **Ba việc phải làm:**
  1. `CHU_HT` — dừng đề xuất tự động, chuyển toàn bộ hồ sơ sang nhân viên xét tay **ngay**.
  2. `RR_AI` — trong **2 ngày làm việc**, xác minh nguồn và phê duyệt của ngưỡng 0.58; cập nhật nhật ký thay đổi và sổ đăng ký. Giữ trạng thái tạm dừng cho đến khi Ủy ban xem xét.
  3. `KD` — trong **5 ngày làm việc**, kiểm định độc lập tác động công bằng và rà soát 84 hồ sơ có đề xuất khác nếu dùng ngưỡng đăng ký 0.50; gửi kết quả cho `UB_AI` để quyết định bước tiếp theo.

## 6. Đối chiếu ca thật

> Đọc `ngay-11/ca-that.md` và nguồn gốc trong đó. Số lấy từ văn bản gốc (lệnh SEC, báo cáo NYDFS, SR 11-7), không lấy từ báo chí.

- Knight Capital: loại sự cố theo mã của lab, và tháng DriverFast giống nhất: …
- Knight Capital: số email cảnh báo gửi trước giờ mở cửa, và vì sao không ai dừng hệ thống: …
- Apple Card: số hồ sơ NYDFS phân tích, và kết luận (VI_PHAM hoặc KHONG_VI_PHAM): …
- SR 11-7: ba thành phần của thẩm định mô hình: …
- SR 11-7: chỉ số nào trong `nguong.csv` đóng vai phân tích kết quả, và giới hạn của nó khi nhãn về muộn: …
