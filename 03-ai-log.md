# 📝 Nhật ký đồng hành cùng AI (AI Thought-Partner Log)
---
## 🏛️ 1. AI đã giúp tôi những gì? (AI co-pilot Contributions)

Trong suốt buổi học, tôi sử dụng các công cụ AI như ChatGPT và Gemini như một “thought-partner” thay vì chỉ đơn thuần là công cụ hỏi đáp. AI hỗ trợ tôi chủ yếu ở giai đoạn brainstorming ý tưởng, phản biện logic bài toán và định hình lại cách tiếp cận solution theo góc nhìn enterprise thực tế.

Cụ thể, tôi dùng AI để:

* Brainstorm các pain point vận hành trong hệ sinh thái VinBus theo 4 lenses (Repetitive, Time-consuming, AI-upgrade, Stakeholder Pain).
* Hỗ trợ chuyển các pain point thành “Quick Problem Card” theo format business problem.
* Phân tích xem bài toán nào thực sự cần AI, bài toán nào chỉ cần rule-based automation hoặc optimization engine.
* Refine metric theo góc nhìn CFO và Operations Director để proposal thực tế hơn.
* Gợi ý architecture phù hợp giữa Rule-based system, ML forecasting, GIS optimization và LLM.


Tuy nhiên, AI cũng có nhiều điểm sai hoặc chưa thực tế.

Ví dụ, ở giai đoạn đầu, AI đề xuất một số metric quá “AI hype” như:

* giảm thời gian quy hoạch trạm từ 45 ngày xuống dưới 5 ngày,
* tăng tỷ lệ lấp đầy hành khách từ 60% lên 85%,
* hoặc giảm thời gian xử lý đồ thất lạc xuống dưới 2 phút.

Sau khi phân tích lại, tôi nhận ra các metric này thiếu business grounding vì:

* thời gian quy hoạch còn phụ thuộc quy trình phê duyệt của cơ quan nhà nước,
* tỷ lệ lấp đầy hành khách chịu ảnh hưởng bởi hành vi người dùng, thời tiết và mật độ dân cư,
* còn lost & found vẫn cần xác minh vật lý từ tài xế hoặc depot.

Ngoài ra, AI cũng có xu hướng over-engineering solution bằng Agent hoặc LLM trong khi nhiều workflow thực tế chỉ cần:

* rule-based routing,
* graph optimization,
* forecasting model,
* hoặc workflow automation thông thường.

Để ép AI trả về kết quả phù hợp hơn, tôi phải liên tục refine prompt và thêm các ràng buộc như:

* “Hãy phản biện dưới góc nhìn CFO và Trưởng phòng Vận hành cực kỳ khắt khe.”
* “Chỉ ra vì sao rule-based system có thể tốt hơn AI.”
* “Không AI-washing problem.”
* “Metric phải realistic và có business justification.”
* “Phân biệt rõ bài toán optimization, ML forecasting và LLM.”