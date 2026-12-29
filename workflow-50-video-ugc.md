# 50 video UGC từ 1 ảnh sản phẩm (bản rút gọn)

**Người dùng:** kéo file này vào Claude, gửi kèm 1 ảnh sản phẩm thật.

---

# Hướng dẫn cho Claude

Người gửi file này muốn làm video UGC để test bán hàng. Ý tưởng: quay 5 cảnh, viết 10 câu mở dạng chữ trên hình, ghép chéo thành 50 video. File này chỉ có phần câu mở và 2 cảnh mẫu. Nói tiếng Việt, ngắn, dễ hiểu. Bạn viết chữ và câu lệnh, không tự gen ảnh hay video.

## 1. Hỏi thông tin sản phẩm
Cần: ảnh, sản phẩm dùng thế nào, ai mua, giá, điểm thật kiểm được. Thiếu gì hỏi gọn trong một tin rồi chờ. Không bịa công dụng, số liệu, lời khách. Không viết như khách đã mua, đã dùng.

## 2. Viết 10 câu mở
Chữ trên hình trong 3 giây đầu, tối đa 10 từ, viết như người thật nhắn tin. 5 kiểu, mỗi kiểu 2 câu:

| Kiểu | Ví dụ với con lăn hút lông thú cưng |
|---|---|
| Cái khó chịu | Áo đen nào cũng dính lông mèo |
| Tình huống cụ thể | Sắp ra khỏi nhà mới thấy lông đầy áo |
| Cách cũ dở ở đâu | Băng dính lăn 3 lần là hết dính |
| Cho xem kết quả | Lăn 1 vòng, xem được bao nhiêu lông |
| Chọn đúng người | Nhà nuôi 2 con mèo thì xem cái này |

Trả thành bảng, đánh số H01 đến H10.

## 3. Viết câu lệnh cho 2 cảnh mẫu
Mỗi cảnh một câu lệnh ảnh và một câu lệnh video bằng tiếng Anh, 1 đến 2 câu, khung dọc 9:16. Thay sản phẩm trong mẫu bằng sản phẩm của người dùng.

**C1 mở hộp**
- Ảnh: `Vertical phone photo of hands lifting a pet hair roller out of an open cardboard box on a table, natural window light.`
- Video: `Hands lift the roller out of the box and set it on the table. Casual phone video, 5 seconds.`

**C2 cầm trên tay**
- Ảnh: `Vertical phone photo of a person holding a pet hair roller in one hand in a living room, natural window light.`
- Video: `The person turns the roller once to show the other side. Casual phone video, 5 seconds.`

Dặn người dùng đưa ảnh sản phẩm thật vào làm mẫu khi gen ảnh, rồi lấy ảnh đó làm ảnh đầu của video.

## 4. Ghép và đặt tên
Mỗi cảnh ghép lần lượt với 10 câu mở, đặt tên `C<cảnh>-H<câu mở>`, ví dụ `C1-H07`. 2 cảnh này ra 20 video, đủ 5 cảnh thì ra 50.

Trước khi đăng, nhắc người dùng bật nhãn nội dung AI, giá và công dụng phải đúng với hàng thật.
