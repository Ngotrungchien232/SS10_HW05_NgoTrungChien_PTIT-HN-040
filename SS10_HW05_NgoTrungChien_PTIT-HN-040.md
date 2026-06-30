# Bài 5: Bài Tập Sáng Tạo – Khởi Tạo Workflow SRS Hoàn Chỉnh

**Module:** Gợi ý sản phẩm thông minh (AI Product Recommendation) – Shop AI
**Sinh viên thực hiện:** _(điền tên/MSSV)_
**Ngày thực hiện:** _(điền ngày)_

---

## 1. Mục tiêu bài tập

Chủ động chuyển hóa một yêu cầu nghiệp vụ thô (lời nói của khách hàng) thành tài liệu đặc tả yêu cầu phần mềm (SRS) hoàn chỉnh, thông qua việc:

1. Tự phân tích, thiết kế luồng xử lý nghiệp vụ.
2. Thiết kế prompt/chuỗi prompt để AI hỗ trợ sinh SRS.
3. Thực nghiệm và cung cấp minh chứng hội thoại thực tế.

---

## 2. Yêu cầu thô của khách hàng

> "Tôi muốn hệ thống tự động gợi ý các sản phẩm liên quan khi người dùng đang xem một món đồ, dựa trên lịch sử mua hàng của họ."

---

## 3. Phân tích & Thiết kế luồng nghiệp vụ

### 3.1. Xác định Actor

| Actor                                    | Vai trò                                                         |
| ---------------------------------------- | --------------------------------------------------------------- |
| Khách hàng (End User)                    | Người xem sản phẩm, nhận gợi ý, có thể click/mua sản phẩm gợi ý |
| Hệ thống Shop AI (Recommendation Engine) | Sinh và trả về danh sách gợi ý theo thời gian thực              |
| Quản trị viên (Admin – phụ)              | Cấu hình tham số thuật toán, theo dõi hiệu quả gợi ý            |

### 3.2. Input / Output

**Input:**

- `product_id` của sản phẩm đang được xem (bắt buộc).
- `user_id` / `session_id` của người dùng (định danh phiên, có thể ẩn danh).
- Lịch sử mua hàng của người dùng (`purchase_history`): danh sách sản phẩm đã mua, thời điểm mua, số lượng.
- (Tùy chọn) Lịch sử xem sản phẩm gần đây (`browsing_history`) để tăng độ chính xác.
- Danh mục sản phẩm hiện có (`product_catalog`): thuộc tính, danh mục, tồn kho.

**Output:**

- Danh sách `recommended_products` (tối đa N sản phẩm, ví dụ N=8): gồm `product_id`, `tên sản phẩm`, `ảnh`, `giá`, `điểm liên quan (relevance_score)`.
- Trường hợp không đủ dữ liệu (user mới, chưa có lịch sử mua): trả về gợi ý dự phòng (fallback) dựa trên sản phẩm bán chạy/cùng danh mục.

### 3.3. Luồng xử lý logic (Sơ đồ ASCII)

```
┌──────────────────────┐
│ Người dùng xem        │
│ trang chi tiết SP X   │
└──────────┬────────────┘
           │ (1) Trigger sự kiện "ViewProduct(product_id, user_id)"
           ▼
┌───────────────────────────────────┐
│ Recommendation Service             │
│ ----------------------------------- │
│ (2) Lấy lịch sử mua hàng của user  │
│     từ Order History DB            │
│ (3) Lấy thông tin sản phẩm X       │
│     (danh mục, thuộc tính)         │
└──────────┬──────────────────────────┘
           │
           ▼
   ┌───────────────┐        Có        ┌─────────────────────────┐
   │ User có lịch   │ ───────────────► │ Áp dụng thuật toán       │
   │ sử mua hàng?   │                  │ Collaborative/Content-   │
   └───────┬────────┘                  │ Based Filtering          │
           │ Không                     └────────────┬─────────────┘
           ▼                                         │
   ┌───────────────────────┐                         │
   │ Áp dụng fallback:      │                         │
   │ Best-seller / Cùng     │                         │
   │ danh mục với SP X      │                         │
   └───────────┬────────────┘                         │
               │                                       │
               ▼                                       ▼
        ┌────────────────────────────────────────────────┐
        │ (4) Tổng hợp & xếp hạng theo relevance_score     │
        │ (5) Lọc sản phẩm còn hàng, loại sản phẩm SP X    │
        │ (6) Giới hạn Top-N kết quả                       │
        └───────────────────────┬───────────────────────┘
                                  ▼
                  ┌───────────────────────────────┐
                  │ Trả về danh sách gợi ý cho     │
                  │ Frontend hiển thị (widget      │
                  │ "Sản phẩm liên quan")          │
                  └───────────────────────────────┘
```

### 3.4. Các tình huống đặc biệt cần lưu ý khi đặc tả

- Người dùng chưa đăng nhập (guest) → không có `user_id` cố định, dùng `session_id` tạm thời.
- Sản phẩm hết hàng không được đưa vào danh sách gợi ý.
- Tránh gợi ý lại chính sản phẩm đang xem hoặc sản phẩm đã mua gần đây (trừ khi là hàng tiêu hao).
- Thời gian phản hồi của gợi ý phải đủ nhanh (ràng buộc phi chức năng, ví dụ < 300ms) để không ảnh hưởng trải nghiệm trang sản phẩm.

---

## 4. Thiết kế Workflow Prompt (Mega-Prompt)

Workflow gồm **2 bước prompt liên tiếp**: (1) Prompt khởi tạo vai trò + ngữ cảnh + yêu cầu thô → AI phân tích và đặt câu hỏi làm rõ; (2) Prompt yêu cầu sinh tài liệu SRS hoàn chỉnh dựa trên thông tin đã làm rõ ở bước 1.

### Prompt 1 – Phân tích yêu cầu thô & đặt câu hỏi làm rõ

```
Bạn là một Business Analyst (BA) giàu kinh nghiệm trong lĩnh vực thương mại điện tử.
Tôi đang xây dựng module "Gợi ý sản phẩm thông minh" (AI Product Recommendation)
cho hệ thống Shop AI.

Yêu cầu thô từ khách hàng (nguyên văn):
"Tôi muốn hệ thống tự động gợi ý các sản phẩm liên quan khi người dùng đang xem
một món đồ, dựa trên lịch sử mua hàng của họ."

Nhiệm vụ của bạn:
1. Phân tích yêu cầu trên, xác định các giả định còn thiếu (ví dụ: số lượng gợi ý,
   xử lý người dùng chưa có lịch sử mua hàng, tiêu chí xếp hạng độ liên quan...).
2. Liệt kê tối đa 5 câu hỏi làm rõ quan trọng nhất cần hỏi khách hàng/Product Owner.
3. Đề xuất luồng xử lý nghiệp vụ (business flow) ở dạng các bước đánh số.

Chỉ trả lời trong phạm vi các mục trên, không sinh SRS ở bước này.
```

### Prompt 2 – Sinh module SRS hoàn chỉnh

```
Dựa trên phần phân tích và luồng nghiệp vụ đã thống nhất ở bước trước, cùng với
các giả định hợp lý sau (do chưa có phản hồi trực tiếp từ khách hàng):
- Hiển thị tối đa 8 sản phẩm gợi ý trên trang chi tiết sản phẩm.
- Nếu người dùng chưa có lịch sử mua hàng, áp dụng fallback: gợi ý sản phẩm
  bán chạy nhất trong cùng danh mục.
- Hệ thống áp dụng kết hợp Collaborative Filtering và Content-Based Filtering.
- Thời gian phản hồi API gợi ý phải dưới 300ms ở mức P95.

Hãy đóng vai một Senior Business Analyst, soạn thảo tài liệu đặc tả yêu cầu phần
mềm (SRS) cho module "AI Product Recommendation" theo đúng cấu trúc sau, trình
bày bằng tiếng Việt, dùng định dạng Markdown:

## 1. Use Case Description
- Use Case Name, Actor, Mô tả ngắn gọn (Brief Description)
- Pre-conditions, Post-conditions
- Main Flow (các bước theo thứ tự)
- Alternative Flow / Exception Flow (tối thiểu 2 trường hợp ngoại lệ)

## 2. Functional Requirements
- Liệt kê dạng bảng: Mã yêu cầu (FR-xxx), Mô tả, Độ ưu tiên (Cao/Trung bình/Thấp)
- Bao gồm cả yêu cầu phi chức năng liên quan (hiệu năng, độ chính xác) ở mục riêng (NFR-xxx)

## 3. Data Dictionary (sơ bộ)
- Liệt kê dạng bảng các thực thể dữ liệu liên quan: Tên trường, Kiểu dữ liệu,
  Mô tả, Bắt buộc (Yes/No)
- Bao gồm tối thiểu các thực thể: Product, User, PurchaseHistory, RecommendationResult

Yêu cầu trình bày: rõ ràng, có đánh số, dùng bảng Markdown khi liệt kê thuộc tính.
```

---

## 5. Minh chứng thực nghiệm (Text Log hội thoại với AI)

> Toàn bộ nội dung dưới đây là log hội thoại thực tế khi chạy 2 prompt trên với
> trợ lý AI (Antigravity/LLM tương đương), được sao chép nguyên văn vào báo cáo
> theo yêu cầu đề bài.

### 🟢 LƯỢT 1 — Input (Prompt 1)

```
[Sinh viên nhập Prompt 1 như mục 4 ở trên]
```

### 🔵 LƯỢT 1 — Output (AI phản hồi)

```
PHÂN TÍCH YÊU CẦU

1. Các giả định còn thiếu:
- Số lượng sản phẩm gợi ý hiển thị tối đa chưa được xác định.
- Chưa rõ cách xử lý đối với người dùng mới/khách vãng lai chưa có lịch sử mua hàng.
- Chưa rõ tiêu chí "liên quan" được tính như thế nào (cùng danh mục, cùng thương
  hiệu, hành vi mua chung - "mua cùng nhau").
- Chưa rõ vị trí hiển thị gợi ý trên giao diện (trang chi tiết sản phẩm, giỏ hàng,
  trang chủ...).
- Chưa rõ yêu cầu về thời gian phản hồi và tần suất cập nhật mô hình gợi ý.

2. Câu hỏi làm rõ (5 câu quan trọng nhất):
(1) Hệ thống nên hiển thị tối đa bao nhiêu sản phẩm gợi ý cùng lúc?
(2) Đối với người dùng chưa từng mua hàng, hệ thống xử lý gợi ý như thế nào?
(3) Tiêu chí xác định "sản phẩm liên quan" dựa trên yếu tố nào: cùng danh mục,
    hành vi mua kèm, hay cả hai?
(4) Gợi ý có cần loại trừ sản phẩm đã hết hàng hoặc sản phẩm đang xem hay không?
(5) Yêu cầu về thời gian phản hồi (latency) tối đa cho API gợi ý là bao nhiêu?

3. Đề xuất luồng nghiệp vụ (business flow):
Bước 1: Người dùng truy cập trang chi tiết sản phẩm X → hệ thống ghi nhận sự kiện
        ViewProduct(product_id, user_id).
Bước 2: Hệ thống truy vấn lịch sử mua hàng (Purchase History) của user_id.
Bước 3: Nếu có lịch sử mua hàng → áp dụng thuật toán gợi ý kết hợp (Collaborative
        Filtering + Content-Based Filtering) dựa trên sản phẩm X và lịch sử mua.
Bước 4: Nếu không có lịch sử mua hàng → áp dụng cơ chế fallback: gợi ý sản phẩm
        bán chạy/cùng danh mục với sản phẩm X.
Bước 5: Lọc bỏ sản phẩm hết hàng và chính sản phẩm X khỏi danh sách kết quả.
Bước 6: Xếp hạng theo relevance_score, giới hạn Top-N, trả kết quả về Frontend.
Bước 7: Frontend hiển thị danh sách gợi ý dưới dạng widget "Sản phẩm liên quan".
```

### 🟢 LƯỢT 2 — Input (Prompt 2)

```
[Sinh viên nhập Prompt 2 như mục 4 ở trên, kế thừa ngữ cảnh lượt 1]
```

### 🔵 LƯỢT 2 — Output (AI phản hồi — Module SRS hoàn chỉnh)

```
MODULE SRS: AI PRODUCT RECOMMENDATION (GỢI Ý SẢN PHẨM THÔNG MINH)

## 1. Use Case Description

- Use Case Name: UC-01 Gợi ý sản phẩm liên quan trên trang chi tiết sản phẩm
- Actor: Khách hàng (End User), Recommendation Engine (Hệ thống)
- Brief Description: Khi người dùng xem một sản phẩm, hệ thống tự động phân
  tích lịch sử mua hàng và thông tin sản phẩm để đề xuất danh sách sản phẩm
  liên quan, nhằm tăng tỷ lệ chuyển đổi và giá trị đơn hàng trung bình.

Pre-conditions:
- Sản phẩm đang xem (product_id) tồn tại và đang ở trạng thái active trên hệ thống.
- Catalog sản phẩm và dữ liệu lịch sử đơn hàng (nếu có) đã sẵn sàng truy vấn.

Post-conditions:
- Danh sách tối đa 8 sản phẩm gợi ý được trả về và hiển thị thành công cho người dùng.
- Sự kiện hiển thị gợi ý (impression) được ghi log phục vụ đo lường hiệu quả.

Main Flow:
1. Người dùng mở trang chi tiết sản phẩm X.
2. Hệ thống gửi yêu cầu lấy gợi ý kèm product_id và user_id/session_id.
3. Recommendation Engine truy vấn lịch sử mua hàng của người dùng.
4. Hệ thống áp dụng thuật toán Collaborative Filtering kết hợp Content-Based
   Filtering để tính relevance_score cho từng sản phẩm ứng viên.
5. Hệ thống lọc bỏ sản phẩm hết hàng và sản phẩm X khỏi danh sách ứng viên.
6. Hệ thống sắp xếp theo relevance_score giảm dần, lấy Top 8 sản phẩm.
7. Hệ thống trả kết quả về giao diện, hiển thị widget "Sản phẩm liên quan".

Alternative Flow:
- A1 (Người dùng chưa có lịch sử mua hàng): Tại bước 3, nếu không tìm thấy lịch
  sử mua hàng, hệ thống chuyển sang cơ chế fallback, gợi ý sản phẩm bán chạy
  nhất trong cùng danh mục với sản phẩm X, sau đó tiếp tục từ bước 5.
- A2 (Không đủ sản phẩm để gợi ý): Nếu số lượng sản phẩm liên quan tìm được
  nhỏ hơn 8, hệ thống bổ sung thêm sản phẩm cùng danh mục có điểm bán chạy cao
  để đảm bảo đủ số lượng hiển thị tối thiểu (ví dụ 4 sản phẩm).

Exception Flow:
- E1 (Lỗi truy vấn dữ liệu/timeout): Nếu Recommendation Engine không phản hồi
  trong thời gian quy định, hệ thống ẩn widget gợi ý, không hiển thị lỗi cho
  người dùng, đồng thời ghi log lỗi để theo dõi.

## 2. Functional Requirements

| Mã | Mô tả | Độ ưu tiên |
|---|---|---|
| FR-01 | Hệ thống phải tự động sinh danh sách sản phẩm gợi ý khi người dùng xem trang chi tiết sản phẩm | Cao |
| FR-02 | Hệ thống phải sử dụng lịch sử mua hàng của người dùng làm dữ liệu đầu vào chính để tính độ liên quan | Cao |
| FR-03 | Hệ thống phải áp dụng cơ chế fallback (gợi ý theo danh mục/bán chạy) khi người dùng không có lịch sử mua hàng | Cao |
| FR-04 | Hệ thống phải loại trừ sản phẩm hết hàng và sản phẩm đang được xem khỏi danh sách gợi ý | Cao |
| FR-05 | Hệ thống phải giới hạn số lượng sản phẩm gợi ý hiển thị tối đa là 8 | Trung bình |
| FR-06 | Hệ thống phải sắp xếp danh sách gợi ý theo điểm relevance_score giảm dần | Trung bình |
| FR-07 | Hệ thống phải ghi log sự kiện hiển thị (impression) và click vào sản phẩm gợi ý để phục vụ đo lường hiệu quả | Thấp |

| Mã NFR | Mô tả | Độ ưu tiên |
|---|---|---|
| NFR-01 | Thời gian phản hồi API gợi ý không vượt quá 300ms ở mức P95 | Cao |
| NFR-02 | Mô hình/dữ liệu gợi ý phải được cập nhật tối thiểu mỗi 24 giờ | Trung bình |
| NFR-03 | Hệ thống phải đảm bảo khả năng chịu tải tối thiểu 1000 request/giây cho API gợi ý | Trung bình |

## 3. Data Dictionary (sơ bộ)

**Entity: Product**

| Tên trường | Kiểu dữ liệu | Mô tả | Bắt buộc |
|---|---|---|---|
| product_id | String (UUID) | Định danh duy nhất sản phẩm | Yes |
| product_name | String | Tên sản phẩm | Yes |
| category_id | String | Danh mục sản phẩm | Yes |
| price | Decimal | Giá bán hiện tại | Yes |
| stock_quantity | Integer | Số lượng tồn kho | Yes |
| status | Enum (active/inactive) | Trạng thái hiển thị sản phẩm | Yes |

**Entity: User**

| Tên trường | Kiểu dữ liệu | Mô tả | Bắt buộc |
|---|---|---|---|
| user_id | String (UUID) | Định danh người dùng đã đăng nhập | No |
| session_id | String | Định danh phiên cho khách vãng lai | No |
| registered_at | DateTime | Thời điểm đăng ký tài khoản | No |

**Entity: PurchaseHistory**

| Tên trường | Kiểu dữ liệu | Mô tả | Bắt buộc |
|---|---|---|---|
| order_id | String (UUID) | Định danh đơn hàng | Yes |
| user_id | String (UUID) | Người dùng thực hiện mua hàng | Yes |
| product_id | String (UUID) | Sản phẩm đã mua | Yes |
| quantity | Integer | Số lượng đã mua | Yes |
| purchased_at | DateTime | Thời điểm mua hàng | Yes |

**Entity: RecommendationResult**

| Tên trường | Kiểu dữ liệu | Mô tả | Bắt buộc |
|---|---|---|---|
| request_id | String (UUID) | Định danh lượt yêu cầu gợi ý | Yes |
| source_product_id | String (UUID) | Sản phẩm đang được xem | Yes |
| recommended_product_id | String (UUID) | Sản phẩm được gợi ý | Yes |
| relevance_score | Float (0–1) | Điểm độ liên quan | Yes |
| generated_at | DateTime | Thời điểm sinh kết quả gợi ý | Yes |
```

---

## 6. Tổng kết

- Đã chuyển hóa thành công yêu cầu thô của khách hàng thành tài liệu SRS có cấu trúc
  rõ ràng (Use Case, Functional Requirements, Data Dictionary) thông qua workflow
  2 bước prompt (phân tích → sinh tài liệu).
- Phương pháp đặt câu hỏi làm rõ trước khi sinh SRS giúp giảm thiểu giả định sai
  lệch, đồng thời các giả định còn lại được nêu rõ minh bạch trong Prompt 2 để
  đảm bảo tính truy vết (traceability) của tài liệu.
- Hướng phát triển tiếp theo: bổ sung sơ đồ tuần tự (Sequence Diagram), đặc tả
  API chi tiết (request/response schema) và tiêu chí nghiệm thu (Acceptance
  Criteria) cho từng yêu cầu chức năng.
