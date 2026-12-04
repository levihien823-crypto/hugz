---
name: asmr-dong-goi-khan
description: "Dùng khi chị gửi ảnh khăn và muốn tạo 5 ảnh tham chiếu nối tiếp (frame) rồi dựng thành 4 scene video Veo3 ASMR đóng gói/ship hàng theo công thức flat-lay top-down đã phân tích từ video viả — mỗi lần gọi skill chị gửi lại 1 ảnh khăn mới."
---

# ASMR Đóng Gói Khăn — 5 Ảnh Tham Chiếu + 4 Scene Video Veo3

Skill này đóng gói công thức video "packing order" ASMR đã phân tích từ 1 video TikTok viral thật (gói 1 chiếc khăn vào hộp, quay flat-lay, không lời thoại). Quy trình gồm **2 giai đoạn bắt buộc**: trước tiên dựng **5 ảnh tham chiếu tĩnh nối tiếp nhau** (ảnh sau sửa tiếp từ ảnh trước, không tạo rời từng ảnh), sau đó mới dùng từng cặp ảnh liền kề làm **Frame Đầu / Frame Cuối** cho 4 scene video Veo3. Cách làm này giữ sản phẩm, bối cảnh và góc máy nhất quán tuyệt đối xuyên suốt video — không để Veo3/AI ảnh tự bịa lại chi tiết mỗi lần generate.

## KÍCH HOẠT

Mỗi lần gọi skill này, cần có **1 ảnh khăn** đính kèm (chụp rõ màu sắc, hoạ tiết, chất liệu, tag/logo nếu có). Nếu chưa có ảnh, hỏi xin ảnh trước khi làm — không tự bịa mô tả khăn.

Lần đầu dùng skill trong phiên làm việc, hỏi thêm 3 việc (chỉ hỏi 1 lần, các lần gọi sau mặc định giữ nguyên trừ khi chị đổi ý):

1.  **Text overlay / tên shop** trên video (mặc định: không overlay, trừ khi chị muốn thêm).

2.  **Màu giấy gói & túi gửi hàng** (mặc định: giấy kraft nâu bọc trong + túi gửi hàng nhựa hồng pastel bên ngoài).

3.  **Kiểu hoàn thiện ngoài cùng** ở Ảnh 5: **buộc nơ ruy băng** hay **bọc túi bóng/túi gửi hàng** (mặc định: túi bóng, đúng bản gốc).

Sau khi có ảnh khăn (+ 3 thông tin trên nếu là lần đầu), làm đủ **Giai đoạn A** rồi mới sang **Giai đoạn B** — không nhảy thẳng sang video khi chưa có đủ 5 ảnh, dù chị có hỏi thẳng "làm video luôn".

## DNA CÔNG THỨC GỐC (đã phân tích từ video tham chiếu)

- **Định dạng**: video dọc 9:16, ASMR unboxing/flat-lay, **không lời thoại, không giọng đọc** — chỉ SFX thật + có thể thêm nhạc lo-fi không lời ở hậu kỳ.

- **Khung hình**: chỉ thấy tay (không mặt, không người), góc máy **top-down/flat-lay nghiêng ~80-85°**, **cố định hoàn toàn** từ ảnh đầu đến ảnh cuối và suốt cả 4 video, không zoom không pan.

- **Bối cảnh cố định**: bàn gỗ màu kem sáng, đèn bàn chao vải xếp ly màu kem đặt góc trên-trái khung hình toả ánh sáng vàng ấm 3000K, phía sau (góc trên-phải, hơi mờ out-focus) là kệ gỗ nhỏ bày phụ kiện thủ công pastel xếp gọn.

- **Nhịp độ**: chậm rãi, động tác tay rõ ràng, "satisfying" — không vội, không cắt cảnh nhanh. Bán hàng gián tiếp, không CTA, không giá.

### Tay — mô tả cố định, PHẢI lặp lại y hệt ở CẢ 5 ẢNH và CẢ 4 VIDEO

Một đôi tay nữ, da sáng mịn, móng tay sơn hồng nhạt, đeo 1 chiếc nhẫn bạc mảnh ở ngón áp út tay trái. Đây là chi tiết dễ lệch nhất giữa các lần generate — phải viết nguyên văn câu này mỗi lần, không được rút gọn.

## GIAI ĐOẠN A — TẠO 5 ẢNH THAM CHIẾU NỐI TIẾP

### Nguyên tắc bắt buộc (quan trọng nhất của cả skill)

- **Ảnh 1** là ảnh duy nhất tạo bằng **text-to-image** từ prompt đầy đủ (bối cảnh chưa có sản phẩm).

- **Ảnh 2, 3, 4, 5 BẮT BUỘC tạo bằng image-editing (I2I)**: đưa chính **ảnh ngay trước nó** làm ảnh gốc vào công cụ sửa ảnh (Gemini 2.5 Flash Image / Nano Banana hoặc tương đương), KHÔNG được generate lại từ đầu bằng text dù prompt có viết giống hệt — generate lại từ text sẽ đổi góc máy/bối cảnh/ánh sáng dù chỉ lệch nhỏ, và đó chính là lỗi gây "lỗi khá nhiều" chị gặp phải ở bản trước.

- Mỗi lệnh sửa ảnh chỉ mô tả **đúng MỘT thay đổi** cần thêm, và luôn kết thúc bằng câu khoá bắt buộc: **"Giữ nguyên 100% bối cảnh, góc máy, ánh sáng, đôi tay và mọi chi tiết khác không được liệt kê ở trên, chỉ thay đổi đúng phần vừa mô tả."**

- Khi sản phẩm xuất hiện lần đầu (Ảnh 2), đính kèm **cả ảnh khăn gốc chị gửi** làm ảnh tham chiếu phụ để công cụ vẽ đúng màu/hoạ tiết/chất liệu/tag — không tự suy diễn thêm chi tiết khăn không có trong ảnh gốc. Từ Ảnh 3 trở đi, sản phẩm đã có sẵn trong ảnh gốc (ảnh ngay trước) nên không cần đính kèm lại ảnh khăn gốc nữa.

- **Kiểm tra bằng mắt cả 5 ảnh trước khi sang Giai đoạn B**: đối chiếu từng ảnh với ảnh ngay trước nó — nếu lệch góc máy / đổi màu nền / đổi tay / sai chi tiết sản phẩm thì sinh lại đúng ảnh đó (cùng ảnh gốc + cùng lệnh sửa) trước khi dùng làm frame cho video — không mang ảnh lỗi sang Giai đoạn B.

### 5 lệnh tạo ảnh

**Ảnh 1 — Trải giấy lót (text-to-image, không có sản phẩm)** Prompt: Ảnh chụp flat-lay từ trên xuống, góc nghiêng khoảng 80 độ, trên bàn gỗ màu kem sáng là một chiếc hộp giấy carton màu nâu kraft đang mở nắp đã được lót một lớp giấy kraft nâu phẳng gọn bên trong đáy và thành hộp, góc trên-trái khung hình có đèn bàn chao vải xếp ly màu kem toả ánh sáng vàng ấm 3000K chiếu chéo xuống hộp, phía sau (góc trên-phải, hơi mờ out-focus nhẹ) là kệ gỗ nhỏ bày các cuộn len màu pastel và vài món đồ len thủ công xếp gọn, một đôi tay nữ da sáng mịn móng sơn hồng nhạt đeo nhẫn bạc mảnh ở ngón áp út tay trái đang đặt yên cạnh hộp vừa vuốt xong mép giấy, ảnh chụp tĩnh, chất lượng cao, không có người/mặt xuất hiện.

**Ảnh 2 — Đặt sản phẩm vào hộp** Ảnh gốc: Ảnh 1 + ảnh khăn gốc chị gửi (dùng làm tham chiếu màu/hoạ tiết/chất liệu/tag). Lệnh sửa: Thêm {mô_tả_khăn đầy đủ đọc từ ảnh khăn} đã gấp gọn đặt ngay ngắn giữa lòng hộp đã lót giấy, hai bàn tay đang đặt nhẹ lên mặt khăn như vừa vuốt phẳng xong. Giữ nguyên 100% bối cảnh, góc máy, ánh sáng, đôi tay và mọi chi tiết khác không được liệt kê ở trên, chỉ thay đổi đúng phần vừa mô tả.

**Ảnh 3 — Gói giấy lót lại + dán tem** Ảnh gốc: Ảnh 2. Lệnh sửa: Giấy kraft đã được gấp kín phủ hoàn toàn bên ngoài khăn theo kiểu phong thư (không còn thấy khăn), bề mặt giấy phẳng gọn, có dán 1 miếng decal tròn nhỏ xinh (cute, nền trắng, hoạ tiết nhỏ) ở chính giữa mặt trên gói giấy, hai bàn tay đang đặt nhẹ cạnh gói như vừa miết xong decal. Giữ nguyên 100% bối cảnh, góc máy, ánh sáng, đôi tay, kích thước và vị trí gói hàng, và mọi chi tiết khác không được liệt kê ở trên, chỉ thay đổi đúng phần vừa mô tả.

**Ảnh 4 — Đóng nắp hộp giấy nguyên vẹn** Ảnh gốc: Ảnh 3. Lệnh sửa: Nắp hộp giấy carton đã được đóng kín hoàn toàn (không còn thấy bên trong), hộp nguyên vẹn phẳng phều nằm yên giữa khung hình đúng vị trí cũ, hai bàn tay đang đặt nhẹ lên nắp hộp như vừa khép xong. Giữ nguyên 100% bối cảnh, góc máy, ánh sáng, đôi tay, và mọi chi tiết khác không được liệt kê ở trên, chỉ thay đổi đúng phần vừa mô tả.

**Ảnh 5 — Hoàn thiện ngoài cùng** Ảnh gốc: Ảnh 4.

- Nếu chọn **túi bóng** (mặc định): Lệnh sửa: Hộp đã đóng kín được bọc gọn bên ngoài bởi 1 chiếc túi gửi hàng nhựa màu hồng pastel đã gấp mép và niêm phong kín, bề mặt túi phẳng không nhăn, hai bàn tay đặt nhẹ hai bên như vừa miết xong đường dán. Giữ nguyên 100% bối cảnh, góc máy, ánh sáng, đôi tay và mọi chi tiết khác không được liệt kê ở trên, chỉ thay đổi đúng phần vừa mô tả.

- Nếu chọn **nơ ruy băng**: Lệnh sửa: Hộp đã đóng kín được buộc 1 dải ruột băng vải pastel bắt chéo quanh hộp, thắt thành nơ nơ gọn đẹp ở chính giữa mặt trên, hai bàn tay đặt nhẹ hai bên như vừa thắt xong nơ. Giữ nguyên 100% bối cảnh, góc máy, ánh sáng, đôi tay và mọi chi tiết khác không được liệt kê ở trên, chỉ thay đổi đúng phần vừa mô tả.

## GIAI ĐOẠN B — 4 SCENE VIDEO (Frame Đầu + Frame Cuối từ 5 ảnh)

Mỗi scene dùng đúng 2 ảnh liền kề làm frame cho Veo3 (chế độ frame-to-frame): Frame Đầu = trạng thái bắt đầu, Frame Cuối = trạng thái kết thúc, video 8 giây lấp đầy hành động chuyển từ Frame Đầu sang Frame Cuối. Mỗi prompt scene **viết đủ tất cả yếu tố, tự đứng độc lập** — không ghi "giống scene trước".

### Scene 1/4 — Frame Đầu: Ảnh 1 (giấy lót, chưa có sản phẩm) → Frame Cuối: Ảnh 2 (đã đặt khăn vào)

**PROMPT:** Video flat-lay top-down cố định ~80 độ, không pan/zoom/rung suốt 8 giây, lens macro cảm giác 50mm, DOF nông, ánh sáng vàng ấm 3000K từ đèn bàn góc trên-trái giữ nguyên từ đầu đến cuối. Từ trạng thái Frame Đầu (hộp đã lót giấy kraft, chưa có sản phẩm), một đôi tay nữ da sáng mịn, móng tay sơn hồng nhạt, đeo 1 chiếc nhẫn bạc mảnh ở ngón áp út tay trái, bụng {mô_tả_khăn} từ ngoài khung hình đưa vào đặt nhẹ nhàng xuống giữa lòng hộp, sau đó hai bàn tay vuốt nhẹ lên bề mặt khăn 2-3 lần để làm phẳng và chỉnh ngay ngắn, kết thúc đúng Frame Cuối (khăn đã nằm gọn giữa hộp, tay đang đặt yên trên khăn). Không có người/mặt xuất hiện, chỉ có tay. Không có chữ overlay nào trên video (trừ khi chị đã chốt có overlay ở bước kích hoạt, khi đó thêm đúng text đã chốt).

**SFX:** 0–2s tiếng khăn đặt nhẹ xuống giấy · 2–5s tiếng tay vuốt bề mặt khăn · 5–8s âm thanh dịu lại khi khăn đã nằm gọn, nhạc lo-fi nhẹ hậu kỳ. **Camera:** Top-down cố định ~80°, không pan/zoom/rung, macro 50mm, DOF nông. **Lighting:** Vàng ấm 3000K từ đèn bàn góc trên-trái, mềm, không đổ bóng gắt, đúng y hệt 2 ảnh frame.

### Scene 2/4 — Frame Đầu: Ảnh 2 (khăn trong hộp) → Frame Cuối: Ảnh 3 (giấy gói lại + tem)

**PROMPT:** Video flat-lay top-down cố định ~80 độ, không pan/zoom/rung suốt 8 giây, lens macro cảm giác 50mm, DOF nông, ánh sáng vàng ấm 3000K từ đèn bàn góc trên-trái giữ nguyên từ đầu đến cuối. Từ trạng thái Frame Đầu ({mô_tả_khăn} nằm gọn giữa hộp đã lót giấy), một đôi tay nữ da sáng mịn, móng tay sơn hồng nhạt, đeo 1 chiếc nhẫn bạc mảnh ở ngón áp út tay trái, lần lượt gấp 4 mép giấy kraft vào trong kiểu phong thư phủ kín khăn (trái → phải → trên gấp tam giác → dưới gấp lên), mỗi nếp miết thẳng dứt khoát, sau đó một tay cầm decal tròn nhỏ từ ngoài khung hình đưa vào dán lên chính giữa mặt trên gói hàng, ngón tay miết nhẹ cho decal dính chắc, kết thúc đúng Frame Cuối (gói giấy kraft đã kín hoàn toàn, decal đã dán xong). Không có người/mặt xuất hiện, chỉ có tay. Không có chữ overlay nào trên video (trừ khi chị đã chốt có overlay).

**SFX:** 0–2s tiếng giấy kraft sột soạt khi gấp mép đầu tiên · 2–5s tiếng gấp các mép còn lại, giấy lạo xạo nhẹ · 5–8s tiếng bóc và ấn decal dán xuống. **Camera:** Top-down cố định ~80°, không pan/zoom/rung, macro 50mm, DOF nông. **Lighting:** Vàng ấm 3000K từ đèn bàn góc trên-trái, mềm, không đổ bóng gắt, đúng y hệt 2 ảnh frame.

### Scene 3/4 — Frame Đầu: Ảnh 3 (gói giấy + tem) → Frame Cuối: Ảnh 4 (nắp hộp đã đóng)

**PROMPT:** Video flat-lay top-down cố định ~80 độ, không pan/zoom/rung suốt 8 giây, lens macro cảm giác 50mm, DOF nông, ánh sáng vàng ấm 3000K từ đèn bàn góc trên-trái giữ nguyên từ đầu đến cuối. Từ trạng thái Frame Đầu (gói giấy kraft đã kín có decal nằm giữa lòng hộp mở nắp), một đôi tay nữ da sáng mịn, móng tay sơn hồng nhạt, đeo 1 chiếc nhẫn bạc mảnh ở ngón áp út tay trái, đẹy hai cánh nắp hộp carton đóng lại từ hai bên vào giữa, dùng lòng bàn tay ấn nhẹ để nắp khớp kín, kết thúc đúng Frame Cuối (nắp hộp đã đóng kín hoàn toàn, không còn thấy bên trong, tay đặt yên trên nắp). Không có người/mặt xuất hiện, chỉ có tay. Không có chữ overlay nào trên video (trừ khi chị đã chốt có overlay).

**SFX:** 0–2s tiếng tay chạm vào cánh nắp hộp · 2–5s tiếng carton kắt khi hai cánh nắp gập vào nhau · 5–8s tiếng ấn nhẹ cuối cùng, khoảng lặng ngắn khi hộp đã kín. **Camera:** Top-down cố định ~80°, không pan/zoom/rung, macro 50mm, DOF nông. **Lighting:** Vàng ấm 3000K từ đèn bàn góc trên-trái, mềm, không đổ bóng gắt, đúng y hệt 2 ảnh frame.

### Scene 4/4 — Frame Đầu: Ảnh 4 (hộp đã đóng) → Frame Cuối: Ảnh 5 (hoàn thiện ngoài cùng)

**PROMPT (bản túi bóng — mặc định):** Video flat-lay top-down cố định ~80 độ, không pan/zoom/rung suốt 8 giây, lens macro cảm giác 50mm, DOF nông, ánh sáng vàng ấm 3000K từ đèn bàn góc trên-trái giữ nguyên từ đầu đến cuối. Từ trạng thái Frame Đầu (hộp carton đã đóng kín nằm trên một túi gửi hàng nhựa hồng pastel trải sẵn), một đôi tay nữ da sáng mịn, móng tay sơn hồng nhạt, đeo 1 chiếc nhẫn bạc mảnh ở ngón áp út tay trái, gấp lần lượt 2 mép bên của túi nhựa vào giữa ôm trọn hộp, vuốt phẳng nếp nhăn, rồi gấp mép có keo dán xuống và ấn miết dọc đường dán niêm phong kín, kết thúc đúng Frame Cuối (gói hàng vuông vắn, túi hồng pastel đã niêm phong hoàn chỉnh). Không có người/mặt xuất hiện, chỉ có tay. Không có chữ overlay nào trên video (trừ khi chị đã chốt có overlay).

**PROMPT (bản nơ ruột băng — dùng khi chị chọn nơ):** Video flat-lay top-down cố định ~80 độ, không pan/zoom/rung suốt 8 giây, lens macro cảm giác 50mm, DOF nông, ánh sáng vàng ấm 3000K từ đèn bàn góc trên-trái giữ nguyên từ đầu đến cuối. Từ trạng thái Frame Đầu (hộp carton đã đóng kín nằm giữa khung hình), một đôi tay nữ da sáng mịn, móng tay sơn hồng nhạt, đeo 1 chiếc nhẫn bạc mảnh ở ngón áp út tay trái, kéo một dải ruột băng vải pastel vòng chéo qua hộp theo 2 hướng, thắt nút và bẻ thành chiếc nơ gọn đẹp ở chính giữa mặt trên hộp, hai tay chỉnh lại hai cánh nơ cho cân, kết thúc đúng Frame Cuối (hộp đã buộc nơ hoàn chỉnh, cân đối). Không có người/mặt xuất hiện, chỉ có tay. Không có chữ overlay nào trên video (trừ khi chị đã chốt có overlay).

**SFX (túi bóng):** 0–2s tiếng túi nhựa sột soạt giòn khi gấp mép · 2–5s tiếng vuốt phẳng bề mặt túi · 5–8s tiếng ấn miết niêm phong, khoảng lặng ngắn kết thúc. **SFX (nơ):** 0–2s tiếng vải ruột băng kéo qua hộp · 2–5s tiếng thắt nút · 5–8s tiếng chỉnh cánh nơ, khoảng lặng ngắn kết thúc. **Camera:** Top-down cố định ~80°, không pan/zoom/rung, macro 50mm, DOF nông. **Lighting:** Vàng ấm 3000K từ đèn bàn góc trên-trái, mềm, không đổ bóng gắt, đúng y hệt 2 ảnh frame.

## GHI CHÚ QUAN TRỌNG

- **Không được bỏ qua Giai đoạn A**: dù chị có hỏi thẳng "làm video luôn", vẫn phải tạo đủ 5 ảnh tham chiếu trước — đây là lý do trực tiếp sửa lỗi sản phẩm/góc máy bị lệch chị gặp ở bản trước.

- **Chuỗi I2I không được đứt quãng**: nếu một ảnh trong chuỗi bị lỗi phải sinh lại, luôn dùng lại đúng ảnh gốc trước nó (không dùng ảnh text-to-image mới) để không phá vỡ tính nối tiếp.

- **Tay và bối cảnh phải nhất quán tuyệt đối** giữa 5 ảnh và 4 video — vì đây là những lần generate riêng biệt, luôn viết lại y hệt mỗi lần.

- **Đổi màu giấy gói / túi gửi hàng / kiểu hoàn thiện**: thay trực tiếp trong tất cả lệnh ảnh liên quan — không đổi lệch giữa các ảnh/scene.

- **Text overlay**: nếu công cụ render chữ sai dấu/font (lỗi phổ biến của AI ảnh/video với chữ nhỏ), thêm chữ ở hậu kỳ bằng CapCut/Premiere thay vì để AI tự vẽ chữ trong khung hình.

- **Ghép 4 video**: thử yêu cầu thẳng công cụ (Google Flow/Veo3) nối liền 4 clip trong 1 lần trước (câu lệnh rõ: "nối 4 cảnh theo đúng thứ tự Scene 1→2→3→4") — chỉ khi không làm được mới tải từng clip rồi ghép ffmpeg/ShinSuLab theo đúng thứ tự.

- Format **ASMR không lời, không CTA, không giá** — không thêm thoại bán hàng vào prompt dù có bị hỏi.

- Nếu khăn dùng cho dòng sản phẩm DrKam, rà chữ overlay (nếu có) qua bộ từ cấm quảng cáo y tế trước khi đăng.

## CHECKLIST TRƯỚC KHI GIAO KẾT QUẢ

- Đã tạo đủ 5 ảnh, ảnh 2-5 đều sinh bằng I2I từ ảnh ngay trước, không tạo rời

  Đã nhìn bằng mắt cả 5 ảnh, đối chiếu từng đôi một — không lệch góc máy/bối cảnh/tay/chi tiết sản phẩm

  Ảnh 2 có dùng ảnh khăn gốc chị gửi làm tham chiếu, không tự bịa chi tiết

  Cả 4 scene video đều ghi rõ Frame Đầu/Frame Cuối đúng cặp ảnh liền kề

  Cả 4 prompt video tự đứng độc lập, không viết tắt "giống scene trước"

  Mô tả đôi tay giống hệt nhau ở cả 5 ảnh và 4 scene

  Màu giấy gói/túi gửi hàng/kiểu hoàn thiện nhất quán xuyên suốt

  Không có lời thoại/giọng đọc/CTA lọt vào prompt ảnh hoặc video
