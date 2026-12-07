# Mask audit · A-0002 · decision 3/4

Người dùng: Lo lx-0260 bi tre, doi sang xe khac phu hop giup toi.

## Phần được tính loss (37 / 1194 token)

```text
<tool_call>
{"name": "assign_vehicle", "arguments": {"shipment_id": "LX-0260", "vehicle_id": "XL-89"}}
</tool_call><|im_end|>
```

## Phần bị loại khỏi loss (trích)

```text
"customer_id": "C-002", "origin_hub": "CT1", "dest_city": "Cần Thơ", "status": "in_transit", "cold_chain": 0, "weight_kg": 1800, "promised_date": "2027-03-13", "vehicle_id": "XL-90"}
</tool_response><|im_end|>
<|im_start|>assistant
<tool_call>
{"name": "find_vehicles", "arguments": {"hub": "CT1", "vehicle_type": "truck", "min_capacity_kg": 1800}}
</tool_call><|im_end|>
<|im_start|>user
<tool_response>
[{"vehicle_id": "XL-89", "type": "truck", "capacity_kg": 3000}, {"vehicle_id": "XL-87", "type": "truck", "capacity_kg": 5000}]
</tool_response><|im_end|>
<|im_start|>assistant
<think>

</think>


```

| Kiểm tra | Kết quả |
|---|---|
| Tool result có bị tính loss không | False |
| Prompt lúc inference là prefix của text training | True |
| Số token supervised theo mode | {'decision': 37, 'all-assistant': 106, 'everything': 1194} |
| Render cả trajectory: số lượt có prefix đúng | 1/4 |

## Nhận xét của bạn

Ở mode `decision`, chỉ 37 trên 1194 token (3.1%) mang loss: đó là đúng một khối `<tool_call>` gọi `assign_vehicle` cùng `<|im_end|>`. Toàn bộ phần còn lại bị loại khỏi loss, gồm system prompt (luật và schema tool), câu của người dùng, hai lượt gọi tool trước đó và các `<tool_response>`. Model vẫn nhìn thấy phần này làm context.
Tool result không được tính loss vì đó là dữ liệu do database LogiX trả về, không phải thứ model sinh ra. Nếu train lên nó, model học cách tự bịa observation (ví dụ tự viết danh sách xe) thay vì gọi tool rồi chờ kết quả thật.
Khi chạy `--mode everything`, cả 1194 token đều mang loss và `tool results supervised?` chuyển thành `True`. Lúc đó hơn 96% số token mang loss là system prompt, câu người dùng và tool result. Model sẽ chủ yếu học chép lại những phần đó, trong khi quyết định cần học chỉ chiếm 3%.
Prompt lúc inference là prefix của text lúc train (`True`). Nhưng nếu render cả trajectory trong một lần thì chỉ 1/4 lượt có prefix đúng, vì chat template đã bỏ khối `<think></think>` ở các lượt assistant trước đó. Đây là lý do pipeline tách mỗi quyết định thành một dòng riêng.
