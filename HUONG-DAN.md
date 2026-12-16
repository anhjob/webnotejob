# web_note_job – hướng dẫn nhanh

Tác giả: Vũ Nguyễn Hoàng Anh · 11/2026 · ver 1.0

## Cấu trúc tệp (đặt chung một thư mục)
- `index.html` – giao diện
- `style.css` – kiểu dáng, giao diện màu
- `app.js` – toàn bộ chức năng
- `bootstrap-css.js` – CSS Bootstrap (dùng cho nút Bootstrap)

Cả 4 tệp phải cùng phiên bản. Nếu thấy khung báo đỏ "lệch phiên bản", hãy chép đè đủ 4 tệp rồi bấm Ctrl+F5.

## Chạy offline
Giải nén, mở `index.html` bằng Chrome/Edge/Safari. Không cần Internet, không cần máy chủ.
Dữ liệu lưu trong trình duyệt (localStorage) trên chính máy đó; dùng 🛠 Công cụ → ⬇ Sao lưu để xuất JSON định kỳ,
hoặc ⚙ Cấu hình → chọn file lưu trữ mặc định.

## Chạy online (GitHub Pages)
1. Tạo repository, chép 4 tệp vào thư mục gốc, commit và push.
2. Settings → Pages → Branch `main` / thư mục `/ (root)` → Save.
3. Mở `https://<tên-tài-khoản>.github.io/<tên-repo>/`.
Mỗi trình duyệt/thiết bị có kho dữ liệu riêng; chuyển dữ liệu giữa các máy bằng Sao lưu → Nhập.

## Chức năng chính
- Cột trái: ＋ tạo ghi chú, 🛠 Công cụ (Chọn để xóa, Thùng rác, Sao lưu, Nhập, Nhật ký), ⚙ Cấu hình, 🎨 Giao diện (16 theme), ℹ Giới thiệu; tìm kiếm, lọc chủ đề.
- Soạn thảo: soạn bằng mã HTML; nút nổi Aa (kéo thả được; hoặc kéo bằng thanh ⠿ trên bảng; Alt+mũi tên; nhấp đúp để về góc cũ) mở nhóm nút thẻ (H1, H2, B, I, bảng, ảnh…), 🎨 Nền, 🕒 Ngày (lịch chọn ngày hoàn thành).
- Ô Mã HTML: phím **Tab** chèn 3 dấu cách (bôi đen thì thay đoạn bôi đen; Ctrl+Z hoàn tác được). Muốn rời khỏi ô bằng bàn phím: **Shift+Tab**.
- Danh sách ghi chú bên trái: mỗi ghi chú có nút ▲ ▼ (44×28 px) để chuyển lên/xuống trong nhóm chủ đề; thứ tự được giữ và đưa vào sao lưu.
- Nút 💾 Lưu (cạnh nhóm Xuất): mờ khi không có thay đổi, sáng khi có thay đổi chưa lưu; Ctrl+S cũng lưu.
- Tab 🏷 Quản lý chủ đề (bên phải Lịch làm việc): tạo, ✏ sửa tên, ẩn/hiện, 🗑 xóa chủ đề.
- Ô soạn thảo tô nền các thẻ HTML (<...>) và chú thích.
- Tab 📅 Lịch làm việc hiện số việc chưa xong sắp đến hạn; số ngày đặt ở ⚙ Cấu hình (mặc định 3).
- ⚙ Cấu hình → "Nút trong popup định dạng": ẩn/hiện nút, tự định nghĩa nút (HTML/Bootstrap), Xuất/Nhập JSON.
- 🛠 Công cụ → **Sao lưu**: một tệp JSON chứa toàn bộ dữ liệu. **Nhập / phục hồi**: *Phục hồi* (thay thế toàn bộ) hoặc *Gộp ghi chú*. Tệp sao lưu kiểu cũ vẫn nhập được.
- Xem trước: nút nổi 📑 Mục lục (kéo thả được, nhấp đúp để về mép phải); xuất .html / PDF.
- Tab 📅 Lịch làm việc: bảng công việc (No., Nội dung, Ngày hoàn thành, Đã hoàn thành, Ghi chú, Ngày ghi chú), sắp xếp theo cột, bấm Nội dung để đến đoạn trong ghi chú.
- Thùng rác (khôi phục/xóa vĩnh viễn), Nhật ký theo tuần, popup kéo/đổi cỡ/phóng to, hỗ trợ Apple Pencil.

## Giới hạn
Đã bỏ chức năng Markdown. Tên dự án: web_note_job; khóa dữ liệu trình duyệt vẫn là `ghichu-html.*`.
Sao lưu KHÔNG gồm "file lưu trữ mặc định" (quyền truy cập file gắn với máy/trình duyệt).
Nút ▲ ▼ chỉ di chuyển trong cùng một nhóm chủ đề.
Chỉ kiểm thử bằng Chromium giả lập; Safari/iPad chưa được thử trên thiết bị thật.

## Bàn phím ảo ⌨
- Nút tròn ⌨ nổi trên màn hình (mặc định góc trái dưới). Kéo để di chuyển (vị trí được nhớ), nhấp đúp để đưa về mặc định, Alt+mũi tên để nhích (giữ Shift nhích xa hơn).
- Bấm ⌨ để mở/đóng bàn phím (Esc cũng đóng). Bàn phím gõ vào ô đang được chọn (ô soạn thảo, tiêu đề, ô tìm kiếm…). Nếu chưa chọn ô nào, mặc định gõ vào ô soạn thảo.
- Ba lớp phím: ABC (⇧ một lần, bấm đúp ⇧ để khóa chữ hoa), Tiếng Việt (chữ có dấu gõ trực tiếp, không cần Telex), 123 / HTML (ký hiệu và mẫu thẻ như <p></p>, <div class="">; con trỏ tự đặt vào trong thẻ).
- ⇥ Tab chèn 3 dấu cách; ◀ ▲ ▼ ▶ Home End di chuyển con trỏ; ⌫ giữ để xóa liên tục.
- "🚫 BP hệ thống" (thử nghiệm): đặt inputmode="none" để thiết bị cảm ứng không bật bàn phím hệ thống khi chạm vào ô nhập. Có thể không có tác dụng trên một số trình duyệt/thiết bị.

## Nút nổi 🅱 Bootstrap
- Nhóm "Bootstrap" không còn nằm trong bảng Aa mà là nút tròn 🅱 riêng, mặc định ngay bên trái nút Aa.
- Kéo để di chuyển (vị trí được nhớ), nhấp đúp để về chỗ cũ, Alt+mũi tên để nhích (giữ Shift nhích xa hơn).
- Bấm 🅱 để mở menu chèn thành phần Bootstrap; menu tự canh để không tràn màn hình. Esc hoặc bấm ra ngoài để đóng.

## Đồng bộ vị trí Mã HTML ↔ Xem trước
- Nút "🔗 Đồng bộ vị trí" cạnh tiêu đề "Xem trước" (bật mặc định, trạng thái được nhớ).
- Mã HTML → Xem trước: di chuyển con trỏ (phím mũi tên, bấm chuột, gõ chữ) thì Xem trước tự cuộn tới phần tử tương ứng và viền nét đứt phần tử đó.
- Xem trước → Mã HTML: bấm vào một đoạn trong Xem trước thì con trỏ bên Mã HTML nhảy tới đúng đoạn đó (bấm vào chữ thì tới đúng chỗ chữ; nếu không khớp thì chọn thẻ mở của phần tử) và khung mã tự cuộn tới.
- Giới hạn: ghép theo thứ tự thẻ nên có thể lệch khi mã có thẻ lồng sai chuẩn; bấm vào chữ có ký tự đặc biệt (&nbsp;, &amp;…) chỉ nhảy tới thẻ chứa nó; thẻ script/style/form không hiển thị nên không có vị trí tương ứng.

## Lịch làm việc: đổi độ rộng cột và sửa cột Ghi chú
- Kéo thanh dọc ở mép phải tiêu đề mỗi cột (No., Nội dung, Ngày hoàn thành, Đã hoàn thành, Ghi chú) để đổi độ rộng; nhấp đúp thanh đó để về mặc định; hoặc bấm vào thanh rồi dùng mũi tên trái/phải (giữ Shift nhích 40px). Độ rộng được nhớ. Cột "Ngày ghi chú" tự giãn phần còn lại. Bảng quá rộng thì cuộn ngang.
- Cột Ghi chú: bấm nút ✏ để sửa Tên ghi chú và Chủ đề ngay tại ô. Enter hoặc "✔ Lưu" để lưu, Esc hoặc "✕ Hủy" để bỏ. Thay đổi được ghi thẳng vào ghi chú (nên các công việc khác của cùng ghi chú, danh sách bên trái và tab Quản lý chủ đề cũng đổi theo).

## Lịch làm việc: ghi chú ngắn cho từng công việc và xóa nhiều công việc
- Cột Ghi chú: bên dưới tên ghi chú và chủ đề có ô ghi chú ngắn của riêng từng công việc. Bấm "＋ ghi chú ngắn" (hoặc bấm vào ghi chú đã có, hoặc nút ✏) để sửa. Trong ô này **Enter = xuống dòng**; Ctrl+Enter hoặc "✔ Lưu" để lưu; Esc hoặc "✕ Hủy" để bỏ. Để trống rồi lưu = xóa ghi chú ngắn. Tối đa 1000 ký tự.
- Ghi chú ngắn được lưu trong chính ghi chú (thuộc tính data-note của đoạn <span class="task">), nên đi cùng ghi chú khi Sao lưu / Nhập và tệp lưu trữ.
- Cột đầu tiên là ô chọn; ô trên tiêu đề chọn / bỏ chọn tất cả. Nút "🗑 Xóa đã chọn (n)" bỏ các công việc đã chọn khỏi Lịch làm việc: chữ trong ghi chú được giữ lại, chỉ bỏ ngày hạn, trạng thái hoàn thành và ghi chú ngắn. Có hộp xác nhận; không hoàn tác được nên nên Sao lưu JSON trước nếu cần.

## Lịch làm việc: cột Ngày ghi chú
- Hiển thị ngày tạo ghi chú theo đồng hồ hệ thống của máy đang dùng, định dạng dd/mm/yyyy (di chuột vào ô để xem cả giờ). Ngày tạo được ghi một lần khi tạo ghi chú và không đổi khi sửa.
- Ghi chú cũ thiếu ngày tạo: lấy từ mã ghi chú (mã sinh theo giờ máy lúc tạo); nếu không có thì dùng ngày sửa cuối.

## Lịch làm việc: sửa Ngày ghi chú
- Bấm ✏ cạnh ngày trong cột "Ngày ghi chú", nhập ngày dạng dd/mm/yyyy (ví dụ 05/03/2026; gõ 5/3/2026 cũng được), Enter hoặc ✔ để lưu, Esc hoặc ✕ để hủy.
- Ngày không có thật (31/02), sai dạng, trước năm 1990 hoặc ở tương lai sẽ bị từ chối kèm thông báo.
- Chỉ đổi ngày, giữ nguyên giờ-phút-giây gốc. Ngày tạo là của cả ghi chú nên các công việc cùng ghi chú đều đổi theo.

## Con trỏ nổi bật trong ô Mã HTML (hữu ích khi dùng Apple Pencil trên iPad)
- Ứng dụng tự vẽ một vạch đứng nhấp nháy đúng vị trí đang soạn thảo trong ô Mã HTML và ẩn con trỏ gốc của trình duyệt để không hiện đôi. Vạch sáng liên tục ngay khi bạn gõ/di chuyển rồi mới nhấp nháy tiếp.
- Khi ô soạn thảo chưa được chọn, vạch vẫn hiện mờ (không nhấp nháy) ở vị trí cuối cùng; khi đang bôi đen một đoạn thì vạch ẩn.
- Bật/tắt trong ⚙ Cấu hình → "Con trỏ nổi bật trong ô Mã HTML" (mặc định bật). Tắt thì trả lại con trỏ gốc.
- Giới hạn: hiệu quả trên iPad/Safari chưa được kiểm thử thực tế (chỉ thử trên Chromium). Vạch đo theo cùng phông, lề và cách ngắt dòng của ô; nếu thấy lệch trên thiết bị của bạn, hãy tắt tùy chọn này và báo lại.

## Tô màu chữ các thẻ HTML trong ô Mã HTML
- Tên thẻ (đỏ), tên thuộc tính (xanh dương), giá trị trong dấu ngoặc (xanh lá), dấu < > = / (xám), chú thích <!-- --> (xám nhạt, nền xám) và ký tự đặc biệt như &nbsp; &amp; (vàng nâu) có màu chữ riêng; chữ nội dung giữ màu thường. Nền xanh nhạt của thẻ vẫn như trước.
- Bảng màu tự đổi sáng/tối theo giao diện đang chọn (đã kiểm tra tương phản ≥ 3,5:1 trên cả 16 giao diện).
- Bật/tắt trong ⚙ Cấu hình → "Tô màu chữ các thẻ HTML…" (mặc định bật).
- Ghi chú dài hơn 40.000 ký tự: tự tắt tô màu chữ (chỉ còn tô nền) để gõ không bị chậm.
- Kỹ thuật: lớp chữ màu nằm phía trên ô nhập, chữ thật của ô nhập được làm trong suốt (con trỏ, bôi đen, bàn phím, Apple Pencil vẫn thao tác trên ô nhập như cũ). Nếu trên iPad thấy chữ lệch hoặc khó chịu, tắt tùy chọn này.
- Đã tắt chữ ghép của phông trong ô Mã HTML để "-->" hiện đúng là 3 ký tự thay vì một mũi tên.

## Bàn phím ảo: kích thước cố định và kéo bằng thanh tiêu đề
- Khung bàn phím luôn rộng 640 px, phím giữ nguyên kích thước dù cửa sổ ứng dụng được phóng to hay thu nhỏ (cửa sổ nhỏ hơn khung thì khung bị che một phần; kéo thanh tiêu đề để dời vào).
- Nhấn giữ chuột trái (hoặc chạm giữ / Apple Pencil) trên thanh tiêu đề màu xanh "⌨ Bàn phím ảo" rồi kéo để di chuyển. Vị trí được nhớ và khung luôn chừa lại ít nhất 140 px thanh tiêu đề trong màn hình để kéo lại được.
- Nhấp đúp thanh tiêu đề: về vị trí tự động cạnh nút ⌨. Alt+mũi tên khi thanh tiêu đề đang được chọn (Tab tới) để nhích 10 px (giữ Shift: 40 px).
- Nút ⌨ vẫn kéo riêng được; khi khung đã có vị trí riêng thì khung không đi theo nút nữa.

## Khung Bootstrap: kích thước cố định, kéo bằng thanh tiêu đề

- Bấm nút 🅱 để mở khung Bootstrap. Khung luôn rộng 470 px (cao tối đa 600 px, dài hơn thì cuộn trong khung), không đổi khi phóng to hay thu nhỏ cửa sổ.
- Nhấn giữ chuột trái (hoặc ngón tay/Apple Pencil) trên thanh tiêu đề xanh "🅱 Bootstrap" rồi kéo để di chuyển. Vị trí được nhớ cho lần mở sau.
- Nhấp đúp thanh tiêu đề: khung về vị trí tự động cạnh nút 🅱. Tab tới thanh tiêu đề rồi Alt+mũi tên để nhích 10 px (giữ Shift: 40 px). Nút ✕ hoặc Esc để đóng.
- Khung luôn chừa ít nhất 140 px thanh tiêu đề trong màn hình, nên không bị kéo mất.
- Cửa sổ hẹp hơn 470 px thì khung bị che một phần; kéo thanh tiêu đề để dời vào.
- Phóng to bằng Ctrl +/− của trình duyệt vẫn làm khung to lên theo cả trang.

## Khung 📑 Mục lục: kích thước cố định, kéo bằng thanh tiêu đề

- Bấm nút 📑 Mục lục (tab Xem trước) để mở khung. Khung luôn rộng 340 px, cao tối đa 420 px (mục lục dài thì cuộn trong khung), không đổi khi phóng to hay thu nhỏ cửa sổ.
- Nhấn giữ chuột trái (hoặc ngón tay/Apple Pencil) trên thanh tiêu đề xanh "📑 Mục lục ghi chú" rồi kéo để di chuyển. Vị trí được nhớ cho lần mở sau.
- Nhấp đúp thanh tiêu đề: khung về vị trí tự động cạnh nút Mục lục. Tab tới thanh tiêu đề rồi Alt+mũi tên để nhích 10 px (giữ Shift: 40 px). Nút ✕ hoặc Esc để đóng.
- Khung luôn chừa ít nhất 140 px thanh tiêu đề trong màn hình. Cửa sổ hẹp hơn 340 px thì khung bị che một phần; kéo thanh tiêu đề để dời vào.
- Chưa kéo khung lần nào thì khung đi theo nút Mục lục khi bạn dời nút. Sau khi kéo riêng, khung giữ vị trí của nó.
- Phóng to bằng Ctrl +/− của trình duyệt vẫn làm khung to lên theo cả trang.
