# TEAM · Track 5 · Day 11

- **Tên nhóm**: onlyVSF
- **Lớp**: K5-L3
- **Nhóm đọc chéo ma trận kiểm soát của chúng tôi**

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 11 và capstone vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | iat-123 | | | Chu trình 1 `cong-phe-duyet.csv`, chu trình 2 `tai-hien.csv`, chu trình 3 ba dòng đầu `nguong.csv`; Lab 11 Phần B |
| 2 | doanlong9304 | | | Lab 11 Phần A bước 1–6 (sổ mô hình, dòng `LECH_TY_LE_DUYET`, nhật ký giám sát, `bao-cao-vong-doi.md` mục 1–5, `lab-11.md`) |
| 3 | CapybaraSlayer96 | Đoàn Xuân Duy Bảo | 2A202603858 | `bao-cao-vong-doi.md` mục 6 (đối chiếu ca thật); `ma-tran-kiem-soat.csv`; Charter mục "Vòng đời mô hình" |

## Vai trong ba chu trình và Lab 11

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to dữ liệu, bản tóm tắt, đối chiếu số với `ket-qua/`, giữ giờ), **Người chạy** (chạy script, ghi kết quả vào `ngay-11/lab-11.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · Cổng và bằng chứng | | | |
| Chu trình 2 · Tái hiện quyết định | | | |
| Chu trình 3 · Ngưỡng | | | |
| Lab 11 | | | |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @iat-123

- Việc đã làm: Đăng ký trước H0, H1, α và chiều cho bốn phép kiểm ở Phần B, commit riêng trước khi chạy `kiem_dinh.py`, rồi đọc kết quả: ở n = 800, phân vị 99 của PSI chỉ là 0.019.
- Điều học được: Quy tắc PSI 0.10/0.25 không gắn với tỷ lệ báo động sai nào. Ở n = 800, khi không có trôi thì PSI hiếm khi quá 0.019, nên p-value chỉ nói "khó là nhiễu", còn độ lớn mới nói mức nghiêm trọng.

### @CapybaraSlayer96

- Việc đã làm: Điền mục 6 của `bao-cao-vong-doi.md` (Knight Capital xếp `THAY_DOI_KHONG_DUYET`, nối với T6; Apple Card; ba thành phần thẩm định của SR 11-7), lập `ma-tran-kiem-soat.csv` tám dòng và mục "Vòng đời mô hình" của Charter.
- Điều học được: Knight Capital có 97 email cảnh báo trước giờ mở cửa mà không ai dừng hệ thống, vì cảnh báo không có người chịu và hành động đã thống nhất. Ngưỡng chỉ có tác dụng khi đi kèm con số, người có quyền dừng và hành động.

### @doanlong9304

- Việc đã làm: Đối chiếu tài liệu để hoàn thiện các cổng phê duyệt, người ký và bằng chứng cần có; xác định ngưỡng cảnh báo, ngưỡng dừng và hành động ứng phó. Tôi cũng xem lại chỉ số T1–T6, tái hiện logic kiểm tra quyết định Q04002, so sánh tác động của ngưỡng 0.58 với ngưỡng 0.50 trong sổ đăng ký, rồi đề xuất tạm dừng mô hình và các bước rà soát tiếp theo.

- Điều học được: PSI giúp nhận biết đầu vào có trôi hay không, nhưng không phải lúc nào cũng giải thích được thay đổi ở đầu ra. Vì vậy cần theo dõi thêm tỷ lệ khớp, tỷ lệ duyệt và chỉ số công bằng. Sổ đăng ký, nhật ký vận hành và nhật ký thay đổi giúp kiểm tra mô hình nào đã chạy, ngưỡng nào được duyệt, và ai chịu trách nhiệm. Khi các yếu tố đó không khớp, quyết định cần được chuyển sang người xét và rà soát trước khi mô hình tiếp tục hoạt động.
