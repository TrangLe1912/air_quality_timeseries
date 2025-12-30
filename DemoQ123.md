Q1. Kiểm tra mức độ hiểu dữ liệu & EDA chuỗi thời gian

1. Khoảng thời gian & tần suất

Dữ liệu bao phủ từ 03/2013 đến 02/2017, được ghi nhận theo giờ.

Sau khi ghép cột datetime và sắp xếp theo thời gian, chuỗi liên tục, không bị đứt gãy giờ, đảm bảo điều kiện cơ bản để áp dụng các mô hình chuỗi thời gian.

2. Thiếu dữ liệu

Tỷ lệ thiếu xuất hiện chủ yếu ở nhóm chất ô nhiễm, trong đó PM2.5 có tỷ lệ thiếu ~2%.

Quan sát theo trục thời gian cho thấy missing rải rác, không tập trung vào một giai đoạn duy nhất → giảm rủi ro sai lệch theo thời kỳ.

Biến thiếu đáng lo nhất là PM2.5, vì đây là biến mục tiêu. Thiếu PM2.5 đồng nghĩa mất thông tin trực tiếp về cấu trúc chuỗi, gây khó khăn cho việc học xu hướng và tự tương quan.

3. Phân phối & ngoại lai

Boxplot và quantile cho thấy PM2.5 lệch phải mạnh, có các giá trị rất cao (spike).

Điều này phản ánh thực tế các đợt ô nhiễm nghiêm trọng, nhưng cũng khiến mô hình dễ bị ảnh hưởng bởi ngoại lai.

4. Chuỗi PM2.5 theo thời gian

Biểu đồ toàn giai đoạn giúp nhận diện xu hướng dài hạn và mức biến động chung.

Biểu đồ zoom 1–2 tháng cho thấy dao động rõ theo ngày, không phải nhiễu ngẫu nhiên.

5. Tự tương quan

Tương quan mạnh tại lag 24h và 168h, cho thấy PM2.5 chịu ảnh hưởng của chu kỳ ngày và tuần.

6. Tính dừng

Kiểm định ADF/KPSS cho kết quả chuỗi chưa dừng hoàn toàn → cần sai phân khi xây dựng ARIMA.

Q2. Giải thích baseline hồi quy dự báo

1. Vì sao lag 24h có ý nghĩa

PM2.5 bị chi phối bởi nhịp sinh hoạt đô thị và điều kiện khí tượng lặp lại theo ngày.

Giá trị PM2.5 tại cùng giờ ngày hôm trước thường là một chỉ báo tốt cho giờ hiện tại.

2. Vì sao phải chia train/test theo cutoff thời gian

Dữ liệu chuỗi thời gian có thứ tự, không thể shuffle.

Chia theo cutoff giúp mô hình không sử dụng thông tin tương lai, tránh hiện tượng leakage và đánh giá “đẹp giả”.

3. Phân biệt RMSE và MAE

MAE phản ánh mức sai lệch trung bình, ổn định và dễ diễn giải.

RMSE phạt nặng sai số lớn, nên tăng cao khi mô hình dự báo sai mạnh ở các đỉnh PM2.5.

Trong dữ liệu có spike, RMSE thường lớn hơn MAE rõ rệt.

Q3. Quy trình ra quyết định ARIMA

Quan sát chuỗi gốc
Nhận diện xu hướng và dấu hiệu mùa vụ (ngày/tuần).

Kiểm định dừng
Dùng ADF/KPSS để quyết định bậc sai phân d, tránh vừa thiếu vừa sai phân quá mức.

ACF/PACF

PACF gợi ý giá trị p.

ACF gợi ý giá trị q.

Grid search có kiểm soát
Thử p, q nhỏ (giữ d cố định), chọn mô hình tốt nhất theo AIC/BIC.

Chẩn đoán phần dư

Kiểm tra residual có gần white noise hay không.

Nếu residual còn tự tương quan, mô hình chưa bắt hết cấu trúc chuỗi.