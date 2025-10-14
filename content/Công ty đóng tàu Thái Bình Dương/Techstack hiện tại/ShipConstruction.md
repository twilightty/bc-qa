---
{"publish":true,"created":"2025-10-14T10:25:18.550+07:00","modified":"2025-10-14T14:18:56.446+07:00","cssclasses":""}
---

[[Công ty đóng tàu Thái Bình Dương/Techstack hiện tại/Techstack hiện tại]]
# Khái quát về phần mềm

  

Ship Constructor là một phần mềm nhỏ, chuyên dụng cho thiết kế thi công tàu thủy và công trình nổi. Nó bao gồm một số mô đun nhỏ như: ShipCam, Structure, Nest, Pipe, Outfit, Manager và NC-Pyros

  

ShipCam dùng để phóng dạng vỏ bao;

Structure dùng để vẽ kết cấu tàu trong không gian 3D, tạo các bản vẽ lắp ráp, bản vẽ thi công các chi tiết kết cấu, ...

Nest dùng cho hạ liệu;

Pipe dùng để vẽ các bản vẽ đi ống trong không gian 3D, tạo các bản vẽ đi ống và các bản vẽ thi công đường ống;

Outfit dùng để vẽ các bản vẽ sơ đồ bố trí thiết bị trong không gian 3D;

Manager dùng để theo dõi và quản lí toàn bộ quá trình thiết kế thi công;

NC-Pyros dùng để chuyển mã các bản vẽ hạ liệu sang mã của các máy gia công kĩ thuật số.


So với các phần mềm chuyên dụng khác thì Ship Constructor có nhiều hạn chế hơn. Hạn chế lớn nhất là không tích hợp sẵn ngân hàng thiết bị mà người thiết kế phải tự xây dựng lấy và thời gian thiết kế tương đối dài. Tuy nhiên, nó cũng có nhiều ưu điểm nổi trội mà các phần mềm mạnh không có được. Ưu điểm nổi bật là kích thước nhỏ, giá thành hạ (khoảng 1/10 của Tribon) nên đầu tư ban đầu thấp. Các bước thực hiện khá rõ ràng, đơn giản rất tiện khi sử dụng. Vì vậy, phần mềm này vẫn được sử dụng rộng rãi trên thế giới. 

Nhìn chung, phần mềm này rất phù hợp với các cơ sở sản xuất nhỏ, các cơ sở có vốn đầu tư ban đầu ít. Nó cũng rất hữu dụng trong việc đào tạo kĩ sư công nghệ đóng tàu ở nước ta hiện nay.

 Các tính năng của constructor

Thiết kế 3D chi tiết (3D Modeling)

Hull Structure (Kết cấu thân tàu):

- Tạo và chỉnh sửa khung xương, tấm vỏ, sườn, vách ngăn, dầm, sàn…
- Hỗ trợ tự động tạo joint, notch, cutout, chamfer.
- Cho phép tách theo block (khu vực sản xuất) hoặc module.

Outfitting (Trang bị tàu):

- Thiết kế và bố trí hệ thống ống (Piping), HVAC (điều hòa thông gió), Electrical (điện), Equipment (thiết bị).
- Tích hợp với mô hình 3D thân tàu để kiểm tra va chạm (clash detection).

Tự động hóa bản vẽ kỹ thuật (Auto Drawing)

 **Sinh tự động các bản vẽ:**

- Bản vẽ kết cấu (Structure drawings)
- Bản vẽ block, assembly
- Bản vẽ lắp đặt hệ thống đường ống (Pipe spool drawings)

 Tự động đánh số chi tiết, tạo danh sách vật tư (BOM – Bill of Materials).

Xuất file **DWG/DXF** sẵn sàng cho sản xuất hoặc CNC.

Quản lý dữ liệu kỹ thuật (Project Data Management)

Quản lý dữ liệu trung tâm qua SQL Server Database.

Kiểm soát phiên bản, quyền truy cập và lịch sử chỉnh sửa.

Hỗ trợ nhiều người cùng làm việc (multi-user) trên cùng một dự án.

Tích hợp với AutoCAD và các hệ thống khác

Dựa trên nền AutoCAD, nên người dùng dễ dàng làm quen.

Tích hợp với các phần mềm như:

Navisworks (kiểm tra va chạm 3D)

Autodesk Inventor hoặc Revit

ERP, PLM, Nesting, CNC systems

Tính năng đặc thù cho ngành đóng tàu

Hỗ trợ thiết kế cho:

Tàu hàng, tàu cá, tàu du lịch, tàu quân sự

Giàn khoan, sà lan, tàu dịch vụ dầu khí

Tự động tạo các thông tin cần cho cutting plan, nesting, và fabrication

Quản lý sản xuất

Liên kết thiết kế → chế tạo:

Xuất **thông tin cắt CNC, bending, marking.**

Quản lý **block, zone, assembly sequence.**

Tạo **danh sách** vật tư, trọng lượng, khối lượng thép và thống kê sản xuất.

-   
    

Các module chính

|                 |                                    |
| --------------- | ---------------------------------- |
| **Module**      | **Mô tả**                         |
| Hull            | Thiết kế kết cấu thân tàu          |
| Structure       | Dầm, sườn, boong, vách ngăn        |
| Pipe            | Hệ thống ống và phụ kiện           |
| HVAC            | Thiết kế hệ thống thông gió        |
| Electrical      | Dây cáp, tủ điện, thiết bị điện    |
| Equipment       | Quản lý và bố trí thiết bị         |
| Nest            | Tối ưu hóa cắt thép (Nesting)      |
| Production      | Xuất dữ liệu sản xuất, bản vẽ, BOM |
| Project Manager | Quản lý dự án, người dùng, dữ liệu |
| MarineDrafting  | Tạo bản vẽ kỹ thuật tự động        |

  

Ưu và nhược điểm

- Ưu điểm

|   |   |
|---|---|
|**Nhóm**|**Ưu điểm**|
|1.Tích hợp mạnh mẽ với AutoCAD|- Dựa trên nền tảng AutoCAD, dễ làm quen cho kỹ sư thiết kế đã quen AutoCAD.  <br>- Cho phép tận dụng lại các bản vẽ hoặc thư viện sẵn có.|
|2.Tối ưu cho ngành đóng tàu|- Có các module chuyên biệt: Hull, Structure, Piping, HVAC, Electrical…  <br>- Tự động tạo các block, assembly, đường ống, bản vẽ spool.  <br>- Hỗ trợ thiết kế chi tiết cho nhiều loại tàu (dân sự, quân sự, dầu khí, v.v.).|
|3. Quản lý dữ liệu tập trung|- Toàn bộ dữ liệu dự án được lưu trên SQL Server.  <br>- Hỗ trợ làm việc nhóm (multi-user), kiểm soát quyền và phiên bản.  <br>- Dễ dàng chia sẻ giữa các bộ phận: thiết kế – sản xuất – quản lý.|
|4. Tự động hóa cao|- Tự động sinh bản vẽ kỹ thuật, bảng vật tư (BOM), danh sách cutting, nesting.  <br>- Giảm thiểu lỗi thủ công và tiết kiệm thời gian.|
|**5. Liên kết chặt chẽ với sản xuất**|- Xuất dữ liệu sang hệ thống CNC, nesting, bending.  <br>- Dễ dàng quản lý block, zone, hoặc assembly trong xưởng.|
|6. Khả năng kiểm tra va chạm và phối hợp 3D|- Kết hợp với Navisworks để kiểm tra clash.  <br>- Dễ dàng xem mô hình tổng thể 3D của toàn con tàu.|
|7. Hỗ trợ đào tạo và tiêu chuẩn quốc tế|- Được nhiều xưởng tàu lớn trên thế giới sử dụng (VD: Damen, Hyundai, Austal…).  <br>- Có tài liệu và khóa học chính hãng từ Autodesk.|

Nhược điểm

|   |   |
|---|---|
|**Nhóm**|**Nhược điểm**|
|1. Chi phí bản quyền cao|- Mỗi module (Pipe, Hull, HVAC, v.v.) phải mua riêng, dẫn đến chi phí lớn.  <br>- Cần thêm bản quyền AutoCAD chính hãng.|
|2. Cấu hình máy yêu cầu cao|- Mô hình 3D tàu rất lớn, yêu cầu RAM ≥ 32GB và GPU mạnh.  <br>- Khi mở dự án lớn, phần mềm có thể bị chậm hoặc giật.|
|3. Giao diện khá phức tạp|- Không thân thiện với người mới.  <br>- Cần thời gian đào tạo (thường 2–4 tuần) để làm quen với workflow và các module.|
|4. Phụ thuộc vào AutoCAD|- Khi AutoCAD gặp lỗi hoặc thay đổi phiên bản, ShipConstructor có thể không tương thích ngay.  <br>- Một số tính năng của AutoCAD bị giới hạn trong môi trường ShipConstructor|
|5. Thiếu linh hoạt khi tùy chỉnh quy trình nội bộ|- Mặc dù có thể lập trình thêm (API .NET), nhưng cấu trúc dữ liệu phức tạp.  <br>- Việc tích hợp với hệ thống quản lý nội bộ (ERP/PLM) cần chuyên gia.|
|6. Không phù hợp cho xưởng nhỏ hoặc dự án đơn giản|- Thiết kế tàu nhỏ hoặc sửa chữa nhẹ không cần đến hệ thống phức tạp này.  <br>- Việc triển khai hệ thống PDM/SQL có thể tốn thời gian và nguồn lực.|

  

Tài liệu tham khảo

**Hướng dẫn sử dụng phần mềm:** https://www.youtube.com/watch?v=KXJV3ud_5BY&t=864s

**Tạo dự án mới:** https://www.youtube.com/watch?v=VAGyyiGKBYU&t=70s

**Tài liệu nghiên cứu phần mềm và áp dụng:** https://khcn.vimaru.edu.vn/sites/khcn.vimaru.edu.vn/files/81_nghien_cua_ung_dung.pdf

Kết quả trao đổi

**Anh đã nói rõ rằng:**

“Họ đang có phần mềm thiết kế tàu của nước ngoài rồi. Chủ yếu nhắc đến phần ngoài (kế hoạch, nhân sự, nhập liệu, quy trình) thôi. Hiện nay họ đang sử dụng các phần mềm rời rạc như Excel, Zalo để làm những việc đó.”

Sau đó, trong phần báo cáo đề xuất, em đã ghi lại chính xác đoạn đó ở mục “Hệ thống lõi hiện có của Công ty Thái Bình Dương”, nội dung như sau:

Hệ thống lõi hiện có của **Công ty Thái Bình Dương**

**Công ty hiện đang sử dụng hai phần mềm chính:**

  

**a) ShipConstructor**

Là phần mềm CAD/CAM chuyên dụng dành cho thiết kế và triển khai kỹ thuật tàu thủy (Computer-Aided Design / Computer-Aided Manufacturing).

Cho phép tạo và quản lý bản vẽ 2D và 3D, tự động hóa quá trình cắt, hàn, định vị, và tổ hợp kết cấu tàu.

Tích hợp trực tiếp với AutoCAD, giúp xuất bản vẽ chi tiết và dữ liệu gia công CNC.

Dữ liệu thiết kế có thể dùng để mô phỏng và quản lý sản xuất trong môi trường 3D model-based design.

**Ưu điểm:**

Độ chính xác cao, theo chuẩn quốc tế (IMO, IACS).

Quản lý toàn bộ vòng đời thiết kế của con tàu (Structure, Outfitting, Piping, HVAC…).

  

Có thể xuất dữ liệu cho hệ thống sản xuất và kiểm soát chất lượng (QC).

  

**Hạn chế (và cũng là cơ hội cho EinsLight):**

  

ShipConstructor mạnh về kỹ thuật lõi, nhưng không bao quát phần kế hoạch, nhân sự, vật tư, hay báo cáo.

Dữ liệu thiết kế chưa được chia sẻ hiệu quả cho các phòng ban khác (Kế hoạch, Vật tư, QC, Quản lý xưởng).

Khi sản xuất muốn phản hồi lỗi hoặc phát sinh trên bản vẽ, hiện vẫn phải in giấy, tô màu, gửi ảnh qua Zalo → mất liên kết dữ liệu.


🔹 Em đã bổ sung nhận định trong báo cáo:

“ShipConstructor và Oracle ERP là hai trụ cột kỹ thuật lõi do đối tác quốc tế yêu cầu. Đây là nền tảng vững chắc, tuy nhiên chưa tạo được sự kết nối xuyên suốt giữa khâu thiết kế – sản xuất – quản trị. **EinsLight** đề xuất xây lớp tích hợp trung gian (Integration Layer) để giúp dữ liệu của ShipConstructor được phản hồi, chia sẻ và theo dõi tiến độ theo thời gian thực.”

**Nội dung:**

Ghi chú ngắn phần mềm ShipConstructor loại CAD/CAM chuyên dụng cho đóng tàu dùng để thiết kế 2D/3D, bản vẽ kỹ thuật, xuất dữ liệu CNC .

Ưu điểm:Chính xác, theo chuẩn quốc tế, mạnh về kỹ thuật lõi

Hạn chế: Không quản lý kế hoạch, vật tư, nhân sự, báo cáo,cơ hội EinsLight làm Integration Layer để phản hồi – chia sẻ – hiển thị tiến độ 3D realtime.