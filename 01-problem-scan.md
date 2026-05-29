## 🏛️ Bối cảnh: Tôi là ai?

Tôi là **Giang**, AI Engineer tại **Vin Smart Future**. Nhóm chúng tôi được giao nhiệm vụ phối hợp với Khối Vận Hành của **Vin Bus** để tìm kiếm các cơ hội tối ưu hóa bằng trí tuệ nhân tạo.

Thông qua phân tích dữ liệu phản hồi trên ứng dụng và quan sát tại các điểm dừng vào giờ cao điểm, tôi nhận thấy hành khách đang phải chịu đựng tình trạng "chờ đợi mù". Rất nhiều người tốn thời gian chờ đợi dưới thời tiết khắc nghiệt, nhưng khi xe đến lại chật kín không thể bước lên, đành ngậm ngùi đợi chuyến tiếp theo. Trải nghiệm đứt gãy này gây ức chế lớn và trực tiếp làm giảm tỷ lệ giữ chân khách hàng. Bài toán tôi mang vào buổi Lab hôm nay nhằm giải quyết triệt để điểm mù thông tin này.

# 🔍 Phase 1 — SCAN: Tìm kiếm cơ hội (Cá nhân)

Dùng **4 Lenses** quét qua vận hành của các công ty thành viên Vingroup.

| # | Subsidiary | Lens | Mô tả ngắn bài toán |
|---|------------|------|---------------------|
| 1 | **VinBus** | Lặp lại |Hành khách chờ đợi lâu dưới thời tiết xấu nhưng khi xe đến lại quá tải không thể bước lên (trải nghiệm chờ đợi "mù"), gây ức chế và phàn nàn trên App. |
| 2 | **VinBus** | Tốn thời gian | Nhân viên vận hành phải tua và xem lại thủ công hàng giờ video từ 4-6 camera trên xe để tìm đồ thất lạc. |
| 3 | **VinBus** | Lặp lại | Điều độ xe xuất bến theo khung giờ tĩnh cố định (ví dụ: 15 phút/chuyến) bất kể nhu cầu thực tế, dẫn đến xe chạy rỗng giờ thấp điểm và thiếu hụt giờ cao điểm. |
| 4 | **VinBus** | AI-upgrade | Thuật toán tính toán thời gian xe đến (ETA) trên App hiện tại thiếu chính xác, chưa tự động cập nhật theo dữ liệu kẹt xe thời gian thực. |
| 5 | **VinBus** | Pain từ người khác | Khách hàng: Hoảng loạn khi để quên đồ giá trị (laptop, ví) nhưng tổng đài báo phải "đợi xe về bến cuối mới nhờ người kiểm tra được" (do quy định tài xế đang chạy không được phép nghe điện thoại). |
| 6 | **VinBus** | Pain từ người khác | Khách hàng: Bức xúc vì "lỡ nhịp" xe trung chuyển (vừa xuống trạm thì tuyến xe cần bắt tiếp theo lăn bánh lướt qua mặt). Phải chờ thêm 15-20 phút chỉ vì sự chênh lệch 1-2 phút do các tuyến không đồng bộ lịch trình thời gian thực. |

# 🃏 Phase 2 — QUICK-ASSESS: 3 Quick Problem Cards (Cá nhân)

Chọn top 3 từ danh sách SCAN: **#1 (Chờ xe nhưng không lên được), #4 (ETA thiếu chính xác), #2 (Khách quên đồ trên xe).**

## Thẻ bài toán tiêu biểu: Card #1 — Chờ xe nhưng không lên được

```text
┌─────────────────────────────────────────────────────────────┐
│ QUICK PROBLEM CARD #1                                       │
│                                                             │
│ Bài toán 1: Hành khách chờ đợi lâu nhưng xe đến lại         │
│ quá tải không thể lên do thiếu thông tin sức chứa từ trước. │
│ Công ty thành viên: [ ] VinFast  [ ] Xanh SM  [ ] Vinhomes  │
│                     [ ] Vinmec   [x] Khác (Ghi rõ) VinBus   │
│                                                             │
│ Ai đang đau (Actor)? Hành khách (ức chế), Tài xế (bị mắng)  │
│                                                             │
│ Workflow thủ công hiện tại (4 bước):                        │
│   1. Khách xem App thấy ETA sắp đến ──> 2. Đứng đợi 15p tại │
│   trạm ──> 3. Xe cập bến nhưng chật kín ──> 4. Tài xế đóng  │
│   cửa, khách ngậm ngùi đợi thêm chuyến sau.                 │
│                                                             │
│ Bước nào tốn thời gian/lỗi nhất? Bước 2-4 ( 15-30 phút/lượt)|
│ AI có thể nhảy vào hỗ trợ ở bước nào? Bước 1                │
│ (AI đếm người trên xe -> Báo trạng thái đầy/trống lên App)  │
│                                                             │
│ Đo thành công bằng gì (Metric có số)?                       │
│ Giảm tỷ lệ khách hàng lỡ chuyến do xe quá tải từ 15% ──>    │
│ dưới 3%, giảm 80% feedback 1-sao về việc chờ đợi.           │
│                                                             │
│ Quick Architecture: [x] AI Computer Vision                  │
└─────────────────────────────────────────────────────────────┘
```

## Thẻ bài toán tiêu biểu: Card #2 — ETA thiếu chính xác

```text
┌─────────────────────────────────────────────────────────────┐
│ QUICK PROBLEM CARD #2                                       │
│                                                             │
│ Bài toán 4: Thuật toán ETA thiếu chính xác do chỉ dựa       │
│ vào GPS tĩnh, không đo lường được mật độ kẹt xe thực tế     │
│ ngay phía trước mũi xe.                                     │
│ Công ty thành viên: [ ] VinFast  [ ] Xanh SM  [ ] Vinhomes  │
│                     [ ] Vinmec   [x] Khác (Ghi rõ) VinBus   │
│                                                             │
│ Ai đang đau (Actor)? Hành khách (trễ giờ), CSKH (nhận chửi) │
│                                                             │
│ Workflow thủ công hiện tại (4 bước):                        │
│   1. App lấy khoảng cách chia vận tốc hiện tại của xe ──>   │
│   2. Tuyến đường xảy ra kẹt xe bất ngờ ──> 3. App hiển thị  │
│   đếm ngược sai hoặc xe "đứng im" ──> 4. Khách bức xúc.     │
│                                                             │
│ Bước nào tốn thời gian/lỗi nhất? Bước 1-3 ( Sai 5-15 phút)  │
│ AI có thể nhảy vào hỗ trợ ở bước nào? Bước 1                │
│ (Edge AI Vision phân tích luồng camera hành trình -> Đếm    │
│ mật độ xe phía trước -> Đánh giá mức độ kẹt -> Tính lại ETA)│
│                                                             │
│ Đo thành công bằng gì (Metric có số)?                       │
│ Giảm sai số ETA từ >5 phút ──> dưới 2 phút cho 85% số       │
│ chuyến đi, giảm 50% phàn nàn về "xe ảo" trên App.           │
│                                                             │
│ Quick Architecture: [x] AI Computer Vision (Edge)           │
└─────────────────────────────────────────────────────────────┘
```

## Thẻ bài toán tiêu biểu: Card #3 — Khách quên đồ trên xe

```text
┌─────────────────────────────────────────────────────────────┐
│ QUICK PROBLEM CARD #3                                       │
│                                                             │
│ Bài toán 2: Nhân sự tốn hàng giờ đồng hồ tua mắt            │
│ thường video camera để tìm kiếm đồ thất lạc của khách .     │
│ Công ty thành viên: [ ] VinFast  [ ] Xanh SM  [ ] Vinhomes  │
│                     [ ] Vinmec   [x] Khác (Ghi rõ) VinBus   │
│                                                             │
│ Ai đang đau (Actor)? NV An Ninh, Pháp chế, Khách (chờ đợi)  │
│                                                             │
│ Workflow thủ công hiện tại (4 bước):                        │
│   1. Xảy ra khiếu nại (quên đồ, mất đồ) ──> 2. NV tải toàn  │
│   bộ video từ 4-6 camera trong ca 8 tiếng ──> 3. Ngồi tua   │
│   thủ công bằng mắt ──> 4. Cắt đoạn clip làm bằng chứng.    │
│                                                             │
│ Bước nào tốn thời gian/lỗi nhất? Bước 3 ( 2-3 giờ/sự vụ)    │
│ AI có thể nhảy vào hỗ trợ ở bước nào? Bước 2-3              │
│ (NV gõ text "tìm đoạn va quẹt xe máy bên phải", Vision-     │
│ Language Model tự động search và cắt đúng clip 10 giây).    │
│                                                             │
│ Đo thành công bằng gì (Metric có số)?                       │
│ Rút ngắn thời gian truy xuất bằng chứng (Investigation Time)│
│ từ 120 phút/ticket ──> dưới 3 phút/ticket. Tăng năng suất.  │
│                                                             │
│ Quick Architecture: [x] Vision-Language Model               │
└─────────────────────────────────────────────────────────────┘
```
