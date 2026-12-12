# Tờ trả lời Lab 11 · Phần B

> Thay mỗi `…` bằng câu trả lời. Giữ nguyên phần chữ trước dấu `:` vì máy chấm đọc theo nhãn. Số lấy từ `ket-qua/phan-b-*.md`, giữ đúng số chữ số thập phân trong file.

## 0 · Đăng ký trước (điền và commit TRƯỚC khi chạy `scripts/kiem_dinh.py`)

| Câu | H0 | H1 | α | Một phía hay hai phía |
|---|---|---|---|---|
| PSI tháng t | Đầu vào tháng t cùng phân phối với tập gốc | Phân phối đã khác tập gốc | 0.05 | Một phía (chỉ PSI lớn mới là trôi; PSI luôn ≥ 0) |
| Đặc trưng × tháng | Ở mỗi ô, phân phối đặc trưng tháng đó giống tập gốc | Phân phối ở ô đó khác tập gốc | 0.05 cho cả họ 24 phép kiểm, hiệu chỉnh bằng Bonferroni hoặc Benjamini–Hochberg | Một phía (chỉ đuôi trên của χ², vì càng lớn càng khác) |
| Tỷ lệ duyệt theo thời gian | Tỷ lệ đề xuất duyệt không đổi so với mức gốc | Tỷ lệ đã dịch chuyển kể từ một quyết định nào đó | Không dùng α cố định: ngưỡng h = 5, k = 0.5 của CUSUM, chấp nhận trung bình khoảng 465 quyết định có một báo động sai mỗi phía (ARL0) | Hai phía (tăng hay giảm đều đáng lo, ví dụ ngưỡng bị hạ thì tỷ lệ duyệt tăng) |
| DI giới tính tháng t | DI tháng t ≥ 0.80 | DI tháng t < 0.80 | 0.05 | Một phía (chỉ lo DI xuống thấp) |

## 1 · PSI dưới H0

- Phân vị 99 của PSI lớn nhất dưới H0: 0.019
- Các tháng bác bỏ H0 ở α đã đăng ký: T3, T4, T5, T6
- Ở n = 800, ngưỡng 0,10 khắt khe hay lỏng so với phân phối không, vì sao: Lỏng: không trôi thì PSI hiếm khi quá 0.019, mà 0.10 gấp khoảng 5 lần mức đó; ngưỡng 0.10 gần như không báo sai, nhưng sẽ bỏ lọt những trôi nhỏ có thật nằm giữa 0.02 và 0.10
- (Không chấm điểm) Ngưỡng χ² hệ số 1/N có khớp p99 bootstrap không? Vì sao hệ số là 1/N chứ không phải 1/M + 1/N: Khớp (0.017 so với 0.017 ở điểm bài kiểm tra). Bootstrap giữ cố định tập gốc 977 hồ sơ, chỉ rút lại tháng; tập gốc không có nhiễu lấy mẫu nên chỉ còn phần 1/N của tháng
- T4 và T6 đều có p bootstrap nhỏ nhất có thể, vậy hai tháng nghiêm trọng như nhau không, vì sao: Không: p chỉ nói "khó là nhiễu" và đã chạm sàn 1/2001; độ lớn mới nói mức nghiêm trọng (PSI 1.286 so với 0.173, khoảng 7 lần)

## 2 · Đa kiểm định

- Số báo động chưa hiệu chỉnh / Bonferroni / BH: 6 / 5 / 5
- Ô bị loại sau hiệu chỉnh: T5 · Loại xe (p = 3.06e-02)
- Vì sao ô đó nhiều khả năng là báo động sai: p = 0.03 chỉ vừa dưới 0.05 trong 24 phép kiểm, mà chỉ riêng nhiễu đã cho khoảng 1.2 báo động sai; nó cũng không nối được với thay đổi nào về loại xe trong nhật ký thay đổi

## 3 · CUSUM

- Điểm bắt đầu ước lượng của thay đổi ở T4 (mã quyết định): Q02406
- Điểm bắt đầu ước lượng của thay đổi ở T6 (mã quyết định): Q04107
- Báo động không nối được với thay đổi nào trong nhật ký: lần 1, phía giảm, báo ở Q01503 (T2)
- Giải thích bằng ARL0: ARL0 khoảng 465 nghĩa là khi ổn định, trung bình 465 quyết định có một báo sai ở mỗi phía; trên 4.800 quyết định, việc có vài báo động sai là bình thường. Báo động nào không nối được với một thay đổi có thật thì coi là nhiễu, không hành động

## 4 · Lực kiểm định của DI

- Các tháng có KTC 95% không chứa 0,80: T4 [0.91, 1.00] nằm trên 0.80; T6 [0.50, 0.75] nằm dưới 0.80, chỉ T6 là bằng chứng DI dưới mốc
- Số ứng viên nữ cần để phát hiện DI = 0,80: 362 (khoảng 4 tháng gộp)
- Nhóm đề xuất giám sát DI thế nào cho Ủy ban: Báo DI hằng tháng kèm n nữ và KTC 95%; xét cảnh báo trên cửa sổ trượt 4 tháng gộp (khoảng 362+ nữ); KTC nằm hẳn dưới 0.80 thì dừng, KTC chứa 0.80 thì ghi là "chưa đủ bằng chứng" chứ không phải "đạt"

## 5 · Monitoring theatre

- Các đoạn có lỗi (số, cách nhau dấu phẩy): 1, 3, 5, 6, 8, 10
- Lý do, mỗi đoạn một câu:
  - [1] Gộp sáu tháng làm loãng tháng trôi mạnh; phải tính PSI theo từng tháng.
  - [3] 240 phép ở α = 0.05 thì chỉ riêng nhiễu đã cho khoảng 2 báo động mỗi tháng; chưa hiệu chỉnh đa kiểm định, và huấn luyện lại khi chưa biết nguyên nhân.
  - [5] DI tăng khi đầu vào đổi chưa chắc là công bằng hơn; "bản cập nhật" không có trong nhật ký thay đổi, tức là thay đổi chưa qua phê duyệt.
  - [6] Đặt ngưỡng sau khi xem dữ liệu là HARKing; ngưỡng phải được đăng ký trước.
  - [8] Đầu vào không trôi không có nghĩa là hiệu năng giữ nguyên (còn trôi khái niệm, còn thay đổi không kiểm soát); hơn nữa PSI T6 là 0.173, đã vượt 0.10.
  - [10] p = 0.03 trong nhiều phép kiểm không còn ý nghĩa sau hiệu chỉnh; p nhỏ cũng không phải độ lớn (χ² = 7.0 là nhỏ); không đủ căn cứ để dừng.

## 6 · Bài đọc Epic (không chấm điểm)

- Bảng 2×2 (TP, FP, FN, TN): TP 843 · FP 6128 · FN 1709 · TN 29775
- Độ nhạy / PPV / độ đặc hiệu / số cảnh báo cho một ca thật: 33.0% / 12.1% / 82.9% / khoảng 8.3 cảnh báo
- Vì sao nhãn khởi phát theo can thiệp làm AUC phát triển cao hơn: Thời điểm "khởi phát" gắn với lúc bác sĩ đã nghi ngờ và hành động (xét nghiệm, kháng sinh); mô hình học được dấu vết của chính hành động đó, tức là rò rỉ nhãn, nên lúc phát triển thì đoán dễ mà ngoài thực tế không có tín hiệu này
- Một lý do AUC theo khung giờ bị lệch: Một lượt nằm viện dài có rất nhiều khung giờ, phần lớn dễ đoán (bệnh nhân ổn định), nên chúng làm AUC phình lên; các khung giờ của cùng một người lại không độc lập
- Giai đoạn COVID hiện ra ở kiểm định nào: CUSUM trên tỷ lệ cảnh báo (mục 3), vì tỷ lệ dịch lên rõ và kéo dài

## 7 · Epic và COVID (không chấm điểm)

- KTC 95% hiệu tỷ lệ tuần +21 so với −21: Hiệu 0.1116 (0.2055 so với 0.0938), KTC 95% [0.1004, 0.1229], không chứa 0
- Tuần CUSUM báo động: Tuần +14, nếu lấy độ lệch chuẩn của 6 tỷ lệ tuần nền (S: +7 → 4.73, +14 → 18.5). Tuần +14 rơi vào khoảng tháng 4/2020, khớp với lúc Michigan tạm dừng cảnh báo
- Bệnh-nhân-ngày không độc lập làm p-value thật lớn hơn hay nhỏ hơn: Lớn hơn: cùng một người tính nhiều ngày nên số quan sát độc lập ít hơn n, phương sai thật lớn hơn, p tính ra đang nhỏ quá mức
- Trôi đầu vào hay trôi khái niệm, kết luận được gì khi chưa có nhãn: Trôi đầu vào: tập bệnh nhân đổi (ít người hơn, nặng hơn vì COVID) nên tỷ lệ cảnh báo tăng. Chưa có nhãn sepsis thì chưa kết luận được mô hình "hỏng"; chỉ biết gánh cảnh báo tăng, cần tạm dừng hoặc xem lại

## 8 · Suy luận ngược EEOC (không chấm điểm)

- Quy tắc 4/5 là sàng lọc hay kiểm định: Sàng lọc: §1607.4(D) đã nói chênh lệch nhỏ, không có ý nghĩa thống kê thì có thể không coi là bất lợi. Bài 4 cho thấy với khoảng 100 nữ, KTC của DI rất rộng (T1 [0.75, 0.99]), nên con số 0.80 đứng một mình không phải là kiểm định
- Rủi ro còn lại nếu bỏ báo cáo DI: Title VII và án lệ disparate impact vẫn còn, nên ứng viên vẫn khởi kiện được; NYC Local Law 144 vẫn đòi kiểm toán thiên lệch; EU AI Act xếp tuyển dụng vào nhóm rủi ro cao. Bỏ báo cáo là mất bằng chứng để tự bảo vệ
- Câu gửi Ủy ban: Ngưỡng DI của nhóm dựa vào mốc đã ghi trong chính sách nội bộ và đăng ký trước, kèm khoảng tin cậy và cỡ mẫu, chứ không dựa vào con số 0.80 trong văn bản liên bang; giữ 0.80 làm mốc sàng lọc, quyết định dừng khi KTC nằm hẳn dưới mốc.
