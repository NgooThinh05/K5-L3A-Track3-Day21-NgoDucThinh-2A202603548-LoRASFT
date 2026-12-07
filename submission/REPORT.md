# LAB 21 · Báo cáo (1 trang)

Nhóm: Ngô Đức Thịnh (cá nhân) · Máy: Colab T4 · Adapter: live do cá nhân train
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L3A-Track3-Day21-NgoDucThinh-2A202603548-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://huggingface.co/NgoThinh05/qwen3-0.6b-logix-lora-n21 · Công cụ AI đã dùng: Antigravity

## 1 · Mask audit
Trên mẫu `A-0002` (decision 3/4), chỉ `37 / 1194` token (`3.1%`) thuộc khối `<tool_call>…</tool_call><|im_end|>` cuối cùng được tính loss, còn system prompt, lượt user, các bước trước, thẻ `<think>` và toàn bộ `<tool_response>` đều bị loại (`tool_results_supervised = False`). Kết quả tool bị loại để model không học cách tự bịa observation của môi trường, còn `prompt_alignment = True` xác nhận prompt lúc inference là prefix của chuỗi training (`decision: 37`, `all-assistant: 106`, `everything: 1194`).

## 2 · Train
Config: `r = 16`, `α = 32`, `target_modules = all-linear`, `lr = 2e-4`, `epochs = 1.0` (`effective_batch = 8`, `max_length = 1536`, `seed = 21`, contract `tool`, `10,092,544` trainable params) · rows: `1040` (từ `1058` trajectory → `782` PASS → `727` sau khử trùng, tách split theo `task_id` 360 train / 60 dev không rò rỉ sang tập dev; `34,400 / 1,118,648` token supervised = `3.08%`) · thời gian: `11.3` phút (`679.6s`).
Training loss giảm từ `0.6454` (step 5) xuống `0.0037` (step 130), cho thấy model khớp nhanh với dữ liệu huấn luyện, nhưng không dùng loss để kết luận vì loss thấp trên tập train không đảm bảo model gọi đúng chuỗi tool và tạo đúng state cuối của database trên tập dev.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.27 | 13283 |
| adapted | zero | 0.95 | 3423 |
| regression: contract còn lại (sql) | base → adapted (few) | 0.17 → 0.13 | |

Kết luận: Fine-tune LoRA thắng vượt trội baseline prompt tốt nhất của base (`few`-shot đạt `pass^k = 0.27` / `0.2667` so với adapted `zero`-shot đạt `0.95`, `pass^1` tăng từ `0.30` lên `0.98`), đồng thời giảm lượng token tiêu tốn mỗi lượt giải đúng từ `13283` xuống `3423` (`prompt tok/call` từ `1920` xuống `1054`). Đổi lại, trên contract `sql` không được train, `pass^k` giảm nhẹ `0.17 → 0.13` (`0.1667 → 0.1333`, `delta = -0.0334`), cho thấy adapter làm giảm nhẹ độ chính xác ở tác vụ ngoài phân phối đã train.

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 1.00 |
| n21-f16.gguf | 1198.2 | 0.90 |
| n21-Q4_K_M.gguf | 396.7 | 0.90 |

So với điểm HF trước export trên cùng 10 dev task (`pass^k = 1.00`), cả hai file GGUF đều giảm nhẹ xuống `pass^k = 0.90` (`pass^1 = 0.9667`, đạt 29/30 lượt đúng; `n21-f16.gguf` sai 1 lượt ở `A-0044`, `n21-Q4_K_M.gguf` sai 1 lượt ở `A-0036`) và vẫn giữ `format = 1.00`. Chat template được nhúng đầy đủ trong GGUF (`template_in_gguf: true`).

## 5 · Điều chúng tôi chưa chắc
Bước 4 chỉ đánh giá trên lát cắt `--limit 10` task và 2 bản `n21-f16.gguf`, `n21-Q4_K_M.gguf` (không chạy `Q8_0`) do `llama-server` trên Colab không nhận GPU (`Available devices: none`) nên phải chạy CPU. Toàn bộ thí nghiệm chỉ chạy 1 epoch với 1 `seed = 21`, `k = 3`, `temperature = 0.7` trên 60 dev task mỗi contract nên chênh lệch nhỏ như regression `-0.0334` trên SQL (2/60 task) vẫn chịu ảnh hưởng của phương sai lấy mẫu.
