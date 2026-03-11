### Giai đoạn 2 — LLM Fundamentals (Tuần 3)

Bạn có thể dùng file này để nắm vững kiến thức LLM ở mức nền tảng, đủ để trả lời phỏng vấn cơ bản.

---

## 1. Mục tiêu giai đoạn 2

- Trả lời trôi chảy câu hỏi:
  - **“Explain how LLM works in simple terms.”**
- Hiểu rõ **pipeline xử lý** của một LLM từ input text đến output.
- Biết được một số **model phổ biến** và các khái niệm quan trọng khi làm việc với LLM.

---

## 2. Pipeline tổng quan của LLM

### 2.1. Sơ đồ pipeline

- Text (câu hỏi / prompt của người dùng)  
- ↓  
- Tokenization  
- ↓  
- Embedding  
- ↓  
- Transformer layers  
- ↓  
- Next token prediction  

### 2.2. Diễn giải từng bước

1. **Text**
   - Người dùng nhập một câu hỏi hoặc yêu cầu, ví dụ:
     - `"Giải thích LLM hoạt động thế nào?"`

2. **Tokenization**
   - Câu được tách thành các **token** (word / subword).
   - Mỗi token được ánh xạ sang một **token ID** (số nguyên).

3. **Embedding**
   - Mỗi token ID được chuyển thành một **vector embedding** trong không gian nhiều chiều.
   - Các embedding này là input đầu vào cho mô hình Transformer.

4. **Transformer layers**
   - Gồm nhiều lớp attention + feed-forward.
   - **Self-attention** cho phép mỗi token “nhìn” các token khác trong câu để hiểu ngữ cảnh.
   - Qua nhiều lớp, mô hình xây dựng được **biểu diễn ngữ nghĩa giàu thông tin** cho mỗi vị trí trong chuỗi.

5. **Next token prediction**
   - Ở bước cuối, mô hình xuất ra một **phân phối xác suất** cho token tiếp theo.
   - Mô hình chọn ra token (theo greedy / sampling / beam search).
   - Token mới được thêm vào chuỗi, sau đó quy trình tiếp tục để sinh ra các token tiếp theo cho đến khi hoàn thành câu trả lời.

---

## 3. Các model LLM phổ biến

- **GPT-4**
  - Model thương mại mạnh của OpenAI, hỗ trợ nhiều ngôn ngữ, khả năng reasoning tốt.

- **Llama 3**
  - Model mã nguồn mở (Meta), cộng đồng dùng nhiều để self-host, fine-tune, RAG.

- **Claude**
  - Model của Anthropic, mạnh về tính an toàn (safety) và khả năng hiểu ngữ cảnh dài.

Bạn không cần nhớ chi tiết kiến trúc từng model, chỉ cần:

- Biết chúng đều dựa trên **Transformer**.
- Khác nhau ở **quy mô**, **dữ liệu huấn luyện**, **tối ưu**, và **giấy phép sử dụng**.

---

## 4. Khái niệm quan trọng khi làm việc với LLM

### 4.1. Context window

- **Context window** là số lượng token tối đa mà model có thể “nhìn thấy” trong một lần suy luận (inference).
- Nếu input + output vượt quá giới hạn này, phần text cũ sẽ bị cắt bớt.
- Hệ quả:
  - Với **context window nhỏ**, model dễ “quên” đầu cuộc hội thoại.
  - Với **context window lớn**, model có thể đọc hiểu cả **tài liệu dài** hoặc **log nhiều bước**.

### 4.2. Inference

- **Inference** là quá trình **chạy mô hình đã huấn luyện** để sinh ra kết quả (không phải training).
- Ví dụ:
  - Gửi prompt đến API GPT-4 và nhận câu trả lời → đó là một lần inference.
- Các yếu tố ảnh hưởng:
  - Kích thước model (số tham số).
  - Độ dài context (số token input + output).
  - Phần cứng chạy (GPU, CPU).

### 4.3. Cost (chi phí)

- Khi dùng LLM (đặc biệt là model thương mại), chi phí thường:
  - Tính theo **số token input + output**.
  - Phụ thuộc vào **loại model** (nhỏ / lớn, nhanh / chậm).
- Ý nghĩa thực tế:
  - Cần tối ưu **prompt** (không thừa, không thiếu).
  - Cần quản lý **độ dài context** (chỉ đưa vào những phần thực sự cần thiết).

---

## 5. Cách trả lời phỏng vấn: “Explain how LLM works in simple terms”

Bạn có thể trả lời theo format ngắn gọn như sau (tiếng Anh, có thể luyện nói):

> An LLM is a large neural network trained on massive text data to predict the next token in a sequence.  
> When I send a prompt, the model first tokenizes the text, converts tokens into embeddings, and then passes them through many Transformer layers with self-attention to understand the context.  
> Finally, it outputs a probability distribution over the next token and generates text step by step, one token at a time, until it forms a complete answer.

Điểm cần thể hiện:

- Bạn hiểu:
  - **Tokenization → Embedding → Transformer → Next token prediction**.
  - LLM thực chất là **mô hình dự đoán token tiếp theo**, lặp đi lặp lại.

---

## 6. Checklist kiến thức Giai đoạn 2

Bạn có thể tự check:

- **Pipeline LLM**
  - [ ] Vẽ hoặc mô tả được pipeline: Text → Tokenization → Embedding → Transformer layers → Next token prediction.
  - [ ] Biết mỗi bước làm gì ở mức high-level.

- **Model phổ biến**
  - [ ] Biết GPT-4, Llama 3, Claude là các LLM phổ biến hiện nay.
  - [ ] Biết chúng đều dựa trên kiến trúc Transformer.

- **Context window**
  - [ ] Giải thích được context window là gì và tại sao quan trọng.

- **Inference & cost**
  - [ ] Phân biệt được training vs inference.
  - [ ] Hiểu cơ bản chi phí inference phụ thuộc vào token và model size.

- **Câu trả lời phỏng vấn**
  - [ ] Nói trôi chảy 3–5 câu tiếng Anh giải thích LLM hoạt động thế nào.

