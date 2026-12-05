# Phase 4 – Dự báo SƠ BỘ lúc 19h cho phiên kế tiếp: kiểm định walk-forward

Dữ liệu tới 01/12/2026. Tạo lúc 02/12/2026 19:00.

**Câu hỏi:** lúc 19h ngày T (giờ VN) đã biết giá trong nước ngày T nhưng phiên Mỹ ngày T chưa đóng cửa. Nếu lấy giá thế giới *đang chạy* lúc 19h (thanh 1 giờ đóng lúc 12:00 UTC) thay cho giá đóng cửa phiên Mỹ rồi áp đúng các mô hình h = 1 của bản sáng, dự báo giá chốt phiên T+1 có còn lợi thế không?

**Cách kiểm định (không nhìn trộm tương lai):** cùng lịch walk-forward với bản sáng (huấn luyện lại mỗi 21 phiên, chỉ học nhãn đã biết). Ở hàng T chỉ thay 6 biến thế giới (vàng, DXY, lợi suất 10 năm, USD/VND, bạc, VIX) bằng giá của thanh 1 giờ đã đóng trước 19h; mã không giao dịch giờ đó (vd. lợi suất 10 năm) giữ giá gần nhất trước đó; khối lượng vàng giữ của phiên trước. Các hàng trước T giữ giá đóng cửa thật (lúc 19h đã biết). Lớp tự học chạy riêng cho từng phiên bản (khởi động bằng dự báo walk-forward của bản sáng trước giai đoạn kiểm định). Ba phiên bản được so trên **cùng các ngày**. Mốc so sánh: Naive (giá giữ nguyên), "luôn đoán tăng"/chiều phổ biến hơn, và tần suất tăng lịch sử (cho xác suất).


## Tóm tắt

- **Vàng miếng SJC** (608 phiên): bản 19h đoán đúng chiều 60.7% số phiên giá có đổi (mốc 54.7%, p = 0.005; bản 7h sáng 69.6%), sai số bằng 97.9% của Naive (DM p = 0.37; bản sáng 89.3%, p = 0.002), Brier skill +0.037 (bản sáng +0.182). → **Khó đoán**.
- **Vàng nhẫn 9999 (PNJ)** (368 phiên): bản 19h đoán đúng chiều 54.8% số phiên giá có đổi (mốc 51.7%, p = 0.160; bản 7h sáng 69.5%), sai số bằng 101.8% của Naive (DM p = 0.54; bản sáng 89.4%, p = 0.065), Brier skill +0.025 (bản sáng +0.268). → **Khó đoán**.

Phần lớn lợi thế của bản sáng đến từ diễn biến **phiên Mỹ** (đêm T) mà lúc 19h chưa có. Giá thế giới lúc 19h giữ lại được một phần tín hiệu về chiều (so với khi không dùng nó), nhưng chưa đủ để vượt Naive có ý nghĩa thống kê và các mức "nghiêng về tăng/giảm" của bản 19h chỉ đúng 41–57% số lần (mức có ≥ 20 lần, tính cả phiên giá đứng yên). Vì vậy thông báo 19h chỉ báo **giá hôm nay** và **khoảng giá có thể** cho phiên tới; chiều tăng/giảm ghi **"Khó đoán"** cho tới khi kiểm định (chạy lại mỗi tuần) cho thấy có lợi thế. Dự báo chính thức vẫn là bản 7h sáng.

Cột: TheilU = RMSE / RMSE(Naive) (< 1 là hơn Naive); DM p: kiểm định Diebold–Mariano so với Naive; Đúng chiều: % phiên đoán đúng tăng/giảm (chỉ phiên giá có đổi); Mốc chiều: % của chiều phổ biến hơn (≥ "luôn đoán tăng"); p (chiều): kiểm định nhị thức một phía "đúng chiều > mốc"; Brier: sai số bình phương của P(tăng) (thấp là tốt), skill so với tần suất lịch sử; Phủ 80%: tỷ lệ giá thật rơi vào khoảng "nhiều khả năng".


## Vàng miếng SJC – 10/07/2024 → 01/12/2026 (608 phiên)


### Toàn giai đoạn có giá theo giờ

| Phiên bản | TheilU | DM p | Đúng chiều % | Mốc chiều % | p (chiều) | Brier | Brier skill | Phủ 80% | N |
|---|---|---|---|---|---|---|---|---|---|
| Bản chính thức 7h sáng (có phiên Mỹ đóng cửa) | 0.893 | 0.002 | 69.6 | 54.7 | 0.000 | 0.203 | +0.182 | 83.8% | 593 |
| **Bản sơ bộ 19h** (giá thế giới lúc 19h) | 0.979 | 0.366 | 60.7 | 54.7 | 0.005 | 0.239 | +0.037 | 84.5% | 593 |
| 19h nhưng KHÔNG dùng giá thế giới trong ngày | 1.010 | 0.394 | 56.0 | 54.7 | 0.304 | 0.251 | -0.014 | 84.7% | 593 |

Mốc: "luôn đoán tăng" đúng **54.7%** trong 461 phiên giá có đổi; 22.3% phiên giá đứng yên; Brier của tần suất lịch sử = 0.248.


### Giai đoạn khoá (sau 2025-11-30, chưa từng dùng để chỉnh tham số)

| Phiên bản | TheilU | DM p | Đúng chiều % | Mốc chiều % | p (chiều) | Brier | Brier skill | Phủ 80% | N |
|---|---|---|---|---|---|---|---|---|---|
| Bản chính thức 7h sáng (có phiên Mỹ đóng cửa) | 0.889 | 0.017 | 66.8 | 54.5 | 0.000 | 0.210 | +0.191 | 81.9% | 249 |
| **Bản sơ bộ 19h** (giá thế giới lúc 19h) | 0.981 | 0.547 | 60.2 | 54.5 | 0.055 | 0.237 | +0.088 | 84.7% | 249 |
| 19h nhưng KHÔNG dùng giá thế giới trong ngày | 1.015 | 0.338 | 49.8 | 54.5 | 0.926 | 0.255 | +0.017 | 84.7% | 249 |

Mốc: "luôn đoán tăng" đúng **45.5%** trong 211 phiên giá có đổi; 15.3% phiên giá đứng yên; Brier của tần suất lịch sử = 0.259.


**Bản sơ bộ: khi nói ... thì đúng mấy lần** (phiên giá đứng yên tính là *không đúng*):

| Mức | Số lần | Đúng |
|---|---|---|
| Nghiêng rõ về giảm | 38 | 53% |
| Hơi nghiêng về giảm | 111 | 48% |
| Không rõ ràng | 96 | – |
| Hơi nghiêng về tăng | 206 | 41% |
| Nghiêng rõ về tăng | 142 | 57% |

**Kết luận cổng trung thực:** KHÔNG đủ lợi thế → thông báo 19h ghi “Khó đoán” (chưa vượt Naive (TheilU 0.979, DM p 0.366)).


*Kiểm tra kỹ thuật:* tái tạo dự báo bản sáng lệch tối đa 1.17e-13 (log-return) so với backtest đã lưu; tính đặc trưng trên cửa sổ cắt lệch tối đa 8.2e-12 so với đặc trưng gốc; 7 ngày chưa có giá vàng của phiên T trước 19h (dùng giá gần nhất).


## Vàng nhẫn 9999 (PNJ) – 20/06/2025 → 01/12/2026 (368 phiên)


### Toàn giai đoạn có giá theo giờ

| Phiên bản | TheilU | DM p | Đúng chiều % | Mốc chiều % | p (chiều) | Brier | Brier skill | Phủ 80% | N |
|---|---|---|---|---|---|---|---|---|---|
| Bản chính thức 7h sáng (có phiên Mỹ đóng cửa) | 0.894 | 0.065 | 69.5 | 51.7 | 0.000 | 0.188 | +0.268 | 78.4% | 359 |
| **Bản sơ bộ 19h** (giá thế giới lúc 19h) | 1.018 | 0.544 | 54.8 | 51.7 | 0.160 | 0.250 | +0.025 | 78.4% | 359 |
| 19h nhưng KHÔNG dùng giá thế giới trong ngày | 1.014 | 0.319 | 51.0 | 51.7 | 0.615 | 0.255 | +0.004 | 78.4% | 359 |

Mốc: "luôn đoán tăng" đúng **51.7%** trong 292 phiên giá có đổi; 18.7% phiên giá đứng yên; Brier của tần suất lịch sử = 0.257.


### Giai đoạn khoá (sau 2025-11-30, chưa từng dùng để chỉnh tham số)

| Phiên bản | TheilU | DM p | Đúng chiều % | Mốc chiều % | p (chiều) | Brier | Brier skill | Phủ 80% | N |
|---|---|---|---|---|---|---|---|---|---|
| Bản chính thức 7h sáng (có phiên Mỹ đóng cửa) | 0.913 | 0.172 | 71.3 | 53.5 | 0.000 | 0.205 | +0.208 | 80.8% | 245 |
| **Bản sơ bộ 19h** (giá thế giới lúc 19h) | 1.025 | 0.469 | 55.9 | 53.5 | 0.263 | 0.255 | +0.017 | 82.0% | 245 |
| 19h nhưng KHÔNG dùng giá thế giới trong ngày | 1.019 | 0.207 | 49.0 | 53.5 | 0.910 | 0.259 | +0.000 | 83.3% | 245 |

Mốc: "luôn đoán tăng" đúng **46.5%** trong 202 phiên giá có đổi; 17.6% phiên giá đứng yên; Brier của tần suất lịch sử = 0.259.


**Bản sơ bộ: khi nói ... thì đúng mấy lần** (phiên giá đứng yên tính là *không đúng*):

| Mức | Số lần | Đúng |
|---|---|---|
| Nghiêng rõ về giảm | 8 | 25% |
| Hơi nghiêng về giảm | 90 | 54% |
| Không rõ ràng | 80 | – |
| Hơi nghiêng về tăng | 58 | 47% |
| Nghiêng rõ về tăng | 93 | 53% |

**Kết luận cổng trung thực:** KHÔNG đủ lợi thế → thông báo 19h ghi “Khó đoán” (chưa vượt Naive (TheilU 1.018, DM p 0.544); giai đoạn khoá TheilU 1.025 >= 1).


*Kiểm tra kỹ thuật:* tái tạo dự báo bản sáng lệch tối đa 2.43e-16 (log-return) so với backtest đã lưu; tính đặc trưng trên cửa sổ cắt lệch tối đa 6.9e-12 so với đặc trưng gốc; 4 ngày chưa có giá vàng của phiên T trước 19h (dùng giá gần nhất).


## Hạn chế

- Giá trong nước ngày T trong kiểm định là giá **cuối ngày** (bản ghi ~23h59 của CafeF). Thông báo dùng giá lúc 19h; dữ liệu CafeF cho thấy giá hầu như không đổi sau 19h (1/465 ngày khác biệt với SJC trong lịch sử CafeF), nên ảnh hưởng nhỏ.
- Giá theo giờ của Yahoo chỉ có ~2 năm gần nhất, nên giai đoạn kiểm định ngắn hơn bản sáng.
- Khi chạy thật, mô hình được huấn luyện trên mọi nhãn đã biết (mới hơn so với lịch huấn luyện lại 21 phiên trong kiểm định), và lớp tự học dùng trạng thái tại lần kiểm định gần nhất (chạy lại tự động mỗi tuần).
- Nếu gửi bù muộn hơn 19h, giá thế giới dùng là giá lúc gửi (nhiều thông tin hơn, không ít hơn).
