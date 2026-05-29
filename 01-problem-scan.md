*Mảng kinh doanh lựa chọn:* **GSM (Xanh SM) — Tối ưu hóa lộ trình di chuyển.**

## 🏛️ 1. Bối cảnh thực tế:

# SCAN (Cá nhân)
📝 List bài toán của tôi:
| # | Subsidiary | Lens | Mô tả ngắn bài toán |
|---|------------|------|---------------------|
| 1 | **Xanh SM** | AI-upgrade| Tìm kiếm đường đi ngắn nhất khi các tuyến đường thỉnh thoảng sẽ được sửa chữa|
| 2 | **Xanh SM** | AI-upgrade| Các tuyến đường mới cần được bổ sung cập nhật vào hệ thống|
| 3 | **Xanh SM** | AI-upgrade| Đánh giá mức độ kẹt xe trên các tuyến đường nhờ vào camera gắn trên đường và vệ tinh|
| 4 | **Xanh SM** | Tốn thời gian| Tìm kiếm các tuyến đường tự phát hoặc chưa kịp vào hệ thống đường xá quốc gia|
| 5 | **Xanh SM** | Pain từ người khác| Tài xế phản ánh tuyến đường thực tế khó đi, ghồ ghề, đường hẹp làm mất thời gian di chuyển|

# QUICK-ASSESS (Cá nhân)
Chọn top 3 từ danh sách SCAN: **#1 (Các tuyến đường sửa chữa), #3 (Đánh giá mức độ kẹt xe), #5 (Tài xế phản ánh tuyến đường thực tế).**

```text
┌─────────────────────────────────────────────────────────────┐
│ QUICK PROBLEM CARD #1                                       │
│                                                             │
│ Bài toán: Tài xế Xanh SM đang di chuyển thì gặp phải tuyến  |
| đường đang được sửa chữa, tài xế cần tìm đường đi khác ngắn |
| nhất.                                                       |
│ Công ty thành viên: [x] Xanh SM (GSM)                       │
│                                                             │
│ Ai đang đau? Tài xế (chờ đợi), người sử dụng dịch vụ        |
| (chờ đợi), hệ thống chỉ đường (chưa cập nhật).              │
│                                                             │
│ Workflow thủ công hiện tại (5 bước):                        │
│   1. Tài xế báo tuyến đường sửa chữa                        │
│   → 2. Điều phối viên tra cứu thủ công vị trí xe trên bản đồ│
│   → 3. Kiểm tra tuyến đường hiện tại                        │
│   → 4. Tìm đường thay thế                                   │
│   → 5. Điều hướng lại cho người dùng                        │
│                                                             │
│ Bước nào tốn nhất? Bước 2-4 (⏱ 15 phút/lượt)               │
│ AI có thể nhảy vào hỗ trợ ở bước nào? Bước 2-5              │
│ (Tự động hóa lấy vị trí -> Tìm tuyến đường mới -> hướng dẫn |
| đường đi mới)                                               │
│                                                             │
│ Đo thành công bằng gì (Metric có số)?                       │
│ Giảm thời gian xử lý sự cố từ 15 phút ──> dưới 1 phút.      │
│                                                             │
│ Quick Architecture: [x] LLM (Tự động tìm đường đi mới)      │
└─────────────────────────────────────────────────────────────┘
```

```text
┌─────────────────────────────────────────────────────────────┐
│ QUICK PROBLEM CARD #3                                       │
│                                                             │
│ Bài toán: Đánh giá mức độ kẹt xe trên các tuyến đường nhờ   |
|vào camera gắn trên đường và vệ tinh.                        |
│ Công ty thành viên: [x] Xanh SM (GSM)                       │
│                                                             │
│ Ai đang đau? Tài xế (chờ đợi), người sử dụng dịch vụ        |
| (chờ đợi), hệ thống chỉ đường (chưa cập nhật).              │
│                                                             │
│ Workflow thủ công hiện tại (5 bước):                        │
│   1. Tài xế báo tuyến đường kẹt xe                          │
│   → 2. Điều phối viên tra cứu thủ công vị trí xe trên bản đồ│
│   → 3. Kiểm tra tuyến đường hiện tại                        │
│   → 4. Tìm đường thay thế                                   │
│   → 5. Điều hướng lại cho người dùng                        │
│                                                             │
│ Bước nào tốn nhất? Bước 2-4 (⏱ 15 phút/lượt)               │
│ AI có thể nhảy vào hỗ trợ ở bước nào? Bước 2-5              │
│ (Tự động hóa lấy vị trí -> Tìm tuyến đường mới -> hướng dẫn |
| đường đi mới)                                               │
│                                                             │
│ Đo thành công bằng gì (Metric có số)?                       │
│ Giảm thời gian xử lý sự cố từ 15 phút ──> dưới 1 phút.      │
│                                                             │
│ Quick Architecture: [x] LLM (Tự động tìm đường đi mới)      │
└─────────────────────────────────────────────────────────────┘
```

```text
┌─────────────────────────────────────────────────────────────┐
│ QUICK PROBLEM CARD #5                                       │
│                                                             │
│ Bài toán: Tài xế phản ánh tuyến đường thực tế khó đi, ghồ   |
| ghề, đường hẹp làm mất thời gian di chuyển.                 |
│ Công ty thành viên: [x] Xanh SM (GSM)                       │
│                                                             │
│ Ai đang đau? Tài xế (chạy chậm, khó di chuyển), người sử    |
| dụng dịch vụ (khó chịu do xe dằn xốc), hệ thống chỉ đường   |
| (chưa cập nhật).                                            │
│                                                             │
│ Workflow thủ công hiện tại (5 bước):                        │
│   1. Tài xế báo tuyến đường khó đi                          │
│   → 2. Điều phối viên tra cứu thủ công vị trí xe trên bản đồ│
│   → 3. Kiểm tra tuyến đường hiện tại                        │
│   → 4. Tìm đường thay thế                                   │
│   → 5. Điều hướng lại cho người dùng                        │
│                                                             │
│ Bước nào tốn nhất? Bước 2-4 (⏱ 15 phút/lượt)               │
│ AI có thể nhảy vào hỗ trợ ở bước nào? Bước 2-5              │
│ (Tự động hóa lấy vị trí -> Tìm tuyến đường mới -> hướng dẫn |
| đường đi mới)                                               │
│                                                             │
│ Đo thành công bằng gì (Metric có số)?                       │
│ Giảm thời gian xử lý sự cố từ 15 phút ──> dưới 1 phút.      │
│                                                             │
│ Quick Architecture: [x] LLM (Tự động tìm đường đi mới)      │
└─────────────────────────────────────────────────────────────┘
```
