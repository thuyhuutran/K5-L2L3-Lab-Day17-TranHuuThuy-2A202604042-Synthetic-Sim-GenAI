# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Trời tối, mặt đường có các mảng phản sáng nhưng vệt mưa khó thấy. Xe buýt chắn ngang gần hết lòng đường, người đi bộ hiện rõ toàn thân và đang bước sang trái ngay trước thân xe, đúng bố cục chính của S-01. Không thấy xe con hay người thứ hai trong khung.
- Nhận xét nhãn: Box và mask xe buýt (#1, visibility 98,6%) bám theo mui, bánh và gương phải. Mask tách được dáng người khỏi thân xe. Box người (#3, 42 × 128 px, visibility 100%) ôm từ đầu đến chân, đủ rõ để giữ. Không thấy đối tượng nào thuộc ba lớp bị bỏ nhãn.
- Cần cải thiện kịch bản: Giữ bố cục này, tăng mức mưa từ 42 lên 60 để thử làm rõ vệt mưa. Dời xe con sang làn đối diện sao cho một phần đầu xe lọt vào khung qua khoảng trống bên trái xe buýt.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Đèn đường tạo quầng sáng và phản chiếu trên mặt đường, vệt mưa khó thấy. Xe buýt chắn ngang đường và người đi bộ hiện rõ toàn thân gần bánh trước, phù hợp với bố cục S-01. Bánh sau ở trên vỉa hè, còn thân xe trông như xuyên qua vị trí gốc cây. Không thấy xe con trong khung.
- Nhận xét nhãn: Box xe buýt (#1, visibility 93,8%) bao phần xe còn thấy từ đuôi đến gương. Mask chừa vùng tán cây che góc trên bên trái của xe. Box và mask người (#3, 48 × 145 px, visibility 100%) bám sát đầu, tay và chân dù người đứng chồng lên bánh xe trong ảnh. Cả hai nhãn đủ rõ để giữ. Không thấy đối tượng nào thuộc ba lớp bị bỏ nhãn.
- Cần cải thiện kịch bản: Dịch vị trí xe buýt khoảng 1–2 m về phía lòng đường và kiểm tra khoảng hở với cây, vỉa hè và tường trước khi ghi ảnh. Lấy thêm khung ở thời điểm người vừa ló khỏi đầu xe để có mẫu người bị che một phần.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Trên đoạn đường rộng có đèn cao, xe buýt chắn ngang làn, người bước qua gần vạch vàng. Vùng sáng loang trên đường hợp cảnh ẩm của S-01, nhưng hai phía xe buýt đều vắng.
- Nhận xét nhãn: Mask ôm hai bánh và thân xe. Box người 40 × 120 px bao đủ đầu và chân, visibility 99,9%, nên giữ cả hai.
- Cần cải thiện kịch bản: Cho một xe con chạy qua phần đường trống bên phải và lấy thêm khung ngay trước khi người chạm vạch vàng.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Trên đoạn đường sát tường đá, thân cây che một phần đuôi xe buýt. Người chính đi sát lề trái, còn xe đỏ bên phải làm rõ bối cảnh có xe khác. Đèn hắt xuống mặt đường, vệt mưa khó thấy.
- Nhận xét nhãn: Mask xe buýt loại phần thân cây che khuất (92,6%). Box người 44 × 123 px bao đủ dáng, box xe đỏ 129 × 39 px rõ và tách khỏi xe buýt. Giữ cả ba.
- Cần cải thiện kịch bản: Dời xe buýt khỏi gốc cây khoảng 1 m và giữ xe đỏ trong nền. Lấy thêm một khung khi người bước từ lề vào làn.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Ở đoạn có bồn hoa bên phải, xe buýt nằm ngang và chiếm gần hết bề ngang ảnh. Người hiện rõ ở giữa đường. Gầm xe trông cao và vệt mưa khó phân biệt trên mặt đường phản sáng.
- Nhận xét nhãn: Box xe buýt 713 × 316 px lớn, mask theo thân và bánh. Người hiện gần đủ (99,9%). Box xe con 77 × 5 px chỉ là một dải dưới gầm (1,2%), nên lọc khỏi tập huấn luyện box.
- Cần cải thiện kịch bản: Kiểm tra độ cao xe buýt so với mặt đường và lấy thêm góc xe buýt xoay khoảng 15° để lộ xe con sau thân.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Vạch đứt uốn sang trái, xe buýt chắn ngang khúc cua, người bước trước nửa phải thân xe. Trời tối và có vệt sáng trên nhựa đường, nhưng cảnh chỉ có hai đối tượng rõ.
- Nhận xét nhãn: Mask xe buýt tách được bánh và gương ra khỏi nền tối (98,5%). Box người 44 × 138 px bao đủ dáng, visibility 100%, nên giữ.
- Cần cải thiện kịch bản: Thêm xe con chạy theo khúc cua và lấy mẫu ở hai vị trí camera cách xe buýt 10 m và 12 m để so bố cục.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Xe buýt chắn ngang sát khối nhà đỏ. Một ô tô xanh ở rìa trái và ánh đỏ hắt dưới xe buýt làm cảnh giao thông rõ hơn. Người chính vẫn lộ toàn thân.
- Nhận xét nhãn: Box xe xanh chạm mép trái nhưng phần thấy được đủ lớn (207 × 71 px). Box xe #7 dưới gầm chỉ cao 18 px và visibility 18,3%, nên lọc. Mask người và xe buýt tách rõ tại vùng chồng hình.
- Cần cải thiện kịch bản: Dịch đường chạy xe xanh vào trong khung khoảng 1 m. Cho xe #7 tiến thêm đến khi thấy rõ đèn và phần đầu xe.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Cảnh nằm trong hầm, đèn trắng chiếu mạnh lên tường gạch và nền bóng. Xe buýt chắn ngang, người đi trước bánh sau. Ánh sáng trong hầm che mất dấu hiệu của cảnh mưa ngoài trời.
- Nhận xét nhãn: Mask bám thân xe và dáng người. Box xe #2 cạnh chân cột chỉ 38 × 9 px, visibility 3,1%, nên lọc.
- Cần cải thiện kịch bản: Lấy cặp khung trong hầm và ngay ngoài cửa hầm, giữ bố cục xe buýt và người để so độ tương phản và dấu mưa.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Xe buýt chắn ngang phía trước dãy nhà trắng, người đi ở nửa phải ảnh. Tường và cửa sổ sáng hơn nền trời, mặt đường hơi óng nhưng khó thấy mưa.
- Nhận xét nhãn: Mask xe buýt theo thân và bánh, box kéo đến gương bên phải. Người 43 × 133 px có đủ đầu và chân. Hai nhãn rõ để giữ.
- Cần cải thiện kịch bản: Giảm ánh sáng hắt từ dãy nhà và thêm xe con ở khoảng trống phía trái đoạn cong để thử nền có nhiều đối tượng hơn.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Trên khúc cua sát dải cỏ, người đi qua trước bánh sau xe buýt. Nền cây tối, mặt đường ít phản chiếu. Xe buýt chắn ngang như S-01 nhưng cảnh vắng.
- Nhận xét nhãn: Box và mask người tách được dáng khỏi bánh xe dù hai vùng chồng nhau. Xe buýt visibility 98%, mask giữ rõ hai bánh, nên giữ cả hai.
- Cần cải thiện kịch bản: Xoay xe buýt khoảng 15° theo hướng khúc cua và bố trí một xe con đi tới từ nhánh trái.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Trên đoạn đường sát tường gạch, mặt đường phản sáng thành mảng lớn ở tiền cảnh. Người đi trước nửa phải xe buýt, không thấy xe con hoặc người bị che.
- Nhận xét nhãn: Box người 38 × 115 px ôm dáng đứng nghiêng, visibility 100%. Mask xe buýt rõ quanh mui và bánh, nên giữ hai nhãn.
- Cần cải thiện kịch bản: Bố trí người thứ hai sau đuôi xe buýt. Lấy ba khung khi người vừa ló đầu, lộ nửa thân và bước hẳn ra.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Xe buýt chiếm phần lớn bề ngang, người bước gần vạch vàng và bánh sau. Nền là các cửa cuốn đóng, mặt đường sáng nhưng thiếu vệt mưa rõ. Không thấy xe con.
- Nhận xét nhãn: Box xe buýt 680 × 302 px bao cả gương. Mask người tách khỏi bánh xe, box 52 × 146 px giữ đủ dáng. Giữ hai nhãn.
- Cần cải thiện kịch bản: Thử đưa camera lùi khoảng 2 m để tăng phần đường nhìn thấy ở hai đầu xe buýt và bố trí một xe con ở khoảng trống đó.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Đèn pha tạo điểm trắng trên tường phải, xe buýt chắn ngang sát tường và người đi qua trước thân. Chỉ thấy các mẩu xe khác quanh đuôi và dưới gầm nên cảnh vẫn thưa.
- Nhận xét nhãn: Box người 36 × 113 px đủ rõ, mask xe buýt đi theo thân. Xe #2 chỉ cao 6 px (2,8%), nên lọc. Xe #17 còn 23 × 29 px (26,5%), nên giữ làm ca che khuất khó.
- Cần cải thiện kịch bản: Dời đầu xe buýt xa tường khoảng 1 m và dịch xe #17 về trái để lấy thêm khung lộ nửa đầu xe.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Xe buýt chắn ngang giữa các cột đèn, người qua ở nửa trái. Xe đỏ chạy bên phải trong vùng đèn hắt vào tường, phù hợp với yêu cầu có xe khác nhưng khung vẫn thưa.
- Nhận xét nhãn: Mask tách rõ ba đối tượng. Box xe đỏ 181 × 59 px chạm mép phải, visibility 96,8% và còn đủ hình dáng để giữ.
- Cần cải thiện kịch bản: Lấy thêm khung sớm hơn khi xe đỏ còn nằm trọn trong ảnh, rồi lấy một khung sát mép để có cả hai mức cắt khung.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Xe buýt nằm ngang giữa vỉa hè trái và tường phải, người đi trước bánh trước sát làn phải. Mặt đường loang sáng, khó thấy mưa và không thấy xe con.
- Nhận xét nhãn: Box người 38 × 122 px bao dáng sát bánh. Mask xe buýt giữ đúng vùng thân và bánh (98,1%), nên giữ cả hai.
- Cần cải thiện kịch bản: Cho người bắt đầu ở sau đầu xe buýt và chụp ngay khi người ló khoảng nửa thân ra làn phải.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Xe buýt chắn ngang gần lề phải. Người chính đi sát bánh trước, người thứ hai đứng rõ trên vỉa hè cạnh hàng rào. Có thêm người như S-01 nhưng người này lộ toàn thân.
- Nhận xét nhãn: Hai box người tách rời, người #7 cao 187 px và visibility 100%. Mask xe buýt chừa phần dáng người #3 chồng lên bánh, giữ cả ba nhãn.
- Cần cải thiện kịch bản: Dời người #7 ra sau đầu xe buýt và lấy khung người lộ 30–60% để bổ sung mức che khuất.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Xe buýt chắn ngang ở đoạn tường gạch, người bước gần bánh sau và vạch vàng. Nền tối, làn trái có mảng phản sáng nhẹ. Không thấy xe con.
- Nhận xét nhãn: Box người 53 × 148 px bao đầy đủ sải chân, mask tách tay và chân khỏi nền xe. Xe buýt còn 98,4%, nên giữ.
- Cần cải thiện kịch bản: Thử thêm một mức mưa 65 và lấy cùng bố cục với xe con xuất hiện ở đầu đường phía trái.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Xe buýt chiếm bề ngang lớn và chắn qua vạch mũi tên rẽ. Người đi gần giữa làn trước thân xe, mặt đường phản sáng rõ dưới chân người nhưng vệt mưa khó thấy.
- Nhận xét nhãn: Box xe buýt rộng 726 px, mask ôm thân và bánh. Box người 52 × 163 px bao từ đầu tới chân, visibility 100%, nên giữ.
- Cần cải thiện kịch bản: Đặt xe buýt lùi thêm 2 m về phía nút rẽ để mở rộng phần đường quan sát, rồi cho một xe con chờ ở làn rẽ.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Xe buýt chắn ngang giao lộ có đèn đỏ. Người quay nghiêng ở giữa ảnh, mặt đường có mảng phản chiếu tối. Giao lộ rộng nhưng thiếu luồng xe nền.
- Nhận xét nhãn: Box người hẹp 27 × 126 px do góc nhìn nghiêng, visibility 100% và mask còn rõ, nên giữ. Mask xe buýt bao hết hai bánh.
- Cần cải thiện kịch bản: Lấy thêm khung ở pha đèn xanh với xe con đi ngang ở nền xa, đồng thời giữ một khung cùng góc với người nhìn chếch 45°.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Dưới dầm cầu sáng, xe buýt chắn ngang và người bước sát đầu xe. Nền đường phản sáng mạnh, một trụ đứng gần mũi xe nhưng người vẫn hiện rõ.
- Nhận xét nhãn: Mask tách được mũi xe khỏi trụ và người khỏi bánh trước. Box người 41 × 128 px đủ rõ, xe buýt có visibility 98,6%, nên giữ cả hai.
- Cần cải thiện kịch bản: Lấy thêm hai vị trí camera lệch sang trái khoảng 0,5 m và 1 m để trụ che các phần khác nhau của đầu xe.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Ở giao lộ, một xe con bật đèn lộ ra sau đuôi xe buýt. Người đi qua gần bánh sau, mặt đường có vệt sáng do đèn pha. Cảnh có xe khác đúng với S-01.
- Nhận xét nhãn: Xe #4 còn 58%, box 129 × 77 px đủ rõ để giữ. Xe #2 chỉ lộ 6 × 2 px, nên lọc. Mask xe buýt và người tách được vùng chồng hình.
- Cần cải thiện kịch bản: Lấy thêm khung khi xe #4 tiến trước khoảng 1 m, giữ một khung che khuất hiện tại để so mức lộ của đầu xe.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Cột hầm ở tiền cảnh che đuôi xe buýt. Người đi trong vùng sáng trước đầu xe, tường phải sáng hơn hẳn lề trái. Cảnh giữ tình huống chắn ngang nhưng khó quan sát mưa.
- Nhận xét nhãn: Mask xe buýt cắt theo mép cột, visibility 86,2%. Box người 44 × 137 px vẫn bao đủ dáng. Giữ cặp nhãn để có mẫu xe bị che.
- Cần cải thiện kịch bản: Lấy thêm một khung khi xe camera tiến qua cột khoảng 1 m để so mức che của cùng xe buýt.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Dưới dầm cầu, xe buýt án ngang gần mép vỉa hè bên phải. Người đi trước phần giữa thân xe. Nền khá sáng, mặt đường bóng và không thấy xe con.
- Nhận xét nhãn: Mask xe buýt tách thân khỏi cửa xanh phía sau. Box người 49 × 153 px vừa với dáng đang bước, visibility 100%, nên giữ.
- Cần cải thiện kịch bản: Lấy thêm khung khi người bước từ lề phải xuống lòng đường. Cho xe con xuất hiện ở phía trống bên trái xe buýt.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Cột hầm chia xe buýt thành hai phần nhìn thấy. Người đi qua vùng tối sát cột nên khó nhận ra dù vẫn thấy đường viền. Đây là ca che xe mạnh và ánh sáng yếu hơn nhiều ảnh S-01.
- Nhận xét nhãn: Box xe buýt bao cả hai phần lộ ra, mask chừa đúng phần cột ở giữa (visibility 66%). Người có visibility 100% nhưng tương phản thấp, nên giữ làm ca ánh sáng khó.
- Cần cải thiện kịch bản: Giữ vị trí cột và lấy cặp khung với camera tiến 0,5 m và 1,5 m. Thử thêm một mức sáng cao hơn để so khả năng nhận ra người.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Trời tối, xe buýt nằm ngang sau vạch sang đường và người đi gần bánh trước. Xe đỏ lộ một phần bên phải, đèn phản trên nền ướt. Bố cục có vạch qua đường rõ.
- Nhận xét nhãn: Người 33 × 117 px có silhouette đủ rõ để giữ. Xe #6 còn 57 × 36 px và 45,7%, nên giữ. Xe #2 chỉ 3 × 3 px, nên lọc. Mask xe buýt còn rõ quanh thân.
- Cần cải thiện kịch bản: Lấy chuỗi khi người đi hết vạch sang đường. Cho xe đỏ tiến qua đầu xe buýt để có thêm mức visibility của xe con.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Dầm thép và đèn dưới cầu tạo nhiều mảng sáng trên đường. Xe buýt chắn ngang, người bước gần vạch vàng. Xe nền phía trái quá xa để dễ nhận ra.
- Nhận xét nhãn: Mask người và xe buýt bám phần thấy được. Xe #4 có visibility 100% nhưng box chỉ 9 × 4 px, nên lọc vì quá nhỏ.
- Cần cải thiện kịch bản: Đặt xe nền gần camera hơn cho đến khi box đạt ít nhất 20 × 20 px, đồng thời đổi góc xe buýt khoảng 15° để thử bố cục bớt lặp.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Mảng tường tối ở trái che một phần đuôi xe buýt. Người đi sát mép bóng đổ, dáng khó phân biệt với nền dù ánh đèn còn phản trên đường. Cảnh thể hiện rõ điều kiện thiếu sáng.
- Nhận xét nhãn: Mask xe buýt dừng ở mép tường (79,7%). Người có box 29 × 131 px và visibility 100% nhưng tương phản thấp, nên giữ làm ca nhận diện khó.
- Cần cải thiện kịch bản: Dịch đường đi của người khoảng 0,5 m ra vùng sáng và lấy thêm khung lúc vừa bước khỏi bóng đổ.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Xe buýt chắn ngang trước dãy cửa cuốn. Người chính ở sát đầu xe, người thứ hai lộ rõ trên vỉa hè phải. Mặt đường phản sáng nhưng không thấy vệt mưa rõ.
- Nhận xét nhãn: Box hai người riêng biệt. Người #29 ở sát rìa phải vẫn đạt 40 × 92 px và visibility 99,9%, đủ rõ để giữ cùng người #3 và xe buýt.
- Cần cải thiện kịch bản: Cho người trên vỉa hè đi từ sau đầu xe buýt ra, lấy khung khi vừa lộ vai và khi bước hẳn ra.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Xe buýt chắn ngang gần ngã tư, đầu xe sát cột đèn. Người đi trước bánh sau, có vệt phản sáng trên mặt đường ở bên phải. Ít xe và người trong khung.
- Nhận xét nhãn: Box xe buýt kéo tới gương sát cột, mask tách được cột khỏi xe. Box người 40 × 131 px bao đủ dáng dù nền bánh tối, nên giữ.
- Cần cải thiện kịch bản: Tăng khoảng hở giữa đầu xe buýt và cột khoảng 1 m và đổi thời điểm ghi để thêm xe con đi qua nhánh bên phải.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Trên đoạn sát tường đá, mảng đèn pha làm sáng mạnh tường bên phải. Xe buýt chắn ngang, người đi trước bánh trước và chỉ thấy một mẩu xe khác dưới gầm.
- Nhận xét nhãn: Mask xe buýt ôm thân và bánh, người 38 × 117 px đủ rõ. Box xe #2 là dải 81 × 11 px, visibility 9,4%, nên lọc.
- Cần cải thiện kịch bản: Xoay xe buýt khoảng 15° để lộ thêm đầu xe con. Giảm độ sáng đèn chiếu lên tường ở một lượt ghi để giữ chi tiết vùng sáng.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất: (1) Mặt đường thường bóng và có phản chiếu, nhưng khó thấy vệt mưa. Các khung trong hầm chịu ảnh hưởng mạnh của đèn trần. (2) Cả 30 ảnh đều có một xe buýt chắn ngang và người chính gần như lộ toàn thân. Xe khác có nhãn nhìn thấy trong 10 ảnh, trong đó nhiều xe chỉ lộ một mẩu. Chỉ hai ảnh có người thứ hai nhìn thấy và cả hai người này đều gần như lộ toàn thân. (3) Tư thế xe buýt và dáng người lặp nhiều dù nền đổi. Một vài vị trí đặt xe tạo bố cục thiếu tự nhiên, như bánh sau trên vỉa hè và thân xe trông như xuyên qua gốc cây ở ảnh 02.
- Tình huống còn thiếu: Người lần lượt bị xe buýt che hoàn toàn, vừa ló ra rồi lộ nửa thân. Các khung có nhiều người và xe con đủ lớn để nhận diện, mưa thấy rõ dưới đèn, hoặc xe buýt đỗ sát lề và người bất ngờ xuất hiện từ phía sau. Ảnh RGB cho thấy bố cục và ánh sáng, còn số tác nhân đã sinh và khoảng cách camera–xe buýt cần đối chiếu nhật ký mô phỏng.
- Đề xuất kịch bản cho lần chạy sau: Giữ một lượt S-01 với mặt trời −8° và mưa 42 để đối chiếu, rồi thử thêm mức mưa 60 và 75 ở ngoài trời. Lấy mẫu ở khoảng cách 10, 12 và 15 m, xoay xe buýt 15–30° so với bố cục chắn ngang và kiểm tra khoảng hở với cây, cột, vỉa hè. Dùng nhiều seed và điểm đặt camera, thêm xe con ở hai phía xe buýt, đồng thời lấy chuỗi ở ba mức visibility của người khoảng 25%, 50% và trên 90%. Giữ mẫu thiếu sáng hoặc che khuất còn nhận ra được, lọc những box chỉ còn vài pixel hoặc một dải mỏng.
