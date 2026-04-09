# Individual reflection — 2A202600057 - Hồ Đắc Toàn

## 1. Role
Data preparation + support cho scripts môi trường và web demo. Phụ trách chuẩn hóa dữ liệu FAQ, hỗ trợ trải nghiệm chạy dự án và quan sát agent trên giao diện web.

## 2. Đóng góp cụ thể
- Làm việc với phần cào dữ liệu FAQ từ API Vinhomes, chuẩn hóa bản ghi về các trường như `id`, `title`, `category_title`, `detail_url`, `content_text`, `publish_time_iso`, `updated_time_iso`
- Rà soát và hỗ trợ phần scripts gồm `setup_venv.ps1`, `check_env.py`, `freeze_lock.ps1` để việc tạo môi trường, kiểm tra package và khóa dependency rõ ràng hơn
- Đóng góp vào hướng tổ chức web demo theo 3 màn hình `index`, `chat`, `sessions`, giúp người dùng vừa chat được với agent vừa theo dõi được session, trace, metrics và snapshot state

## 3. SPEC mạnh/yếu
- Mạnh nhất: nhóm không chỉ làm agent trả lời, mà còn nghĩ đến khả năng quan sát hệ thống. Việc tách session, trace, metrics và snapshot state là một điểm mạnh vì rất hữu ích cho demo và debug
- Yếu nhất: phần duy trì lâu dài chưa được mô tả đủ rõ, nhất là cơ chế cập nhật lại dữ liệu FAQ theo thời gian, xử lý code frontend khi mở rộng tính năng, và cách dọn các file/luồng cũ không còn dùng

## 4. Đóng góp khác
- Viết nhận xét và review lại chất lượng phần data crawl: ưu điểm, hạn chế và hướng cải thiện cho knowledge base
- Rà soát README để phần hướng dẫn chạy dự án khớp hơn với code hiện tại, đặc biệt ở phần `.env`, scripts và web routes
- Đánh giá thêm cấu trúc frontend để chỉ ra điểm tốt về UX cũng như rủi ro bảo trì khi logic đang tập trung nhiều trong file JavaScript thuần

## 5. Điều học được
Trước khi làm phần này, em nghĩ dữ liệu, scripts chạy môi trường và giao diện web chỉ là các phần phụ xung quanh agent. Sau khi làm mới thấy đây đều là những phần ảnh hưởng trực tiếp đến chất lượng sản phẩm. Nếu dữ liệu không sạch thì chatbot trả lời thiếu nhất quán; nếu scripts setup không rõ thì mỗi máy chạy một kiểu; nếu webapp không có trace và metrics thì rất khó demo và debug agent. Em học được rằng trong dự án AI, trải nghiệm sử dụng và khả năng quan sát hệ thống quan trọng gần như ngang với logic model.

## 6. Nếu làm lại
Sẽ làm phần hậu kiểm dữ liệu và phần vận hành sớm hơn, thay vì tập trung nhiều vào việc "có chạy được hay chưa". Cụ thể, em sẽ bổ sung kế hoạch crawl định kỳ ngay từ đầu, thêm kiểm tra lỗi rõ hơn cho scripts, và dọn cấu trúc frontend sớm hơn để tránh việc một file JavaScript gánh quá nhiều trách nhiệm khi tính năng bắt đầu tăng lên.

## 7. AI giúp gì / AI sai gì
- **Giúp:** AI hỗ trợ brainstorm khá tốt ở các phần như gợi ý edge cases cho dữ liệu, rà soát nội dung README, và đưa ra các hướng cải thiện UX/observability cho webapp nhanh hơn cách nghĩ thủ công
- **Sai/mislead:** AI có xu hướng gợi ý thêm nhiều ý tưởng "nghe rất hay" như mở rộng frontend theo framework lớn hoặc thêm nhiều tính năng ngoài scope. Nếu làm theo ngay thì rất dễ scope creep. Bài học em rút ra là AI hợp với việc gợi ý và phản biện nhanh, nhưng người làm dự án vẫn phải giữ giới hạn scope và ưu tiên những phần tác động trực tiếp đến demo
