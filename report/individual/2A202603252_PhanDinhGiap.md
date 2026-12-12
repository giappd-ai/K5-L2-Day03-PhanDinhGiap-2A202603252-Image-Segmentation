# Báo cáo thực hành Day 3 — điền trực tiếp trong fork của bạn

**Cách dùng:** Thay mọi dấu `…` bằng bài làm thật của bạn trước khi nộp link fork trên [LMS](https://aithucchien.vinuni.edu.vn). Giữ nguyên bốn mục và bảng để coach đọc nhanh. Viết ngắn, cụ thể theo ảnh/vùng; không cần thuật ngữ chuyên sâu. Ví dụ trong [hướng dẫn mẫu](../../reports/REPORT_TEMPLATE.md) chỉ giúp hiểu cách điền, không phải câu trả lời để chép lại.

- Mã học viên theo lớp: 2A202603252
- Ngày / CVAT local: 27/11/2026 · [CVAT local 2.83.0](http://localhost:8080/)
- Công cụ đã dùng: CVAT local 
Mã học viên là mã lớp cấp; không cần ghi họ tên trong report nếu kênh [LMS](https://aithucchien.vinuni.edu.vn) đã nhận diện bạn. Chỉ ghi công cụ thật sự đã dùng; không có SAM vẫn làm bài bình thường.

## 1. Bài đã nộp

Ghi tên ZIP đúng như file trong `submissions/` và số ảnh đã vẽ, Save. Chưa làm hoặc export lỗi thì ghi `chưa có`, không tạo ZIP rỗng. Cột điểm là điểm tối đa của task, **không phải điểm tự chấm**.

| Task | File ZIP đúng tên | Hoàn thành mấy ảnh | Điểm tối đa (coach chấm sau) |
| --- | --- | ---: | ---: |
| easy_semantic | `easy_semantic.zip` (Segmentation mask 1.1) | 3 / 3 | 20 |
| medium_instance | `medium_instance.zip` (COCO 1.0, 82 mask) | 3 / 3 | 32 |
| hard_panoptic | `hard_panoptic.zip` (COCO 1.0, 69 mask: stuff + things) | 2 / 2 | 30 |
| cp1_holes | `cp1_holes.zip` (COCO 1.0, 6 mask) | 1 / 1 | 3 |
| cp2_slice | `cp2_slice.zip` (COCO 1.0, 14 mask) | 1 / 1 | 3 |
| cp5_occlusion | `cp5_occlusion.zip` (COCO 1.0, 44 mask) | 1 / 1 | 3 |
| cp3_thin | `cp3_thin.zip` (Segmentation mask 1.1) | 1 / 1 | 3 |
| cp4_curb | `cp4_curb.zip` (Segmentation mask 1.1) | 1 / 1 | 3 |
| cp6_coverage | `cp6_coverage.zip` (Segmentation mask 1.1) | 1 / 1 | 3 |
| **Tổng tối đa** | | | **100** |

Nếu export lỗi, ghi task, dữ liệu đã Save đến đâu và lỗi đã báo coach.

Không có lỗi export. 

## 2. Một quyết định trước khi dùng gợi ý

Chọn object đầu tiên bạn tự vẽ ở `medium_instance`, trước khi xem bất kỳ đề xuất tự động nào cho object đó. Ghi ảnh/vị trí đủ để tìm lại; “quy tắc biên” là lý do bạn chọn hoặc dừng mask ở ranh đó.

- Ảnh, vị trí và object Medium đầu tiên tự vẽ: xe bán tải, 000000181542, hộp (270, 115)–(467, 244).
- Class và quy tắc tôi dùng để chọn biên: quyết định gán nhãn chính áp cho mọi mask vật là **lấp lỗ bên trong mask** (`binary_fill_holes`): kính xe, khe giữa nan bánh xe, khoảng hở trong khung xe đều thuộc vật, theo quy tắc cp1 "kính/khe nằm trong mask vật". Mask chỉ được cắt trong hộp phát hiện cộng thêm 2 px, để SAM không tràn sang nền. Phần nhìn thấy bị vật khác che thành nhiều mảnh rời vẫn giữ trong cùng một mask, theo quy tắc cp5. Chỉ bỏ các mảnh vụn nhỏ hơn 5 % mảnh lớn nhất.
- Nếu dùng gợi ý sau đó: gợi ý nhìn chung bám đúng biên vật. Gợi ý sai ở hai chỗ chính, đều đã sửa (chi tiết ở mục 3):
  - `cp1_holes`: chiếc mô tô bị tách thành 2 object.
  - `hard_panoptic` 000000350023: sót một đèn tín hiệu.
- Với vùng (semantic/stuff), tôi quyết định **không ép mọi pixel vào 5 class**. Ví dụ đồi cỏ khô ở `easy_semantic` 7ee6d192, tường và rào: cả ba thuộc terrain/wall/fence, các lớp này không có trong `classes.json`, nên để trống thay vì gán bừa vào vegetation hay building.

## 3. Một lỗi tôi tìm thấy và sửa

Chọn một lỗi **có thật** trong bài. Nếu công cụ lỗi khiến bạn chưa sửa được, ghi rõ đã thử gì và cần coach hỗ trợ gì; không ghi “đã sửa” khi chưa sửa.

- Task/ảnh/vùng: `cp1_holes` / 000000144300.jpg / chiếc mô tô Honda đỏ-trắng chiếm gần cả ảnh.
- Lỗi thuộc loại: **gộp-tách**. Một vật bị tách thành hai object `motorcycle`.
- Bằng chứng tôi nhìn thấy: trên ảnh xem trước có 2 mask motorcycle. Mask thứ nhất là nửa trước, hộp (46, 68)–(346, 358). Mask thứ hai là nửa sau, hộp (290, 125)–(586, 369). Hai mask chồng nhau 1 369 px ở giữa xe. Khe giữa nan bánh trước cũng chưa được phủ.
- Quy tắc và hành động sửa: áp quy tắc một vật một mask. Tôi gộp hai hộp thành một hộp bao cả xe, cắt lại bằng SAM, rồi lấp lỗ để khe bánh xe nằm trong mask (quy tắc cp1). Kết quả còn **1** object motorcycle.
- Cùng ảnh, tôi bổ sung chiếc van tải màu xanh đậm phía sau, hộp (300, 55)–(497, 172), là `truck`. Van nhìn thấy rõ nhưng bộ phát hiện bỏ sót.
- Các lỗi khác đã sửa:
  - `hard_panoptic` 000000350023: thêm đèn tín hiệu treo trên cần đèn bên trái, hộp (220, 389)–(237, 428). Model chỉ cho 0,15 nên bị lọc mất.
  - Cũng ảnh đó: bỏ một mask `person` trùng với người lái mô tô.
  - `hard_panoptic` 000000460147: 3 ô tô trên xe chở (2 tầng trên, 1 tầng dưới) lúc đầu nằm chung trong mask `truck`. Đã tách mỗi chiếc thành một `car` riêng (gộp-tách, quy tắc từng thing một instance), import và export lại.
  - `cp6_coverage`: xe và người ở xa (taxi vàng, xe đỗ dưới mái hiên) lúc đầu để trống. Đã phủ thêm `car`/`person` bằng mask SAM.
- Sau sửa đã Save và export lại chưa? **Rồi.** Mask đã sửa được import vào task `cp1_holes_ai`, export lại COCO 1.0. `inspect_submissions.py` báo `[OK]`, 6 annotation.

Chưa có điểm. Ground truth chưa được phát cho tôi, nên chưa chạy scorer so với reference. Scorecard ba tier tối đa **82**, không phải điểm cuối trên 100. Không tự ghi PASS/top 3/bonus; người phụ trách xác nhận theo tiêu chí lớp. Không đưa file ground truth vào fork.

## 4. Ba ca chưa chắc hoặc đã cân nhắc

Mỗi ca là một **vùng cụ thể** khiến bạn phải cân nhắc hai cách hiểu. Ghi dấu hiệu nhìn thấy hoặc quy tắc đã dùng, rồi nêu quyết định hoặc câu hỏi cho coach. Không cần ba lỗi; ca đã quyết định được cũng hợp lệ.

| Ảnh/vị trí | Hai cách hiểu có thể | Quy tắc/chứng cứ | Quyết định hoặc câu hỏi cho coach |
| --- | --- | --- | --- |
| `cp1_holes` 000000144300, nhà xe caravan góc trên trái (0, 0)–(291, 258) | (a) `truck`; (b) không thuộc class nào vì caravan/rơ-moóc không có trong 6 class | Bộ phát hiện gán `truck` (0,61). Caravan là phương tiện kéo theo, gần nghĩa nhất với truck. | Giữ là `truck`. Câu hỏi cho coach: caravan có được tính là truck không, hay nên bỏ? |
| `hard_panoptic` 000000460147, xe chở ô tô giữa đường (≈ 320–440, 185–370) | (a) cả xe là một `truck`; (b) `truck` cho thân xe chở, cộng mỗi ô tô trên sàn là một `car` riêng | Các ô tô trên sàn nhìn thấy rõ, đếm được. Quy tắc panoptic là từng thing là một instance. | Giữ cả hai: 1 `truck` cho xe chở, mỗi ô tô nhìn thấy là 1 `car`. Mask nhỏ hơn (car) đè lên truck ở chỗ chồng nhau. |
| `cp4_curb` 7d83710e, vùng sau hàng rào bên phải (bãi đỗ trước xe SUV trắng) | (a) `road` vì xe chạy/đỗ được; (b) `sidewalk` vì nằm sau bó vỉa, cùng mặt bê tông | Ranh theo chức năng và bó vỉa: đây là bãi đỗ riêng, không phải lòng đường hay vỉa hè đi bộ. | Để trống vì không có class parking. Phần vỉa hè trước hàng rào gán `sidewalk`, lòng đường bên trái gán `road`. |
