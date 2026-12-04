# bookforge

Hệ thống viết sách tự động có kiểm chứng. Đây là **Giai đoạn 1 và một phần Giai đoạn 2** của kế hoạch:
khung xương chạy được, có checkpoint, phanh, Codex ghi ngược, kiểm hai tầng, gói ngôn ngữ en/vi, định tuyến
nhiều mô hình khác nhau, và xuất bản PDF (Typst) / EPUB (Pandoc). Chỉ dùng thư viện chuẩn Python 3.11+.

## Trạng thái thật (đã kiểm và chưa kiểm)

| Hạng mục | Trạng thái |
|---|---|
| Logic pipeline, phanh, checkpoint, resume, ngân sách, cổng duyệt, chuỗi dự phòng | **Đã kiểm** bằng 39 bài test với mô hình giả |
| Client OpenAI-compatible (auth, rơi về khi máy chủ không hỗ trợ `response_format`) | **Đã kiểm** với máy chủ HTTP giả cục bộ |
| SymPy kiểm đẳng thức trong tiến trình con có giới hạn | **Đã kiểm** (không kiểm được chứng minh) |
| EPUB qua Pandoc (ngôn ngữ `vi`, giữ dấu) | **Đã kiểm** |
| Sinh Typst (escape bằng mã) | Kiểm chuỗi sinh ra; **chưa biên dịch thật** vì môi trường dev không có `typst` |
| Chất lượng văn của bất kỳ mô hình thật nào, tốc độ thật trên Mac | **Chưa kiểm**, dùng `bookforge bench` |
| Danh sách sáo rỗng en/vi | **Danh sách khởi tạo**, cần dựng lại bằng phương pháp Antislop |
| Số liệu bộ nhớ của danh mục mô hình | Ước lượng từ bài tổng hợp bên thứ ba; cần đối chiếu trên máy |
| `scripts/phase0.sh` trên macOS thật, `typst compile` thật | **Chưa kiểm** (cú pháp bash đã kiểm bằng `bash -n`) |
| Truyện tranh (Giai đoạn 4), CBZ, bộ lập lịch RAM luân phiên chữ/ảnh, LangGraph, cloud | **Chưa làm** |

## Chạy thử

```bash
python -m unittest discover -s tests          # 39 test
python -m bookforge demo --lang vi            # chạy end-to-end bằng mô hình giả
python -m bookforge models                    # mô hình nào vừa Mac mini 24GB
python -m bookforge --config configs/mac-mini-m4pro-24gb.toml doctor --skip-servers   # kiểm tra môi trường
python -m bookforge --config configs/mac-mini-m4pro-24gb.toml plan
```

### Chạy với LM Studio local

Khởi động Local Server của LM Studio tại `127.0.0.1:1234`, nạp model, rồi kiểm tra:

```bash
curl http://127.0.0.1:1234/v1/models
python -m bookforge --config configs/local-lmstudio.toml plan
python -m bookforge --config configs/local-lmstudio.toml doctor
python -m bookforge --config configs/local-lmstudio.toml new --title "Sách thử" --lang vi --kind prose --units 1 --idea "Một chuyến đi qua miền núi"
python -m bookforge --config configs/local-lmstudio.toml run 1
```

`local-lmstudio.toml` dùng Gemma 4 E4B để viết và Qwen3.5 9B làm critic; model ID phải khớp với `/v1/models`.
`reasoning_effort = "none"` tắt phần suy luận riêng mà một số model trả ngoài trường `content`.

## Chọn mô hình cục bộ cho Mac mini M4 Pro 24GB

Ngân sách mô hình ≈ 19,2GB (80% RAM), băng thông 273GB/s. `bookforge models` tính từng mô hình trong
`bookforge/models_catalog.toml`. Kết quả hiện tại:

| Mô hình | Kết luận |
|---|---|
| Gemma 4 26B-A4B (MoE) | Vừa, ngữ cảnh >100K, trần tốc độ cao (chỉ 4B hoạt động). Nhà phát hành nêu hỗ trợ tiếng Việt |
| Qwen3.8-27B (dense) | Vừa nhưng ngữ cảnh chỉ ~30K, tốc độ bị chặn bởi băng thông. Điểm Creative Writing (tiếng Anh) cao nhất trong nhóm vừa |
| Gemma 4 12B, Qwen3.5-9B | Nhỏ, dùng cho vai phụ hoặc ngữ cảnh dài |
| Gemma 4 31B, Qwen3.6-35B-A3B | **Không vừa 24GB** |

Quy tắc trong cấu hình mẫu: mỗi sách một ngôn ngữ nên chỉ **một** mô hình cục bộ nằm trong RAM; `extract` và
`summary` dùng chính mô hình viết. `plan` cảnh báo nếu bạn cấu hình hai mô hình lớn cùng lúc.
Tiếng Việt đặt cloud trước, cục bộ dự phòng, cho tới khi `bench` chứng minh mô hình cục bộ đạt.

## Định tuyến nhiều mô hình

`[backends.*]` khai báo từng mô hình/nơi chạy; `[routes]` gán theo vai trò (`blueprint`, `draft`, `critic`,
`extract`, `summary`) hoặc vai trò + ngôn ngữ (`draft.vi`). Phần tử đầu là chính, còn lại là dự phòng.
Mỗi đơn vị lưu mô hình nào đã viết/chấm (cột `models`), mỗi lần gọi lưu backend + model + token (bảng `usage`).
Critic nên khác mô hình viết; `plan` cảnh báo khi trùng. Backend OpenAI-compatible có thể đặt
`reasoning_effort` để truyền tùy chọn này tới máy chủ, ví dụ `"none"` để tắt phần suy luận riêng của một số model.

## Chạy Giai đoạn 0 trên Mac mini

Hướng dẫn đầy đủ và cách chấm mù: `docs/PHASE0.md`. Kịch bản tự động (chưa kiểm trên macOS thật):

```bash
GEMMA_REPO=<repo MLX của Gemma 4 26B-A4B> ./scripts/phase0.sh
```
Kịch bản đo lần lượt từng mô hình (mỗi lần chỉ một mô hình trong RAM), ghi RAM/swap mỗi 10 giây. Không đoán tên
repo Hugging Face: bạn phải tự cung cấp repo MLX thật. `BOOKFORGE_MODEL_<TÊN_BACKEND>` ghi đè `model` khi id máy chủ khác cấu hình.
`doctor` báo LỖI khi một backend không kết nối được và route đó không còn dự phòng, còn nếu có dự phòng thì chỉ cảnh báo.

## Quy trình đo (Giai đoạn 0)

```bash
python -m bookforge --config my.toml bench --backends local_gemma4 local_qwen38 cloud_a --lang vi
```
Ra `results.json` (tok/s, token/từ), `blind/` (ẩn tên mô hình), `blind_key.json`, `score_sheet.csv`.
Người đọc bản ngữ chấm trước, mở khóa sau. Đo RAM bằng Activity Monitor trong lúc chạy.

## Cho agent lập trình

`AGENTS.md` là nguồn hướng dẫn duy nhất (lệnh, bất biến, quy ước, trạng thái, nhật ký); `CLAUDE.md` trỏ về đó.

## Bản đồ mã

`pipeline/orchestrator.py` (vòng đời, vòng theo đơn vị, phanh) · `checks/` (xác định → SymPy → rubric) ·
`state/` (SQLite, Codex) · `llm/` (gateway, client, mock) · `hardware.py` + `models_catalog.toml` ·
`publish/` (Typst sinh bằng mã, Pandoc) · `languages/<mã>/` (gói ngôn ngữ) · `bench.py`.

Mỗi bước điều phối là hàm thuần trên (store, gateway) nên bọc vào LangGraph được mà không viết lại logic.

## Lưu ý an toàn

- Máy chủ mô hình cục bộ chỉ nên lắng nghe `127.0.0.1`.
- Sandbox SymPy là phòng thủ cơ bản (danh sách ký tự cho phép, giới hạn CPU/RAM). Khi triển khai thật, chạy trong container không có mạng.
- Kiểm giấy phép từng mô hình (Gemma, mô hình ảnh) trước khi dùng thương mại.
