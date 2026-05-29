## Tên nhóm: The-First-Class
## Thành viên: 
- Trương Thành Thảo - 2A202600735
- Phạm Thị Thắm - 2A202600789
- Kim Hồng Khang - 2A202600600


# 🗳️ Quyết định lựa chọn của nhóm: 
Nhóm quyết định chọn bài toán **Card #1** “Quy trình xử lý đồ thất lạc trên VinBus còn chậm, phụ thuộc nhiều vào nhân viên vận hành xử lý thủ công gây rò rỉ hiệu suất và trải nghiệm tệ cho hành kháchg” để thực hiện Deep-Dive.


## Lý do loại bỏ các thẻ khác:
* **Card #3 XanhSM**: Google maps đã làm tốt về việc tìm đường đi ngắn nhất nên chỉ cần hợp tác để có sản phẩm nhanh nhất, không cần cần phải áp dụng AI cũng như build lại thuật toán lại từ đầu
* **Card #1 VinBus**: Khách hàng vẫn phải chờ, nên AI chưa tác động quá mạnh
# 🏗️ Phase 3 — DEEP-DIVE (Nhóm)
## 3.1. Current-State Workflow
“Quy trình xử lý đồ thất lạc trên VinBus"

```text
┌──────────────┐     ┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│ Bước 1       │     │ Bước 2       │     │ Bước 3       │     │ Bước 4       │
│ Khách hàng   │     │ CSKH tiếp    │     │ Xác định     │     │ CSKH/Depot   │
│ gọi điện báo │ ──→ │ nhận và ghi  │ ──→ │ tuyến xe,    │ ──→ │ kiểm tra dữ  │
| mất đồ qua   |     | nhận yêu cầu.|     | thời gian,   |     | liệu camera  |
| Hotline/App  |     |              |     | biển số.     |     | và bãi đỗ.   |
│              │     │              │     │              │     │              │
│ Ai: Dispatch │     │ Ai: Dispatch │     │ Ai: Dispatch │     │ Ai: Dispatch │
│ ⏱ 2 phút     │     │ ⏱ 2 phút     │    │ ⏱ 5 phút 🔴 │     │ ⏱ 5 phút 🔴  │
│ In: Điện thoại│     │ In: Biển số  │    │ In: Vị trí GPS│     │ In: Raw data │
│ Out: Log sự cố│     │ Out: Toạ độ  │    │ Out: Địa chỉ │     │ Out: SMS     │
└──────────────┘     └──────────────┘     └──────────────┘     └──────────────┘
                                                                      │
                                                                      ▼
                                            ┌──────────────┐   ┌──────────────┐
                                            | Bước 6       |   │ Bước 5       │
                                            | Phản hồi     |   │ Liên hệ tài  │
                                            | khách hàng và|   │ xế để xác    │
                                            | hướng dẫn    |   | đồ vật còn   | 
                                            | nhận lại đồ. |<──| còn trên xe. |
                                            |              |   |              |
                                            | Ai: Dispatch |   │ Ai: Dispatch │
                                            | ⏱ 1 phút    |    │ ⏱ 1 phút    │
                                            └──────────────┘  └──────────────┘

🔴 = Bottlenecks
⏱ Tổng thời gian xử lý thủ công: 16 phút/lượt.
```



## 3.2. Problem Statement (6-field) — Vin Smart Future Standard
# Problem Statement (6-field) — Vin Smart Future Standard

| Field                       | Nội dung                                                                                                                                                                                                                                                                                                                                                                                      |
| --------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **1. Actor / Operator**     | Nhân viên Chăm sóc khách hàng (CSKH), nhân viên vận hành Depot và tài xế VinBus phụ trách xử lý các case đồ thất lạc trên xe buýt điện.                                                                                                                                                                                                                                                       |
| **2. Current Workflow**     | Khi hành khách báo mất đồ qua Hotline/App, nhân viên CSKH tiếp nhận yêu cầu, xác định tuyến xe/thời gian/biển số, sau đó liên hệ Depot để kiểm tra camera và bãi đỗ thủ công. Tiếp theo, CSKH liên hệ tài xế để xác minh đồ vật còn trên xe hay không trước khi phản hồi lại khách hàng. Quy trình gồm 6 bước, xử lý chủ yếu bằng thao tác thủ công và liên lạc nội bộ qua điện thoại/Zalo.   |
| **3. Bottleneck**           | Bước 4 (20–60 phút/case): Việc kiểm tra camera và đối chiếu dữ liệu thủ công mất nhiều thời gian do nhân viên phải tua video thủ công, kiểm tra nhiều xe hoặc nhiều Depot khác nhau. Ngoài ra việc phối hợp giữa CSKH, Depot và tài xế còn phân mảnh, chưa có workflow tập trung.                                                                                                             |
| **4. Business Impact**      | Trung bình mỗi ngày phát sinh nhiều case đồ thất lạc tại các tuyến VinBus đông khách. Quy trình thủ công làm tiêu tốn đáng kể thời gian của CSKH và Depot, gây chậm phản hồi khách hàng, tăng workload vận hành và làm giảm trải nghiệm dịch vụ. Tỷ lệ tìm lại tài sản chưa cao do phụ thuộc nhiều vào thao tác con người và khả năng truy vết camera hạn chế.                                |
| **5. Success Metric**       | 1. Giảm mean resolution time từ khoảng 45 phút xuống dưới 12 phút (Efficiency).<br>2. Giảm số lượng nhân sự tham gia xử lý từ 3 người xuống còn 1 người/case (Operational Efficiency).<br>3. Tăng recovery rate từ khoảng 60% lên trên 80% (Service Quality).                                                                                                                                 |
| **6. Operational Boundary** | AI được phép truy xuất metadata chuyến xe, dữ liệu camera nội bộ và hệ thống Depot để hỗ trợ tìm kiếm đồ vật thất lạc và auto-routing case phù hợp. **CẤM:** AI không được tự động kết luận chắc chắn đồ vật thuộc về khách hàng nếu chưa có xác minh từ nhân viên vận hành; không được tự động đóng case hoặc tự gửi xác nhận cuối cùng cho khách hàng mà không có Human-in-the-loop (HITL). |



## 3.3. Future-State Flow & AI Fit
* **AI Fit:** Chọn **AI Vision** 
**Quy trình xử lý đồ thất lạc VinBus**

```text
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│ Bước 1       │     │ 🔵 AI Step   │    | 🔵 AI Step   │
│ Khách hàng   │ ──→ │ Auto-pull    │ ──→ │ Vision AI    │
│ gửi yêu cầu  │     │ metadata     │     │ search trên  │
│ mất đồ qua   │     │ chuyến xe,   │     │ camera &     │
│ Hotline/App  │     │ GPS & depot  │     │ depot        │
└──────────────┘     └──────────────┘     └──────────────┘
                                                  │
                                                  ▼
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│ 🔵 AI Step   │    │ 🟢 HITL Step │    │ 🟢 Human Step│
│ AI draft     │ ──→ │ CSKH review  │ ──→ │ CSKH phản hồi│
│ summary &    │     │ kết quả AI   │     │ khách hàng & │
│ routing case │     │ confidence   │     │ hướng dẫn    │
│ đến Depot    │     │ trước duyệt  │     │ nhận lại đồ  │
└──────────────┘     └──────────────┘     └──────────────┘

````

↩️ Fallback:
- Nếu Vision AI không tìm thấy đồ vật hoặc confidence thấp:
  → CSKH/Depot quay về quy trình kiểm tra camera thủ công.

- Nếu AI routing sai tuyến/depot:
  → CSKH manually re-assign case như workflow hiện tại.

- Nếu AI draft phản hồi không chính xác:
  → CSKH chỉnh sửa hoặc viết tay trước khi gửi khách hàng.