# Quy trình VẬN HÀNH — Đo Khách Tiềm Năng mỗi ngày (Con số #1 & #2)

> Lý thuyết chỉ có giá trị khi được **đo mỗi ngày**. Đây là phần biến Con số #1
> (Khách tiềm năng) và #2 (Tỷ lệ chuyển đổi) thành thói quen vận hành.

## Công cụ: "Sổ Khách Hàng Tiềm Năng"

Một app riêng (artifact, lưu dữ liệu bền) để nạp khách mỗi ngày và tự tính số liệu.
Link sổ là **riêng tư** — không lưu trong repo công khai này; hỏi Claude để lấy lại link,
hoặc mở từ phần artifacts của tài khoản.

Mỗi dòng khách gồm: **Ngày · Tên/SĐT · Kênh · Nội dung hỏi/vấn đề · Trạng thái**.
Trạng thái: `Mới hỏi → Đang quan tâm → Đã mua` (hoặc `Mất / không mua`).

App tự hiện:
- **Con số #1** = tổng khách tiềm năng trong kỳ.
- **Con số #2** = Đã mua ÷ Tổng khách tiềm năng.
- **Phân tích theo kênh**: kênh nào mang về nhiều khách & chốt tốt nhất.

## Ai được tính là "khách tiềm năng"?

Bất kỳ ai **để lại dấu vết quan tâm mà chưa mua**:
- Người **nhắn tin / gọi / bình luận** hỏi mua cá, hỏi giá.
- Người **đang gặp vấn đề** (hồ bị rêu, cá bệnh, nước đục) tìm tới mình.
- Người **quan tâm** (like, theo dõi, hỏi thăm) nhưng chưa xuống tiền.

→ Tất cả đều phải được **nạp vào sổ để đo lường**. Không đo thì không cải thiện được.

## Các kênh của Linh Long Koi Farm

Facebook · Facebook Ads (tách riêng để đo hiệu quả tiền quảng cáo) · TikTok · Zalo ·
Website/Blog (`longcakoi`) · Cẩm nang miễn phí (mồi câu thu liên hệ).

## Lịch rà soát hằng ngày

- **Mỗi tối (~19:46 giờ VN):** có lời nhắc tự động trên điện thoại.
- Việc cần làm: rà soát các kênh trên xem ai đã hỏi/quan tâm trong ngày → nạp vào sổ.
- Định kỳ (tuần/tháng): hỏi Claude đọc sổ và báo cáo Con số #1, #2, kênh mạnh nhất,
  rồi kê hành động (xem `references/01-...` và `02-...`).

## Nối với cả 5 con số

Sổ này lo **#1 và #2**. Ba con số còn lại cần **dữ liệu bán hàng**:
- #3 Số lần mua, #4 Giá trị đơn (AOV): từ danh sách khách ĐÃ mua.
- #5 Tỷ lệ lợi nhuận: từ giá bán − giá vốn.

Khi có đủ, hỏi Claude để ráp thành **bảng 5 con số hoàn chỉnh** và tính lợi nhuận.
