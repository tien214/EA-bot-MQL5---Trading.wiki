Dưới đây là mô tả chi tiết, chuyên nghiệp và chuẩn cấu trúc dành cho tệp **`README.md`** trên GitHub. Nội dung đã được chuẩn hóa theo phong cách Open-Source / Commercial EA, nêu bật kiến trúc Engine modular của phiên bản 5.30.

---

# 🚀 Zenflow EMA Master Trade PRO v5.30

**Zenflow EMA Master Trade PRO** là một Robot Giao Dịch Tự Động (Expert Advisor - EA) dành cho nền tảng MetaTrader 5 (MQL5). EA được thiết kế theo kiến trúc **Modular Engine**, kết hợp giữa xu hướng đa đường EMA Ribbon, mô hình giá Price Action nâng cao và cơ chế quản lý rủi ro chặt chẽ.

---

## 📌 Các Tính Năng Nổi Bật (Key Features)

### 1. 📈 Trend Engine (Bộ Lọc Xu Hướng)

* **EMA Ribbon dải rộng:** Sử dụng kết hợp chuỗi EMA (10, 15, 20, 50, 90, 120) xếp chồng để xác định xu hướng chính.
* **Giao dịch thuận xu hướng:** Chỉ mở lệnh BUY khi dải EMA xếp chồng tăng và SELL khi dải EMA xếp chồng giảm. Có thể linh hoạt bật/tắt từng đường EMA.
* **Pullback Zone:** Bắt buộc giá quay về kiểm tra (test) vùng EMA Pullback (mặc định EMA 20) trước khi tìm tín hiệu vào lệnh.

### 2. 🔍 Entry Pattern Engine (Price Action)

EA tích hợp 6 mô hình nến Price Action đa dạng, cho phép tùy chỉnh bật/tắt độc lập:

* **Pinbar:** Nến từ chối giá (Rejection).
* **Engulfing:** Nến nhấn chìm phá vỡ động lượng (Momentum Break).
* **Triple Inside Bar:** Mô hình dịch chuyển cấu trúc 3 nến (Structure Shift).
* **Sweep Reversal:** Quét thanh khoản và lấy lại mốc giá (Liquidity Grab & Reclaim).
* **Pinbar Break:** Phá vỡ giả và tiếp diễn xu hướng (Fake Break Continuation).
* **Star Pattern (Morning/Evening Star):** Mô hình sao sáng/sao đêm 3 nến đảo chiều chuẩn xác.

### 3. 🛡️ Risk & Equity Guard Engine (Quản Lý Rủi Ro)

* **Linh hoạt chế độ Risk:** Tính khối lượng lệnh (Lot size) theo `% Equity` hoặc `Fixed Money` (Số tiền cố định).
* **Dynamic StopLoss:** SL được tính dựa trên điểm cao nhất (Highest) hoặc thấp nhất (Lowest) của cấu trúc mô hình nến + Buffer điều chỉnh.
* **Equity Guard:** Tự động cắt toàn bộ lệnh và dừng EA khi tài khoản đạt `Target Equity` (Mục tiêu lợi nhuận) hoặc chạm `Stop Equity` (Mức lỗ tối đa).
* **Min Lot Override:** Cho phép ép vào lot tối thiểu (`0.01`) nếu khối lượng tính toán nhỏ hơn mức sàn của sàn.

### 4. ⚙️ Position & Trailing Management Engine

* **Tách biệt xử lý Realtime vs Candle Close:**
* **BreakEven (OnTick):** Dời SL về mốc Entry ngay khi đạt mục tiêu $X \cdot R$ (mặc định $1.0R$) realtime mà không cần chờ đóng nến.
* **Trailing Exit (On Close):** Quản lý thoát lệnh theo EMA 20 khi đóng nến, tránh nhiễu giá trong nến (intrabar volatility).


* **Scale-In (Nhồi lệnh dương):** Hỗ trợ nhồi thêm vị thế khi lệnh chính đạt $1.0R$. Cho phép chọn mode kiểm tra toàn bộ vị thế hoặc chỉ vị thế chính.
* **Alert / Auto Exit Switch:** Tuỳ chọn gửi cảnh báo qua Mobile/Terminal hoặc tự động đóng lệnh khi giá đóng cửa vi phạm đường EMA Trailing.

### 5. ⏱️ Execution & Time Filter Engine

* **Chống trượt giá (Slippage Control):** Thiết lập `SetDeviationInPoints` tùy chỉnh theo từng loại tài sản (Vàng, BTC, Forex).
* **Retry Logic:** Cơ chế tự động thử lại khi gặp lỗi gửi lệnh từ Sever.
* **Bộ lọc thời gian (Giờ Việt Nam):** Giới hạn khung giờ giao dịch trong ngày và tự động né giao dịch Thứ 7, Chủ Nhật.

---

## 🛠️ Thông Số Cấu Hình Chính (Input Parameters)

| Nhóm tham số | Input Name | Mô tả | Mặc định |
| --- | --- | --- | --- |
| **Timeframe Control** | `InpTimeframe` | Khung thời gian chạy EA | `PERIOD_H1` |
| **Risk Mode** | `InpRiskMode` | Chế độ quản lý vốn (`RISK_PERCENT` / `RISK_FIXED_MONEY`) | `RISK_PERCENT` |
|  | `InpRiskPercent` | % Risk trên mỗi lệnh | `1.0%` |
| **Equity Guard** | `InpTargetEquity` | Mức Equity chốt lời toàn bộ | `10,800` |
|  | `InpStopEquity` | Mức Equity cắt lỗ toàn bộ | `9,500` |
| **Quản lý lệnh** | `InpRewardRatio` | Tỷ lệ Risk : Reward (TP) | `5.0` (1:5) |
|  | `InpSLBufferPoints` | Khoảng đệm cho StopLoss (Points) | `100` |
|  | `InpUseScaleIn` | Bật/tắt tính năng nhồi lệnh | `true` |
| **Trailing Control** | `UseBreakEven` | Bật dời SL về Entry khi đạt $1R$ | `true` |
|  | `UseEMA20Trailing` | Bật thoát lệnh theo EMA 20 | `true` |
| **Time Filter** | `InpStartHourVT` / `InpEndHourVT` | Khung giờ giao dịch (Giờ Việt Nam) | `14:00 - 23:00` |

---

## 📜 Nhật Ký Cập Nhật (Changelog v5.0 - v5.30)

* **v5.30:** Chuẩn hóa thuật toán mô hình nến Morning Star / Evening Star và Pinbar ngược.
* **v5.20:** Bổ sung tham số `AllowMinLotOverride` cho phép mở lệnh $0.01$ lot khi lot tính toán nhỏ hơn $0.01$.
* **v5.10:** Chuyển đổi Target % sang giá trị tiền tuyệt đối; thêm Switch tùy chọn giữa Cảnh báo EMA Exit và Tự động Exit.
* **v5.00:** Tích hợp tính năng nhồi lệnh dương (**Scale-In Engine**) khi lệnh chính đạt $1R$; chuẩn hóa kiến trúc EA thành các Engine độc lập.

---

## 💻 Yêu Cầu Hệ Thống & Cài Đặt

1. **Nền tảng:** MetaTrader 5 (MT5).
2. **Ngôn ngữ:** MQL5.
3. **Thư viện bắt buộc:** Standard Library `<Trade\Trade.mqh>`.
4. **Cài đặt:**
* Copy file `.mq5` vào thư mục `MQL5/Experts/`.
* Mở MetaEditor, nhấn `F7` để Compile.
* Kéo EA vào biểu đồ mong muốn (Khuyến nghị: XAUUSD, BTCUSD hoặc các cặp Forex chính trên khung H1/M15).
* Đảm bảo đã bật nút **`Allow Algo Trading`** trên thanh công cụ MT5.



---