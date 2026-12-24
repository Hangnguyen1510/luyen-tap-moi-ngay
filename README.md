# Luyện Tập Mỗi Ngày

Trang web một tệp (`index.html`) để hai bé (lớp 5 và lớp 2) làm bài luyện mỗi ngày: 15 câu, có đồng hồ cho từng câu, gợi ý khi hết giờ và tự chấm điểm. Chạy hoàn toàn trên trình duyệt, không cần máy chủ.

## 1. Mục tiêu

- Mỗi ngày mỗi bé làm 15 câu: 5 Toán tư duy, 5 Tiếng Việt, 5 Tiếng Anh.
- Nội dung nâng cao hơn chương trình ở trường (ví dụ toán tư duy logic).
- Có tính thời gian cho từng câu. Quá thời gian mà chưa làm được thì hiện gợi ý để bé có hướng nghĩ tiếp.
- Làm xong tự chấm điểm, cho xem lời giải.
- Phụ huynh đưa link cho bé mở bằng điện thoại hoặc máy tính bảng, không cần đăng nhập.

## 2. Người dùng

| Người dùng | Nhu cầu |
|---|---|
| Bé lớp 5 | Đề nâng cao: toán logic, tổng - hiệu, bài toán đố, câu ghép, hiện tại hoàn thành, câu điều kiện, bị động |
| Bé lớp 2 | Đề đơn giản, chủ yếu trắc nghiệm để ít phải gõ |
| Phụ huynh | Duyệt đề, thêm đề, xem điểm và tiến bộ |

Mỗi lớp có bộ đề riêng và lịch sử riêng, chọn bằng hai nút "Lớp 5" / "Lớp 2" ở đầu trang.

## 3. Yêu cầu chức năng

### 3.1 Bộ đề
- Mỗi lớp có 5 bộ đề, mỗi bộ gồm 15 câu (5 `toan`, 5 `viet`, 5 `anh`). Bộ đề đầu tiên của ngày = (số ngày kể từ 1/1/1970) chia 5 lấy dư. Mỗi lượt làm xong, lượt sau tự chuyển sang bộ chưa làm trong ngày (không lặp lại bộ cũ); khi đã làm hết 5 bộ thì quay lại bộ làm sớm nhất. Phụ huynh vẫn chọn được bộ khác trong ô "Chọn bộ đề".
- Thứ tự làm bài: Toán, rồi Tiếng Việt, rồi Tiếng Anh.
- Dạng câu hỏi: trắc nghiệm (các lựa chọn được xáo thứ tự mỗi lần) hoặc điền một số (chấp nhận dấu phẩy hoặc dấu chấm thập phân).

### 3.2 Đồng hồ và gợi ý
| Lớp | Toán tư duy | Tiếng Việt | Tiếng Anh |
|---|---|---|---|
| 5 | 120 giây | 60 giây | 45 giây |
| 2 | 90 giây | 60 giây | 45 giây |

- Mỗi câu đếm ngược theo thời gian trên. Còn 10 giây thì đổi màu cảnh báo.
- Hết giờ: tự hiện **gợi ý 1**. Sau thêm 30 giây: tự hiện **gợi ý 2**. Bé vẫn làm tiếp được, không bị khóa câu.
- Bé có thể bấm "Xin gợi ý" sớm; mỗi lần bấm mở một tầng gợi ý.
- Nút "Chưa làm được, xem lời giải" để bỏ qua câu và xem đáp án.
- Gợi ý 1 chỉ dẫn hướng nghĩ, gợi ý 2 cụ thể hơn, cả hai đều không nêu đáp án cuối.

### 3.3 Chấm điểm
- Đúng khi chưa xem gợi ý: **2 điểm**.
- Đúng sau khi đã xem gợi ý: **1 điểm**.
- Sai hoặc bỏ qua: **0 điểm**.
- Tối đa 30 điểm mỗi ngày (10 điểm mỗi môn).
- Sau mỗi câu: báo đúng/sai kèm lời giải. Sai thì hiện thêm đáp án đúng.

### 3.4 Màn kết quả
- Tổng điểm /30 kèm lời nhận xét ngắn theo mức điểm.
- Điểm từng môn dạng thanh ngang.
- Danh sách các câu cần xem lại: câu sai, câu bỏ qua, câu đúng nhờ gợi ý (kèm câu trả lời của bé, đáp án và lời giải).

### 3.5 Lịch sử
- Lưu điểm theo ngày và theo lớp trong `localStorage` của trình duyệt (khóa `luyen-tap-moi-ngay-v1`).
- Trang chủ hiển thị biểu đồ 7 ngày gần nhất và số ngày luyện liên tiếp.
- Nếu trình duyệt không cho lưu, trang vẫn chạy và báo rằng lịch sử sẽ mất khi đóng trang.
- Điểm không đồng bộ giữa các thiết bị; mỗi bé nên dùng thiết bị của mình.

### 3.6 Câu nghe (Tiếng Anh)
- Mỗi bộ đề có 2 trong 5 câu Tiếng Anh là câu nghe (tổng vẫn 15 câu, 30 điểm).
- Bài nghe được đọc bằng giọng tiếng Anh có sẵn của trình duyệt (Web Speech API), tự phát khi vào câu; có nút "Nghe" và "Nghe chậm", nghe lại không giới hạn.
- Nội dung bài nghe được ẩn khi làm bài; chỉ hiện trong phần giải thích sau khi trả lời, kèm bản dịch tiếng Việt.
- Câu nghe được cộng thêm 15 giây so với thời gian Tiếng Anh thông thường.
- Nếu thiết bị không hỗ trợ phát âm, trang hiện nội dung để phụ huynh đọc to cho bé.
- Khi thêm đề: dùng tham số thứ 7 của `Q(...)` là nội dung bài đọc, ví dụ `Q(đề, lựa_chọn, đáp_án, gợi_ý_1, gợi_ý_2, lời_giải, "bài đọc tiếng Anh")`. Viết số bằng chữ (six fifteen) để giọng đọc đúng.

## 4. Yêu cầu phi chức năng

- Một tệp `index.html` duy nhất, không cần build. Phông chữ Baloo 2 và Be Vietnam Pro nạp từ Google Fonts, có phông dự phòng (Segoe UI, system-ui).
- Hiển thị tốt ở khổ điện thoại (khoảng 400 px), không cuộn ngang, nút bấm cao tối thiểu 44 px.
- Có giao diện sáng và tối theo cài đặt thiết bị.
- Tôn trọng `prefers-reduced-motion`.
- Không thu thập dữ liệu cá nhân, không gọi dịch vụ bên ngoài ngoài phông chữ.

## 5. Định dạng dữ liệu đề

Dữ liệu nằm trong khối `GRADES` ở đầu thẻ `<script>`, giữa hai dòng chú thích `//DATA-START` và `//DATA-END`.

```js
Q(đề, lựa_chọn_hoặc_null, đáp_án, gợi_ý_1, gợi_ý_2, lời_giải)
```

- Trắc nghiệm: `lựa_chọn` là mảng chuỗi, `đáp_án` là **một chuỗi trùng khớp hoàn toàn** với một lựa chọn.
- Điền số: `lựa_chọn = null`, `đáp_án` là mảng số chấp nhận được, ví dụ `[14.4]`.

```js
const GRADES = {
  "5": { label: "Lớp 5", times: {toan: 120, viet: 60, anh: 45},
         sets: [ { toan:[Q(...)×5], viet:[Q(...)×5], anh:[Q(...)×5] }, /* ×5 bộ */ ] },
  "2": { label: "Lớp 2", times: {toan: 90, viet: 60, anh: 45}, sets: [ /* ×5 bộ */ ] }
};
```

Quy tắc khi thêm đề:
- Mỗi bộ đúng 5 + 5 + 5 câu.
- Mọi đáp án trắc nghiệm phải nằm trong danh sách lựa chọn, các lựa chọn không trùng nhau.
- Tính lại đáp án các câu toán bằng cách độc lập trước khi đưa lên.
- Gợi ý và lời giải viết bằng tiếng Việt, dễ hiểu theo độ tuổi.

## 6. Triển khai

GitHub Pages: tạo repo công khai, tải `index.html` lên, vào Settings > Pages > Deploy from a branch, chọn nhánh `main` và thư mục `/(root)`. Cập nhật đề bằng cách tải `index.html` mới đè lên.

## 7. Việc tiếp theo (đề xuất, chưa làm)

1. Soạn đủ 30 bộ đề mỗi lớp để không lặp lại trong một tháng.
2. Chế độ phụ huynh: xem điểm theo môn và dạng câu hay sai.
3. Tự sinh đề mới mỗi ngày kèm bước rà soát đáp án của phụ huynh.
4. Thêm dạng câu: sắp xếp thứ tự, nối cặp.
5. Đồng bộ điểm giữa các thiết bị nếu cần (cần thêm nơi lưu dữ liệu).

## 8. Tiêu chí nghiệm thu

- Mở link trên điện thoại: thấy hai nút lớp, bấm "Bắt đầu làm bài" vào được câu 1 trong 1 lần chạm.
- Để hết giờ một câu: gợi ý 1 tự hiện, 30 giây sau gợi ý 2 tự hiện.
- Trả lời đúng sau khi có gợi ý được 1 điểm; đúng không gợi ý được 2 điểm.
- Làm hết 15 câu: màn kết quả hiện tổng điểm /30 và danh sách câu cần xem lại.
- Đóng và mở lại trang: ngày vừa làm vẫn xuất hiện trong biểu đồ 7 ngày.
- Không có lỗi trong console của trình duyệt.

## 7. Cập nhật 06/12/2026

### 7.1 Ngân hàng đề sinh tự động (thay cho 5 bộ đề cố định)
- Mỗi lần bấm "Bắt đầu làm bài" / "Làm thêm đề mới" là một đề mới (5 Toán, 5 Tiếng Việt, 5 Tiếng Anh, trong đó 2 câu Tiếng Anh là câu nghe).
- Câu hỏi được sinh bằng bộ sinh đề (số liệu ngẫu nhiên, đáp án và lời giải tính sẵn) kết hợp câu tĩnh; thiết bị ghi nhớ các câu đã ra (`seen`) để hạn chế lặp.
- **Lớp 5 – Toán** bám 5 chủ đề học kỳ I: Ôn tập và bổ sung (phân số); Số thập phân; Đơn vị đo diện tích; Các phép tính với số thập phân; Hình phẳng, chu vi và diện tích (tam giác, hình thang, hình tròn). Mỗi đề lấy đủ 5 chủ đề.
- **Lớp 5 – Tiếng Việt** bám các dạng bài viết/đọc hiểu: kể chuyện sáng tạo, tả phong cảnh, đoạn văn cảm xúc, giới thiệu nhân vật, báo cáo công việc; kèm từ và câu. Phần viết văn không chấm tự động: kết quả hiển thị một đề viết gợi ý "không chấm điểm".
- **Lớp 2** và **Tiếng Anh**: chương trình chung (chưa có tài liệu của trường) — cần điều chỉnh khi có mục lục/chủ điểm cụ thể.
- Có thể chọn "Trọng tâm ôn tập" để cả 5 câu của một môn tập trung vào một dạng bài.

### 7.2 Tab Sudoku
- Chọn cấp độ khi vào: Rất dễ 4×4, Dễ 6×6, Dễ / Trung bình / Khó / Rất khó 9×9 (khác nhau ở số ô cho sẵn).
- Mỗi ván được sinh mới, luôn có đúng một nghiệm. Có ghi chú, xóa ô, gợi ý, kiểm tra, tô trùng số, đồng hồ, kỷ lục theo cấp độ (chỉ tính ván không dùng gợi ý), tự lưu ván dở (`luyen-tap-sudoku-v1`).

### 7.3 Bộ ôn tập lớp 5, học kỳ I – 100 câu mỗi môn (19/12/2026)
- Thẻ "Bộ ôn tập" trên trang chủ lớp 5: Cả 200 câu / Toán 100 câu / Tiếng Việt 100 câu. Có nút "Dừng bài và xem kết quả" giữa chừng. Điểm lưu riêng (`rev`), không tính vào điểm hằng ngày và chuỗi ngày.
- Toán 100 câu bám bảng tổng hợp: Số thập phân 26; Đơn vị đo diện tích 24; Tính nhẩm – chuyển dấu phẩy 24 (mỗi trường hợp ×/: với 10; 100; 1 000; 0,1; 0,01; 0,001 hai lần); Công thức hình phẳng 26. Số liệu sinh ngẫu nhiên.
- Tiếng Việt 100 câu: từ loại 16; đồng nghĩa 10; đa nghĩa 12; thành ngữ 12; từ Hán Việt "vô" 6; đại từ 16; kết từ và cặp kết từ 14; dấu gạch ngang 8; điệp từ, điệp ngữ 6. Gồm câu soạn sẵn và câu sinh theo mẫu nên mỗi lượt khác nhau.

### 7.4 Bộ ôn tập Tiếng Anh 100 câu – lớp 5 và lớp 2 (20/12/2026)
- Thẻ "Bộ ôn tập Tiếng Anh · 100 câu" trên trang chủ của cả hai lớp: 80 câu từ vựng, ngữ pháp, hỏi đáp (chia đều theo chủ điểm) và 20 câu nghe (chạy bằng giọng đọc của trình duyệt). Không trùng câu trong một lượt; điểm lưu riêng như các bộ ôn tập khác.
- Chưa có chương trình Tiếng Anh của trường nên nội dung dựa trên chủ đề chung: lớp 5 (từ vựng trường học, nghề nghiệp, thì hiện tại đơn, quá khứ đơn, từ để hỏi, giới từ…), lớp 2 (đồ vật, màu sắc, số 1–20, to be, số nhiều, chào hỏi). Cần chỉnh khi có danh sách unit.
- Đã sửa vài câu hiện tại đơn có trật tự từ chưa tự nhiên ("every day" đặt cuối câu, bỏ "his/her").

### 7.5 Đề thi thử Hà Nội – Tiếng Việt lớp 5, HK I (20/12/2026)
- Thẻ "Đề thi thử Hà Nội · Tiếng Việt lớp 5" trên trang chủ lớp 5: bài đọc "Làng mộc Chàng Sơn", 10 câu (trắc nghiệm, Đúng/Sai, nối từ đồng nghĩa, nghĩa gốc – nghĩa chuyển, câu tự luận) và phần Viết (chọn 1 trong 2 đề). Đồng hồ 60 phút (chỉ nhắc, không khóa bài). Bài làm tự lưu, tải lại trang vẫn làm tiếp được.
- Nộp bài: máy chấm 14 ý có đáp án cố định và giải thích từng ý; câu 5, câu 10 và bài viết hiển thị gợi ý bài làm và tiêu chí tự chấm. Đề không công bố thang điểm nên chỉ đếm số ý đúng.
- Nội dung chép từ ảnh đề; đoạn 3 của bài đọc bị che một phần trong ảnh (đánh dấu […]) — cần đối chiếu đề giấy.

### 7.6 Ôn tập theo đề cương lớp 5 – Khoa học, Lịch sử – Địa lí, Công nghệ (21/12/2026)
- Thẻ "Ôn tập theo đề cương học kỳ I" trên trang chủ lớp 5: mỗi môn 50 câu (bốc ngẫu nhiên từ ngân hàng 61 câu Khoa học, 58 câu Lịch sử – Địa lí, 51 câu Công nghệ) và nút "Cả 3 môn (150 câu)". Điểm lưu riêng, không tính vào điểm hằng ngày.
- Nội dung chép và chuyển thành câu hỏi trắc nghiệm / Đúng–Sai / điền từ / nối từ tờ đề cương (đáp án theo phần trả lời trong đề cương, không theo nét bút làm bài của học sinh). Mỗi câu có gợi ý và giải thích.
- Mục "thời kì Pháp thuộc – dựng bia chủ quyền, lập đơn vị hành chính" (đề cương câu 12 môn Sử – Địa) suy ra từ ngữ cảnh, cần giáo viên xác nhận.

### 7.7 Câu trả lời ngắn (tự luận) — Khoa học, Lịch sử – Địa lí, Công nghệ (lớp 5)
- 50 câu mỗi môn (`SHORT`), nút "Sử – Địa tự luận 50 câu", "Công nghệ tự luận 50 câu", "Cả hai môn (100 câu)" trong thẻ đề cương.
- Bé gõ 1–2 câu → hiện đáp án mẫu → bé/phụ huynh tự chấm: Đúng ý (2đ), Đúng một phần (1đ), Chưa đúng (0đ). Dùng gợi ý thì "Đúng ý" còn 1đ.
- Máy chỉ **gợi ý** mức điểm theo nhóm từ khóa (không dấu, so khớp theo từ); câu mở (không có từ khóa) để bé tự đối chiếu.
- Đáp án mẫu bám nội dung đề cương; điểm lưu riêng trong `store.rev`.
- Bổ sung Khoa học tự luận 50 câu và nút "Cả 3 môn tự luận (150 câu)".

### 7.8 Sudoku đề in sẵn
- Mục "Đề in sẵn" trong tab Sudoku (`SDK_PRINTED`): Câu 086 – Level 3 Trung bình (30 số gợi ý, nghiệm duy nhất). Có 2 nút: "Làm từ đầu" và "Tiếp tục phần bé đã viết" (8 ô bé đã điền tay, đều đúng).
- Sửa lỗi: ván đang chơi dở và kỷ lục Sudoku nay được nạp lại khi mở lại trang (`sdkLoad()` trước đây chưa được gọi).
- Đề in thứ hai (`c2`, 25 số gợi ý, nghiệm duy nhất; 3 ô viết tay của bé đều đúng). Trang chủ hiển thị mọi đề trong `SDK_PRINTED`.
- Liên kết mở thẳng đề: `…/luyen-tap-moi-ngay/?sudoku=c2` (hoặc `?sudoku=c086`); nếu đang có ván dở cùng đề thì chơi tiếp.
- Gợi ý Sudoku nay có 2 kiểu để chọn: "🧭 Cách làm tiếp" (chỉ ra bước suy luận kế tiếp – ô duy nhất, số duy nhất trong hàng/cột/khối, bộ đôi – tô ô đích màu xanh, không điền số) và "🔢 Cho biết số" (điền luôn ô). Cả hai đều tính là 1 lần dùng gợi ý; nếu đang có ô sai thì yêu cầu sửa trước.

### 7.9 Ôn thi HKI lớp 2 (Toán 50 + Tiếng Việt 50)
- Thẻ "Ôn thi học kỳ I · Lớp 2" (chỉ hiện ở lớp 2): Toán 50 câu, Tiếng Việt 50 câu, hoặc cả hai (100 câu). Điểm lưu riêng trong `store.rev`.
- Toán (sinh ngẫu nhiên, đề mới mỗi lần): cộng/trừ qua 10 (4+4), cộng/trừ có nhớ trong 100 (5+5), tìm x (5), nhiều hơn/ít hơn (4), thêm/bớt (3), số và so sánh (3), đơn vị đo (3), đường gấp khúc (3), **xem đồng hồ (6)**, **xem lịch (5)**.
- Tiếng Việt (55 câu, mỗi lần bốc 50): chính tả, từ chỉ sự vật/hoạt động/đặc điểm, từ trái nghĩa/cùng nghĩa, câu và dấu câu, đọc hiểu 2 đoạn. Nội dung theo chương trình lớp 2 phổ thông (chưa có đề cương riêng của lớp).
