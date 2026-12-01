# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Phố có nhà gạch đỏ bên trái, nhà trắng bên phải. Xe buýt nằm ngang giữa khung hình (x 224–803), người đi bộ đi giữa hai bánh xe, thấy toàn thân. Mặt đường xám khô, chỉ hơi bóng dưới gầm xe, không thấy hạt mưa nên chưa đạt "mưa 42". Trời xám chì, giống chập tối hơn là đêm. Không có xe nào khác trong khung hình, trong khi kịch bản yêu cầu một xe con phía trước. Bố cục đúng S-01 nhưng thiếu mưa và thiếu giao thông.
- Nhận xét nhãn: Box bus bao cả gương chiếu hậu, box person 42×128 sát người, mask khớp viền. Có 14 instance (11 car, 3 person) bbox `null`, vis 0, là actor ngoài tầm nhìn, cần lọc trước khi train. Không thấy vật nào bị thiếu nhãn.
- Cần cải thiện kịch bản: Tăng `precipitation` lên 70–80 và `precipitation_deposits`/`wetness` lên 60–80 để thấy vệt mưa và vũng nước. Spawn xe con phía trước ở làn đối diện, cách 15–25 m để đúng mô tả "một xe con phía trước".

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Đầu xe buýt cắm vào tường chắn bên phải, cây trên vỉa hè bên trái đâm xuyên qua nóc và thân xe (gốc cây nằm trong lòng xe). Đây là lỗi va chạm khi spawn, cảnh không thật. Người đi bộ đứng sát bánh trước, nửa người dưới chồng lên bánh xe. Có vệt nước phản chiếu đèn đường, đây là một trong số ít ảnh thấy dấu hiệu mưa.
- Nhận xét nhãn: Bus vis 0.94 vì tán cây phủ lên, nhưng cây xuyên xe là lỗi hình học nên con số này không đáng tin. Box person 48×145 sát người. 39 instance `null` (29 car, 10 person) cần lọc. Nên loại cả ảnh khỏi tập train vì cảnh vật lý sai.
- Cần cải thiện kịch bản: Kiểm tra va chạm giữa bounding box xe buýt với static mesh (tường, cây) trước khi chụp, nếu chạm thì dời xe 2–3 m hoặc chọn spawn point khác. Không dùng spawn point sát tường chắn.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Ngã tư có đèn tín hiệu và nhiều cột đèn, xe buýt nằm ngang giữa đường, người đi giữa hai bánh. Có sương nhẹ ở hậu cảnh (đúng sương 12). Mặt đường khô, đồng màu, không có vũng nước hay vệt mưa. Cả ảnh chỉ có 7 actor, không có xe nào khác hiện trong khung, nên mật độ thấp hơn nhiều so với "40 xe, 20 người".
- Nhận xét nhãn: Box bus và person (40×120) sát vật, mask đều. 5 car `null` cần lọc. Không có vật thấy mà thiếu nhãn.
- Cần cải thiện kịch bản: Ngã tư là bối cảnh tốt: nên spawn thêm 3–5 xe chờ đèn ở các nhánh và 2–3 người đứng trên vỉa hè. Bật mưa rõ hơn (precipitation ≥ 70, wetness ≥ 60).

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Thân sau xe buýt đè lên vỉa hè trái, có cây đứng phía trước (che hợp lý). Người đi bộ đứng trên vỉa hè cạnh gốc cây, chồng lên bánh sau, chứ không băng qua đường như S-01 yêu cầu. Xe con đỏ bật đèn ở hậu cảnh bên phải. Có đèn đường, mặt đường hơi ướt.
- Nhận xét nhãn: Bus vis 0.93 do cây che phần đuôi, mask khớp. Person 44×123 đúng nhưng phần thân trên tối, gần lẫn vào bánh xe. Car #16 129×39 sát xe. 34 instance `null` cần lọc.
- Cần cải thiện kịch bản: Ràng buộc vị trí người đi bộ phải nằm trên làn xe chạy (lane type Driving), không spawn trên vỉa hè. Đặt xe buýt hoàn toàn trên mặt đường, cách mép vỉa hè ≥ 0,5 m.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt rất to (x 20–733, cao 316 px), nên khoảng cách có vẻ chỉ ~7 m, gần hơn mức 10–12 m. Bánh trước trèo lên mép vỉa hè lát gạch có chậu hoa. Người đi bộ ở giữa, nhìn rõ. Phía sau đầu xe có một xe màu đỏ đỗ (prop tĩnh) không có nhãn. Đường khô, không thấy mưa.
- Nhận xét nhãn: Box bus và person 46×156 sát vật. Car #4 chỉ là dải 77×5 px với vis 0.012 (phần xe lọt qua gầm xe buýt), nên lọc. Xe đỏ ở ~x 700, y 240 bị thiếu nhãn vì là vật tĩnh của bản đồ, không phải actor. 9 instance `null` cần lọc.
- Cần cải thiện kịch bản: Đo khoảng cách camera–xe buýt khi đặt xe và ép trong khoảng 10–12 m. Dùng `semantic segmentation` của CARLA (tag Vehicles) để gán nhãn cả xe tĩnh, hoặc tránh bản đồ có xe tĩnh.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Khu nhà ở, có nhà trắng mái đỏ bên phải và hàng rào lưới bên trái. Xe buýt ngang đường, người đi gần bánh trước. Mặt đường khô, đèn đường sáng, không thấy hạt mưa. Trời xám, ánh sáng đều như chiều tối, chưa ra "đêm mưa".
- Nhận xét nhãn: Box bus và person 44×138 sát vật. 10 instance `null` cần lọc. Không thấy vật thiếu nhãn.
- Cần cải thiện kịch bản: Giảm cường độ ánh sáng môi trường (sun altitude −15° đến −20°) để thực sự là đêm, bật đèn pha xe ego. Đổi asset người đi bộ, vì ảnh này lại là cùng một người mặc đồ bảo hộ màu be.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Tòa nhà gạch đỏ bên phải, đèn giao thông phía sau. Xe con màu tối (#12) đỗ phía trái trước đuôi xe buýt. Dưới gầm xe buýt lọt ra đèn hậu đỏ của một xe khác phía sau. Người đi bộ đi giữa hai bánh. Đường khô, chỉ có vệt sáng đỏ phản chiếu nhẹ.
- Nhận xét nhãn: Car #12 (vis 0.94) box sát. Car #7 82×18, vis 0.18, chỉ thấy qua gầm xe, nên lọc hoặc đánh `occluded` + bỏ qua khi train. Person 38×119 đúng. 10 instance `null` cần lọc.
- Cần cải thiện kịch bản: Đặt ngưỡng lọc tự động: bỏ đối tượng có visibility < 0.2 hoặc chiều cao box < 20 px. Ảnh này có mật độ xe hợp lý hơn, nên giữ làm mẫu.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Cảnh trong hầm hoặc gầm cầu: xe buýt kẹt giữa trụ bê tông bên trái và tường gạch men bên phải (xuyên vào cả hai). Mặt đường có vũng nước phản chiếu rất rõ dù đang ở trong hầm (mưa không thể làm ướt chỗ có mái che). Người đi bộ đứng ở đuôi xe, chồng lên bánh sau. Đèn huỳnh quang trong hầm làm ảnh sáng, không giống đêm.
- Nhận xét nhãn: Bus vis 0.99 nhưng thực tế xe xuyên tường, mask không phản ánh đúng. Person 49×138 đúng. Car #2 38×9 vis 0.03 nằm sau gầm, nên lọc. 18 instance `null` cần lọc.
- Cần cải thiện kịch bản: Loại spawn point trong hầm hoặc dưới mái che khi cần cảnh mưa. Nếu muốn giữ cảnh hầm thì tắt `wetness` ở vùng có mái che hoặc ghi rõ là cảnh hầm, không gắn nhãn thời tiết mưa.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Dãy nhà trắng có cục nóng điều hòa bên phải, đèn đường phía sau. Xe buýt lớn ngang đường, người đi gần bánh trước. Đường khô, hơi lóa sương nhẹ. Không có xe con nào khác, chỉ có 8 actor trong cả ảnh.
- Nhận xét nhãn: Box bus và person 43×133 sát vật. 6 instance `null` cần lọc. Không thấy thiếu nhãn.
- Cần cải thiện kịch bản: Tăng mật độ xe quanh ego (spawn trong bán kính 50 m thay vì rải đều toàn bản đồ). Bật mưa rõ hơn.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đường cong cạnh bãi cỏ, có nhà gỗ và cây hai bên. Xe buýt nằm ngang trên khúc cua, đầu xe chĩa ra cỏ, trông không giống đậu xe thật. Người đi bộ đứng ngay trước bánh sau. Mặt đường hơi ướt ở đoạn có đèn. Cả cảnh chỉ có 5 actor.
- Nhận xét nhãn: Box bus và person 45×129 sát. Box người nằm trong box xe buýt, nên detector có thể nhầm. Đây là ca chồng lấn tốt, nên giữ. 3 instance `null` cần lọc.
- Cần cải thiện kịch bản: Đặt xe buýt theo hướng của làn (yaw = hướng đường ± 90° chỉ khi ở đoạn thẳng). Tránh khúc cua vì xe nằm ngang trên đường cong không hợp lý.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Bánh trước xe buýt đè lên dải cỏ và mép vỉa hè bên phải, cạnh tường gạch. Người đi giữa xe. Mặt đường khô, vân texture lặp thành ô vuông rõ. Cả ảnh chỉ có 3 actor (bus, người, 1 xe ẩn), quá thưa so với kịch bản.
- Nhận xét nhãn: Box bus và person 38×115 sát. Chỉ 1 instance `null`. Không thấy vật thiếu nhãn.
- Cần cải thiện kịch bản: Tăng số xe và người lên đủ 40/20 thật sự (kiểm tra lại Traffic Manager có spawn đủ không). Đặt xe hoàn toàn trên mặt đường.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Xe buýt rất gần và to (x 46–726, cao 302 px), đuôi xe gần chạm mép trái ảnh. Người đi bộ đứng trước bánh sau, chồng lên bánh. Bên phải có chung cư nhiều tầng, cửa cuốn. Ảnh lóa xám, đường khô, không có mưa hay phản chiếu.
- Nhận xét nhãn: Bus vis 0.98, person 52×146 sát. 34 instance `null` (21 car, 13 person), nhiều actor ở gần mà không vào khung hình nào. Cần lọc.
- Cần cải thiện kịch bản: Giữ khoảng cách 10–12 m (ảnh này gần hơn). Hướng camera hoặc vị trí xe để các xe và người đã spawn nằm trong khung, ví dụ tạo cụm xe đỗ ven đường phía trước.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Đầu xe buýt cắm vào tường đá bên phải, trên tường có đốm sáng tròn rất chói (đèn pha của một xe bị che). Có cột đèn đôi, cây, hàng rào gạch. Người đi phía trước giữa xe. Mặt đường có phản chiếu nhẹ, gần với đêm mưa hơn các ảnh khác.
- Nhận xét nhãn: Car #17 23×29, vis 0.27, ở sau đuôi xe buýt: sát ngưỡng 20 px, giữ với `occluded`. Car #2 80×6 vis 0.03 dưới gầm: lọc. Person 36×113 đúng. 24 instance `null` cần lọc.
- Cần cải thiện kịch bản: Kiểm tra va chạm với tường như ảnh 02. Đốm sáng trên tường là chi tiết thật, nên giữ nhưng tránh để xe đâm vào tường.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Xe buýt ngang đường, xe thể thao đỏ (#14) bật đèn ở bên phải, bị mép ảnh cắt một phần. Có cột đèn bên trái, tường đá phía sau. Người đi phía trước nửa trái xe. Đường khô, ánh sáng đều.
- Nhận xét nhãn: Car #14 179×59 vis 0.97, nhưng xe bị mép ảnh cắt, mà visibility không tính phần bị cắt. Nên thêm cờ `truncated`. Person 48×140 sát. 30 instance `null` cần lọc.
- Cần cải thiện kịch bản: Bổ sung trường `truncation` (phần box ngoài khung ảnh) vào nhãn. Thêm mưa và bật đèn pha để thấy vệt sáng phản chiếu trên đường ướt.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Đầu xe buýt sát hoặc lấn vào tường đá bên phải. Người đi bộ đứng ở đầu xe, ngay cạnh tường, gần như kẹt giữa xe và tường. Mặt đường có vệt ướt nhẹ. Không có xe nào khác dù có 43 actor được ghi trong nhãn.
- Nhận xét nhãn: Box bus và person 38×122 sát. 41 instance `null` cần lọc, đây là ảnh có tỷ lệ actor ẩn cao nhất.
- Cần cải thiện kịch bản: Để khoảng trống ≥ 2 m giữa đầu xe và tường để người đi qua hợp lý. Spawn actor gần camera thay vì khắp Town03.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Có thêm người thứ hai (#7, nữ, áo xanh) đứng trên vỉa hè bên phải, không bị che. Người chính đứng sát bánh trước. Đầu xe buýt chạm hàng rào cây và ghế đá. Đây là ảnh đa dạng nhất về người đi bộ. Đường khô, đèn đường sáng.
- Nhận xét nhãn: Person #3 48×145 và #7 53×187 đều sát. Bus vis 0.98. 4 instance `null` cần lọc. Không thiếu nhãn.
- Cần cải thiện kịch bản: Giữ ảnh này. Nên tăng tần suất có người phụ và cho họ đi bộ thật (dùng AI controller) thay vì đứng yên.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Người đi bộ ở đuôi xe, chồng lên bánh sau. Phía sau có tường gạch, cây, mái tôn. Mặt đường có vân lặp thành ô vuông và vài vệt sáng, gần như khô. Chỉ có 3 actor trong cảnh.
- Nhận xét nhãn: Box bus vis 0.98 và person 53×148 sát. 1 instance `null`. Không thiếu nhãn.
- Cần cải thiện kịch bản: Đa dạng vị trí người: hiện người hay ở cạnh bánh xe. Nên thêm ca người vừa bước ra từ đầu xe buýt (thấy 30–60% thân), đó mới là ca nguy hiểm của S-01.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Có mũi tên rẽ trên mặt đường, hàng rào gỗ và cây bên phải. Xe buýt lớn, người đi giữa phía trước. Mặt đường hơi bóng, có vệt phản chiếu đèn. Ánh sáng sáng như chập tối, bầu trời xám.
- Nhận xét nhãn: Box bus và person 52×163 sát. 26 instance `null` cần lọc.
- Cần cải thiện kịch bản: Giảm ánh sáng môi trường, thêm mưa. Đặt thêm xe chờ ở làn rẽ để cảnh hợp lý với mũi tên.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư có hai đèn đỏ, dãy nhà gạch đỏ bên phải. Mặt đường có vũng phản chiếu rõ, gần nhất với "đêm mưa" trong lô. Người đi giữa phía trước xe, nhìn nghiêng nên box hẹp. Không có xe khác dừng đèn đỏ, trông vắng.
- Nhận xét nhãn: Person 27×126 (người nhìn nghiêng) vẫn sát. Bus vis 0.99. 4 car `null` cần lọc.
- Cần cải thiện kịch bản: Spawn xe dừng chờ đèn đỏ ở hai nhánh ngã tư. Giữ mức mưa và wetness như ảnh này cho các frame khác.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Dưới đường trên cao, đầu xe buýt cắm vào trụ bê tông bên phải. Phía sau có nhà phố và tường gạch đỏ. Người đi sát bánh trước. Mặt đường khô, hơi lóa.
- Nhận xét nhãn: Box bus và person 41×128 sát. Do xe xuyên trụ nên vis 0.99 không đúng thực tế. 14 instance `null` cần lọc.
- Cần cải thiện kịch bản: Kiểm tra va chạm với trụ cầu. Nếu muốn giữ bối cảnh gầm cầu, đặt xe ở giữa hai trụ.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Xe con đen (#4) bật đèn pha ở sau đuôi xe buýt bên trái, bị che một nửa, có vẻ đang chờ đi. Người đi bộ ở phía trái trước bánh sau. Hậu cảnh là đường trên cao và nhà cũ. Đường có vệt sáng đèn pha, hơi ướt.
- Nhận xét nhãn: Car #4 129×77 vis 0.58: giữ, gắn `occluded`. Car #2 6×2 vis 0.001: lọc vì quá nhỏ. Person 54×154 sát. Bus vis 0.98.
- Cần cải thiện kịch bản: Đây là ca tốt (xe khác bị xe buýt che một phần). Nên tăng các frame kiểu này, ví dụ xe con đi ra từ sau xe buýt.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Trong hầm, trụ bê tông bên trái che đuôi xe buýt (vis 0.86). Người đi gần bánh trước. Đèn huỳnh quang trên trần, mặt đường tối, có vệt nước. Không có mưa vì đang ở trong hầm, nên không đúng S-01.
- Nhận xét nhãn: Mask bus cắt đúng phần bị trụ che. Person 44×137 sát. 19 instance `null` cần lọc.
- Cần cải thiện kịch bản: Không đặt cảnh hầm cho kịch bản mưa. Nếu giữ, hãy tách thành nhóm "hầm/thiếu sáng" riêng.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Dưới đường trên cao, có ghế đá và bụi cây bên trái, cửa kính bên phải. Người đi giữa phía trước xe. Mặt đường bóng có phản chiếu, nhưng ánh sáng vàng rất sáng, không giống đêm. Đầu xe chạm sát mặt tiền nhà.
- Nhận xét nhãn: Box bus vis 0.98 và person 49×153 sát. 1 instance `null`. Không thiếu nhãn.
- Cần cải thiện kịch bản: Giảm cường độ đèn và ánh sáng môi trường. Chừa khoảng trống giữa xe và tòa nhà.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Trong hầm, trụ bê tông che giữa thân xe buýt (vis 0.66, ca che nhiều nhất của bus). Người đi bộ đứng trước trụ nhưng gần như tối đen, chỉ lờ mờ thấy viền người.
- Nhận xét nhãn: Person 53×150 có vis 1.00 về hình học, nhưng trên ảnh gần như không thấy. Visibility không tính ánh sáng. Nên gắn thêm cờ `low_light` hoặc kiểm tra độ sáng trong box. Mask bus tách đúng hai phần quanh trụ.
- Cần cải thiện kịch bản: Ca này hữu ích (người trong bóng tối), nên giữ. Thêm chỉ số độ sáng trung bình trong box vào nhãn để lọc hoặc chia nhóm khó/dễ.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Ảnh tối nhất, gần với đêm nhất. Có vạch qua đường phía trước xe buýt, đây là ảnh duy nhất có zebra. Tuy nhiên người không đi trên vạch mà đi sát đầu xe. Xe đỏ (#6) bật đèn sau đầu xe buýt. Phần dưới thân xe buýt mờ, nhòe. Không thấy mưa.
- Nhận xét nhãn: Car #6 57×36 vis 0.46: giữ với `occluded`. Car #2 3×3 vis 0.002: lọc. Person 33×117 sát. 13 instance `null` cần lọc.
- Cần cải thiện kịch bản: Cho người đi đúng trên vạch qua đường khi có zebra. Giữ mức ánh sáng như ảnh này cho cả lô.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Dưới đường trên cao, đèn vàng sáng. Người đi giữa phía trước xe. Mặt đường có vân lặp ô vuông rõ. Car #4 ở xa phía trái, rất nhỏ. Không có mưa.
- Nhận xét nhãn: Car #4 chỉ 9×4 px: dưới ngưỡng 20 px, nên lọc. Person 48×146 và bus đều sát. 4 instance `null` cần lọc.
- Cần cải thiện kịch bản: Đổi texture mặt đường hoặc bật wetness để che lặp texture. Thêm xe ở khoảng cách 15–30 m để đủ lớn để gán nhãn.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Rất tối. Khối nhà bên trái che đuôi xe buýt (vis 0.80), đầu xe sát tường đá bên phải. Người đi bộ đứng ở đuôi xe, sát mép khối nhà, gần như lẫn vào bóng tối, chỉ thấy chân nhờ đèn rọi. Mặt đường có vệt ướt.
- Nhận xét nhãn: Person 29×131 vis 1.00 nhưng trên ảnh gần như không thấy. Box hẹp hơn bình thường do một phần người bị cạnh khối nhà cắt, cần kiểm tra lại. Mask bus đúng phần bị che. 12 instance `null` cần lọc.
- Cần cải thiện kịch bản: Giữ làm ca khó, gắn cờ thiếu sáng. Dời xe ra khỏi tường và khối nhà để tránh xuyên mô hình.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Có người thứ hai (#29, áo kẻ ca rô) đứng trên vỉa hè phải. Người chính đứng ở đầu xe, quay gần về phía camera. Đầu xe buýt sát góc tòa nhà. Đường khô, có vệt sáng.
- Nhận xét nhãn: Person #3 53×152 và #29 40×92 sát vật. Bus vis 0.98. 35 instance `null` cần lọc.
- Cần cải thiện kịch bản: Tăng số người như ảnh này và cho họ băng qua đường thay vì đứng yên. Đặt thêm người khuất sau xe buýt, ló một phần, để có ca che khuất.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Đầu xe buýt chạm cột đèn giao thông bên phải. Người đi ở bánh sau, lệch trái. Đèn đường sáng, đường khô hoàn toàn. Có thùng rác và hàng cây ở hậu cảnh.
- Nhận xét nhãn: Box bus và person 40×131 sát. 10 instance `null` cần lọc.
- Cần cải thiện kịch bản: Kiểm tra va chạm với cột. Thêm mưa, bật đèn pha xe ego để có lóa sáng.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Đầu xe buýt lấn vào tường đá bên phải, trên tường có đốm sáng tròn rất chói. Người đi ở nửa phải xe. Đường khô, có cột đèn bên trái và cây.
- Nhận xét nhãn: Car #2 81×11 vis 0.09 dưới gầm: lọc. Person 38×117 sát. Bus vis 0.98. 34 instance `null` cần lọc.
- Cần cải thiện kịch bản: Như các ảnh 02, 13, 15: cần kiểm tra va chạm với tường. Spawn xe khác ở làn đối diện để có giao thông thật.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Thời tiết và ánh sáng không đúng "đêm mưa".** Không ảnh nào thấy hạt mưa. Chỉ ~8/30 ảnh có mặt đường ướt rõ (02, 08, 13, 15, 19, 22, 23, 27), còn lại khô và xám. Ánh sáng giống chập tối nhiều mây hơn là đêm (ngoại trừ 25, 27). Ảnh 08, 22, 24 ở trong hầm mà mặt đường vẫn ướt.
  2. **Xe buýt đặt sai vị trí, xuyên vật thể.** Xe luôn cùng một model, cùng hướng (đầu xe bên phải), nhìn nghiêng 90°. Ít nhất 12/30 ảnh xe xuyên tường, trụ, cây, cột hoặc đè lên vỉa hè/cỏ (02, 04, 05, 08, 11, 13, 15, 16, 20, 27, 29, 30). Vài ảnh xe gần hơn 10 m (05, 12).
  3. **Người đi bộ và giao thông thiếu đa dạng.** 30/30 ảnh có cùng một người (nam, đồ bảo hộ màu be, cùng tư thế đi nghiêng), luôn đứng trước xe buýt và vis ≈ 1.0. Chỉ 2 ảnh có người thứ hai (16, 28), và cả hai đều đứng yên trên vỉa hè. Nhãn có tới 1–41 actor ẩn (bbox `null`) mỗi ảnh nhưng xe thấy được chỉ 0–2 chiếc, nên mật độ "40 xe, 20 người" không thể hiện trên ảnh.
  - Về nhãn: box và mask từ mô phỏng sát vật. Cần lọc (a) actor `null`, (b) xe lọt qua gầm vis < 0.2 hoặc box < 20 px (ảnh 05, 07, 08, 13, 21, 25, 26, 30), (c) bổ sung cờ `truncated` (ảnh 14) và `low_light` (ảnh 24, 27) vì visibility chỉ tính che khuất hình học. Xe tĩnh của bản đồ không có nhãn (ảnh 05).
- Tình huống còn thiếu:
  - Người **khuất một phần** sau đầu hoặc đuôi xe buýt (vis 0.3–0.7), đây là ca chính của S-01 nhưng không có ảnh nào.
  - Người đi trên vạch qua đường, trẻ em, người cầm ô, người đi xe máy/xe đạp, nhóm nhiều người.
  - Xe buýt nhìn chéo hoặc từ phía đuôi, xe buýt đang chạy, nhiều loại xe buýt.
  - Lóa đèn pha xe ngược chiều, hạt mưa trên ống kính, vệt nước bắn.
  - Đường đông xe, xe con cắt ngang sau xe buýt.
- Đề xuất kịch bản cho lần chạy sau:
  - Thời tiết: `sun_altitude` −15° đến −20°, `precipitation` 70–90, `precipitation_deposits` 60–80, `wetness` 70–100, `fog_density` 10–25. Bật đèn pha xe ego và đèn xe khác. Bỏ spawn point trong hầm hoặc dưới mái che.
  - Xe buýt: kiểm tra va chạm bounding box với static mesh và vỉa hè trước khi chụp. Đo khoảng cách để ép 10–12 m. Xoay yaw ±30° quanh vuông góc, thêm 2–3 model xe buýt.
  - Người đi bộ: random trong ≥ 10 blueprint `walker.pedestrian.*` (có trẻ em). Đặt vị trí theo vis mục tiêu: 1/3 frame vis 0.3–0.7 (ló ra từ đầu xe buýt), 1/3 người phụ đi thật bằng AI controller, có frame người đi trên zebra.
  - Mật độ: spawn 15–20 xe và 10 người trong bán kính 60 m quanh ego, thay vì rải đều Town03. Đảm bảo mỗi frame có ≥ 2 xe con thấy được.
  - Đa dạng bản đồ: thêm Town05/Town10HD để giảm nền lặp (tường đá, hầm, gầm cầu xuất hiện nhiều lần).
  - Nhãn: tự động lọc vis < 0.2, box < 20 px, actor ngoài khung; thêm trường `truncated`, `occluded` và độ sáng trung bình trong box.
