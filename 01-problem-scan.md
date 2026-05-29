## 🏛️ Bối cảnh: Tôi là ai?

Tôi là **Thảo**, AI Engineer tại **Vin Smart Future**. Nhóm chúng tôi được giao nhiệm vụ phối hợp với Khối Vận Hành của **VinBus** để tìm kiếm các cơ hội tối ưu hóa bằng trí tuệ nhân tạo. 

Thông qua khảo sát thực địa tại Trung tâm Điều vận VinBus Hà Nội và các Depot xe buýt điện, tôi nhận thấy các điều phối viên (Dispatchers) đang gặp áp lực cực kỳ lớn vào giờ cao điểm trong việc điều động xe và quản lý chu trình sạc pin, dẫn đến việc dồn toa kẹt tuyến (bus bunching), rò rỉ chi phí điện năng và tăng thời gian chờ đợi của hành khách tại trạm.


# 🔍 Phase 1 — SCAN: Tìm kiếm cơ hội (Cá nhân)

Dùng **4 Lenses** quét qua vận hành của các công ty thành viên Vingroup.

| # | Subsidiary | Lens | Mô tả ngắn bài toán |
|---|------------|------|---------------------|
| 1 | **VinBus** | Stakeholder Pain | Khách hàng phàn nàn việc xử lý đồ thất lạc còn chậm do phải kiểm tra camera và liên hệ nhiều depot thủ công. Một case có thể mất 20–60 phút xử lý liên phòng ban. |
| 2 | **VinBus** | Time-consuming | Nhân sự phải manually kiểm tra camera để xác minh dispute giữa khách hàng và tài xế (bỏ trạm, thái độ, không dừng đúng điểm...) |
| 3 | **VinBus** | Stakholder Pain | Các trạm xe buýt hiện chưa được tối ưu theo mật độ dân cư, luồng di chuyển và hành vi thực tế của người dùng. Nhiều khách phải đi bộ xa, chuyển tuyến bất tiện hoặc chờ lâu vào giờ cao điểm, gây giảm trải nghiệm và tỷ lệ sử dụng VinBus. |
| 4 | **VinBus** | Repetitive| Nhân sự vận hành phải manually đối soát dữ liệu chuyến xe giữa GPS, app và hệ thống vé để kiểm tra chuyến thiếu/chuyến lỗi vào cuối ngày. |
| 5 | **VinBus** | AI-upgrade | Việc quy hoạch và điều chỉnh vị trí trạm hiện chủ yếu dựa trên rule-based planning và khảo sát thủ công, chưa tận dụng GPS, heatmap hành khách, traffic và urban mobility data để tối ưu mạng lưới trạm theo realtime demand. | 


# 🃏 Phase 2 — QUICK-ASSESS (Cá nhân)

```text
┌─────────────────────────────────────────────────────────────┐
│ QUICK PROBLEM CARD #1                                       │
│                                                             │
│ Bài toán (1 câu): Quy trình xử lý đồ thất lạc trên VinBus   │
│ còn chậm, phụ thuộc nhiều vào nhân viên vận hành xử lý thủ  │
│ công gây rò rỉ hiệu suất và trải nghiệm tệ cho hành khách.  │
│                                                             │
│ Công ty thành viên: [ ] VinFast  [ ] Xanh SM  [ ] Vinhomes  │
│                     [ ] Vinmec   [X] Khác (Ghi rõ): VinBus  │
│                                                             │
│ Ai đang đau (Actor)?                                        │
│ - Khách hàng bị mất đồ cá nhân trên xe                      │
│ - Nhân viên CSKH (tốn thời gian tiếp nhận & phân loại)      │
│ - Nhân viên vận hành tại Depot                              │
│                                                             │
│ Workflow thủ công hiện tại (3-6 bước):                      │
│   1. Khách hàng gọi điện báo mất qua Hotline/App            │
│   → 2. CSKH tiếp nhận & ghi nhận yêu cầu                    |
    -> 3. Xác định tuyến xe/thời gian/ biển số                │ 
│   → 4. CSKH/Depot kiểm tra dữ liệu camera và bãi đỗ         │
│   → 5. Liên hệ tài xế để xác nhận đồ vật còn trên xe        │
│   → 6. Phản hồi khách hàng & hướng dẫn nhận lại đồ          │
│                                                             │
│ Bước nào tốn nhất? Bước 4 (⏱ 20 - 60 phút/lượt)             │
│                                                             │
│ AI có thể nhảy vào hỗ trợ ở bước nào?                       │
│ - Vision AI search trên camera                              │
│ - Rule-based auto-routing đến Depot phù hợp                 │
│                                                             │
│ Đo thành công bằng gì (Metric có số)?                       │
│ - Giảm mean resolution time từ ~45 phút → dưới 12 phút      │
│ - Giảm manpower handling từ 3 người → 1 người/case          │
│ - Tăng recovery rate từ ~60% → >80%                         │
│                                                             │
│ Quick Architecture: [] AI Vision                            │
└─────────────────────────────────────────────────────────────┘
```

```text
┌─────────────────────────────────────────────────────────────┐
│ QUICK PROBLEM CARD #3                                       │
│                                                             │
│ Bài toán (1 câu): Mạng lưới trạm VinBus hiện chưa phản ánh  │
│ chính xác nhu cầu di chuyển thực tế của hành khách theo     │
│ khu vực và khung giờ, dẫn đến nhiều trạm hoạt động kém hiệu │
│ quả hoặc gây bất tiện khi tiếp cận.                         │
│                                                             │
│ Công ty thành viên: [ ] VinFast  [ ] Xanh SM  [ ] Vinhomes  │
│                     [ ] Vinmec   [X] Khác (Ghi rõ): VinBus  │
│                                                             │
│ Ai đang đau (Actor)?                                        │
│ - Hành khách (đi bộ xa, chuyển tuyến bất tiện)              │
│ - Đội ngũ Quy hoạch & Vận hành                              │
│ - Ban điều hành cần tối ưu hiệu suất tuyến                  │
│                                                             │
│ Workflow thủ công hiện tại (3-5 bước):                      │
│   1. Thu thập dữ liệu GPS, vé xe và khảo sát thủ công       │
│   → 2. Tổng hợp dữ liệu lên GIS/Excel                       │
│   → 3. Phân tích mật độ dân cư & lưu lượng hành khách       │
│   → 4. Đề xuất điều chỉnh vị trí trạm                       │
│                                                             │
│ Bước nào tốn nhất? Bước 2-3 (⏱ ~7–15 ngày/lượt phân tích)  │
│                                                             │
│ AI có thể nhảy vào hỗ trợ ở bước nào?                       │
│ - ML forecast nhu cầu di chuyển theo khu vực/thời gian      │
│ - AI heatmap mobility demand từ GPS & passenger data        │
│ - AI-assisted recommendation cho planner                    │
│                                                             │
│ Đo thành công bằng gì (Metric có số)?                       │
│ - Giảm thời gian phân tích quy hoạch từ ~10 ngày → 2 ngày   │
│ - Giảm số trạm under-utilized 10–20%                        │
│ - Tăng ridership tại khu vực pilot 8–15%                    │
│                                                             │
│ Quick Architecture: [ ] No AI  [X] Rule  [ ] LLM  [ ] Agent │
└─────────────────────────────────────────────────────────────┘
```

```text
┌─────────────────────────────────────────────────────────────┐
│ QUICK PROBLEM CARD #5                                       │
│                                                             │
│ Bài toán (1 câu): Điều phối xe và lập lịch sạc pin tại      │
│ VinBus hiện phụ thuộc nhiều vào dispatcher xử lý thủ công,  │
│ đặc biệt vào giờ cao điểm, dẫn đến bus bunching, tăng thời  │
│ gian chờ và tiêu hao điện năng chưa tối ưu.                 │
│                                                             │
│ Công ty thành viên: [ ] VinFast  [ ] Xanh SM  [ ] Vinhomes  │
│                     [ ] Vinmec   [X] Khác (Ghi rõ): VinBus  │
│                                                             │
│ Ai đang đau (Actor)?                                        │
│ - Dispatcher tại Trung tâm Điều vận                         │
│ - Tài xế vận hành tuyến                                     │
│ - Hành khách chờ xe giờ cao điểm                            │
│ - Bộ phận quản lý năng lượng & depot                        │
│                                                             │
│ Workflow thủ công hiện tại (3-5 bước):                      │
│   1. Dispatcher theo dõi GPS và mật độ xe trên tuyến        │
│   → 2. Manual điều phối xe tăng cường/chuyển tuyến          │
│   → 3. Theo dõi SOC pin và slot sạc tại depot               │
│   → 4. Sắp lịch xe vào sạc theo kinh nghiệm vận hành        │
│                                                             │
│ Bước nào tốn nhất? Bước 2-4 (⏱ liên tục giờ cao điểm)       │
│                                                             │
│ AI có thể nhảy vào hỗ trợ ở bước nào?                       │
│ - Demand forecasting theo khung giờ/tuyến                   │
│ - AI optimization cho bus dispatching                       │
│ - Predictive charging schedule optimization                 │
│                                                             │
│ Đo thành công bằng gì (Metric có số)?                       │
│ - Giảm bus bunching incidents 20–30%                        │
│ - Giảm thời gian chờ trung bình 10–15%                      │
│ - Giảm peak-hour energy waste 10–20%                        │
│ - Tăng fleet utilization efficiency                         │
│                                                             │
│ Quick Architecture: [ ] No AI  [X] Rule  [ ] LLM  [X] Agent │
└─────────────────────────────────────────────────────────────┘
```
# Phase 3