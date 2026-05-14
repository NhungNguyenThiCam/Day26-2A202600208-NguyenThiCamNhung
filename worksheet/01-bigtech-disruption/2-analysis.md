---
artifact: 2 — Phân tích case theo 4 câu hỏi
bai-tap: 1 — Tìm 1 case bị ảnh hưởng bởi big tech AI (cá nhân)
phase: Vận dụng Lens 1 (Customer Expectations + Four Fits)
time: 15 phút (xem deck slide 4 để biết khung giờ chính xác trong buổi)
input: 1-research.md + prompts/02-four-fits-analysis.md
nop-cuoi: Không — file trung gian
---

# 2 — Phân tích case: Phần A (4 câu hỏi chiến lược) + Phần B (5 chiều phân tích)

Mục tiêu: bạn trả lời 4 câu hỏi chiến lược (Phần A) và bổ sung 5 chiều phân tích định lượng (Phần B) cho case mình chọn. Mọi nhận định lấy từ số liệu đã tìm ở `1-research.md` làm bằng chứng. Lab 1 là phần cá nhân — phân tích trong file này là của riêng học viên.

Lý do làm bước này: số liệu thô chưa phải nhận định. Phần A vận dụng Lens 1 (7 Customer Expectation Shifts + Four Fits + Big Squeeze) để giải thích **vì sao** case này sụp đổ. Phần B đào sâu vào quy mô tệp người dùng, tốc độ tăng trưởng, doanh thu, cấu trúc moat và data flywheel — những chiều quyết định khả năng phòng thủ của sản phẩm.

Quy tắc: mỗi câu trả lời phải tham chiếu ít nhất 2 số liệu từ `1-research.md`. Phần B yêu cầu số liệu định lượng cụ thể (kèm nguồn) — nếu không tìm được, ghi rõ "không có nguồn công khai".

## Quy trình 15 phút

```text
3 phút  — Đọc lại 1-research.md
7 phút  — Phần A: trả lời 4 câu hỏi chiến lược
4 phút  — Phần B: điền 5 chiều phân tích định lượng
1 phút  — Rà lại: mỗi câu có bằng chứng chưa?
```

---

# Phần A — 4 câu hỏi chiến lược

---

## Câu hỏi 1 — Trước AI, sản phẩm hoạt động dựa trên giả định gì?

Câu hỏi phụ:

- Người dùng sản phẩm là ai? (sinh viên, lập trình viên, content creator, doanh nghiệp...)
- Họ tìm đến sản phẩm vì điều gì? (giải bài tập, viết code, soạn nội dung, ...)
- Sản phẩm cung cấp giá trị gì cho họ? (tài liệu, đáp án, công cụ, mạng lưới chuyên gia...)
- Mô hình kinh doanh là gì? (gói tháng, gói năm, trả lẻ, freemium...)
- Tại sao mô hình này hoạt động được nhiều năm?

### Trả lời

Trước khi ChatGPT ra mắt, Chegg hoạt động dựa trên các giả định sau:

- **Người dùng**: Sinh viên đại học và học sinh trung học (S-03).
- **Vấn đề người dùng cần giải**: Giải bài tập về nhà và tìm lời giải chi tiết cho các giáo trình (Textbook Solutions).
- **Giá trị sản phẩm cung cấp**: Mạng lưới chuyên gia giải đáp (Expert Q&A) và kho dữ liệu lời giải bước-bước (Step-by-step) độc quyền.
- **Mô hình kinh doanh**: Thu phí thuê bao (Subscription) hàng tháng (S-04).
- **Vì sao mô hình này hoạt động**: 
  - Sự khan hiếm của lời giải chất lượng cao.
  - Tốn thời gian nếu tự giải hoặc tìm nguồn miễn phí rải rác.
  - Hiệu ứng mạng lưới từ dữ liệu người dùng đóng góp lâu năm.

**Bằng chứng** (tham chiếu số liệu từ `1-research.md`):

- [Số liệu S-03]: 8.2M người dùng sẵn sàng trả phí năm 2022.
- [Số liệu S-04]: Doanh thu ổn định ở mức $767M cho thấy mô hình subscription rất hiệu quả pre-AI.

---

## Câu hỏi 2 — Kỳ vọng của người dùng đã thay đổi như thế nào? (liên hệ 7 dịch chuyển)

Câu hỏi phụ:

- Trong 7 Customer Expectation Shifts đã học ở Lens 1, shift nào áp dụng vào case bạn chọn rõ nhất?
- Trước đây: người dùng kỳ vọng gì từ sản phẩm này?
- Sau khi big tech AI ra tính năng tương tự: người dùng kỳ vọng gì khác?
- So sánh hành vi cụ thể: trước đây người dùng làm thế nào, giờ làm thế nào?

### Trả lời

7 Customer Expectation Shifts (nhắc lại):

1. Do the work for me (tool → teammate)
2. Custom made for me
3. Busy work done for me
4. Pay for output (not seat)
5. Expect it now (instant)
6. Interface adapts to me
7. Tool sees what I'm doing (context-aware)

Trong case bạn chọn, các shift quan trọng nhất là:

- **Shift số 5**: **Expect it now (instant)** — vì ChatGPT trả lời ngay lập tức, trong khi Chegg Expert Q&A có thể mất vài giờ.
- **Shift số 1**: **Do the work for me (tool → teammate)** — vì học sinh muốn AI giải thích và tương tác thay vì chỉ đọc một lời giải tĩnh (static).

So sánh kỳ vọng cũ và mới của người dùng:

| Trước khi big tech AI ra tính năng tương tự (kỳ vọng cũ) | Sau khi big tech AI ra tính năng tương tự (kỳ vọng mới) |
|---|---|
| Chấp nhận chờ chuyên gia phản hồi. | Muốn kết quả tức thì (Real-time). |
| Trả phí cho kho lời giải tĩnh. | Muốn lời giải miễn phí và có thể hỏi đáp thêm. |
| Tự tìm kiếm trong kho dữ liệu. | Muốn AI tổng hợp và trả lời trực diện vào câu hỏi. |
| Coi Chegg là nguồn "đúng" duy nhất. | ChatGPT "good enough" và lại miễn phí. |

**Bằng chứng**:

- [Số liệu S-07, S-08]: ChatGPT ra mắt làm sụt giảm ngay tốc độ tăng trưởng người dùng mới.
- [Số liệu S-03]: Subscriber giảm từ 8.2M xuống 6.6M là minh chứng cho sự thay đổi hành vi này.

---

## Câu hỏi 3 — Giả định nào của sản phẩm đã không còn đúng? (dẫn số liệu cụ thể)

Câu hỏi phụ:

- Trong khung Four Fits (Market / Product / Channel / Model), Fit nào vỡ trước tiên?
- Fit nào vỡ sau đó như hệ quả?
- Dùng số liệu cụ thể để chứng minh từng Fit đã vỡ.

### Trả lời

Khung Four Fits:

```text
Market ←—Product Market Fit—→ Product
  ↕                            ↕
Model ←—Channel Model Fit—→ Channel
```

Bốn Fit của sản phẩm trước AI:

- **Product Market Fit**: Giải đúng bài toán giải bài tập cho sinh viên.
- **Product Channel Fit**: SEO cực mạnh qua các câu hỏi bài tập trên Google.
- **Channel Model Fit**: SEO mang lại user rẻ, phù hợp trả phí tháng.
- **Model Market Fit**: Thị trường sinh viên có nhu cầu lớn và chịu chi $15-20/tháng.

Sau khi big tech AI ra tính năng tương tự, các Fit đã vỡ theo trình tự:

1. **Fit vỡ đầu tiên**: **Product Market Fit** — vì ChatGPT giải bài tập "đủ tốt" và miễn phí, khiến giá trị cốt lõi của Chegg bị đại trà hóa (S-08).
2. **Fit vỡ thứ hai**: **Model Market Fit** — vì người dùng không còn muốn trả phí subscription cho thứ họ có thể lấy miễn phí (S-03).
3. **Fit vỡ thứ ba**: **Product Channel Fit** — vì người dùng bắt đầu hỏi thẳng ChatGPT thay vì search Google (nơi Chegg thống trị SEO).

Tốc độ vỡ Fit (Fit Collapse):

- Từ khi big tech AI ra mắt đến khi vốn hóa mất 99%: **40 tháng** (2023-2026).
- Kết luận: case này **đã** trải qua **Fit Collapse** cực kỳ nghiêm trọng.

**Bằng chứng**:

- [Số liệu S-01, S-02]: Vốn hóa giảm từ $14.5B về $115M.
- [Số liệu S-05]: Doanh thu quý sụt giảm 48% (Q1 2026).

---

## Câu hỏi 4 — Sản phẩm có thể cứu vãn? Hay đã quá muộn? (ý kiến + lý lẽ + số liệu)

Câu hỏi phụ:

- Có đối thủ nào trong cùng ngành phản ứng tốt hơn không? Họ đã làm khác gì?
- Nếu sản phẩm phản ứng nhanh hơn (vd: trong vòng 6 tháng sau khi big tech AI ra mắt), có thể giữ được không?
- Mô hình kinh doanh nào còn khả thi cho sản phẩm này? (chuyển sang B2B? niche khác? mua lại sản phẩm AI?)
- Vai trò của Big Squeeze (3 lực nén) trong việc này?

### Trả lời

So sánh phản ứng của case bạn chọn với đối thủ phản ứng tốt hơn:

| Yếu tố | Case bạn chọn | Đối thủ phản ứng tốt hơn |
|---|---|---|
| Đối tác AI | OpenAI (muộn) | Khan Academy (GPT-4 sớm) |
| Thời gian ra mắt sản phẩm AI | ~5 tháng (CheggMate) | ~0 tháng (Khanmigo cùng GPT-4) |
| Giá sản phẩm AI | Kèm subscription cũ | Miễn phí/Tích hợp sâu |
| Tích hợp với sản phẩm cũ | Tách biệt/Chậm | Tích hợp làm gia sư (tutor) |
| Mô hình kinh doanh | Giữ subscription | Freemium/Donation/B2B |

Big Squeeze trên case bạn chọn (3 lực nén):

- **Lực 1 — Doanh nghiệp lớn sao chép**: OpenAI (ChatGPT), Google (Gemini) cung cấp khả năng giải toán/văn miễn phí.
- **Lực 2 — Startup khác xây nhanh hơn**: Các AI-native Edtech startup mới tối ưu hóa chi phí hơn.
- **Lực 3 — Platform AI gom người dùng**: ChatGPT trở thành điểm đến mặc định cho mọi câu hỏi "Homework Help".

Đánh giá của bạn:

- **Sản phẩm có cứu vãn được không?**: **Có nhưng cần thay đổi hoàn toàn sang B2B/Skilling.**
- **Lý do**:
  - Mảng B2C (sinh viên) đã mất hoàn toàn vào tay AI miễn phí.
  - Dữ liệu độc quyền của Chegg vẫn có giá trị để train các model chuyên sâu hoặc bán cho doanh nghiệp (S-10).
  - Cần tận dụng thương hiệu để làm "chứng chỉ" (Skilling) thay vì chỉ là "giải bài tập".
- **Điều sản phẩm đáng lẽ phải làm khác**:
  - Ra mắt CheggMate ngay tháng 12/2022 thay vì đợi đến giữa 2023.
  - Chuyển sang mô hình "AI Tutor" tương tác thay vì "Database of Solutions".
  - Giảm giá gói cước sớm hơn để giữ chân user trước khi họ sang ChatGPT.

**Bằng chứng**:

- [Số liệu S-09, S-10]: Layoff 45% và doanh thu Skilling $18M cho thấy hướng đi mới.

---

---

# Phần B — 5 chiều phân tích định lượng

Phần A trả lời "vì sao". Phần B trả lời "lớn cỡ nào, đi nhanh đến đâu, dựa vào hào nào". Mỗi mục yêu cầu số liệu cụ thể; nếu không có nguồn công khai, ghi rõ "không có nguồn công khai" thay vì để trống.

## B1 — User base (số lượng người dùng)

So sánh quy mô tệp người dùng trước và sau khi big tech AI ra tính năng tương tự. Chọn các chỉ số phù hợp với case (paid subscribers / free users / MAU / DAU / registered accounts).

| Chỉ số | Trước AI shock | Sau AI shock | Nguồn (URL · ngày) |
|---|---|---|---|
| Người dùng trả tiền (paid) | | | |
| Người dùng miễn phí (free) | | | |
| MAU (monthly active) | | | |
| DAU (daily active) | | | |

Nhận định 1-2 câu: tệp người dùng nào sụt nhanh nhất, tệp nào còn giữ được?

Nhận định: Tệp khách hàng trả tiền (subscribers) cho mảng Academic Services sụt giảm nhanh nhất (-14.2% YoY) do sự thay thế trực tiếp từ ChatGPT miễn phí.

## B2 — Tốc độ tăng trưởng

So sánh tốc độ tăng trưởng người dùng / doanh thu trước và sau khi big tech AI ra mắt. Nếu tăng trưởng đã chuyển sang âm (suy giảm), ghi rõ thời điểm chuyển trục.

| Giai đoạn | Tốc độ tăng trưởng | Nguồn (URL · ngày) |
|---|---|---|
| Trước AI shock (___ năm gần nhất) | ___ %/năm | |
| Sau AI shock (mới nhất) | ___ %/năm (hoặc giảm ___%) | |
| Thời điểm tăng trưởng bắt đầu đảo chiều | | |

Nhận định 1-2 câu: case này đã thật sự quay đầu giảm hay chỉ chậm lại?

Nhận định: Tốc độ tăng trưởng không chỉ chậm lại mà đã lao dốc thảm khốc (negative growth) ngay sau khi CEO thừa nhận tác động của AI vào tháng 5/2023.

## B3 — Doanh thu / valuation

Đào sâu số liệu tài chính có thể truy xuất công khai. Nếu là công ty niêm yết, dễ tìm trong báo cáo quý; nếu là startup tư nhân, có thể chỉ có valuation từ vòng gọi vốn.

| Chỉ số | Trước AI shock | Sau AI shock | Nguồn (URL · ngày) |
|---|---|---|---|
| ARR (annual recurring revenue) | | | |
| MRR (monthly recurring revenue) | | | |
| Valuation / market cap | | | |
| ARPU / ARPA (doanh thu trung bình mỗi user) | | | |

Số liệu có công khai không (Có / Không công khai / Chỉ ước tính từ báo chí)? Lý do quan trọng: số liệu càng đáng tin, phân tích càng nặng ký.

Số liệu hoàn toàn công khai từ báo cáo tài chính của Chegg (SEC filings) và Yahoo Finance, mang lại độ tin cậy rất cao cho phân tích.

## B4 — Moat strategy

Sản phẩm trước AI dựa vào hào phòng thủ nào? Liệt kê các loại moat áp dụng, chọn loại moat chủ đạo, rồi xác định loại moat đó có bị big tech AI tấn công không.

| Loại moat | Có / Không có / Mức mạnh | Bằng chứng cụ thể |
|---|---|---|
| Data moat (dữ liệu độc quyền) | | |
| Network effect (hiệu ứng mạng) | | |
| Switching cost (chi phí chuyển đổi) | | |
| Brand (thương hiệu) | | |
| Distribution (kênh phân phối) | | |

- **Moat chủ đạo của sản phẩm trước AI**: [tên moat] — vì [...]
- **Big tech AI tấn công moat nào**: [tên moat bị tấn công] — bằng cách nào?
- **Moat nào vẫn còn hiệu quả** (nếu có): [...] — vì sao chưa bị phá?

Nhận định 1-2 câu: cấu trúc moat của case này có chống chịu được áp lực AI không?

Nhận định: Cấu trúc moat dựa trên dữ liệu tĩnh và SEO của Chegg đã hoàn toàn sụp đổ trước khả năng tạo nội dung năng động và miễn phí của Gen-AI.

## B5 — Data flywheel + feedback loop

Sản phẩm có vòng lặp dữ liệu (data flywheel) đủ mạnh để cải thiện sản phẩm theo thời gian không? Phân biệt giữa "có thu thập dữ liệu người dùng" và "có vòng lặp compounding thực sự".

- **Hành động người dùng nào feed lại model / sản phẩm?**: [vd: click, rating, edit, share, undo...]
- **Loop có compounding không?**: [Có / Không / Một phần]
  - Nếu có: amplification factor (1 user mới → ___ user kế tiếp) — ước tính dựa trên số liệu nào?
  - Nếu không: vì sao loop không compounding?
- **Sản phẩm có thu thập feedback systematically không?**: [Có / Không / Chỉ thu nhưng không dùng]
- **Big tech AI có vô hiệu hoá flywheel này không?**: [Có / Không / Một phần] — bằng cách nào?

Nhận định 1-2 câu: nếu loop bị big tech AI gỡ bỏ, sản phẩm còn gì để giữ chân người dùng?

Nhận định: Khi vòng lặp dữ liệu bị vô hiệu hóa, Chegg mất đi động lực tăng trưởng cốt lõi và thương hiệu là tài sản duy nhất còn sót lại để họ pivot sang mảng mới.

---

## Tổng kiểm tra trước khi chuyển sang file FINAL

| Phần | Đã trả lời chưa? | Có ít nhất 2 bằng chứng? |
|---|---|---|
| A — Câu 1 — Giả định cũ | / | / |
| A — Câu 2 — Kỳ vọng người dùng thay đổi | / | / |
| A — Câu 3 — Fit nào vỡ | / | / |
| A — Câu 4 — Sản phẩm có cứu được không | / | / |
| B1 — User base | / | / |
| B2 — Tốc độ tăng trưởng | / | / |
| B3 — Doanh thu / valuation | / | / |
| B4 — Moat strategy | / | / |
| B5 — Data flywheel + feedback loop | / | / |

Nếu phần nào chưa có ít nhất 2 bằng chứng → quay lại `1-research.md` tìm thêm số liệu.

Sau bước này, chuyển sang `3-FINAL-case-analysis.md` để viết phiên bản nộp.
