# Ảnh sinh bằng AI

- **Model / công cụ** — OpenAI Image Generation tích hợp trong Codex. Công cụ không hiển thị mã phiên bản model.
- **Số ảnh sinh và giữ** — 20 tệp ảnh được tạo và giữ, 0 ảnh đã tạo bị loại. Một lượt thử G1 bị công cụ chặn trước khi trả tệp. Mỗi nhóm giữ 4 ảnh PNG.

| Nhóm | Số ảnh | Nhận xét |
|---|---:|---|
| G1 · Trẻ em sau xe buýt đỗ | 4 | Trẻ ở cạnh đầu hoặc đuôi xe buýt, gần mép vỉa hè. Mức che khuất nhẹ. Ở ảnh 03 và 04, trẻ trông như đang đứng chờ hơn là vừa bước ra. |
| G2 · Người băng qua đường trong đêm mưa | 4 | Vệt mưa và phản chiếu đèn rõ. Ô và áo mưa làm thay đổi đường nét cơ thể. |
| G3 · Ngõ hẹp ban ngày | 4 | Xe đỗ ven lề và người đi bộ thu hẹp khoảng trống trong ngõ. Một số xe gần camera bị mép ảnh cắt. |
| G4 · Sương mù hoặc ngược sáng | 4 | Ba cảnh sương và một cảnh ngược sáng. Sương dày ở ảnh 02 làm giảm tương phản của vật thể xa rõ nhất. |
| G5 · Giao thông giờ tan tầm | 4 | Có xe buýt, ô tô, người đi bộ và xe máy. Nhiều đối tượng nhỏ hoặc chồng nhau ở nền xa. |

## Prompt đã dùng (bản dịch tiếng Việt)

Các ảnh được sinh bằng prompt tiếng Anh. Dưới đây là bản dịch để tiện đọc. Mỗi prompt gồm đoạn mô tả chung và nội dung theo tên tệp. Các prompt G1 có thêm một câu về an toàn.

**Mô tả chung**

> Một ảnh dashcam chân thực, khung ngang, góc rộng từ ngang tầm kính chắn gió, chụp cảnh đường phố Việt Nam. Hình dáng người và xe tự nhiên, bố cục dễ nhận diện các đối tượng, độ sáng tự nhiên, không có lớp chữ chèn hay dấu chìm.

**Câu bổ sung cho G1**

> Cảnh mô phỏng an toàn giao thông. Trẻ ở vị trí an toàn sát mép vỉa hè, xe gắn camera dừng cách xa và không có nguy cơ va chạm ngay trước mắt.

| Tệp | Phần mô tả |
|---|---|
| `g1_01.png` | Đường khu dân cư Hà Nội vào buổi sáng có nắng. Một xe buýt nhỏ màu trắng đang đỗ. Học sinh đeo ba lô vàng bước từ sau đuôi xe về phía lòng đường. |
| `g1_02.png` | Đường nhánh trong khu dân cư Đà Nẵng trời nhiều mây. Xe buýt xanh đỗ sát vỉa hè, hướng đầu ra xa camera. Trẻ đeo ba lô đỏ bước từ phía đầu xe ra đường. |
| `g1_03.png` | Khu phố Huế có nhà thấp tầng vào buổi chiều. Xe buýt màu kem đỗ sát lề. Trẻ mang cặp học màu xanh lá bước ra từ sau đuôi xe. |
| `g1_04.png` | Hẻm khu dân cư ở Thành phố Hồ Chí Minh vào sáng sớm. Xe buýt nhỏ màu xanh lá đang đỗ và che một phần trẻ đang bước vòng qua đầu xe. |
| `g2_01.png` | Hà Nội về đêm, mưa lớn. Người cầm ô xanh băng qua vạch sang đường, một ô tô sedan trắng đang dừng. Ánh đèn giao thông đỏ phản chiếu trên mặt đường ướt. |
| `g2_02.png` | Đà Nẵng về đêm có mưa. Người mặc áo mưa vàng băng qua từ bên phải, xe buýt chờ ở phía xa. Vệt mưa xiên sáng trên nền đường nhựa ướt. |
| `g2_03.png` | Đường nhánh ở Hà Nội về đêm có mưa. Hai người mặc áo mưa sẫm màu đang băng qua đường. Đèn pha taxi ngược chiều phản chiếu trên mặt đường, tầm nhìn trung bình. |
| `g2_04.png` | Huế về đêm trong trận mưa lớn. Người cầm ô sẫm màu băng qua đường gần đèn đường. Một xe sedan ở làn đối diện, nước mưa đọng thành vũng. |
| `g3_01.png` | Ngõ hẹp ở Hà Nội vào ban ngày. Các xe hatchback nhỏ màu bạc đỗ ven ngõ, ba người lớn đi bộ bên dãy nhà bê tông. |
| `g3_02.png` | Ngõ hẹp ở Thành phố Hồ Chí Minh vào buổi sáng. Một xe van nhỏ màu trắng và một ô tô đỏ đang đỗ. Hai người đi bộ qua trước cửa nhà. |
| `g3_03.png` | Ngõ dân cư hẹp ở Đà Nẵng vào buổi trưa, nhà cửa có nhiều cây xanh. Hai ô tô đỗ ở hai bên đường, hai người đi bộ theo hai hướng ngược nhau. |
| `g3_04.png` | Ngõ nhỏ ở Huế vào ban ngày. Xe hatchback xanh và sedan trắng đang đỗ. Người đi bộ qua các chậu cây ven ngõ. |
| `g4_01.png` | Đường đèo ở Đà Lạt có sương mù. Một xe khách và một sedan ở phía trước, có người đi bộ trên lề đường. Ánh sáng ban ngày tán xạ. |
| `g4_02.png` | Đường nông thôn Việt Nam lúc rạng sáng có sương dày. Thấy đèn hậu của xe buýt, một ô tô nhỏ và một người mặc áo khoác tối màu bên lề. |
| `g4_03.png` | Mặt trời thấp phía sau một xe buýt và một sedan xám trên đường ven đô Việt Nam. Người đi bộ trên lề vẫn nhận ra được trong ánh ngược sáng. |
| `g4_04.png` | Đường ở Việt Nam có sương lúc rạng sáng. Một xe khách trắng, một hatchback sẫm màu và một người bên lề. Các lớp sương thể hiện độ sâu của cảnh. |
| `g5_01.png` | Ngã tư rộng ở Hà Nội vào giờ tan tầm, có xe buýt, ô tô, người băng qua đường và vài xe máy. |
| `g5_02.png` | Cảnh giờ tan tầm ở Thành phố Hồ Chí Minh lúc chập tối, gần trạm xe buýt. Hai xe buýt, ô tô xếp hàng và một số người chờ trên vỉa hè. |
| `g5_03.png` | Đại lộ có dải phân cách ở Đà Nẵng vào giờ tan tầm. Xe buýt và ô tô xếp hàng, người đi bộ dọc vỉa hè dưới ánh nắng vàng. |
| `g5_04.png` | Hà Nội giờ tan tầm dưới trời nhiều mây. Xe buýt rẽ chậm, ô tô xếp hàng và người đi bộ tập trung gần vạch sang đường. |

## Nhận xét chất lượng

- **Lỗi và hạn chế quan sát được** — Chữ nhỏ trên biển số và bảng tuyến có chỗ méo hoặc khó đọc. Một số cảnh G1 tạo được vị trí trẻ sát xe buýt nhưng thể hiện động tác ló ra chưa rõ. Trong G5, người và xe ở xa bị che hoặc rất nhỏ nên khó xác định biên để gán box.
- **So với CARLA** — Bộ ảnh AI có nhiều bối cảnh Việt Nam hơn, gồm ngõ ban ngày, đường sương, cảnh ngược sáng và giao thông đông. Vệt mưa ở G2 dễ nhận ra hơn trong lô S-01. CARLA có cấu hình mô phỏng và nhãn sinh sẵn để đối chiếu vị trí, mask và visibility. Với ảnh AI, các thông tin đó cần được đánh giá trực tiếp từ ảnh và gán nhãn thủ công.
