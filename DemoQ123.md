Q1. Kiểm tra mức độ hiểu dữ liệu & EDA chuỗi thời gian

## 1. Kiểm tra khoảng thời gian và tính liên tục của dữ liệu

**Khoảng thời gian:**  
Dữ liệu bao phủ từ **2013-03-01 00:00:00** đến **2017-02-28 23:00:00**.

**Xác nhận tính liên tục:**  
Qua kiểm tra, mỗi trạm trong tổng số **12 trạm** đều có **chính xác 35.064 dòng dữ liệu**.

**Kết luận:**  
Với số dòng khớp tuyệt đối cho từng trạm trên cùng một khoảng thời gian, có thể khẳng định rằng **dữ liệu theo tần suất giờ là liên tục**, không bị mất bản ghi nào về mặt cấu trúc thời gian.

---

## 2. Tỷ lệ dữ liệu thiếu và quan sát theo thời gian

**Tỷ lệ thiếu:**  
- **CO:** ~4,92% (cao nhất)  
- **O3:** ~3,16%  
- **PM2.5 (biến mục tiêu):** ~2,076%

**Quan sát:**  
Các biến trễ như **pm25_24h** có tỷ lệ thiếu khoảng **1,86%**, thấp hơn biến gốc **PM2.5**. Điều này cho thấy dữ liệu thiếu có xu hướng tập trung ở một số cụm thời gian cố định. Khi tạo các đặc trưng trễ (*lag features*), các giá trị bị thiếu sẽ kéo theo sự thiếu hụt ở các dòng dữ liệu kế tiếp.

---

## 3. Ngoại lai (Outliers) và phân phối dữ liệu

**Phân phối lệch:**  
Dữ liệu **PM2.5** có xu hướng **lệch phải (right-skewed)** rất mạnh. Biểu đồ phân phối theo lớp AQI cho thấy các mức ô nhiễm cao như **Unhealthy** và **Moderate** chiếm tỷ trọng lớn, trong khi mức **Good** chỉ chiếm một tỷ lệ rất nhỏ.

**Ngoại lai:**  
Đồ thị chuỗi thời gian xuất hiện nhiều **đỉnh nhọn (spikes)** vượt quá **600**, thậm chí tiệm cận **1000**. Đây là các giá trị cực đoan quan trọng vì chúng có thể gây **sai số lớn (RMSE cao)** cho mô hình dự báo.

---

## 4. Trực quan hóa chuỗi thời gian PM2.5

**Toàn bộ giai đoạn:**  
Chuỗi thời gian thể hiện **tính mùa vụ (seasonality)** rõ rệt. Nồng độ **PM2.5** thường tăng cao đột biến vào **mùa đông** (cuối năm và đầu năm).

**Phóng to 30 ngày:**  
Biểu đồ cận cảnh giúp quan sát rõ **chu kỳ ngày/đêm** và các đợt ô nhiễm kéo dài **2–3 ngày liên tục** trước khi giảm xuống.

---

## 5. Kiểm tra tự tương quan và tính dừng của chuỗi

**Tự tương quan:**  
Đặc trưng trễ **pm25_24h** được khởi tạo thành công. Giá trị PM2.5 hiện tại có mối liên hệ chặt chẽ với giá trị **24 giờ trước**, cho thấy sự tồn tại của **chu kỳ ngày**.

**Kiểm tra tính dừng (ADF Test):**  
- **P-value:** 0.0

**Kết luận:**  
Vì **P-value < 0.05**, bác bỏ giả thuyết đơn vị nghiệm. Chuỗi **PM2.5** là **chuỗi dừng (stationary)**, cho phép sử dụng các mô hình như **ARIMA** mà **không cần sai phân** (chọn \( d = 0 \)).

---

## 6. Biến đáng lo ngại nhất và nguyên nhân

**Biến đáng lo ngại nhất:**  
**PM2.5**

**Lý do:**  

- **Biến mục tiêu (Target):**  
  PM2.5 là giá trị cần dự báo. Việc thiếu dữ liệu sẽ khiến mô hình không có nhãn chính xác để học.

- **Lỗi dây chuyền trong đặc trưng trễ:**  
  Trong chuỗi thời gian, \( y_t \) phụ thuộc vào các giá trị quá khứ như \( y_{t-1}, y_{t-24}, \dots \).  
  Nếu **PM2.5 tại thời điểm \( t \)** bị thiếu, các biến lag tại **\( t+1, t+24, \dots \)** cũng sẽ bị **NaN**, tạo ra các khoảng trống lớn và làm giảm đáng kể độ chính xác của mô hình.


Q2. Giải thích baseline hồi quy dự báo

## 1. Ý nghĩa của đặc trưng Lag 24h

Trong dự báo nồng độ **PM2.5**, đặc trưng trễ **24 giờ (pm25_lag24)** thường là đặc trưng quan trọng nhất vì các lý do sau:

**Chu kỳ sinh hoạt:**  
Các hoạt động phát thải như giao thông và sản xuất công nghiệp thường lặp lại theo **khung giờ cố định mỗi ngày**, dẫn đến sự tương đồng về mức ô nhiễm giữa cùng thời điểm của các ngày liên tiếp.

**Chu kỳ khí tượng:**  
Các điều kiện khí tượng như **nhiệt độ, độ ẩm, tốc độ gió và mức độ ổn định của khí quyển** có xu hướng tương tự nhau tại cùng thời điểm trong ngày hôm trước.

**Kết quả thực nghiệm:**  
Với hệ số xác định **\( R^2 = 0.949 \)**, có thể thấy các đặc trưng trễ (*lag features*) đã giúp mô hình giải thích được **gần như toàn bộ sự biến động** của nồng độ PM2.5 theo thời gian.

---

## 2. Tầm quan trọng của việc chia dữ liệu bằng mốc Cutoff

Trong nghiên cứu, mốc thời gian **2017-01-01** được sử dụng để chia tập dữ liệu huấn luyện và kiểm tra, thay vì chia ngẫu nhiên.

**Chống rò rỉ dữ liệu (Data Leakage):**  
Đối với dữ liệu chuỗi thời gian, việc chia ngẫu nhiên có thể khiến mô hình vô tình sử dụng thông tin của **tương lai** để dự báo cho **quá khứ**. Điều này tạo ra kết quả đánh giá sai lệch, không phản ánh đúng năng lực dự báo thực tế của mô hình.

**Tính thực tiễn:**  
Phương pháp chia theo **Cutoff time** đảm bảo mô hình tuân thủ nguyên tắc nhân quả, tức là **chỉ sử dụng dữ liệu đã xảy ra để dự báo cho các thời điểm chưa xảy ra**, phù hợp với kịch bản triển khai ngoài thực tế.

---

## 3. Phân biệt RMSE và MAE thông qua kết quả thực tế

Từ kết quả đánh giá mô hình thu được:

- **MAE (Mean Absolute Error):** 12.32  
- **RMSE (Root Mean Square Error):** 25.33  

**Phân tích sự chênh lệch:**  
Giá trị **RMSE cao gấp đôi MAE**, điều này xuất phát từ các yếu tố sau:

**Đặc điểm dữ liệu:**  
Dữ liệu PM2.5 tại Bắc Kinh xuất hiện nhiều **đỉnh ô nhiễm đột ngột (spikes)** với giá trị rất lớn.

**Cơ chế toán học:**  
RMSE sử dụng **bình phương sai số**, do đó **phạt rất nặng các sai số lớn**. Khi mô hình dự báo lệch đáng kể tại các đỉnh ô nhiễm, RMSE sẽ tăng mạnh, trong khi MAE chỉ phản ánh mức độ lệch trung bình tuyệt đối.

**Kết luận:**  
Sự chênh lệch lớn giữa RMSE và MAE cho thấy mô hình **Baseline** hoạt động tốt ở các mức ô nhiễm trung bình, nhưng vẫn gặp hạn chế trong việc **bắt kịp các thời điểm ô nhiễm cực đoan**.

Q3. Quy trình ra quyết định ARIMA

## 1. Quan sát chuỗi gốc (Trend & Seasonality)

**Nhận diện biến động:**  
Thông qua biểu đồ PM2.5 toàn giai đoạn và biểu đồ phóng to 30 ngày, chuỗi dữ liệu thể hiện nhiều **biến động cực đoan (spikes)** với biên độ lớn.

**Mùa vụ:**  
Biểu đồ **trung bình theo giờ trong ngày (Average by hour-of-day)** cho thấy **tính chu kỳ ngày (24h)** rất rõ rệt. Nồng độ PM2.5 thường **tăng cao vào đêm muộn và sáng sớm**, sau đó **giảm xuống mức thấp nhất vào khoảng 15h–16h chiều**.

---

## 2. Kiểm định tính dừng để lựa chọn tham số \( d \)

**ADF Test:**  
Kết quả kiểm định ADF cho **P-value = 0.0 (< 0.05)**, do đó **bác bỏ giả thuyết chuỗi không dừng**.

**KPSS Test:**  
Kiểm định KPSS cho **P-value = 0.1 (> 0.05)**, cho thấy **không có bằng chứng bác bỏ tính dừng** của chuỗi.

**Quyết định:**  
Vì cả hai kiểm định đều nhất quán, chuỗi PM2.5 gốc được xem là **chuỗi dừng ổn định**, do đó chọn **tham số sai phân \( d = 0 \)**.

---

## 3. Quan sát ACF và PACF để gợi ý \( p, q \)

**ACF (Autocorrelation Function):**  
Biểu đồ ACF giảm dần theo độ trễ (*die out*), gợi ý sự tồn tại của **thành phần tự hồi quy (AR)** trong chuỗi.

**PACF (Partial Autocorrelation Function):**  
Biểu đồ PACF có hiện tượng **sụt giảm đột ngột sau một vài độ trễ đầu tiên**, từ đó cung cấp các giá trị ứng viên tiềm năng cho **bậc \( p \)**.

**Tương quan trễ 24h:**  
Hệ số tự tương quan tại độ trễ **24 giờ** đạt **0.401**, một lần nữa khẳng định **chu kỳ ngày** đã được quan sát ở bước phân tích mùa vụ.

---

## 4. Grid Search và lựa chọn mô hình tối ưu theo AIC

**Thiết lập tìm kiếm:**  
Tiến hành **Grid Search** với các giới hạn:
$P\_MAX=3, Q\_MAX=3$ và giữ cố định $D=0$.

**Kết quả tối ưu:**  
Mô hình được lựa chọn là **ARIMA(1, 0, 3)** với **AIC = 294792.71**.  
Đây là mô hình đạt sự **cân bằng tốt nhất giữa độ chính xác và độ phức tạp** của tập tham số.

---

## 5. Kết quả dự báo và chẩn đoán sai số (Residuals)

**Hiệu suất dự báo:**  
Trên tập **Test (2 tháng đầu năm 2017)**, mô hình **ARIMA(1, 0, 3)** đạt:
- **MAE:** 77.69  
- **RMSE:** 104.10  

**Chẩn đoán sai số:**  
- Biểu đồ **Forecast vs Actual** cho thấy ARIMA mô hình hóa tốt **xu hướng trung bình** của chuỗi.  
- Tuy nhiên, mô hình có xu hướng **hội tụ về giá trị trung bình (mean-reverting)** khi dự báo dài hạn, dẫn đến việc **không bắt kịp các đỉnh ô nhiễm lớn (spikes)**.

**So sánh với mô hình Regression:**  
Sai số của mô hình **Baseline ARIMA** lớn hơn đáng kể so với mô hình **Regression ở Q2** (MAE **77.69** so với **12.32**).  
Điều này cho thấy các **biến ngoại sinh (đặc biệt là yếu tố khí tượng)** đóng vai trò **rất quan trọng** trong việc dự báo chính xác nồng độ PM2.5, trong khi mô hình **ARIMA đơn biến** chưa khai thác được các thông tin này.
