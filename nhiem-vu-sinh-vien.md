Đềbài bài tập lớn 

Bài tập lớn DevOps — VIMARU News Portal 

# **Đềbài bài tập lớn** 

### Bài tập lớn DevOps: VIMARU News Portal 

## **Giới thiệu** 

Đây là đềbài **bài tập lớn môn DevOps** . Sinh viên triển khai (deploy) một ứng dụng web đã có sẵn mã nguồn — không viết thêm tính năng nghiệp vụ— theo kiến trúc microservice gồm ba service tách rời: **frontend** , **backend** và **auth service** . Trọng tâm bài tập là quy trình DevOps: quản lý mã nguồn, đóng gói container, chạy đa nền tảng, triển khai online có tên miền thật. 

## **Cấu trúc mã nguồn** 

Mã nguồn được tổchức thành 3 thư mục độc lập ởgốc repo, mỗi thư mục là một service, tựchạy được riêng, không phụthuộc lẫn nhau vềmã nguồn: 

- `frontend/` — giao diện người dùng và trang quản trị(trang chủ, giới thiệu, danh sách/chi tiết tin tức, form thêm/sửa tin tức). Chỉgọi API của hai service kia qua HTTP, không tựđọc/ghi dữliệu. 

- `backend/` — REST API cho tin tức và thông tin nhà trường. Là nơi duy nhất đọc/ghi file dữliệu JSON đóng vai trò ”database”. Các thao tác thêm/sửa/xóa tin tức yêu cầu phải có token đăng nhập hợp lệ. 

- `auth-service/` — chỉlàm một việc duy nhất: nhận mật khẩu quản trị, kiểm tra đúng/sai, và nếu đúng thì cấp một token đăng nhập (JWT) cho frontend sửdụng. 

Ba service giao tiếp với nhau qua HTTP như sơ đồdưới đây: 



<!-- Start of picture text -->
Auth Services Backend<br>Port 5000 Port 4000<br>Goi đăng Goi API Trà v<br>Nhn JWT<br>nhp ly tin túrc thông tin<br>Frontend<br>Port 3000<br><!-- End of picture text -->

_(Khái niệm JWT — token đăng nhập — được giải thích ởcuối tài liệu.)_ 

Sinh viên không bắt buộc phải đọc hiểu chi tiết mã nguồn bên trong từng service — chỉcần nắm vai trò và cách chúng giao tiếp như trên là đủđểtriển khai. 

1 

Đềbài bài tập lớn 

Bài tập lớn DevOps — VIMARU News Portal 

## **1 Mốc 0 — Chạy ứng dụng không cần Docker** 

- Chạy được backend bằng Node.js thuần. 

- Chạy/build được frontend bằng Node.js thuần. 

- Cho frontend gọi được sang backend, xác nhận dữliệu hiển thịđúng. 

## **2 Mốc 1 — Đưa mã nguồn lên GitHub** 

- Tạo repo chung, cấu trúc thư mục rõ ràng, `.gitignore` hợp lý. 

- Đưa mã nguồn lên qua Pull Request, chia commit theo từng phần việc. 

- Review và duyệt Pull Request trước khi merge vào nhánh chính. 

## **3 Mốc 2 — Đóng gói bằng Docker** 

- Viết Dockerfile riêng cho từng service, build và chạy thửđộc lập. 

- Viết `docker-compose.yml` chạy đồng thời cảba service. 

- Xác nhận ba service giao tiếp được với nhau khi chạy bằng Docker. 

## **4 Mốc 3 — Triển khai trên Windows** 

- Chạy được toàn bộứng dụng bằng Docker trên môi trường Windows. 

## **5 Mốc 4 — Triển khai trên Linux** 

- Chạy được toàn bộứng dụng bằng Docker trên môi trường Linux (máy ảo hoặc WSL2). 

- Đối chiếu kết quảvới Mốc 3, ghi nhận khác biệt (nếu có). 

## **6 Mốc 5 (tùy chọn) — Triển khai online có tên miền thật** 

- Kiếm một VPS (free hoặc thuê), triển khai ứng dụng lên đó. 

- Kiếm một tên miền (mua hoặc miễn phí) và trỏvềVPS. 

- Kiểm tra truy cập ứng dụng qua tên miền thật từbên ngoài VPS. 

- GiữVPS hoạt động ổn định cho đến buổi bảo vệ. 

## **7 Báo cáo nộp kèm** 

Tất cảminh chứng của các mốc trên (ảnh chụp terminal, trình duyệt, cấu hình, bản ghi tên miền...) tổng hợp vào một báo cáo duy nhất, gồm: 

- Thông tin chung: thành viên nhóm, link repo, link demo online. 

2 

Đềbài bài tập lớn 

Bài tập lớn DevOps — VIMARU News Portal 

- Mô tảkiến trúc hệthống và cách ba service giao tiếp. 

- Minh chứng thực hiện cho từng mốc từMốc 0 đến Mốc 4, và Mốc 5 nếu nhóm có thực hiện. 

- Khó khăn gặp phải trong quá trình triển khai và cách khắc phục. 

## **8 Bảo vệbài tập lớn** 

Đến buổi bảo vệ, nhóm **demo lại trực tiếp** ứng dụng đang chạy (kèm bản online qua tên miền thật nếu có làm Mốc 5) và trảlời câu hỏi của giảng viên vềcác bước đã thực hiện. Điểm sốưu tiên tính trên kết quả chạy thực tếtại thời điểm bảo vệ, không chỉdựa vào ảnh chụp trong báo cáo. 

## **9 Phổđiểm (tóm tắt)** 

Thang điểm tổng **10 điểm** , chia theo các mốc ởtrên; cộng thêm tối đa **+2.0** điểm nâng cao (CI/CD, reverse proxy/HTTPS, giám sát/logging), chặn trần ở10.0. Mốc 5 là tùy chọn — không làm mốc này, nhóm vẫn có thểđạt tối đa 10.0 nếu hoàn thành tốt phần điểm nâng cao. Chi tiết tiêu chí trừđiểm xem tại tài liệu hướng dẫn triển khai. 

|**Phần**|**Điểm**|
|---|---|
|Mốc 0 — Chạy không cần Docker|1.0|
|Mốc 1 — GitHub|1.0|
|Mốc 2 — Dockerfile & Compose|1.0|
|Mốc 3 — Windows|1.0|
|Mốc 4 — Linux|1.0|
|Báo cáo|2.0|
|Bảo vệ|3.0|
|_Mốc 5 (tùy chọn) — VPS & domain_|_+1.0_|
|_Điểm cộng (CI/CD, reverse proxy/HTTPS, giám sát)_|_+2.0_|



## **JWT (token đăng nhập) là gì?** 

JWT (JSON Web Token) là một **chuỗi ký tự** do `auth-service` tạo ra sau khi kiểm tra mật khẩu đúng, đóng vai trò như một ”thẻra vào” tạm thời cho quản trịviên — tương tựvé xem phim: mua vé (đăng nhập) một lần, sau đó chỉcần đưa vé (token) ra là được vào mà không cần trình chứng minh nhân dân lại từđầu. 

- Sau khi đăng nhập thành công, `frontend` lưu token này lại (trong trình duyệt) và đính kèm vào mọi yêu cầu thêm/sửa/xóa tin tức gửi tới `backend` . 

- `backend` không cần hỏi lại `auth-service` xem token có hợp lệkhông — vì hai service này được cấu hình dùng chung một **khóa bí mật** ( `JWT_SECRET` ), giống như hai bên cùng giữmột con dấu giống hệt nhau: bên nào cũng có thểtựkiểm tra chữký trên ”vé” mà không cần gọi điện hỏi bên kia. 

- Token có **thời hạn** (ví dụ2 giờ) — hết hạn thì phải đăng nhập lại đểlấy token mới. 

Vềmặt triển khai, sinh viên chỉcần nhớmột điều: **giá trị** **`JWT_SECRET` cấu hình cho** **`backend` và** **`auth-service`** 

3 

Đềbài bài tập lớn 

Bài tập lớn DevOps — VIMARU News Portal 

**phải giống hệt nhau** , nếu không hai service sẽ”không hiểu” token của nhau và mọi thao tác quản trịsẽbáo lỗi. 

4 

