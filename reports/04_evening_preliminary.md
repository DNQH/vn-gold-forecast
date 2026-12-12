# Phase 4 – Dự báo SƠ BỘ lúc 19h cho phiên kế tiếp: kiểm định walk-forward

Dữ liệu tới 08/12/2026. Tạo lúc 09/12/2026 19:00.

**Câu hỏi:** lúc 19h ngày T (giờ VN) đã biết giá trong nước ngày T nhưng phiên Mỹ ngày T chưa đóng cửa. Nếu lấy giá thế giới *đang chạy* lúc 19h (thanh 1 giờ đóng lúc 12:00 UTC) thay cho giá đóng cửa phiên Mỹ rồi áp đúng các mô hình h = 1 của bản sáng, dự báo giá chốt phiên T+1 có còn lợi thế không?

**Cách kiểm định (không nhìn trộm tương lai):** cùng lịch walk-forward với bản sáng (huấn luyện lại mỗi 21 phiên, chỉ học nhãn đã biết). Ở hàng T chỉ thay 6 biến thế giới (vàng, DXY, lợi suất 10 năm, USD/VND, bạc, VIX) bằng giá của thanh 1 giờ đã đóng trước 19h; mã không giao dịch giờ đó (vd. lợi suất 10 năm) giữ giá gần nhất trước đó; khối lượng vàng giữ của phiên trước. Các hàng trước T giữ giá đóng cửa thật (lúc 19h đã biết). Lớp tự học chạy riêng cho từng phiên bản (khởi động bằng dự báo walk-forward của bản sáng trước giai đoạn kiểm định). Ba phiên bản được so trên **cùng các ngày**. Mốc so sánh: Naive (giá giữ nguyên), "luôn đoán tăng"/chiều phổ biến hơn, và tần suất tăng lịch sử (cho xác suất).


## Tóm tắt

- **Vàng miếng SJC** (613 phiên): bản 19h đoán đúng chiều 60.3% số phiên giá có đổi (mốc 54.5%, p = 0.007; bản 7h sáng 69.7%), sai số bằng 98.0% của Naive (DM p = 0.38; bản sáng 89.4%, p = 0.002), Brier skill +0.035 (bản sáng +0.182). → **Khó đoán**.
- **Vàng nhẫn 9999 (PNJ)** (373 phiên): bản 19h đoán đúng chiều 54.4% số phiên giá có đổi (mốc 51.7%, p = 0.192; bản 7h sáng 69.6%), sai số bằng 101.9% của Naive (DM p = 0.53; bản sáng 89.5%, p = 0.065), Brier skill +0.022 (bản sáng +0.263). → **Khó đoán**.

Phần lớn lợi thế của bản sáng đến từ diễn biến **phiên Mỹ** (đêm T) mà lúc 19h chưa có. Giá thế giới lúc 19h giữ lại được một phần tín hiệu về chiều (so với khi không dùng nó), nhưng chưa đủ để vượt Naive có ý nghĩa thống kê và các mức "nghiêng về tăng/giảm" của bản 19h chỉ đúng 41–57% số lần (mức có ≥ 20 lần, tính cả phiên giá đứng yên). Vì vậy thông báo 19h chỉ báo **giá hôm nay** và **khoảng giá có thể** cho phiên tới; chiều tăng/giảm ghi **"Khó đoán"** cho tới khi kiểm định (chạy lại mỗi tuần) cho thấy có lợi thế. Dự báo chính thức vẫn là bản 7h sáng.

Cột: TheilU = RMSE / RMSE(Naive) (< 1 là hơn Naive); DM p: kiểm định Diebold–Mariano so với Naive; Đúng chiều: % phiên đoán đúng tăng/giảm (chỉ phiên giá có đổi); Mốc chiều: % của chiều phổ biến hơn (≥ "luôn đoán tăng"); p (chiều): kiểm định nhị thức một phía "đúng chiều > mốc"; Brier: sai số bình phương của P(tăng) (thấp là tốt), skill so với tần suất lịch sử; Phủ 80%: tỷ lệ giá thật rơi vào khoảng "nhiều khả năng".


## Vàng miếng SJC – 10/07/2024 → 08/12/2026 (613 phiên)


### Toàn giai đoạn có giá theo giờ

| Phiên bản | TheilU | DM p | Đúng chiều % | Mốc chiều % | p (chiều) | Brier | Brier skill | Phủ 80% | N |
|---|---|---|---|---|---|---|---|---|---|
| Bản chính thức 7h sáng (có phiên Mỹ đóng cửa) | 0.894 | 0.002 | 69.7 | 54.5 | 0.000 | 0.203 | +0.182 | 83.8% | 598 |
| **Bản sơ bộ 19h** (giá thế giới lúc 19h) | 0.980 | 0.383 | 60.3 | 54.5 | 0.007 | 0.240 | +0.035 | 84.4% | 598 |
| 19h nhưng KHÔNG dùng giá thế giới trong ngày | 1.010 | 0.387 | 55.8 | 54.5 | 0.305 | 0.252 | -0.013 | 84.4% | 598 |

Mốc: "luôn đoán tăng" đúng **54.5%** trong 466 phiên giá có đổi; 22.1% phiên giá đứng yên; Brier của tần suất lịch sử = 0.248.


### Giai đoạn khoá (sau 2025-11-30, chưa từng dùng để chỉnh tham số)

| Phiên bản | TheilU | DM p | Đúng chiều % | Mốc chiều % | p (chiều) | Brier | Brier skill | Phủ 80% | N |
|---|---|---|---|---|---|---|---|---|---|
| Bản chính thức 7h sáng (có phiên Mỹ đóng cửa) | 0.890 | 0.017 | 67.1 | 54.6 | 0.000 | 0.210 | +0.190 | 81.9% | 254 |
| **Bản sơ bộ 19h** (giá thế giới lúc 19h) | 0.983 | 0.569 | 59.3 | 54.6 | 0.097 | 0.238 | +0.081 | 84.6% | 254 |
| 19h nhưng KHÔNG dùng giá thế giới trong ngày | 1.015 | 0.330 | 49.5 | 54.6 | 0.942 | 0.255 | +0.017 | 84.3% | 254 |

Mốc: "luôn đoán tăng" đúng **45.4%** trong 216 phiên giá có đổi; 15.0% phiên giá đứng yên; Brier của tần suất lịch sử = 0.259.


**Bản sơ bộ: khi nói ... thì đúng mấy lần** (phiên giá đứng yên tính là *không đúng*):

| Mức | Số lần | Đúng |
|---|---|---|
| Nghiêng rõ về giảm | 39 | 51% |
| Hơi nghiêng về giảm | 113 | 48% |
| Không rõ ràng | 97 | – |
| Hơi nghiêng về tăng | 207 | 41% |
| Nghiêng rõ về tăng | 142 | 57% |

**Kết luận cổng trung thực:** KHÔNG đủ lợi thế → thông báo 19h ghi “Khó đoán” (chưa vượt Naive (TheilU 0.980, DM p 0.383)).


*Kiểm tra kỹ thuật:* tái tạo dự báo bản sáng lệch tối đa 1.17e-13 (log-return) so với backtest đã lưu; tính đặc trưng trên cửa sổ cắt lệch tối đa 8.2e-12 so với đặc trưng gốc; 7 ngày chưa có giá vàng của phiên T trước 19h (dùng giá gần nhất).


## Vàng nhẫn 9999 (PNJ) – 20/06/2025 → 08/12/2026 (373 phiên)


### Toàn giai đoạn có giá theo giờ

| Phiên bản | TheilU | DM p | Đúng chiều % | Mốc chiều % | p (chiều) | Brier | Brier skill | Phủ 80% | N |
|---|---|---|---|---|---|---|---|---|---|
| Bản chính thức 7h sáng (có phiên Mỹ đóng cửa) | 0.895 | 0.065 | 69.6 | 51.7 | 0.000 | 0.189 | +0.263 | 78.4% | 364 |
| **Bản sơ bộ 19h** (giá thế giới lúc 19h) | 1.019 | 0.529 | 54.4 | 51.7 | 0.192 | 0.251 | +0.022 | 78.4% | 364 |
| 19h nhưng KHÔNG dùng giá thế giới trong ngày | 1.014 | 0.312 | 51.0 | 51.7 | 0.615 | 0.256 | +0.004 | 78.4% | 364 |

Mốc: "luôn đoán tăng" đúng **51.7%** trong 296 phiên giá có đổi; 18.7% phiên giá đứng yên; Brier của tần suất lịch sử = 0.256.


### Giai đoạn khoá (sau 2025-11-30, chưa từng dùng để chỉnh tham số)

| Phiên bản | TheilU | DM p | Đúng chiều % | Mốc chiều % | p (chiều) | Brier | Brier skill | Phủ 80% | N |
|---|---|---|---|---|---|---|---|---|---|
| Bản chính thức 7h sáng (có phiên Mỹ đóng cửa) | 0.913 | 0.172 | 71.4 | 53.4 | 0.000 | 0.206 | +0.203 | 80.8% | 250 |
| **Bản sơ bộ 19h** (giá thế giới lúc 19h) | 1.025 | 0.455 | 55.3 | 53.4 | 0.313 | 0.256 | +0.012 | 82.0% | 250 |
| 19h nhưng KHÔNG dùng giá thế giới trong ngày | 1.020 | 0.201 | 49.0 | 53.4 | 0.908 | 0.259 | -0.001 | 83.2% | 250 |

Mốc: "luôn đoán tăng" đúng **46.6%** trong 206 phiên giá có đổi; 17.6% phiên giá đứng yên; Brier của tần suất lịch sử = 0.259.


**Bản sơ bộ: khi nói ... thì đúng mấy lần** (phiên giá đứng yên tính là *không đúng*):

| Mức | Số lần | Đúng |
|---|---|---|
| Nghiêng rõ về giảm | 9 | 22% |
| Hơi nghiêng về giảm | 94 | 54% |
| Không rõ ràng | 80 | – |
| Hơi nghiêng về tăng | 58 | 47% |
| Nghiêng rõ về tăng | 93 | 53% |

**Kết luận cổng trung thực:** KHÔNG đủ lợi thế → thông báo 19h ghi “Khó đoán” (chưa vượt Naive (TheilU 1.019, DM p 0.529); giai đoạn khoá TheilU 1.025 >= 1).


*Kiểm tra kỹ thuật:* tái tạo dự báo bản sáng lệch tối đa 2.43e-16 (log-return) so với backtest đã lưu; tính đặc trưng trên cửa sổ cắt lệch tối đa 6.9e-12 so với đặc trưng gốc; 4 ngày chưa có giá vàng của phiên T trước 19h (dùng giá gần nhất).


## Hạn chế

- Giá trong nước ngày T trong kiểm định là giá **cuối ngày** (bản ghi ~23h59 của CafeF). Thông báo dùng giá lúc 19h; dữ liệu CafeF cho thấy giá hầu như không đổi sau 19h (1/465 ngày khác biệt với SJC trong lịch sử CafeF), nên ảnh hưởng nhỏ.
- Giá theo giờ của Yahoo chỉ có ~2 năm gần nhất, nên giai đoạn kiểm định ngắn hơn bản sáng.
- Khi chạy thật, mô hình được huấn luyện trên mọi nhãn đã biết (mới hơn so với lịch huấn luyện lại 21 phiên trong kiểm định), và lớp tự học dùng trạng thái tại lần kiểm định gần nhất (chạy lại tự động mỗi tuần).
- Nếu gửi bù muộn hơn 19h, giá thế giới dùng là giá lúc gửi (nhiều thông tin hơn, không ít hơn).
