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

Trong mẫu `A-0002` (quyết định 3/4), chỉ có 37 / 1194 token (3.1%) thuộc khối `<tool_call>…</tool_call><|im_end|>` ở quyết định cuối được tính loss; toàn bộ system prompt, câu hỏi người dùng, các lượt gọi tool trước đó, thẻ `<think>` rỗng và kết quả tool đều bị gán `-100` để loại khỏi loss. Kết quả tool (`<tool_response>`) tuyệt đối không được tính loss vì đó là dữ liệu phản hồi từ cơ sở dữ liệu/môi trường chứ không phải lời model sinh ra — nếu tính loss lên phần này, model sẽ học cách tự bịa đặt observation thay vì chờ kết quả thực tế từ tool. Nếu dùng mode `everything` (tính loss cả 1194 token), gradient bị phân tán vào phần prompt quy định cố định và nội dung tool response trong context, làm giảm hiệu quả học quyết định gọi tool. Ngoài ra, kiểm tra `Prompt lúc inference là prefix của text training` cho kết quả `True`, đảm bảo định dạng chat template lúc train khớp hoàn toàn với lúc suy luận.
