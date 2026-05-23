Xin chào.
- Tại sao lại có Bài viết này?
Answer: tôi định dùng cái SW hoặc Button trên De10_lite của tôi làm xung clock nhưng nó bị lỗi tùm lum.
Kịch bản: Bấm button --> +1 bit vào thanh ghi, nghe thì ngon đó chứ nhưng nó đâu có cộng 1 nó cộng tùm lùm lúc 5-6 :)))).
Lý do là tại sao: Nó do cấu tạo của button và SW, nó nghe mơ hồ thì do cấu tạo vật lý của nó tạo ra vấn đề này
(Hiểu rõ hơn) thì Button được cấu tạo bởi hai lá đồng việc bạn bấm thì hai lá đồng va vào nhau, bạn nghĩ nó sẽ gắn với nhau luôn á, không hề nó  sẽ giao động do thành
phần phản lực của nó, tạo giao động và khiến nó lên xuống liên tục tạo ra một chuỗi 1 - 0. Theo tôi nghĩ sẽ 0 tới 1 đâu nhưng vì còn ngoài 1 ra thì nó còn gì để biểu
khác 0V đâu nên nó sẽ là một chuỗi như sau: 0-1-0-1-0-1-.......     :)))
Và nhờ việc FPGA của tôi chụp lấy dữ liệu với tần số siêu cao vì vậy mà nó sẽ là nhiều lần 0-1.
Cách tôi khắc phục nó:
- Tôi giảm cái tần số lấy mẫu của FPGA đi để nó không lấy nhiều thế.
- Và dựa vào GEMINI tôi đã biết nên lấy tần số lấy mẫu là 20ms thì ok.
- Và yeah tôi đã làm vậy. Bước đầu tôi tạo ra một tần số 20ms dựa vào xung nhịp của chính FPGA là 50MHz.
- Bước 2: để quan sát được trạng thái của BUtton tôi tạo ra thêm 2 thanh ghi chụp với tần số 20ms tôi vừa tạo để xác định được rằng trạng thái trước và sau của button
- để biết được khi nào button bấm, button thả, button giữ :))) 
