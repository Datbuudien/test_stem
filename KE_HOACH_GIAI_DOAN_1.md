# Kế hoạch giai đoạn 1: bắn hạt alpha trong nguyên tử vàng

Dự án test_stem, ngày 31/12/2026. Trạng thái: **chờ duyệt, chưa viết code**.

## Cần bạn trả lời

1. Chỉ hiện vùng sát hạt nhân, với tỉ lệ 1 m trong kính = 100 fm? (mục 2.1)
2. Nhãn trong app ghi "làm chậm" thay cho "tăng tốc"? (mục 2.2)
3. Cho thêm ba package XR vào dự án và viết code theo mục 4?

Đồng ý cả ba thì nhắn "duyệt". Muốn đổi chỗ nào thì nhắn số mục và ý muốn đổi.

## 1. Dự án làm gì

Thí nghiệm Rutherford bắn hạt alpha vào lá vàng, cho học sinh Vật lí 12. Chơi trên Quest 3, khoảng 15 phút, chữ tiếng Việt. Nhóm 3 người, mỗi người một kính, cùng phòng, chung Wi-Fi.

Hạt nhân bị giấu. Ba vai phải trao đổi để tìm ra nó, và đổi vai sau mỗi lượt:

- **Người bắn** chỉnh vị trí và năng lượng, không thấy kết quả.
- **Người quan sát** đọc góc lệch trên màn, không biết hạt bắn từ đâu.
- **Người phân tích** ghi số liệu, đoán vị trí, chỉ đạo phát tiếp theo.

Cuối buổi, cả ba thu nhỏ vào nguyên tử, xem lại các đường bay và so với dự đoán theo mô hình Thomson.

Giai đoạn 1 chỉ làm bản một người bắn hạt trong nguyên tử, nhưng tách sẵn dữ liệu phát bắn để sau này gửi qua mạng.

## 2. Hai điểm khác với mô tả ban đầu

### 2.1. Chỉ hiện vùng sát hạt nhân

Nguyên tử vàng rộng gấp khoảng 20.000 lần hạt nhân. Nếu bắn vào cả nguyên tử ở 5 MeV, khoảng 3.000 hạt mới có 1 hạt lệch quá 1°, nên gần như không có gì để đoán.

Đề xuất: 1 m trong kính = 100 fm (1 fm = 10⁻¹⁵ m), tức phóng to 10 nghìn tỉ lần.

- Hạt nhân là quả cầu đường kính 14 cm. Rìa nguyên tử cách đó khoảng 1,4 km.
- Đường bay đúng cả hình dạng lẫn góc.
- Không vẽ electron quanh người chơi. Ở tỉ lệ này, lớp trong cùng cũng cách hạt nhân khoảng 7 m (ước tính theo mô hình Bohr).

Cái giá: phát nào cũng lệch thấy rõ, trong khi ở thí nghiệm thật hầu hết hạt đi thẳng. Để học sinh không hiểu ngược:

- Trong cảnh có bảng ghi rõ đây là vùng đã chọn sẵn: khoảng 700.000 hạt xuyên qua nguyên tử mới có 1 hạt lọt vào lưới ngắm 3 × 3 m này.
- Phần xem lại cuối buổi nên thêm cảnh bắn hàng loạt lên cả nguyên tử.

### 2.2. Làm chậm, không phải tăng tốc

Hạt alpha 5 MeV bay khoảng 15.500 km/s. Ở tỉ lệ trên, phải làm chậm 100 tỉ tỉ lần (10²⁰) thì hạt mới bay qua cảnh 4 m trong 2–3 giây. Chữ "tăng tốc" chỉ hợp với cảnh bắn hàng loạt.

## 3. Trò tìm hạt nhân có chơi được không

Có. Từ góc lệch và năng lượng tính được hạt nhân cách điểm ngắm bao xa, tức một vòng tròn quanh điểm ngắm. Vòng tròn của vài phát cắt nhau ở chỗ hạt nhân.

Kết quả mô phỏng, mỗi dòng 1.000 lượt, hạt nhân giấu ngẫu nhiên, chỉ biết góc lệch:

| Cách bắn | Năng lượng | Góc đọc tới | Chưa tìm ra | Sai số thường gặp |
|---|---|---|---|---|
| 2 phát | 5 MeV | 1° | 88% | 7,6 cm |
| 3 phát xếp tam giác | 5 MeV | 1° | 0% | 2,5 cm |
| 3 phát ngẫu nhiên | 5 MeV | 1° | 7% | 2,2 cm |
| 4 phát ngẫu nhiên | 5 MeV | 1° | 1% | 1,4 cm |
| 3 phát xếp tam giác | 8 MeV | 1° | 0% | 3,7 cm |
| 3 phát xếp tam giác | 5 MeV | 2° | 1% | 4,8 cm |
| 3 phát xếp tam giác | 5 MeV | 5° | 63% | 6,5 cm |

"Chưa tìm ra" nghĩa là các chỗ còn khả năng trải rộng hơn 25 cm. Sai số chỉ tính trên những lượt tìm ra, theo cỡ nhìn thấy trong kính.

Điều này đặt ra mấy yêu cầu cho bản 3 người:

- Màn của người quan sát phải đọc được góc tới 1–2°.
- Màn không được hiện hướng lệch (trái, phải, trên, dưới), vì biết cả hướng thì 1 phát là ra.
- Người phân tích cần bảng đổi góc ra khoảng cách, hoặc một bảng tự vẽ vòng tròn, vì học sinh khó tự tính.
- Năng lượng càng thấp thì góc càng lớn và đoán càng chính xác, nên việc chỉnh năng lượng có ý nghĩa.

## 4. Giai đoạn 1 làm gì

Người chơi đứng yên sau súng, hạt nhân ở trước mặt. Đứng yên cũng giúp 3 người chung phòng sau này không va vào nhau.

1. Chỉ tia tay cầm vào lưới 3 × 3 m để đặt vị trí ngắm.
2. Kéo thanh năng lượng, từ 4 đến 8 MeV.
3. Bấm "Bắn". Hạt bay, chậm lại khi tới gần hạt nhân và để lại đường bay.
4. Bảng số liệu ghi góc lệch và khoảng cách gần nhất.

Cảnh giữ 12 đường bay gần nhất, có nút xóa và 3 chỗ teleport để xem từ các phía.

| Bước | Làm gì | Xong khi |
|---|---|---|
| 1. Nền VR | Thêm XR Interaction Toolkit 3.7.0, OpenXR 1.16.1, XR Management 4.5.4 (cùng bộ với Den_mau); viết menu dựng VR và menu cấu hình Quest | Điều khiển được trong Play Mode bằng bộ giả lập |
| 2. Vật lí và dữ liệu | Tính đường bay, góc lệch và `ShotData`, đặt trong assembly riêng, không dính tới cảnh hay giao diện | Test tự động khớp với số tính độc lập |
| 3. Cảnh nguyên tử | Viết menu dựng sẵn hạt nhân, súng, lưới ngắm, các bảng và nhãn tỉ lệ | Chạy menu 2 lần không sinh đồ thừa |
| 4. Nối và thử | Bấm "Bắn" thì hạt bay, bảng cập nhật | Trên kính: chữ rõ, giữ 72 hình/giây với đủ 12 đường bay |

Đường bay dùng công thức hyperbol chính xác, không mô phỏng từng bước, nên các kính sẽ ra cùng một đường. Đã so hai cách trên 5 trường hợp: góc chênh dưới 0,001°.

Code và asset nằm trong `Assets/_Stem`. Thư mục `Assets/_VR` đang trống, để nguyên.

## 5. Dữ liệu phát bắn

`ShotData` chỉ gồm số thứ tự, vị trí ngắm x, y và năng lượng: 16 byte. Mỗi phát đi qua ba khúc:

1. Bảng điều khiển gửi yêu cầu bắn.
2. `ShotLog` kiểm tra giới hạn, đánh số, lưu lại rồi phát `ShotData` đi.
3. Phần vẽ và bảng số liệu tự tính đường bay từ `ShotData` và vị trí hạt nhân.

Khi làm mạng chỉ thay khúc 2: server kiểm tra rồi ghi vào danh sách đồng bộ, theo mẫu `ScorchMarkRegistry.cs` của Test_3D (`Assets/_Project/Scripts/Weapons`). Kính vào muộn vẫn có đủ các phát cũ để xem lại.

## 6. Chưa làm ở giai đoạn này

Mạng (chưa cài Netcode), 3 vai, giấu hạt nhân, so sánh Thomson, âm thanh, hướng dẫn người mới.

Về phần Thomson sau này: theo mô hình đó hạt lệch tối đa chỉ khoảng 0,02° khi qua một nguyên tử, nên hình so sánh sẽ là các đường gần như thẳng.

## 7. Phần của bạn

- Bấm menu và chạy test trong Unity khi Claude nhắn. Unity đang mở dự án nên Claude không tự chạy được.
- Duyệt chữ kiến thức trên các bảng. Claude mới đọc bài 21 qua trang giải bài tập, chưa đối chiếu với SGK.
- Cho phép trước mỗi lần cài app lên kính.

## 8. Số liệu để tra

Góc lệch theo khoảng ngắm lệch khỏi tâm hạt nhân:

| Ngắm lệch | 4 MeV | 5 MeV | 6 MeV | 8 MeV |
|---|---|---|---|---|
| 0 (thẳng vào tâm) | 180° | 180° | 180° | 180° |
| 0,1 m | 141° | 133° | 124° | 110° |
| 0,2 m | 110° | 97° | 87° | 71° |
| 0,3 m | 87° | 74° | 65° | 51° |
| 0,5 m | 59° | 49° | 42° | 32° |
| 1,0 m | 32° | 26° | 21° | 16° |
| 1,5 m | 21° | 17° | 14° | 11° |
| Gần nhất khi bắn thẳng vào tâm | 57 cm | 46 cm | 38 cm | 28 cm |

Tự kiểm tra bằng máy tính: tan(góc / 2) = 113,8 / (E × b), với E là năng lượng (MeV), b là khoảng ngắm lệch (fm). 1 cm trong kính = 1 fm.

- **Bán kính hạt nhân vàng:** 7 fm, từ công thức R = 1,2 × 10⁻¹⁵ × A^(1/3) m với A = 197 ([trang giải bài 21, Kết nối tri thức](https://loigiaihay.com/giai-vat-li-12-bai-21-trang-91-92-93-ket-noi-tri-thuc-a161818.html)). Hạt chỉ tới gần nhất 28 fm, không chạm hạt nhân, nên chỉ tính lực Coulomb là đủ.
- **Bán kính nguyên tử vàng:** 144 pm ([Wikipedia](https://en.wikipedia.org/wiki/Atomic_radii_of_the_elements_(data_page))).
- **Góc lệch tối đa theo Thomson:** khoảng 0,02° ([Wikipedia](https://en.wikipedia.org/wiki/Rutherford_scattering_experiments)); tự tính ở 5 MeV cũng ra 0,02°.
- **Coi hạt nhân đứng yên:** nếu tính cả giật lùi, góc chỉ đổi khoảng 0,01°.
- Các số còn lại là tự tính từ công thức Coulomb.
