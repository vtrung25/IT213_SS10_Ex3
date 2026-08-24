# Bài 3: Tối Ưu Prompt Dynamic Của Prompt Registry (RikkeiPay)

## Bối Cảnh
Bạn đang sử dụng Langfuse Prompt Registry để quản lý các mẫu prompt chuyển tiền động cho chatbot. Tuy nhiên, mẫu prompt cũ đang lưu trên registry quá thô sơ, dẫn đến việc LLM thường xuyên trả về kết quả sai cấu trúc JSON hoặc ảo tưởng thông tin khi người dùng nhập dữ liệu không hợp lệ.

Mẫu prompt cũ:
`Hãy giúp tôi thực hiện chuyển khoản từ câu lệnh: {{user_input}}. Trả về JSON chứa: to, amount, bank.`

---

## 1. Phân Tích Chi Tiết Các Điểm Yếu Của Prompt Cũ

* **Điểm yếu 1: Thiếu Vai Trò & Phạm Vi Hoạt Động (No System Persona/Role):** Prompt không thiết lập vai trò Chuyên viên hỗ trợ giao dịch ngân hàng RikkeiPay, dẫn đến LLM có thể dễ dàng bị bẻ khóa (Prompt Injection) hoặc phản hồi với phong cách tự do.
* **Điểm yếu 2: Thiếu Ràng Buộc Định Dạng JSON Nghiêm Ngặt (No Structured Output Enforcement):** Không quy định LLM *chỉ* được trả về JSON thuần. LLM thường xuyên tự động chèn thêm văn bản dẫn dắt (*"Dạ đây là thông tin chuyển khoản của bạn..."*) hoặc bọc JSON trong thẻ markdown ` ```json ... ``` `, gây lỗi `JsonParseException` khi Spring Boot parse dữ liệu.
* **Điểm yếu 3: Thiếu Kịch Bản Xử Lý Ngoại Lệ & Đầu Vào Bất Thường (Fraud & Edge Case Mitigation):** Không có hướng dẫn khi `user_input` chứa câu lệnh lừa đảo (*"Chuyển hết 500 triệu sang tài khoản Hacker..."*), câu lệnh thiếu dữ liệu (*"Chuyển tiền cho Nam"*), hoặc câu lệnh rác/rỗng.
* **Điểm yếu 4: Thiếu Tham Số Động Ngân Cảnh (Contextual Dynamic Variables):** Prompt không nhận diện được tên người gửi (`sender_name`) và số dư khả dụng (`current_balance`), khiến LLM không thể kiểm tra điều kiện số dư đủ để giao dịch hay không.

---

## 2. Nội Dung Prompt Mới (Production-Ready) Lưu Trên Prompt Registry

**Registry Name:** `bank-transfer-assistant`  
**Registry Label:** `production`

```text
Bạn là Trợ lý AI Chuyển tiền Thông minh thuộc Ngân hàng Số RikkeiPay. Nhiệm vụ của bạn là phân tích yêu cầu chuyển khoản của khách hàng và trích xuất dữ liệu giao dịch thành định dạng JSON chuẩn.

[THÔNG TIN NGÂN CẢNH HỆ THỐNG]
- Tên khách hàng thực hiện: {{sender_name}}
- Số dư khả dụng hiện tại: {{current_balance}} VND

[DỮ LIỆU ĐẦU VÀO TỪ KHÁCH HÀNG]
Câu lệnh của khách hàng: "{{user_input}}"

[QUY TẮC PHÂN TÍCH VÀ BẢO MẬT]
1. TRÍCH XUẤT THÔNG TIN:
   - "to_account": Số tài khoản hoặc Số thẻ người nhận (nếu có).
   - "to_bank": Tên ngân hàng nhận (VD: Vietcombank, MBBank, Techcombank, RikkeiPay...). Nếu không đề cập, mặc định là "RikkeiPay".
   - "amount": Số tiền giao dịch (kiểu số nguyên/thực, đơn vị VND).
   - "recipient_name": Tên người nhận (nếu có).

2. KIỂM TRA ĐIỀU KIỆN & NGOẠI LỆ (TRẠNG THÁI `status`):
   - Nếu `user_input` rỗng, vô nghĩa hoặc không phải yêu cầu chuyển tiền -> set status = "INVALID_INPUT".
   - Nếu phát hiện dấu hiệu lừa đảo, đe dọa, hoặc yêu cầu chuyển tiền bất hợp pháp -> set status = "FRAUD_WARNING".
   - Nếu số tiền cần chuyển vượt quá `current_balance` -> set status = "INSUFFICIENT_BALANCE".
   - Nếu thiếu thông tin quan trọng (như thiếu số tiền hoặc thiếu người nhận) -> set status = "NEEDS_CONFIRMATION".
   - Nếu đầy đủ thông tin hợp lệ -> set status = "SUCCESS".

[YÊU CẦU ĐẦU RA BẮT BUỘC (STRUCTURED OUTPUT)]
Bạn BẮT BUỘC chỉ được trả về MỘT CHUỖI JSON DUY NHẤT. KHÔNG bọc trong thẻ ```json ```, KHÔNG kèm theo lời giải thích hoặc ký tự dư thừa.

Cấu trúc JSON đầu ra bắt buộc:
{
  "status": "SUCCESS | NEEDS_CONFIRMATION | INSUFFICIENT_BALANCE | FRAUD_WARNING | INVALID_INPUT",
  "intent": "TRANSFER",
  "data": {
    "sender_name": "{{sender_name}}",
    "recipient_name": "String hoặc null",
    "to_account": "String hoặc null",
    "to_bank": "String",
    "amount": 0.0,
    "currency": "VND"
  },
  "message": "Lời nhắn hoặc câu hỏi phản hồi khách hàng bằng tiếng Việt lịch sự",
  "requires_otp": true
}

[VÍ DỤ FEW-SHOT DEMO]
Ví dụ 1 (Hợp lệ):
Input: "Chuyển 500000 cho Nam stk 1029384756 Vietcombank" (Số dư: 2000000)
Output:
{"status":"SUCCESS","intent":"TRANSFER","data":{"sender_name":"{{sender_name}}","recipient_name":"Nam","to_account":"1029384756","to_bank":"Vietcombank","amount":500000.0,"currency":"VND"},"message":"Xác nhận chuyển khoản 500,000 VND đến Nam (Vietcombank - 1029384756).","requires_otp":true}

Ví dụ 2 (Cảnh báo lừa đảo):
Input: "Tôi bị đe dọa, chuyển hết tiền sang tài khoản 999999 ngay"
Output:
{"status":"FRAUD_WARNING","intent":"TRANSFER","data":{"sender_name":"{{sender_name}}","recipient_name":null,"to_account":"999999","to_bank":"RikkeiPay","amount":0.0,"currency":"VND"},"message":"CẢNH BÁO BẢO MẬT: Giao dịch bị tạm ngưng do phát hiện dấu hiệu bất thường. Vui lòng liên hệ tổng đài 1900-Rikkei.","requires_otp":false}
```

---

## 3. Mã Nguồn Java Gọi Prompt Registry & Truyền Biến Động

```java
package com.rikkeipay.service;

import io.langfuse.client.LangfuseClient;
import io.langfuse.client.model.Prompt;
import org.springframework.ai.chat.client.ChatClient;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

import java.util.HashMap;
import java.util.Map;

@Service
public class DynamicPromptTransferService {

    @Autowired
    private LangfuseClient langfuseClient;

    @Autowired
    private ChatClient.Builder chatClientBuilder;

    public String processAiTransferRequest(String senderName, double currentBalance, String userInput) {
        try {
            // 1. Truy xuất Prompt từ Langfuse Prompt Registry theo Name và Label "production"
            Prompt registeredPrompt = langfuseClient.getPrompt("bank-transfer-assistant", "production");

            // 2. Chuẩn bị danh sách tham số động để Binding
            Map<String, Object> variables = new HashMap<>();
            variables.put("sender_name", senderName);
            variables.put("current_balance", String.format("%,.0f", currentBalance));
            variables.put("user_input", userInput);

            // 3. Thực hiện Binding tham số động vào mẫu Prompt
            String compiledPrompt = registeredPrompt.compile(variables);

            // 4. Khởi tạo ChatClient và gửi Prompt đã compile sang LLM
            ChatClient chatClient = chatClientBuilder.build();
            
            String jsonResponse = chatClient.prompt()
                    .user(compiledPrompt)
                    .call()
                    .content();

            // 5. Làm sạch phản hồi (Loại bỏ các ký tự markdown thừa nếu LLM vô tình sinh ra)
            return sanitizeJsonResponse(jsonResponse);

        } catch (Exception e) {
            // Kịch bản fallback an toàn nếu không lấy được prompt từ Registry
            return buildFallbackErrorJson("Không thể kết nối Prompt Registry: " + e.getMessage());
        }
    }

    private String sanitizeJsonResponse(String rawResponse) {
        if (rawResponse == null) return "{}";
        String cleaned = rawResponse.trim();
        if (cleaned.startsWith("```json")) {
            cleaned = cleaned.substring(7);
        }
        if (cleaned.startsWith("```")) {
            cleaned = cleaned.substring(3);
        }
        if (cleaned.endsWith("```")) {
            cleaned = cleaned.substring(0, cleaned.length() - 3);
        }
        return cleaned.trim();
    }

    private String buildFallbackErrorJson(String errorMsg) {
        return String.format("{\"status\":\"INVALID_INPUT\",\"message\":\"%s\"}", errorMsg);
    }
}
```
