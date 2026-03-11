### Giai đoạn 1 — AI Foundation (Tuần 1–2)

Bạn có thể dùng file này để nắm vững kiến thức cơ bản trong giai đoạn 1.

---

## English–Vietnamese Key Terms

| English term                 | Vietnamese (giải thích ngắn)                                  |
|-----------------------------|----------------------------------------------------------------|
| Large Language Model (LLM)  | Mô hình ngôn ngữ lớn, dự đoán từ tiếp theo trong câu          |
| Token                       | Đơn vị nhỏ trong câu (ký tự / từ / subword)                   |
| Tokenization                | Quá trình tách text thành các token                           |
| Embedding                   | Biểu diễn token bằng vector số trong không gian nhiều chiều   |
| Sequence model              | Mô hình xử lý dữ liệu có thứ tự (chuỗi)                       |
| Recurrent Neural Network    | Mạng nơ-ron hồi quy, xử lý tuần tự theo thời gian             |
| Long Short-Term Memory      | Kiến trúc RNN có bộ nhớ dài–ngắn hạn (LSTM)                   |
| Hidden state                | Trạng thái ẩn, mang thông tin ngữ cảnh tại một bước           |
| Cell state                  | Bộ nhớ chính trong LSTM, lưu thông tin lâu dài                |
| Gate (in LSTM)              | Các “cổng” điều khiển giữ / quên / thêm thông tin             |
| Next token prediction       | Dự đoán token tiếp theo trong chuỗi                           |
| Fine-tuning                 | Huấn luyện tiếp một model đã pretrain trên dữ liệu riêng      |
| Retrieval-Augmented Gen.    | RAG: kết hợp truy xuất tài liệu và sinh nội dung bằng LLM     |
| Vector database             | CSDL lưu trữ vector embedding để tìm kiếm theo độ tương tự    |
| Inference                   | Quá trình chạy model để sinh ra kết quả (không phải training) |

---

## 1. LLM là gì?

**Định nghĩa ngắn gọn**

- **LLM (Large Language Model)** là mô hình học sâu được huấn luyện trên lượng dữ liệu văn bản rất lớn để:
  - Dự đoán **từ tiếp theo** trong câu.
  - Từ đó có thể **viết**, **dịch**, **tóm tắt**, **trả lời câu hỏi**, **viết code**, v.v.

**Ý tưởng cốt lõi**

- Mọi thứ LLM làm đều là:  
  \(\text{Input tokens} \rightarrow \text{Dự đoán token tiếp theo tốt nhất}\)
- Lặp lại hàng ngàn lần → thành một đoạn text dài có vẻ “thông minh”.

---

## 2. LSTM là gì?

**Vấn đề trước khi có LSTM**

- Mô hình RNN cũ gặp khó với **long-term dependency**:
  - Thông tin ở đầu câu **dễ bị quên** khi xử lý đến cuối câu.
  - Gradient bị **vanishing** hoặc **exploding** khi chuỗi dài.

**LSTM giải quyết gì?**

- **LSTM (Long Short-Term Memory)** là một loại RNN có **“bộ nhớ” (cell state)** giúp:
  - Giữ thông tin quan trọng lâu hơn.
  - Bỏ bớt thông tin không cần thiết.

**Pipeline đơn giản của LSTM**

- Input text  
- → Word embedding  
- → LSTM memory cell  
- → Hidden state  
- → Prediction (từ tiếp theo / nhãn)

**Điều cần nắm**

- Hiểu **khái niệm**:
  - LSTM có **memory cell** và **các cổng (gates)** để quyết định:
    - Nên **giữ** thông tin nào.
    - Nên **quên** thông tin nào.
- Không cần đi sâu vào công thức toán.

---

## 3. NLP Basics

### 3.1. Tokenization

**Token là gì?**

- **Token** là đơn vị nhỏ mô hình xử lý, có thể là:
  - Ký tự
  - Từ
  - Subword (một phần của từ, ví dụ: `inter`, `nation`, `al`)

**Tokenization**

- Quá trình **chuyển text → danh sách token**.
- Ví dụ:
  - Câu: `"Hôm nay trời đẹp quá."`
  - Token (theo word): `["Hôm", "nay", "trời", "đẹp", "quá", "."]`

**Vì sao quan trọng?**

- Mô hình không làm việc trực tiếp với **chuỗi ký tự thô**, mà với **token**.

---

### 3.2. Embeddings

**Khái niệm**

- **Embedding** là cách biểu diễn từ / token dưới dạng **vector số** trong không gian nhiều chiều (ví dụ 256, 768 chiều).
- Từ giống nghĩa → vector gần nhau.

**Ví dụ trực giác**

- “king” – “man” + “woman” ≈ “queen”.
- Trong ngữ cảnh tiếng Việt:
  - “đẹp” gần với “xinh”, “dễ thương”.

**Mục đích**

- Chuyển text thành dạng **số** để mô hình có thể:
  - Tính toán
  - Đo khoảng cách, độ tương đồng
  - Học được quan hệ ngữ nghĩa

---

### 3.3. Sequence Models

**Sequence là gì?**

- Dữ liệu có **thứ tự**, ví dụ:
  - Câu chữ (chuỗi từ)
  - Audio (chuỗi mẫu tín hiệu)
  - Log thời gian (events theo thời gian)

**Sequence models**

- Mô hình xử lý lần lượt theo thứ tự:
  - RNN
  - LSTM
  - GRU
  - Transformer (hiện đại, dùng cơ chế attention thay vì recurrence)

**Ý chính cần nắm**

- Trong NLP, câu là **chuỗi token**.
- Mô hình phải:
  - Nhớ **ngữ cảnh trước đó**.
  - Dùng ngữ cảnh này để dự đoán token tiếp theo.

---

## 4. LLM hoạt động thế nào? (High-level)

**Pipeline cơ bản**

1. **Text input** (câu hỏi của bạn)
2. **Tokenization** → chuyển text thành chuỗi token ID.
3. **Embedding** → chuyển mỗi token ID thành vector.
4. **Transformer layers**:
   - Các lớp attention nhìn **toàn bộ câu** để hiểu ngữ cảnh.
5. **Next token prediction**:
   - Mô hình dự đoán **xác suất** cho mọi token có thể là tiếp theo.
   - Chọn 1 token (sampling / greedy / beam search).
6. Lặp lại bước 4–5 để sinh ra **câu trả lời hoàn chỉnh**.

---

## 5. Fine-tuning vs RAG

### 5.1. Fine-tuning

**Ý tưởng**

- Lấy một model đã được pretrain (ví dụ Llama, GPT-like).
- Tiếp tục huấn luyện trên **dataset riêng** của bạn:
  - Dữ liệu chat
  - Tài liệu nội bộ
  - Các cặp `input → output` mong muốn

**Ưu điểm**

- Mô hình có thể **học phong cách trả lời đặc trưng**.
- Tốt cho các task **lặp lại** cùng format (ví dụ: phân loại, tóm tắt đặc biệt).

**Nhược điểm**

- Cần:
  - Nhiều dữ liệu tốt.
  - GPU / chi phí tính toán.
- Mỗi lần dữ liệu thay đổi nhiều → phải fine-tune lại.

---

### 5.2. RAG (Retrieval-Augmented Generation)

**Ý tưởng**

- Thay vì “nhồi” mọi kiến thức vào model:
  - Lưu tài liệu vào **vector database**.
  - Khi có câu hỏi:
    1. Embed câu hỏi.
    2. Tìm **tài liệu liên quan** trong vector DB (retrieval).
    3. Đưa tài liệu + câu hỏi vào LLM để sinh câu trả lời.

**Ưu điểm**

- Dễ **cập nhật kiến thức**:
  - Thêm / sửa tài liệu trong DB là xong.
- Giải thích được nguồn: có thể show đoạn tài liệu đã dùng.

**Nhược điểm**

- Cần thiết kế:
  - Cách **chunking** tài liệu.
  - Cách chọn **k documents**.
  - Cách **prompt** LLM với tài liệu retrieve được.

---

### 5.3. So sánh nhanh

- **Fine-tuning**
  - Học **pattern mới** bên trong model.
  - Tốt cho task cố định, không phụ thuộc nhiều vào dữ liệu thay đổi liên tục.
- **RAG**
  - Dùng model để đọc và suy luận trên **tài liệu ngoài**.
  - Tốt cho hệ thống QA, tìm kiếm tri thức, document chatbot.

---

## 6. Checklist kiến thức Giai đoạn 1

Bạn có thể tự check:

- **LLM**
  - [ ] Giải thích được LLM là gì trong 2–3 câu.
  - [ ] Mô tả được “next token prediction” là gì.

- **NLP basics**
  - [ ] Biết token, tokenization là gì, ví dụ đơn giản.
  - [ ] Hiểu embedding là gì và tại sao cần.
  - [ ] Biết “sequence” và “sequence model” trong NLP là gì.

- **LSTM**
  - [ ] Giải thích sơ lược vấn đề long-term dependency.
  - [ ] Mô tả pipeline: input → embedding → LSTM → output.
  - [ ] Biết rằng LSTM có “memory cell” để nhớ lâu hơn.

- **Fine-tuning vs RAG**
  - [ ] Nói được khi nào dùng fine-tuning, khi nào dùng RAG.
  - [ ] Hiểu rằng RAG dùng **retrieval + LLM**, fine-tuning là **huấn luyện tiếp model**.

