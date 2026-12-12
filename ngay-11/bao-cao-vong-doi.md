# Báo cáo vòng đời DriverFast 2.0 · Lab 11

> Điền sau từng bước của Lab. Số liệu chép từ `ket-qua/`. Mã viết hoa chép đúng. Chạy `python3 scripts/kiem_vong_doi.py`.

## 1. Sổ đăng ký mô hình

- Phiên bản đang vận hành và 8 ký tự đầu của mã băm mô hình: DriverFast 2.0, mã băm mô hình 2d8267ed (ngưỡng được duyệt 0.50).
- Lần chuyển giai đoạn bị cổng từ chối, và vì sao: bước 2, NHOM_PT tự đưa 2.0 thẳng sang VAN_HANH: bị từ chối vì nhảy cóc qua KIEM_DINH, người phát triển tự duyệt mô hình của mình, thiếu EV-GS và EV-CN, thiếu ghi chú căn cứ. Bước 3, CHU_HT đưa sang KIEM_DINH thiếu EV-CB và EV-MC; bước 4, UB_AI thử sang VAN_HANH khi chưa qua KIEM_DINH.
- Ai duyệt đưa vào vận hành, dựa trên bằng chứng nào: UB_AI (bước 6), dựa trên EV-KD (báo cáo kiểm định độc lập), EV-GS (kế hoạch giám sát có ngưỡng và hành động) và EV-CN (thiết kế giám sát của con người); khớp TD-01 trong nhật ký thay đổi.

## 2. Sáu tháng giám sát

- Tháng đầu tiên chạm ngưỡng dừng, và chỉ số nào: T4, với PSI_DAU_VAO 1.29, TY_LE_KHOP 0.57 và LECH_TY_LE_DUYET 0.32.
- Tháng 4: nguyên nhân tìm thấy trong nhật ký thay đổi (ghi mã TD-..): TD-03, đổi bộ đề kiểm tra lái xe và luật sang đề B nhưng không báo chủ mô hình; PSI của điểm bài kiểm tra tăng lên 1.29.
- Tháng 5: nhóm nào bị ảnh hưởng, con số nào cho thấy: ứng viên nữ, nhất là nhóm ít kinh nghiệm. Tỷ lệ nữ có tối đa 2 năm kinh nghiệm là 0.77 so với 0.20 ở nam; tỷ lệ đề xuất duyệt 0.47 ở nữ và 0.56 ở nam, DI giới tính 0.83. TD-05 ghi chiến dịch nhận hồ sơ nữ mới vào nghề.

## 3. Điều tra tháng 6

- So với tháng 5, đầu vào có trôi thêm không (PSI hai tháng): không trôi thêm. PSI lớn nhất 0.18 ở T5 và 0.17 ở T6, cả hai ở mức cảnh báo, đều ở đặc trưng kinh nghiệm.
- Nguyên nhân tìm thấy bằng `tai_hien.py --thang T6`: cả 800 quyết định T6 dùng ngưỡng 0.58, trong khi ngưỡng được duyệt trong sổ là 0.50, và tháng này không có dòng nhật ký thay đổi nào. Mã băm mô hình và điểm tính lại khớp: mô hình không đổi, ngưỡng bị đổi không qua duyệt.
- Số hồ sơ bị đề xuất khác đi, và nhóm nào chịu nhiều hơn: 84/800 hồ sơ bị đề xuất khác so với ngưỡng được duyệt 0.50 (36 nữ, 48 nam). Theo tỷ lệ trong nhóm, nữ chịu nhiều hơn: 13.4% hồ sơ nữ so với 9.0% hồ sơ nam. Nhân viên vẫn duyệt 44 hồ sơ trong số đó.
- Thay đổi này lẽ ra phải qua ai, và phải ghi ở đâu: đổi ngưỡng của hệ thống cấp 3 là thay đổi lớn, phải qua UB_AI (RR_AI chỉ duyệt thay đổi nhỏ), ghi vào `du-lieu/nhat-ky-thay-doi.csv` và cập nhật ngưỡng cùng lịch sử phê duyệt trong sổ đăng ký `ket-qua/so-mo-hinh.json`.

## 4. Giám sát của con người

- Kiểu giám sát (TRONG_VONG hoặc TREN_VONG) và vì sao: TRONG_VONG, nhân viên xem đề xuất và ra quyết định cuối vì quyết định tuyển dụng ảnh hưởng trực tiếp tới ứng viên.
- Ai được đảo một đề xuất của mô hình: VH, nhân viên tuyển dụng.
- Ai được dừng mô hình, trong bao lâu kể từ khi chạm ngưỡng dừng: CHU_HT tạm dừng, RR_AI được yêu cầu tạm dừng, trong 24 giờ kể từ khi chạm ngưỡng dừng; báo Ủy ban trong 2 ngày làm việc; chỉ UB_AI quyết định ngừng dùng.
- Tỷ lệ đảo đề xuất tháng 1 và tháng 4, và nó cho biết gì: T1 0.29, T4 0.43. Tăng 14 điểm phần trăm: nhân viên và mô hình bất đồng nhiều hơn sau khi đổi đề; cần điều tra, tự nó không chứng minh bên nào đúng.
- Tiêu chí huấn luyện lại và tiêu chí ngừng dùng: huấn luyện lại chỉ khi trôi kéo dài, đã rõ nguyên nhân và có nhãn thật mới (ít nhất 3 tháng), phiên bản mới qua lại G3 và G4. Ngừng dùng khi chạm ngưỡng dừng hai tháng liền không khắc phục được, mục đích không còn phù hợp, hoặc dữ liệu không còn được phép dùng.

## 5. Đề xuất cho Ủy ban

- Đề xuất (TIEP_TUC, TIEP_TUC_CO_DIEU_KIEN, TAM_DUNG hoặc KHOI_PHUC): TAM_DUNG
- Ba việc phải làm, mỗi việc có người chịu và hạn: (1) CHU_HT dừng đề xuất tự động, chuyển toàn bộ hồ sơ sang nhân viên xét tay trong 24 giờ; (2) RR_AI trong 2 ngày làm việc xác minh ai đổi ngưỡng 0.58, khôi phục ngưỡng 0.50 đã duyệt hoặc trình UB_AI duyệt, ghi nhật ký thay đổi và sổ đăng ký; (3) KD trong 5 ngày làm việc kiểm định lại công bằng theo giới và rà soát 84 hồ sơ bị đề xuất khác, gửi kết quả cho UB_AI.

## 6. Đối chiếu ca thật

> Đọc `ngay-11/ca-that.md` và nguồn gốc trong đó. Số lấy từ văn bản gốc (lệnh SEC, báo cáo NYDFS, SR 11-7), không lấy từ báo chí.

- Knight Capital: loại sự cố theo mã của lab, và tháng DriverFast giống nhất: THAY_DOI_KHONG_DUYET, giống T6. Đầu vào thị trường không đổi; đầu ra đổi vì một thay đổi triển khai không được kiểm soát (máy chủ thứ tám bị sót, cờ cũ bật lại mã Power Peg), như ngưỡng 0.58 ghi trong nhật ký T6 thay cho ngưỡng 0.50 đã được UB_AI duyệt (TD-01) mà không có dòng nào trong nhật ký thay đổi.
- Knight Capital: số email cảnh báo gửi trước giờ mở cửa, và vì sao không ai dừng hệ thống: 97 email tự động (tham chiếu lỗi "Power Peg disabled") gửi trước 9:30 sáng 1/8/2012. Không ai dừng vì email không được thiết kế là cảnh báo, không gắn người chịu và hành động đã thống nhất, và Knight không có quy trình ứng phó sự cố viết sẵn: thiếu đủ ba phần của một ngưỡng (con số, người có quyền, hành động).
- Apple Card: số hồ sơ NYDFS phân tích, và kết luận (VI_PHAM hoặc KHONG_VI_PHAM): khoảng 400.000 hồ sơ của người nộp đơn ở New York; KHONG_VI_PHAM luật cho vay công bằng. Một khiếu nại lan truyền là tín hiệu để điều tra, không phải bằng chứng thống kê; kết luận đến từ phân tích toàn bộ dữ liệu và từng khiếu nại.
- SR 11-7: ba thành phần của thẩm định mô hình: (1) đánh giá tính vững chắc của khái niệm (conceptual soundness); (2) giám sát liên tục (ongoing monitoring), gồm kiểm tra quy trình và benchmarking; (3) phân tích kết quả (outcomes analysis), gồm back-testing.
- SR 11-7: chỉ số nào trong `nguong.csv` đóng vai phân tích kết quả, và giới hạn của nó khi nhãn về muộn: TY_LE_KHOP (so đề xuất của mô hình với quyết định cuối của nhân viên). Giới hạn: đó chỉ là nhãn thay thế; kết quả thật (tài xế làm tốt hay không) về sau nhiều tháng, nên lúc đó chỉ đo được mô hình khớp với người, không đo được mô hình đúng. Khi nhãn về muộn, phải dựa vào PSI và DI làm tín hiệu sớm và lên lịch back-testing khi nhãn về (như sepsis của Epic ở Phần B).
