# Báo cáo cá nhân — Lab 19

## 1. Thông tin

- Họ và tên: Lê Thành Đạt
- MSSV: `2A202603579`
- Lớp: L3L4 - Track 2
- Repo bài nộp: [K5-L3L4-Track2-DAY19-LeThanhDat-2A202603579-Lakehouse-AI-Data](https://github.com/datlt203357/K5-L3L4-Track2-DAY19-LeThanhDat-2A202603579-Lakehouse-AI-Data)
- Tên repo theo mẫu: `K5-L3L4-Track2-DAY19-LeThanhDat-2A202603579-Lakehouse-AI-Data`
- Commit bài làm: [`9fc3f80e8ef7f1505cc926e03bc5b5521c07d9aa`](https://github.com/datlt203357/K5-L3L4-Track2-DAY19-LeThanhDat-2A202603579-Lakehouse-AI-Data/commit/9fc3f80e8ef7f1505cc926e03bc5b5521c07d9aa)
- Môi trường kiểm thử: Windows, PowerShell, Python `3.13.11`, pytest `8.4.2`, NumPy `2.5.4`.
- Repo ghim NumPy `2.0.2` trong requirements. Môi trường Python 3.13 dùng NumPy `2.5.4` cài trực tiếp trong `.venv`.

## 2. Tóm tắt cách làm

Ở CP1, bài làm lưu snapshot v1 cùng cấu hình model, số chiều, prompt và index vào `run_manifest.json`. Sau khi cập nhật lên v2, chương trình đọc lại manifest để truy vấn snapshot cũ. Em kiểm tra được phí COD ở bản cũ là `1.5%`, bản mới là `2.0%`, và con trỏ của bảng vẫn ở v2 sau khi đọc. Ở CP2, đọc trực tiếp từ metadata cho 8 dòng và bị chặn khi thử ghi. Khi ghi thêm một chunk qua catalog, bảng có 9 dòng và sinh snapshot mới.

Ở CP3, chunk thu hồi được ghi vào một file riêng. Em kiểm tra theo ba mốc: sau xóa logic, chunk còn đọc được từ snapshot cũ và file vẫn tồn tại. Sau expire, catalog hết đọc được snapshot cũ. Đến bước dọn file mồ côi, file mới bị xóa khỏi đĩa.

Ở CP4, chương trình dùng khóa gồm hash nội dung, model và số chiều để quyết định có cần tính vector mới. Ba lượt gọi embedder lần lượt là `8`, `2` và `8`. Ở CP5, dữ liệu được chia thành bốn file theo bưu cục. Truy vấn `HN-CG` chỉ đọc một file và trả về đúng hai chunk COD. Engine lưu dữ liệu bằng JSON/JSONL để mô phỏng các thao tác lakehouse. Embedder tạo vector từ hash nên kết quả CP4 cho biết số lần tính lại, chưa đánh giá chất lượng truy hồi.

## 3. Kết quả và bằng chứng

- [Mã bài làm](../../lab/src/template.py)
- FROZEN: `17/17` file khóa khớp.
- [Log core](../../lab/results/pytest-core.txt): `8 passed, 2 deselected`.
- [Log kiểm tra biên và FROZEN](../../lab/results/pytest-edge.txt): `20 passed`.

| Checkpoint | Bằng chứng kiểm thử | Kết quả đã xác nhận |
|---|---|---|
| M1 — Time Travel và Run Manifest | `-k m1`, 2 test đạt. [Run manifest](../../lab/results/run_manifest.json) | Manifest ghim snapshot `1001`. Bản lịch sử có phí COD `1.5%` và 8 hash. Bản mới nhất có phí `2.0%`. Con trỏ vẫn ở snapshot `1002` sau khi đọc lịch sử. |
| M2 — Direct Path và Catalog | `-k m2`, 1 test đạt | Direct path đọc 8 dòng và chặn ghi bằng `PermissionError`. Sau khi ghi qua catalog, bảng có 9 dòng và snapshot tiến lên. |
| M3 — Delete-But-Still-There | `-k m3`, 2 test đạt | Xóa logic ẩn chunk khỏi bản mới nhất. Snapshot cũ vẫn đọc được và file vẫn tồn tại. Sau expire, catalog hết đọc được snapshot cũ. File biến mất sau khi dọn file mồ côi. |
| M4 — Hash-Keyed Incremental Re-Embed | `-k m4`, 2 test đạt | Embedder được gọi lần lượt `8`, `2`, `8` lần. Tổng cộng 18 bản ghi vector, gồm cả 64 và 128 chiều. |
| M5 — Partition Pruning | `-k m5`, 1 test đạt | Plan có 4 file, đọc 1 file, bỏ qua 3 file và trả về `CHUNK-COD-01A`, `CHUNK-COD-01B`. |

Lệnh tự kiểm từng checkpoint từ root repo bằng PowerShell (thay `m1` lần lượt bằng `m2`, `m3`, `m4`, `m5`):

```powershell
.\.venv\Scripts\python.exe lab/tools/test_lab.py lab/tests/autograder -k m1 -v
```

### S1 — Nâng cấp bảng từ v2 lên v3

Bài làm nâng bảng lên format v3 rồi xóa logic chunk `CHUNK-SLA-04B`. Snapshot v2 vẫn đọc được 8 dòng, còn snapshot v3 đọc được 7 dòng. Các dòng ở snapshot v3 có `_row_id`. Engine dùng ID này để nhận diện dòng cần ẩn và tạo file JSON mô phỏng Puffin deletion vector.

[Log stretch](../../lab/results/pytest-stretch.txt) từ lượt em tự chạy ghi nhận `2 passed, 8 deselected`. Lượt kiểm tra core sau khi thêm S1 vẫn có `8 passed, 2 deselected`.

## 4. Quyết định kỹ thuật

Ở CP4, bài làm dùng khóa `(chunk_hash, model_id, dimension)` để tra vector đã có. Nếu chỉ dùng `chunk_id`, một chunk đổi nội dung nhưng giữ nguyên ID có thể dùng lại vector cũ. Dùng `chunk_hash` giúp nhận ra hai chunk đã đổi ở v2, nên lượt cập nhật ở 64 chiều chỉ cần gọi embedder hai lần.

Khi chuyển từ 64 sang 128 chiều, cả tám chunk có khóa mới. Các vector cũ vẫn được giữ, giúp hai cấu hình có thể dùng song song. Đổi lại, số bản ghi vector tăng lên 18.

## 5. Khó khăn và cách xử lý

Khi setup, em dùng Python `3.13.11`, còn file requirements của đề ghim NumPy `2.0.2`. Em cài NumPy `2.5.4` và pytest `8.4.2` trong `.venv`. Sau khi cài, em chạy lại smoke và kiểm tra FROZEN. Smoke chạy hết và cả 17 file khóa đều khớp.

Lần đầu chạy autograder, smoke đã xong nhưng 8 test core vẫn lỗi. Lỗi đầu tiên là `KeyError: 'snapshot_id'` vì hàm tạo manifest của starter trả dictionary rỗng. Em chạy test riêng từ `-k m1` đến `-k m5` để xác nhận từng checkpoint. Lần chạy cuối có đủ 8 test core đạt.

## 6. Tự đánh giá và sử dụng AI

Đối chiếu với rubric, em đã kiểm chứng các tiêu chí bằng test của cả năm milestone core, gồm M1, M3 và M4 là ba phần bắt buộc. Kết quả em chạy là 8 test core và 20 test edge/FROZEN đạt. Phần S1 đã được kiểm tra bằng hai test stretch trên engine mô phỏng. Em chưa kiểm tra trên hệ thống Iceberg thật.

AI hỗ trợ thực hiện bài lab, gồm hướng dẫn setup, giải thích yêu cầu, triển khai code CP1–CP5 và S1. Em tự chạy test từng checkpoint core, chạy lại core, edge, FROZEN và kiểm tra S1 trên máy của mình. Em đối chiếu kết quả với yêu cầu của đề và chốt kết quả dùng để nộp bài. Log core, log edge và log stretch là output từ các lượt chạy của em.

## 7. Tài liệu tham khảo

- [Hướng dẫn thực hành](../../docs/student_guide.md) và [các checkpoint](../../docs/CHECKPOINTS.md) của Lab 19.
- [Rubric](../../docs/RUBRIC.md) và [phạm vi mô phỏng](../../docs/references/README.md) của Lab 19.
- [Ghi chú phát hành NumPy 2.0.2](https://numpy.org/devdocs/release/2.0.2-notes.html) và [ghi chú hỗ trợ Python 3.13 từ NumPy 2.1.0](https://numpy.org/doc/2.1/release/2.1.0-notes.html), dùng để đối chiếu tương thích khi setup.
