# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Vũ Lê Đức · MSSV: 2A202603683 · Mã học viên (`--team`): 

Máy đo: CPU `AMD Ryzen 5 7520U with Radeon Graphics`, số lõi `8`, RAM `16GB`, hệ điều hành `Windows 11 (10.0.26300)`, compose dùng (`compose.yaml` hay thêm `compose.small.yaml`): `compose.yaml`

Quy ước: mọi con số phải có trong `results/`. Ghi đường dẫn tệp và dòng (hoặc tham số) sau mỗi số. 3–5 trang, memo Phần E tối đa 1 trang.

## Phần A: ngân sách SLO

**A1.** Bảng chia ngân sách 100 ms:

| Bước trong luồng phê duyệt | Ước lượng (ms) | Lý do |
|---|---:|---|
| Mạng vào: POS/ATM → switch (Napas) → hệ thống phát hành | 15 | Nhiều chặng mạng, TLS; phần ngân hàng không kiểm soát được |
| Giải mã bản tin ISO 8583, xác thực, HSM kiểm PIN/CVV/cryptogram | 10 | Gọi HSM là thao tác đồng bộ, có hàng đợi riêng |
| Lấy feature trực tuyến (số dư, velocity, hồ sơ khách) | 10 | Tra key–value theo `customer_id`, vài lần đọc cache/DB |
| **Tra vector (kNN giao dịch tương tự)** | **≤ 25 (p99)** | Bước nặng nhất về tính toán (tìm láng giềng trên hàng trăm nghìn tới hàng triệu vector), nên nhận phần lớn nhất nhưng vẫn phải chừa chỗ cho các bước khác |
| Rule engine (hạn mức, blacklist, luật quốc gia/MCC) | 10 | Nhiều luật nhưng đều là so sánh đơn giản |
| Model chấm điểm (GBDT/NN) dùng feature + kết quả kNN | 15 | Suy luận model cỡ vừa trên CPU, phụ thuộc kết quả tra vector nên phải chạy sau |
| Quyết định, ghi log/audit đồng bộ, trả lời về switch | 10 | Ghi log bắt buộc trước khi trả lời |
| Dự phòng (GC, retry, jitter) | 5 | Không có dự phòng thì một bước chậm làm vỡ cả luồng |
| **Tổng** | **100** | |

Các bước chạy nối tiếp (model cần kết quả kNN), nên ngân sách cộng dồn. Sau khi trừ mạng, HSM, feature, rule, model và log (~70 ms), tra vector còn tối đa ~25–30 ms; đặt 25 ms để giữ 5 ms dự phòng.

Vì sao SLO đặt trên p99 chứ không phải trung bình: mỗi giao dịch chờ đúng câu trả lời của nó. Giao dịch nào vượt ngân sách sẽ rơi sang giám sát bất đồng bộ, nên gian lận có thể lọt qua. Ở 2 000 TPS, 1% chậm nhất là 20 giao dịch mỗi giây, tức ~1,7 triệu giao dịch mỗi ngày. Trung bình che mất phần đuôi. Ngay trong số đo của tôi: ở conc=16, mean 17,23 ms (< 25) nhưng p99 tới 53,46 ms (`results/ramp.csv` dòng 6); ở conc=1, mean 6,41 ms nhưng p99 31,87 ms (dòng 2). SLO đặt trên trung bình sẽ coi cả hai điểm này là đạt, trong khi thực tế đều trượt.

**A2.** p50 và p99 của exact search trên PaySim (`results/fraud.csv` dòng 2, `index=none`, `setting=exact`, k=10, 1 client): **p50 = 15,22 ms, p99 = 20,89 ms** (`uses_index=False`, quét tuần tự).

Có cần ANN ở quy mô này không: **chưa bắt buộc**. ~70 000 dòng × 10 chiều vẫn nằm trong ngân sách 25 ms, và exact cho recall = 1,0, fill = 1,0, catch@1% = 0,8915, AUC = 0,9796 (cùng dòng). Nhưng dư địa chỉ còn ~4 ms, và số đo này là 1 client không tải; dưới tải đồng thời, quét tuần tự tranh CPU nên p99 sẽ tăng nhanh.

Từ quy mô nào thì bắt buộc: chi phí quét tuần tự tỉ lệ thuận với số dòng. Ngoại suy tuyến tính từ p99 ≈ 20,9 ms / 70K dòng (≈ 0,3 µs/dòng):
- ~85–100K dòng: p99 chạm 25 ms → **bắt buộc ANN từ khoảng 10⁵ dòng** (tức chỉ cần 1,2–1,4 lần dữ liệu hiện tại);
- 1 triệu dòng: p99 ~300 ms;
- 100 triệu dòng: p99 ~30 s, vượt ngân sách hơn 1 000 lần.

Với vector chiều cao hơn (ví dụ 768 chiều của Cohere), chi phí mỗi dòng còn lớn hơn nhiều, nên ngưỡng phải dùng ANN còn thấp hơn.

**A3.** Ramp `pg-hnsw`, `ef_search=40` trên Cohere (`results/ramp.csv` dòng 2–8, `results/ramp.png`; index: 95 000 dòng, build 115,7 s, index 371,1 MB theo `results/state.json`):

| conc | QPS (X) | mean R (ms) | p99 (ms) | L = X·R | L/conc | CPU server (lõi) | dòng |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 137,4 | 6,41 | 31,87 | 0,88 | 0,88 | 0,62 | 2 |
| 2 | 426,3 | 4,69 | 11,29 | 2,00 | 1,00 | 1,10 | 3 |
| 4 | 641,1 | 5,18 | 10,61 | 3,32 | 0,83 | 1,94 | 4 |
| **8** | **831,7** | **7,85** | **18,52** | **6,53** | **0,82** | **3,05** | **5** |
| 16 | 747,2 | 17,23 | 53,46 | 12,87 | 0,80 | 3,41 | 6 |
| 32 | 697,7 | 28,94 | 101,93 | 20,19 | 0,63 | 3,57 | 7 |
| 64 | 669,7 | 74,93 | 306,40 | 50,18 | 0,78 | 3,85 | 8 |

Đầu gối: **conc = 8**. Từ 1 lên 8 client, QPS tăng 137 → 832 và p99 vẫn ≤ 18,5 ms. Từ 8 lên 16, QPS *giảm* (832 → 747) trong khi p99 tăng gần 3 lần (18,5 → 53,5 ms). Sau đầu gối chỉ có hàng đợi dài thêm: ở conc=64, mean 74,9 ms, p99 306 ms, QPS vẫn ~670. CPU server dừng ở ~3,4–3,9 lõi; máy chỉ có 8 luồng (4 lõi vật lý) và client Python chạy chung máy, nên tài nguyên cạn ngay sau conc=8. Điểm conc=1 có p99 31,87 ms bất thường: đây là bước đầu tiên của lượt chạy, cache còn lạnh và có 1 lỗi khởi động, nên tôi không dùng điểm này để kết luận.

Kiểm `L=X*R` so với `conc` (định luật Little):
- Trước và tại đầu gối, L xấp xỉ conc: 2,00/2; 3,32/4; 6,53/8 (tỉ lệ 0,82–1,0). Phần thiếu là thời gian client ở ngoài phép đo latency (vòng lặp Python, GIL, chuẩn bị truy vấn), nên L luôn hơi nhỏ hơn conc.
- Sau đầu gối, độ lệch lớn hơn (0,63 ở conc=32) vì chính phía client cũng tranh CPU với Postgres trên cùng máy.
- Cột `errors` bằng `conc` ở nhiều dòng (dòng 4–8; dòng 2 có 1 lỗi). Mỗi client gặp một lỗi, nhiều khả năng ở biên mở/đóng cửa sổ đo. Số này rất nhỏ so với hàng nghìn truy vấn mỗi bước, nên không đổi kết luận về đầu gối. Tuy vậy, ở Phần D (luật `Lỗi = 0`) tôi phải xem lại `error_sample`.

Số replica cho 2 000 TPS giờ cao điểm:
- Điểm cao nhất còn giữ p99 ≤ 25 ms là conc=8: X = 831,7 QPS, p99 = 18,52 ms. Ở conc=16 p99 đã 53 ms, nên **năng lực mỗi replica ≈ 830 QPS**.
- Tối thiểu: 2 000 / 831,7 = 2,40 → **3 replica**. Khi đó mỗi replica gánh ~667 QPS (80% năng lực). Mức này nằm giữa conc=4 (641 QPS, p99 10,6 ms) và conc=8, nên p99 dự kiến 11–19 ms.
- Khuyến nghị: **4 replica (N+1)**. Khi một replica hỏng hoặc đang bảo trì/VACUUM/rebuild index, 3 replica còn lại vẫn giữ p99 ≤ 25 ms. Nếu muốn mỗi replica chạy ≤ 70% năng lực để chừa chỗ cho luồng ghi (insert/xoá ở Phần D): 2 000 / (0,7 × 831,7) = 3,4 → 4 replica, vẫn ra cùng kết quả.
- Giới hạn: số đo đến từ laptop có client và DB chung máy, 95K vector, không có luồng ghi. Replica thật trên server riêng sẽ có năng lực khác, nên cần đo lại trên phần cứng đích.

## Phần B: index và đánh đổi

**B1.** Bảng cấu hình (ít nhất 3, tính cả `pg-hnsw`, có ít nhất 1 Postgres không phải HNSW float32 và 1 Qdrant có nén). Kèm `results/pareto.png`.

Cohere 95 000 vector 768 chiều, k=10, đo QPS closed-loop ở 8 client (`results/sweep.csv`; build/dung lượng/RAM lấy từ cùng dòng, khớp `results/state.json`). RAM là bộ nhớ của cả container (`mem_mb`), không riêng index.

| engine | `--opt` | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | recall | QPS | p99 c=8 (ms) | dòng |
|---|---|---:|---:|---:|---|---:|---:|---:|---:|
| `pg-hnsw` (HNSW float32) | `m=16,ef_construction=64` | 115,7 | 371,1 | 839,4 | `ef_search=20` | 0,9077 | 1 422,5 | 12,20 | 3 |
| `pg-halfvec` (HNSW float16) | `m=16,ef_construction=64` | 112,8 | 185,6 | 890,4 | `ef_search=20` | 0,9041 | 1 465,6 | 11,67 | 16 |
| `pg-vchordrq` (IVF + RaBitQ) | `lists=300,build_threads=4` | 25,3 | 394,4 | 877,5 | `probes=10` | 0,9046 | 933,8 | 19,23 | 11 |
| `qd-int8` (Qdrant HNSW + scalar int8) | `m=16,ef_construct=64` | 19,2 (+26,4 nạp) | 402,0 | 483,9 | `ef=32` | 0,9079 | 909,6 | 11,44 | 22 |

Bảng đã có đủ điều kiện: `pg-hnsw`, một Postgres không phải HNSW float32 (`pg-vchordrq`, thêm `pg-halfvec`) và một Qdrant có nén (`qd-int8`). Đường cong đầy đủ ở `results/pareto.png`: ở vùng recall 0,90–0,98, hai đường HNSW của Postgres nằm trên cùng; `qd-int8` phẳng (QPS gần như không đổi từ `ef=16` đến `ef=64`: 924 → 856) nên vượt `pg-hnsw` từ recall ≈ 0,98 (`ef=256`: 0,9857 / 681,5 QPS so với `ef_search=160`: 0,9901 / 488,1). Qdrant chỉ dùng 1,7–2,2 lõi server (cột `server_cores`, dòng 21–25) so với 3,3–3,8 lõi của Postgres. Nghĩa là Qdrant chưa bão hoà CPU, nút cổ chai nhiều khả năng nằm ở client Python/RPC chạy chung máy; QPS của Qdrant ở đây là cận dưới.

VectorChord so với HNSW: build nhanh hơn **4,6 lần** (25,3 s so với 115,7 s). Đổi lại:
- **QPS thấp hơn ở cùng recall**: tại recall ≥ 0,90 là 933,8 so với 1 422,5 QPS (−34%); tại recall ≈ 0,95 là 731,9 (`probes=20`, dòng 12) so với 1 058,8 (`ef_search=40`, dòng 4), −31%. p99 ở 8 client cũng cao hơn (19,2 so với 12,2 ms) và đã chạm 25,02 ms ở `probes=20`.
- **Recall rơi rất dốc khi `probes` nhỏ** (0,51 ở `probes=1`), nên phải chỉnh `probes` cẩn thận hơn `ef_search`.
- **Index không nhỏ hơn** (394,4 so với 371,1 MB) vì RaBitQ vẫn giữ vector gốc để chấm lại.
- **Tâm cụm IVF học từ dữ liệu lúc build**: khi phân phối dữ liệu trôi (xem B3d) phải train lại, còn HNSW chèn từng điểm vào đồ thị. Ưu điểm build nhanh có giá trị khi phải rebuild thường xuyên (rollback, đổi tham số).

`halfvec`: index giảm từ 371,1 xuống **185,6 MB (−50%)**, đúng tỉ lệ float32 → float16 (2 byte/chiều), build gần như bằng nhau (112,8 so với 115,7 s), recall gần như không đổi (0,9518 so với 0,9549 ở `ef_search=40`). QPS tăng nhẹ ở mọi `ef_search`: +3% ở 20 (1 465,6 so với 1 422,5), +11% ở 40 (1 174,9 so với 1 058,8), +10% ở 80 (837,2 so với 760,2). Lý do: mỗi bước duyệt đồ thị đọc vector của các láng giềng. Vector 768 chiều chiếm 1,5 KB thay vì 3 KB nên mỗi trang 8 KB chứa gấp đôi số nút, index nằm gọn trong `shared_buffers`/page cache hơn, ít trang phải đọc hơn và ít băng thông bộ nhớ hơn cho mỗi phép tính khoảng cách. Tìm kiếm HNSW bị giới hạn bởi truy cập bộ nhớ nhiều hơn bởi phép tính, nên giảm byte thì tăng QPS. Lưu ý: RAM container không giảm (890,4 so với 839,4 MB) vì bảng vẫn lưu float32 (`table_mb` 380,8 trong `results/state.json`); chỉ index được thu nhỏ.

**B2.** Ba lần chạy lại cùng một điểm (cấu hình: `qd-int8`, `ef=64`, 8 client; `results/sweep.csv` dòng 26–28, cộng lượt đầu ở dòng 23):

| lượt | dòng | recall | QPS | p99 c=8 (ms) |
|---|---:|---:|---:|---:|
| lượt trong sweep | 23 | 0,9551 | 855,9 | 13,68 |
| chạy lại 1 | 26 | 0,9551 | 852,1 | 12,09 |
| chạy lại 2 | 27 | 0,9551 | 725,0 | 13,89 |
| chạy lại 3 | 28 | 0,9551 | 697,6 | 27,79 |

- **QPS**: 3 lần chạy lại trong khoảng 697,6–852,1, trung bình 758,2, chênh lệch max–min 154,5 QPS (**≈ 20%** trung bình); tính cả lượt đầu thì 697,6–855,9. QPS giảm dần theo thời gian, nhiều khả năng do laptop nóng lên và hạ xung (Ryzen 7520U, không có tản nhiệt chủ động mạnh), cộng nhiễu từ tiến trình khác trên Windows.
- **recall**: không đổi (0,9551 cả 4 lần). Với cùng một index đã build và cùng truy vấn, tìm kiếm HNSW là tất định, nên dao động recall giữa các lần chạy bằng 0. Dao động recall chỉ xuất hiện khi **build lại** index (xem B3b: cùng `m=16, ef_search=10` mà hai lần build cho recall 0,9387 và 0,9700).
- **p99**: 12,1–27,8 ms, tức đuôi còn nhiễu hơn QPS; một lượt có thể vượt 25 ms dù hai lượt kia ~13 ms.

Khác biệt tối thiểu đáng tin giữa hai cấu hình trên máy này: **QPS chênh > ~20%** (lớn hơn biên độ max–min của 3 lần chạy lại) và nên đo xen kẽ hai cấu hình thay vì đo lần lượt, để nhiệt độ máy không thiên vị bên nào. Ví dụ: `pg-halfvec` hơn `pg-hnsw` 3% ở `ef_search=20` là **không** đáng tin; `pg-hnsw` hơn `pg-vchordrq` 34% ở recall 0,90 là đáng tin. Trong sweep, `qd-int8` `ef=128` (584,0 QPS) thấp hơn `ef=256` (681,5), chính là nhiễu cỡ này. Với recall: trên cùng một index, chênh 0,001 đã có thật; giữa hai lần build khác nhau, cần chênh > ~0,03–0,06 (biên độ giữa các lần build ở B3b). Với p99, nên lấy max của 3 lần chạy để so với SLO 25 ms, không lấy một lượt may mắn.

**B3.** Bảng PaySim (`results/fraud.csv`, k=10, 1 client; mỗi cấu hình HNSW build 2 lần, nên ghi cả hai giá trị build 1 / build 2):

| index | tham số | recall@k | fill | catch@1% | AUC | p99 (ms) | dòng |
|---|---|---:|---:|---:|---:|---:|---:|
| none (exact) | quét tuần tự | 1,0000 | 1,0 | 0,8915 | 0,9796 | 20,89 | 2 |
| hnsw `m=16,ef_construction=64` | `ef_search=5` | 0,4745 / 0,4889 | **0,5006** | 0,8705 / 0,8827 | 0,9620 / 0,9669 | 3,49 / 3,58 | 3 / 8 |
| hnsw `m=16,ef_construction=64` | `ef_search=10` | 0,9387 / 0,9700 | 1,0 | 0,8732 / 0,8825 | 0,9730 / 0,9776 | 3,38 / 3,24 | 4 / 9 |
| hnsw `m=16,ef_construction=64` | `ef_search=40` | 0,9536 / 0,9769 | 1,0 | 0,8831 / 0,8869 | 0,9764 / 0,9785 | 3,93 / 3,05 | 6 / 11 |
| hnsw `m=16,ef_construction=64` | `ef_search=100` | 0,9617 / 0,9811 | 1,0 | 0,8878 / 0,8897 | 0,9783 / 0,9790 | 4,14 / 3,44 | 7 / 12 |
| hnsw `m=4,ef_construction=16` | `ef_search=5` | 0,4017 / 0,4273 | **0,5007 / 0,5002** | 0,8557 / 0,8506 | 0,9504 / 0,9576 | 3,28 / 59,25 | 13 / 17 |
| hnsw `m=4,ef_construction=16` | `ef_search=10` | 0,7072 / 0,7659 | 1,0 | 0,8509 / 0,8661 | 0,9620 / 0,9721 | 3,34 / 16,44 | 14 / 18 |
| hnsw `m=4,ef_construction=16` | `ef_search=40` | 0,7349 / 0,7932 | 1,0 | 0,8612 / 0,8794 | 0,9674 / 0,9745 | 4,68 / 6,88 | 16 / 20 |
| ivfflat `lists=265` | `probes=1` | 0,8779 | 1,0 | 0,8878 | 0,9767 | 5,99 | 21 |
| ivfflat `lists=265` | `probes=2` | 0,9774 | 1,0 | 0,8906 | 0,9793 | 5,76 | 22 |
| ivfflat `lists=265` | `probes=4` | 0,9985 | 1,0 | 0,8913 | 0,9796 | 5,85 | 23 |
| ivfflat `lists=265` | `probes=32` | 1,0000 | 1,0 | 0,8915 | 0,9796 | 11,95 | 25 |

(`ef_search=20` của HNSW ở dòng 5/10/15/19 và `probes=8` ở dòng 24 có số nằm giữa các dòng kề, không đổi kết luận. Một số p99 lẻ rất cao như 59,25 ms ở dòng 17 hay 44,32 ms ở dòng 24 là gai nhiễu đo 1 client trên laptop; p50 của các dòng đó vẫn 2–4 ms.)

- **B3a.** `fill` < 1 ở **mọi lần chạy có `ef_search=5`** (dòng 3, 8, 13, 17): fill ≈ 0,50, tức mỗi truy vấn chỉ nhận ~5 trên k=10 dòng. Lý do: pgvector HNSW giữ danh sách ứng viên động cỡ `ef_search`, và index scan chỉ trả tối đa `ef_search` dòng. Khi `ef_search` < k, `ORDER BY ... LIMIT 10` chỉ nhận được 5 dòng (khi chưa bật iterative scan). **Không có exception, cũng không có warning**: `LIMIT` là giới hạn trên chứ không phải cam kết, SQL trả về ít dòng hơn là hợp lệ. Hệ quả: recall rơi xuống ~0,47 chủ yếu do thiếu dòng chứ không phải do chọn sai, còn model phía sau nhận vector feature thiếu một nửa láng giềng mà không biết. Cách phát hiện trong production:
  1. metric `knn_rows_returned / k` cho từng truy vấn (histogram, cảnh báo khi tỉ lệ truy vấn có fill < 1 > 0);
  2. kiểm tra cấu hình lúc deploy: chặn mọi cấu hình có `ef_search < k`;
  3. theo dõi phân phối điểm model và recall trên một tập truy vấn canary đối chiếu với exact (shadow query) định kỳ.
- **B3b.** Mốc so sánh là exact (recall 1,0; catch 0,8915).
  - (i) HNSW m=16, `ef_search=5`: recall giảm **51–53 điểm %** (còn 0,4745 / 0,4889) nhưng catch chỉ giảm **0,9–2,1 điểm %** (0,8705 / 0,8827).
  - (ii) HNSW m=4 (fill = 1): recall giảm **21–29 điểm %** (0,7072–0,7932 ở `ef_search` 10–40) và catch giảm **1,2–4,1 điểm %** (0,8509–0,8794).
  - So hai cách: m=4 `ef_search=40` có recall *cao hơn* m=16 `ef_search=5` (0,73–0,79 so với 0,47–0,49) nhưng catch *không cao hơn* (0,8612 / 0,8794 so với 0,8705 / 0,8827); AUC thì tương đương (0,9674 / 0,9745 so với 0,9620 / 0,9669). Tính theo mỗi điểm recall mất đi, m=4 làm catch giảm nhiều hơn khoảng 2–4 lần. Hai cách giảm recall **không** làm catch giảm như nhau.
  - Cơ chế: với `ef_search=5` trên đồ thị tốt (m=16), 5 dòng trả về gần như đúng là 5 láng giềng gần nhất; mất vị trí 6–10 nhưng điểm kNN chủ yếu do các láng giềng gần nhất quyết định. Gian lận PaySim tập trung thành cụm chặt trong không gian feature (TRANSFER → CASH_OUT, rút cạn số dư, lỗi số dư đặc trưng; `vlab/bank.py` mô tả mẫu "account drained, balance errors, amount/balance ratio"), nên chỉ 5 láng giềng gần nhất vẫn đủ để bỏ phiếu đúng. Với m=4 `ef_construction=16`, đồ thị thưa và nối kém: đủ 10 dòng nhưng tìm kiếm dễ kẹt ở vùng cục bộ, nên các láng giềng "sai" thay vào **ở mọi thứ hạng, kể cả các vị trí đầu**, và có thể là giao dịch hợp lệ nằm sát biên cụm gian lận, kéo lệch phiếu. Mất đuôi (ef nhỏ) rẻ; sai đầu (đồ thị kém) đắt.
  - Độ nhiễu giữa các lần build: cùng cấu hình mà recall lệch 0,02–0,06 (ví dụ m=4 ef=10: 0,7072 / 0,7659), catch lệch 0,6–1,8 điểm % (m=4 ef=40: 0,8612 / 0,8794). Khoảng cách recall giữa m=16 và m=4 (~0,2) lớn hơn nhiều so với nhiễu, nên chắc chắn. Khoảng cách catch giữa m=16 ef=40 và m=4 ef=40 (0,75–2,6 điểm %) chỉ cùng cỡ với nhiễu build, nên chỉ kết luận được **xu hướng**, cần thêm lần build mới khẳng định được.
  - Thêm một bằng chứng recall và catch không đơn điệu theo nhau: IVFFlat `probes=1` recall 0,8779 nhưng catch 0,8878, cao hơn HNSW m=16 `ef_search=10` build 1 (recall 0,9387, catch 0,8732).
  - **Kết luận cho hội đồng: đặt SLO trên cả hai, với vai trò khác nhau.** catch@1% FPR là chỉ số nghiệp vụ, phải là SLO chính. Nhưng nó cần nhãn gian lận, mà nhãn về chậm (chargeback, khiếu nại tính bằng ngày–tuần), nên không dùng làm cảnh báo thời gian thực được. recall@10 (cộng fill = 1) đo được liên tục bằng shadow query so với exact, nên dùng làm SLO vận hành/guardrail: nếu recall tụt, catch *có thể* tụt. Không được coi recall là chỉ số thay thế catch, vì cùng mức recall có thể ra catch khác nhau tuỳ cách recall bị mất.
- **B3c.** Exact ở PaySim có p99 20,89 ms (dòng 2), vẫn nằm trong 25 ms. ANN mua được:
  1. **Dư địa độ trễ**: HNSW m=16 p99 3–4 ms, IVFFlat `probes=4` 5,85 ms, nhanh hơn 4–6 lần, trả lại ~15–20 ms ngân sách cho các bước khác trong luồng 100 ms ở A1.
  2. **Thông lượng/CPU**: exact tốn ~15 ms CPU cho mỗi truy vấn, nên 2 000 TPS cần ~30 lõi chỉ để quét; ANN cần ít hơn ~5–7 lần.
  3. **Giá trị nghiệp vụ gần như không mất**: IVFFlat `lists=265, probes=4` cho catch 0,8913, AUC 0,9796, gần như bằng exact (0,8915 / 0,9796), với index chỉ 5,0 MB build 0,91 s. Với dữ liệu 10 chiều, IVFFlat là lựa chọn rẻ hơn HNSW (22,9 MB, ~13 s) mà catch tốt hơn.

  Ở **100 triệu giao dịch**: ngoại suy tuyến tính từ A2 (~0,3 µs/dòng), một truy vấn exact mất **~30 s**, vượt ngân sách hơn 1 000 lần; 2 000 TPS sẽ cần cỡ 60 000 lõi. Đây là bất khả thi chứ không phải đắt. ANN tăng chậm: HNSW cỡ log N, IVF với `lists` ~ √N thì mỗi truy vấn chỉ quét `probes/lists` phần dữ liệu. Index cũng phải tính: ngoại suy từ 22,9 MB / ~70K dòng, HNSW 100 triệu dòng ~33 GB, IVFFlat ~7 GB, nên RAM và thời gian build/rebuild thành ràng buộc chính. Cái giá của ANN là mất 0,02–4 điểm % catch tuỳ cấu hình (B3b), phải đo và chấp nhận có chủ đích.
- **B3d.** Tỉ lệ gian lận theo tuần trong PaySim (`data/paysim/paysim-stats.json`, `fraud_rate_by_week`): 0,225% → 0,149% → 0,335% → **1,881% → 2,815%**, tăng ~12 lần từ tuần 2 sang tuần 4. Bộ nhớ kNN chỉ chứa giao dịch tới phân vị 70 của bước giờ, truy vấn nằm sau đó (`lab.py` dòng 302), tức truy vấn rơi vào chính giai đoạn gian lận bùng lên. Khi hồ sơ gian lận trong bộ nhớ "già" đi:
  - các kiểu gian lận mới (tài khoản mule mới, mức tiền khác, chuỗi chiếm tài khoản mới) không có láng giềng gần trong bộ nhớ, nên kNN bỏ phiếu theo giao dịch hợp lệ và **catch giảm**, dù recall vẫn 1,0. Recall chỉ đo "tìm đúng láng giềng trong bộ nhớ", không đo "bộ nhớ còn đúng hay không";
  - tỉ lệ gian lận nền thay đổi làm ngưỡng điểm tại FPR 1% đã hiệu chỉnh trên dữ liệu cũ bị lệch;
  - với index IVF, tâm cụm học từ phân phối cũ cũng trôi, làm cụm mất cân bằng và recall giảm dần, nên phải train lại (`docs/GUIDE.md` mục độ trôi).

  Liên hệ luật độ tươi ở Phần D (`insert_lag_p99_s` ≤ 2 s): gian lận đến theo đợt chiếm tài khoản 2–4 giao dịch của cùng một khách trong 3 bước giờ (`vlab/bank.py`). Nếu giao dịch gian lận đầu tiên đã xác nhận được đưa vào bộ nhớ trong vài giây thì các giao dịch tiếp theo của cùng đợt sẽ có láng giềng gần, nên bắt được. Nếu ghi chậm hàng giờ (batch đêm), cả đợt đã xong trước khi bộ nhớ biết. Độ tươi của vector chỉ giải quyết được một nửa: nhãn gian lận vẫn về chậm, nên còn cần theo dõi catch theo tuần, cửa sổ bộ nhớ trượt hoặc trọng số theo thời gian, và lịch train lại cho IVF. Giới hạn: lab chỉ đo catch tổng trên toàn bộ truy vấn sau mốc chia, không tách theo tuần, và luồng insert của lab cùng phân phối với dữ liệu gốc, nên tôi chưa đo trực tiếp mức catch giảm theo độ trôi.

## Phần C: lọc theo chi nhánh và RLS

Bảng Phần C (`results/branch.csv`): 180 000 giao dịch PaySim 10 chiều, 300 truy vấn, k=10, `ef_search=40`, 1 client. Ba chi nhánh: 1 (9,78%, 17 605 dòng), 18 (1,04%, 1 864 dòng), 95 (0,20%, 358 dòng); số dòng lấy từ cột `plan` của Qdrant. Viết tắt plan: **HNSW** = `HNSW index scan`, **btree** = `btree bitmap + sort`.

| chi nhánh (tỉ lệ) | chế độ | fill | recall | p99 (ms) | `foreign_rows` | `plan` | dòng |
|---|---|---:|---:|---:|---:|---|---:|
| 1 (9,78%) | post-filter | **0,392** | 0,3733 | 5,86 | 0 | HNSW | 2 |
| 1 (9,78%) | iterative-strict | 1,0 | 0,9240 | 7,78 | 0 | HNSW | 3 |
| 1 (9,78%) | iterative-relaxed | 1,0 | 0,9297 | 4,91 | 0 | HNSW | 4 |
| 1 (9,78%) | exact-btree | 1,0 | 1,0000 | 22,41 | 0 | btree | 5 |
| 1 (9,78%) | rls | **0,392** | 0,3733 | 13,90 | 0 | HNSW | 6 |
| 1 (9,78%) | rls-iterative | 1,0 | 0,9240 | 42,73 | 0 | HNSW | 7 |
| 1 (9,78%) | qdrant | 1,0 | 1,0000 | 10,91 | 0 | filtered HNSW (17 605 điểm) | 8 |
| 18 (1,04%) | post-filter | **0,044** | 0,0437 | 3,98 | 0 | HNSW | 9 |
| 18 (1,04%) | iterative-strict | 1,0 | 0,9170 | 54,65 | 0 | HNSW | 10 |
| 18 (1,04%) | iterative-relaxed | 1,0 | 0,9593 | 13,67 | 0 | HNSW | 11 |
| 18 (1,04%) | exact-btree | 1,0 | 1,0000 | 6,37 | 0 | btree | 12 |
| 18 (1,04%) | rls | **0,044** | 0,0437 | 13,66 | 0 | HNSW | 13 |
| 18 (1,04%) | rls-iterative | 1,0 | 0,9170 | 89,23 | 0 | HNSW | 14 |
| 18 (1,04%) | qdrant | 1,0 | 1,0000 | 31,13 | 0 | payload-index scan, exact (1 864 điểm) | 15 |
| 95 (0,20%) | post-filter | 1,0 | 1,0000 | 7,83 | 0 | btree | 16 |
| 95 (0,20%) | iterative-strict | 1,0 | 1,0000 | 4,10 | 0 | btree | 17 |
| 95 (0,20%) | iterative-relaxed | 1,0 | 1,0000 | 7,13 | 0 | btree | 18 |
| 95 (0,20%) | exact-btree | 1,0 | 1,0000 | 17,52 | 0 | btree | 19 |
| 95 (0,20%) | rls | 1,0 | 1,0000 | 19,16 | 0 | btree | 20 |
| 95 (0,20%) | rls-iterative | 1,0 | 1,0000 | 51,69 | 0 | btree | 21 |
| 95 (0,20%) | qdrant | 1,0 | 1,0000 | 7,63 | 0 | payload-index scan, exact (358 điểm) | 22 |

p99 ở đây là 300 truy vấn với 1 client, chỉ chạy 1 lần, nên tôi chỉ kết luận về các khác biệt từ ~2× trở lên. Ví dụ ở chi nhánh 95 mọi chế độ đều chạy cùng một plan btree mà p99 vẫn dao động 4,1–51,7 ms; p50 thì chỉ 3,1–10,8 ms.

- **C1.** `ef_search=40`: HNSW chỉ đưa ra ~40 ứng viên gần nhất trên toàn bảng, sau đó `WHERE branch_id` (hoặc policy RLS) mới lọc. Số dòng còn lại kỳ vọng = 40 × tỉ lệ chi nhánh:

  | chi nhánh | kỳ vọng 40 × tỉ lệ | fill kỳ vọng | fill đo (post-filter = rls) |
  |---|---:|---:|---:|
  | 1 (9,78%) | 3,91 dòng | 0,391 | 0,392 (dòng 2, 6) |
  | 18 (1,04%) | 0,42 dòng | 0,042 | 0,044 (dòng 9, 13) |
  | 95 (0,20%) | 0,08 dòng | 0,008 | **1,0** (dòng 16, 20) |

  Ở chi nhánh 1 và 18, số đo khớp tính tay tới chữ số thứ ba, và `rls` giống hệt `post-filter`: policy RLS chỉ là một bộ lọc sau index, nên RLS **không sửa** được fill. Chi nhánh 95 không theo công thức vì planner bỏ HNSW, chọn btree (xem C2).

  Giao dịch viên ở chi nhánh 1%: trung bình chỉ nhận **0,44 dòng thay vì 10**. Nếu số dòng trả về xấp xỉ phân phối Poisson với trung bình 0,42 thì khoảng e^−0,42 ≈ 66% truy vấn trả về **màn hình trống** ("không có giao dịch tương tự"), phần còn lại thường chỉ 1 dòng (đây là ước lượng của tôi, lab chỉ in fill trung bình). Với luồng chấm điểm gian lận, "không có láng giềng" trông giống khách sạch, nên giao dịch được duyệt mà không ai biết đã thiếu dữ liệu.

  Kiểm thử chỉ đếm "0 dòng của chi nhánh khác" sẽ **báo đạt ở cả 21 dòng** của bảng trên (`foreign_rows = 0` ở mọi chế độ), kể cả `post-filter`/`rls` với recall 0,0437. Một kết quả rỗng thì luôn không rò. Kiểm thử cách ly chỉ kiểm một mặt (không thấy thứ không được thấy), không kiểm mặt kia (thấy đủ thứ phải thấy). CI phải thêm điều kiện: khi chi nhánh có ≥ k dòng thì `len(result) = k` (fill = 1), và recall@k so với exact trên đúng chi nhánh đó ≥ ngưỡng (ví dụ 0,90), chạy riêng cho chi nhánh lớn, vừa, nhỏ.
- **C2.** Ở chi nhánh nhỏ nhất (95, 358 dòng), cả 6 chế độ Postgres đều có plan **`btree bitmap + sort`** (dòng 16–21), kể cả `post-filter` và `rls` vốn không có iterative scan. Planner ước lượng `branch_id = 95` chỉ khớp ~0,2% bảng, nên đọc 358 dòng qua btree rồi tính khoảng cách và sắp xếp thì rẻ hơn duyệt HNSW. Đây là **tìm kiếm chính xác** trên đúng tập dòng của chi nhánh, nên recall = 1,0 và fill = 1,0. Vì thế recall ở đây tốt nhờ planner tình cờ chọn đúng chứ không nhờ cấu hình. Ở chi nhánh 1%, planner vẫn chọn HNSW và recall rơi xuống 0,0437, tức là ngưỡng planner chuyển đường nằm giữa 0,2% và 1%, quá thấp so với nhu cầu.

  Chi phí exact-btree ở chi nhánh 10% (17 605 dòng, dòng 5): p50 13,83 ms, **p99 22,41 ms**, sát ngưỡng 25 ms và gấp ~4,5 lần p99 của `iterative-relaxed` (4,91 ms) ở cùng chi nhánh, chỉ để tăng recall từ 0,93 lên 1,0. Ở chi nhánh 1% (1 864 dòng, dòng 12), exact-btree có p50 4,90 ms, p99 6,37 ms: rẻ hơn cả `iterative-strict` (p99 54,65 ms) lẫn `iterative-relaxed` (13,67 ms) mà recall 1,0. Từ hai điểm này, chi phí exact tăng ~0,6 µs/dòng ở p50 và ~1 µs/dòng ở p99, nên p99 chạm 25 ms ở khoảng **~20 000 dòng**.

  Luật chọn đường đề xuất (theo số dòng của chi nhánh, lấy từ bảng thống kê cập nhật định kỳ, ứng dụng quyết định chứ không phó mặc ước lượng của planner):

  | số dòng chi nhánh | đường | lý do |
  |---|---|---|
  | < ~10 000 (≤ ~5% bảng 180K) | **exact-btree** (`ORDER BY (emb <-> q) + 0`) | recall 1,0, p99 < ~15 ms, còn dư cho tải đồng thời |
  | ≥ ~10 000 | HNSW **`iterative-relaxed` + sắp xếp lại bên ngoài**, có giới hạn `hnsw.max_scan_tuples` | recall ~0,93, p99 ~5 ms ở chi nhánh 10% |
  | mọi cỡ | **cấm `post-filter` thuần** khi `ef_search × tỉ lệ < k` (ở đây là mọi chi nhánh < 25%) | fill < 1 mà không có lỗi |

  Ngưỡng ~10 000 đặt dưới điểm hoà vốn ~20 000 để chừa chỗ cho tải đồng thời: số đo trên là 1 client, còn ở A3 p99 tăng nhiều lần sau đầu gối. Phải đo lại khi dữ liệu tăng, vì ngưỡng tính theo **số dòng tuyệt đối** chứ không theo tỉ lệ.
- **C3.** Ở cả hai chi nhánh dùng HNSW, `iterative-relaxed` **vừa nhanh hơn vừa có recall cao hơn** `iterative-strict`:

  | chi nhánh | strict: recall / p99 | relaxed: recall / p99 |
  |---|---|---|
  | 1 (9,78%) | 0,9240 / 7,78 ms (dòng 3) | 0,9297 / 4,91 ms (dòng 4) |
  | 18 (1,04%) | 0,9170 / 54,65 ms (dòng 10) | 0,9593 / 13,67 ms (dòng 11) |

  Cái phải đánh đổi là **thứ tự**. `strict_order` bảo đảm index trả dòng đúng theo khoảng cách tăng dần, nên mỗi lần quét thêm nó phải giữ thứ tự chặt, bỏ bớt ứng viên lệch thứ tự và quét nhiều hơn trước khi đủ k dòng; ở chi nhánh 1% điều này thành đuôi p99 54,65 ms. `relaxed_order` cho phép dòng ra hơi lệch thứ tự, nên dừng sớm hơn và giữ được nhiều ứng viên đúng hơn. Cả hai đều có fill = 1, khác hẳn post-filter.

  Bản relaxed **bắt buộc sắp xếp lại bên ngoài**: index trả dòng không theo đúng khoảng cách, nên kết quả của `LIMIT k` không có thứ tự đúng. Lab bọc trong `WITH c AS MATERIALIZED (...) SELECT ... ORDER BY d + 0` (`vlab/txstore.py`); `+ 0` cần thiết vì PG 17+ có thể coi thứ tự bên trong là đã đúng và bỏ bước sort. Nếu quên: tập 10 dòng vẫn giống nhau, recall@10 (đo theo tập) không đổi, **nên metric recall không phát hiện được**, nhưng dòng đứng đầu có thể không phải láng giềng gần nhất. Mọi thứ phụ thuộc thứ hạng sẽ sai lặng lẽ: feature "khoảng cách tới láng giềng gần nhất", phiếu bầu có trọng số theo hạng, top-3 hiển thị cho giao dịch viên. Kiểm thử CI cần kiểm thêm `distances` không giảm dần trong mỗi kết quả.

  Ngoài ra, `rls-iterative` có recall giống hệt `iterative-strict` (0,9240 / 0,9170) nhưng p99 cao hơn nhiều (42,73 / 89,23 ms). Chi phí RLS nhìn rõ hơn ở p50: `rls` 9,3–10,2 ms so với `post-filter` 2,6–3,2 ms, tức ~6–7 ms mỗi truy vấn cho transaction, `SET LOCAL ROLE`, `set_config` và đánh giá policy. Khoản này phải tính vào ngân sách 25 ms.
- **C4.** Kết quả `leak` (`results/leak-20261207-223330.json`, chi nhánh thử: 18 với 1 864 dòng). Cột `pass` = true ở cả 8 phép thử chỉ có nghĩa kết quả **đúng như lab dự đoán**: 4 đường lách đã được dựng sẵn để rò, và chúng rò thật.

| phép thử | số dòng thấy | dòng chi nhánh khác | ý nghĩa |
|---|---:|---:|---|
| analyst + `SET LOCAL` branch | 1 864 | 0 | Đường an toàn: thấy đúng và đủ 1 864 dòng của chi nhánh 18 |
| analyst, quên đặt branch | 0 | 0 | Fail-closed: không có `app.branch_id` thì policy so với NULL, trả 0 dòng chứ không trả cả bảng |
| pool: request trước `SET` mức session, request sau quên | 17 605 | **17 605** | **Rò.** `set_config(..., false)` của request trước (chi nhánh 1) còn bám trên connection; request của chi nhánh 18 quên đặt ngữ cảnh nên đọc toàn bộ 17 605 dòng của chi nhánh 1 thay vì 0 dòng |
| view của superuser (`security_invoker=false`) | 180 000 | **178 136** | **Rò toàn bảng.** View chạy bằng quyền owner (superuser), nên RLS bị bỏ qua dù người gọi là `analyst` đã đặt đúng chi nhánh |
| view `security_invoker=true` | 1 864 | 0 | Cách sửa: view chạy bằng quyền người gọi, nên RLS áp dụng |
| hàm `SECURITY DEFINER` (top-k) | 10 | **8** | **Rò.** Hàm trả top-10 của toàn ngân hàng; 8/10 dòng thuộc chi nhánh khác |
| hàm `SECURITY INVOKER` (top-k) | **2** | 0 | Hết rò, nhưng chỉ trả **2/10 dòng**: RLS + HNSW không iterative gặp lại đúng vấn đề fill ở C1. Sửa rò rỉ mà không sửa đường tìm kiếm thì đổi lỗi bảo mật lấy lỗi nghiệp vụ |
| role `BYPASSRLS` (`etl_job`) | 180 000 | **178 136** | Đúng thiết kế cho ETL, nhưng role này thấy cả bảng nên phải được kiểm soát và audit như superuser |

  Cách sửa và kiểm thử CI cho từng đường lách trong bốn đường ở docs/GUIDE.md mục 2.4:

  1. **Connection pool.** Sửa: chỉ đặt ngữ cảnh bằng `set_config('app.branch_id', $b, true)` (tương đương `SET LOCAL`) bên trong transaction của từng request, để ngữ cảnh tự mất khi `COMMIT`/`ROLLBACK`; pool chạy `DISCARD ALL` (hoặc `server_reset_query` của PgBouncer) khi trả connection; middleware từ chối request không có branch. Kiểm thử CI:
     - tĩnh: grep/lint chặn `set_config(..., false)` và `SET app.` không có `LOCAL` trong mã nguồn;
     - động: pool kích thước 1; request 1 cho chi nhánh A chạy xong; request 2 mượn đúng connection đó, **không** đặt branch, chạy `SELECT count(*) FROM tx_branch` dưới role `analyst` → assert `= 0`. Thêm biến thể request 2 đặt chi nhánh B → assert `count(*) FILTER (WHERE branch_id <> B) = 0`.
  2. **View thường.** Sửa: mọi view trên bảng có RLS tạo bằng `WITH (security_invoker = true)` (PG 15+), và owner của view là role thường `NOBYPASSRLS`, không phải superuser. Kiểm thử CI bằng SQL, kết quả phải rỗng:
     ```sql
     SELECT c.oid::regclass FROM pg_class c
     WHERE c.relkind IN ('v','m') AND c.relnamespace = 'public'::regnamespace
       AND NOT coalesce(c.reloptions @> ARRAY['security_invoker=true'], false);
     ```
     Kèm kiểm thử hành vi: với mỗi view, dưới `analyst` + chi nhánh B, assert `count(*) FILTER (WHERE branch_id <> B) = 0` **và** `count(*) =` số dòng thật của B (để không đạt nhờ trả rỗng, xem C1).
  3. **Hàm `SECURITY DEFINER`.** Sửa: dùng `SECURITY INVOKER` (mặc định). Nếu bắt buộc definer (ví dụ cần đọc bảng mà người gọi không có quyền), owner phải là role `NOBYPASSRLS`, hàm tự lọc `WHERE branch_id = current_setting('app.branch_id')::int`, và `SET search_path` cố định. Bên trong hàm top-k phải bật `hnsw.iterative_scan` hoặc theo luật C2 để fill = 1. Kiểm thử CI: `SELECT p.oid::regprocedure FROM pg_proc p WHERE p.prosecdef AND p.pronamespace = 'public'::regnamespace` phải rỗng hoặc chỉ chứa danh sách cho phép đã review; kiểm thử hành vi gọi mọi hàm tìm kiếm dưới `analyst` + chi nhánh B, assert 0 dòng lạ **và** đủ k dòng.
  4. **Role `BYPASSRLS`.** Sửa: ứng dụng kết nối bằng role thường (`analyst`, `NOSUPERUSER NOBYPASSRLS`), không bao giờ bằng `postgres`. `etl_job` chỉ đăng nhập được từ máy ETL (`pg_hba.conf`), mật khẩu trong vault, mọi câu lệnh được ghi log (pgaudit). Kiểm thử CI:
     ```sql
     SELECT rolname FROM pg_roles
     WHERE (rolbypassrls OR rolsuper) AND rolname NOT IN ('postgres','etl_job');  -- phải rỗng
     SELECT rolsuper OR rolbypassrls FROM pg_roles WHERE rolname = current_user;   -- phải false khi chạy bằng tài khoản ứng dụng
     ```
     Kèm cảnh báo khi danh sách role có `BYPASSRLS` thay đổi so với danh sách đã duyệt.
- **C5.** Cột `plan` của Qdrant (dòng 8, 15, 22): ngưỡng `full_scan_threshold` = 100 KB / (10 chiều × 4 B) ≈ **2 560 vector** (`vlab/txstore.py`, `QD_FULL_SCAN_KB = 100`).
  - Chi nhánh 18 (1 864 điểm) và 95 (358 điểm) nằm dưới ngưỡng, nên Qdrant **tính exact** bằng cách quét payload index `branch_id`: recall 1,0.
  - Chi nhánh 1 (17 605 điểm) nằm trên ngưỡng, nên Qdrant đi **filtered HNSW**, tức xấp xỉ. Ở lần đo này recall vẫn đạt 1,0 với fill 1,0. Lý do: payload index được tạo trước khi nạp dữ liệu, nên Qdrant xây thêm cạnh theo giá trị `branch_id` vào đồ thị (filter-aware HNSW), và filter được áp **trong lúc** duyệt đồ thị chứ không phải sau đó như post-filter của pgvector.

  Logic này giống hệt luật C2: tập lọc nhỏ thì quét exact qua index trên trường lọc, tập lọc lớn thì đi đồ thị. Khác biệt là Qdrant quyết định **tự động cho từng truy vấn** theo số điểm khớp, và ngưỡng tính theo số vector tuyệt đối, đúng như tôi đề xuất cho Postgres. Postgres thì để planner tự ước lượng nên chọn sai ở chi nhánh 1%. Ngưỡng ~2 560 của Qdrant thấp hơn ngưỡng ~10 000 tôi đề xuất vì nó tính theo dung lượng (KB), không theo độ trễ đo được. (p99 31,13 ms ở chi nhánh 18 là gai nhiễu 1 client; p50 chỉ 6,84 ms.)

  Qdrant không có RLS: filter `branch_id` chỉ có nếu **client tự gửi**. Request nào quên filter sẽ nhận top-k của toàn ngân hàng, giống hệt đường lách `SECURITY DEFINER`, mà không có lớp chặn fail-closed nào. Cơ chế đề xuất:
  - **Dịch vụ tìm kiếm (gateway) là đường duy nhất tới Qdrant.** Qdrant chỉ nghe trong mạng nội bộ, API key chỉ gateway giữ. Gateway lấy `branch_id` từ claim trong JWT do IdP ký (không lấy từ tham số request) và **tự chèn** `must: [{key: branch_id, match: ...}]` vào mọi truy vấn, bỏ qua filter do client gửi. Thiếu claim thì trả 403 (fail-closed).
  - Cái giá:
    - thêm một chặng mạng (~1–2 ms trong ngân sách 25 ms);
    - gateway thành thành phần trọng yếu phải chạy HA, có log, có kiểm thử;
    - mọi endpoint quản trị của gateway (tìm toàn ngân hàng cho đội chống gian lận trung tâm) chính là một "BYPASSRLS" mới, phải nằm trong danh sách audit.
  - Kiểm thử CI cho gateway: JWT chi nhánh A cộng filter giả chi nhánh B → 0 dòng lạ và đủ k dòng; request không JWT → 403; từ mạng ứng dụng không kết nối thẳng được cổng Qdrant.
  - Phương án khác là **collection riêng cho mỗi chi nhánh**. Cô lập mạnh nhất, quên filter cũng không rò. Nhưng nó tốn index và RAM cho hàng trăm collection, chi nhánh nhỏ có đồ thị quá nhỏ, truy vấn liên chi nhánh của đội chống gian lận phải gộp nhiều collection, và vận hành (migrate, backup) nhân lên theo số chi nhánh. Với ~100 chi nhánh phân bố Zipf như dữ liệu lab, tôi chọn gateway cộng payload index.

## Phần D: cuộc đua giờ cao điểm

Cấu hình nộp (`submission/race-config.json`): `{"team": "2A202603683", "engine": "qd-int8", "opt": "", "set": "ef=64"}`. Build mặc định `m=16, ef_construct=64`, nén scalar int8.

Dòng leaderboard tốt nhất (`results/leaderboard.csv` dòng 2, lượt 1/3 theo `results/race-attempts.csv`) và `results/race-2A202603683-qd-int8-20261207-235921.json`:

| điều kiện | ngưỡng | đo được | đạt |
|---|---|---:|:---:|
| recall@10 trên tập sống sau lượt đua | ≥ 0,90 | 0,9563 | ✓ |
| p99 toàn lượt (16 client) | ≤ 25 ms | **42,52** (p50 16,94; p95 29,96) | ✗ |
| `insert_lag_p99_s` | ≤ 2 s | **6,719** (p50 0,078) | ✗ |
| ghost hit | 0 | 0 | ✓ |
| lỗi | 0 | **16** (cả 16 là `client ready after the measurement window started`) | ✗ |
| ghi kịp | ≥ 95% | 99,6% (2 995/3 000 insert, 239/240 khách) | ✓ |
| **QPS / điểm** | | 824,3 / **0** (`failed: p99,no_errors,fresh`) | |

`insert_lag_p99_s`: **6,719 s** (p50 0,078 s, max 7,318 s) · `erasure_lag_p99_s`: **6,512 s** (p50 0,092 s, max 7,107 s; 656 dòng của 239 khách) · `write_ratio`: **0,996**

Lượt này trượt trên máy của tôi. Ba điều kiện trượt có hai nguyên nhân khác nhau, tôi đã tách bằng các lượt `churn` (tập dượt, `results/churn-*.json`) trước khi dùng lượt race:
- **Lỗi và độ tươi: do môi trường Windows, không do engine.** `vlab/bench.py` cho client 3 s để sẵn sàng (`warm=3.0`). Trên Windows, mỗi tiến trình con được tạo bằng `spawn`, phải import lại `lab.py` (kéo theo pandas, ~2,5 s đo bằng `python -X importtime`) và `qdrant_client` (~2,4 s), và 5 tiến trình khởi động lần lượt. Đo trực tiếp: client Qdrant chỉ sẵn sàng sau 4,9–6,6 s. Ngoài ra, ban đầu `localhost` thử `::1` trước và mất 2,05 s mỗi kết nối vì Docker chỉ mở cổng trên `127.0.0.1`; tôi đã sửa bằng ưu tiên IPv4 nhưng chưa đủ. Writer cũng khởi động trễ nên phải đuổi kịp hàng đợi: insert lag p50 chỉ 0,078 s nhưng p99 6,7 s, tức độ trễ dồn ở đầu lượt chứ không phải Qdrant ghi chậm. Không được sửa `vlab/` (RULES), nên tôi ghi nhận thay vì vá.
- **p99: do năng lực máy, không phụ thuộc giai đoạn khởi động.** Timeline của lượt race (`timeline_p99`) cho p99 31–52 ms ở **mọi** cửa sổ 5 s, kể cả khi đủ 16 client đã chạy. Xem câu 3.

Thứ hạng và điểm SLO lấy từ lượt giảng viên chạy lại trên cùng một máy cho cả lớp; tôi chọn cấu hình theo lập luận dưới đây cho lượt đó, không tối ưu cho laptop này. Tôi còn 2 lượt race chưa dùng, vì thêm lượt trên máy này không thể đạt p99 (câu 3).

Năm câu giải thích, mỗi câu dẫn số đo Phần A–C:
1. **Chọn Qdrant vì nó nuốt được luồng ghi, Postgres thì không.** Dưới đúng tải đua (16 client + 50 insert/s + 4 khách xoá/s), `qd-int8` ghi kịp 99,6–99,8% với insert lag p50 0,08–0,11 s ở mọi lượt dượt (`churn-qd-int8-*.json`). `pg-halfvec` thì tụt hậu: `ef_search=40` có insert lag p50 22,3 s, chỉ ghi được 89,6% (`churn-pg-halfvec-20261207-233959.json`); `ef_search=20` có insert lag p50 8,8 s, ghi được 91% (`churn-pg-halfvec-20261207-235731.json`), cả hai dưới ngưỡng 95%. Lý do nằm ở A3: Postgres đã dùng 3,4–3,9 lõi ở 16–64 client (`results/ramp.csv` dòng 6–8), nên chèn vào đồ thị HNSW 768 chiều phải tranh CPU với chính các truy vấn. Qdrant chỉ dùng 1,7–2,2 lõi server ở B1 (`results/sweep.csv` dòng 21–25) và tách ghi vào segment chưa đánh index (sau race: 97 339 dòng sống, 95 000 đã index), nên ghi không chặn đọc. Postgres có QPS cao hơn ở B1 (1 465,6 so với 909,6 tại recall ≥ 0,90), nhưng QPS là 0 nếu trượt luật ghi kịp.
2. **Chọn `ef=64` chứ không phải `ef=32`, để có biên recall.** `ef=32` là điểm rẻ nhất đạt recall ≥ 0,90 ở B1, nhưng chỉ 0,9079 (`results/sweep.csv` dòng 22), và sau churn còn 0,9107 (`churn-qd-int8-20261207-235502.json`): biên ~0,01. Ở B3b, cùng cấu hình mà hai lần build lệch recall 0,02–0,06 (`results/fraud.csv` dòng 14/18: 0,7072 so với 0,7659), mà giảng viên sẽ build lại index. Biên 0,01 dễ trượt. `ef=64` cho recall 0,9551 tĩnh (dòng 23) và 0,9563 trên tập sống sau race: biên 0,056, lớn hơn nhiễu build. Cái giá về QPS nhỏ: ở 8 client, `ef=32` 909,6 so với `ef=64` 855,9 QPS (−6%), trong khi ở B2 nhiễu giữa các lần chạy đã ~20%.
3. **p99 trượt vì 16 client đã vượt đầu gối của máy này, chứ không vì núm search.** A3 cho đầu gối ở conc=8; từ 8 lên 16 client, p99 nhảy 18,5 → 53,5 ms (`results/ramp.csv` dòng 5–6). Lượt race đúng như Little dự báo: L = X·R = 824,3 × 18,17 ms = 14,98 ≈ 16 client. Tức mỗi truy vấn trung bình đã chờ ~18 ms, so với p50 3,9 ms ở 1 client (`results/sweep.csv` dòng 23), nên phần lớn là xếp hàng. Hạ núm không cứu được: `ef=32` vẫn p99 39,5 ms (`churn-qd-int8-20261207-235502.json`), `pg-halfvec ef_search=20` (điểm có QPS cao nhất ở B1) vẫn 34,0 ms. Máy có 4 lõi vật lý; 16 client Python, writer và DB chạy chung trên đó. Theo A3, một replica chỉ gánh ~830 QPS ở p99 ≤ 25 ms, và lượt race 824,3 QPS chính là con số đó. Đạt p99 ở 16 client cần tách client khỏi DB hoặc thêm lõi (đúng hướng 3–4 replica ở A3), không phải chỉnh `ef`.
4. **Insert lag và erasure lag là cam kết nghiệp vụ, và ở đây chúng hỏng do khởi động trễ chứ không do Qdrant.** p50 của insert lag 0,078 s và erasure lag 0,092 s, gần như tức thời; chỉ p99/max (6,7/7,3 s) vọt lên, cùng cỡ với thời gian writer khởi động trễ. 16 lỗi của lượt đua đều là `client ready after the measurement window started`. Theo B3d, độ tươi quyết định có bắt được các giao dịch tiếp theo của một đợt chiếm tài khoản hay không (2–4 giao dịch trong 3 giờ), nên insert lag p50 ~0,1 s ở trạng thái ổn định là bằng chứng Qdrant đáp ứng được cam kết 2 s khi môi trường không khởi động chậm. Ghost = 0 và 239/240 khách được xoá đủ 656 dòng cho thấy xoá có hiệu lực ngay với truy vấn sau đó. Erasure lag p99 6,5 s vẫn nhỏ hơn rất nhiều so với thời hạn xử lý yêu cầu xoá dữ liệu tính bằng ngày (Phần E).
5. **Qdrant cũng là lựa chọn đúng cho bài toán lọc chi nhánh ở Phần C, với một điều kiện.** Ở C, Qdrant cho fill = 1,0 và recall = 1,0 ở cả ba chi nhánh 9,78% / 1,04% / 0,20% (`results/branch.csv` dòng 8, 15, 22), tự chọn quét exact dưới ~2 560 điểm và đi filtered HNSW trên ngưỡng. Postgres cần luật chọn đường tự viết (C2), và nếu dùng RLS thì tốn thêm ~6–7 ms p50 mỗi truy vấn (dòng 6 so với dòng 2), mà ngân sách 25 ms đã không đủ ở câu 3. Build Qdrant cũng nhanh (19,2 s so với 115,7 s của `pg-hnsw`, B1), giúp rollback/rebuild rẻ. Điều kiện: Qdrant không có RLS, nên phải có gateway chèn filter `branch_id` từ JWT và các kiểm thử CI như mô tả ở C5; đây là chi phí vận hành tôi chấp nhận đổi lấy luồng ghi và fill ổn định.

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

Lựa chọn (pgvector trong Postgres sẵn có / Qdrant tách riêng / kết hợp): **Kết hợp.** Postgres sẵn có giữ bản gốc giao dịch, bảng lineage `customer_id → vector id`, RLS và audit. **Qdrant (`qd-int8`, `ef=64`)** là index tra cứu dẫn xuất từ Postgres, chỉ truy cập qua một gateway. Đề xuất **duyệt có điều kiện**: chưa đạt p99 ở tải đỉnh trên máy đo (mục 1), nên cần đo lại trên phần cứng đích trước khi lên production.

1. **Số đo.**
   - **p99:** 13,68 ms ở 8 client không ghi (`results/sweep.csv` dòng 23); **42,52 ms** ở 16 client có ghi, **trượt** ngưỡng 25 ms (`results/leaderboard.csv`). Theo A3, một node chỉ gánh ~830 QPS ở p99 ≤ 25 ms, nên 2 000 TPS cần 3–4 replica.
   - **QPS tại recall ≥ 0,90:** 909,6 (`ef=32`, recall 0,9079, dòng 22). Cấu hình chọn có recall 0,9563 trên tập sống sau lượt đua.
   - **catch@1%:** lab chỉ đo trên Postgres: HNSW m=16 `ef_search=40` cho 0,8831 / 0,8869 so với exact 0,8915 (`results/fraud.csv` dòng 6/11/2). **Chưa đo catch trên Qdrant.**
   - **fill ở chi nhánh 1%:** Qdrant 1,0, recall 1,0 (`results/branch.csv` dòng 15); pgvector post-filter/RLS chỉ 0,044 (dòng 9/13).
2. **Cô lập chi nhánh.**
   - **Postgres:** RLS `FORCE`, fail-closed, ứng dụng chạy bằng role `analyst` (NOBYPASSRLS). Đã kiểm 8 phép thử (`results/leak-*.json`): 4 đường lách đều rò như dự đoán, gồm pool 17 605 dòng, view của superuser 178 136, `SECURITY DEFINER` 8/10, `BYPASSRLS` 178 136. Mỗi đường có cách sửa và kiểm thử CI (C4).
   - **Qdrant:** không có RLS. Gateway lấy `branch_id` từ JWT và tự chèn filter; Qdrant chỉ nghe trong mạng nội bộ (C5).
   - **Rủi ro còn lại:** gateway thành điểm cô lập duy nhất cho Qdrant, nên endpoint tìm toàn ngân hàng tương đương một `BYPASSRLS` mới; lượt đua không đo rò rỉ; kiểm thử "0 dòng lạ" không bắt được kết quả rỗng, nên CI phải kiểm thêm fill = 1.
3. **Dữ liệu nhạy cảm và quyền xoá.**
   - **Phân loại:** lịch sử giao dịch là **dữ liệu nhạy cảm** (NĐ 356/2025, Điều 4 khoản 1 điểm k), nên phải phân quyền hạn chế và có biện pháp bảo mật (Điều 4 khoản 2). Vector tính từ giao dịch của một khách, lại nối được với `customer_id` qua lineage, nên vẫn "giúp xác định" khách đó: tôi coi nó là dữ liệu cá nhân, **không** coi là đã khử nhận dạng (Luật 91/2025, Điều 2 khoản 1; Điều 12 khoản 1: dữ liệu mã hoá vẫn là dữ liệu cá nhân).
   - **Cơ chế xoá:** yêu cầu xoá (Luật 91, Điều 4 khoản 1 điểm d; Điều 14 khoản 1) đi theo `customer_id`. Tra lineage lấy mọi vector id, xoá trong Qdrant và Postgres, rồi ghi log (NĐ 356, Điều 8).
   - **Thời hạn:** đo được `erasure_lag_p99_s` = 6,5 s (p50 0,09 s; 239 khách, 656 dòng, 0 ghost). Thời hạn là phản hồi trong 2 ngày làm việc và thực hiện trong 20 ngày (NĐ 356, Điều 5 khoản 4), nên nút thắt là **quy trình** (xác minh danh tính, kiểm tra ngoại lệ giữ lại), không phải kỹ thuật.
   - **Biến mất khỏi đĩa:** xoá logic chưa phải xoá vật lý. Sau `VACUUM` (36–70 s), Postgres có 0 dead row nhưng bảng vẫn 391,6 MB: trang chỉ được đánh dấu tái sử dụng, byte cũ vẫn còn tới khi bị ghi đè. Qdrant chỉ gỡ điểm khi optimizer gộp segment (một lượt dượt: đĩa 638 → 405 MB sau optimizer). Ngoài ra dữ liệu còn trong WAL, snapshot và backup.
   - **"Biện pháp an toàn, chặn khôi phục" (Luật 91, Điều 14 khoản 3):** vì vậy cần thêm mã hoá đĩa và backup, `VACUUM`/optimizer theo lịch, và vòng đời backup có hạn. Lệnh xoá chỉ được báo "hoàn tất" khi bản backup cuối cùng còn chứa dữ liệu đó đã hết hạn.
   - **Ngoại lệ giữ lại:** Điều 14 khoản 2 loại trừ các trường hợp ở Điều 19, như phòng, chống tội phạm (Điều 19 khoản 1 điểm b; ví dụ ca gian lận đã xác nhận đang điều tra) hoặc thời hạn lưu theo luật chuyên ngành (lab không kết luận thời hạn này). Khi đó giao dịch giữ lại trong Postgres ở **vùng lưu trữ cách ly**, chỉ role điều tra có quyền đọc. Vector **bị gỡ khỏi Qdrant** để không còn tham gia tra cứu, trừ ca gian lận đã xác nhận còn dùng làm mẫu có căn cứ Điều 19. Ngân hàng phải thông báo cho khách lý do không xoá (Điều 14 khoản 5).
4. **Vận hành theo TT 09/2020** (chưa xác minh các văn bản sửa đổi sau 2020).
   - **Cấp độ:** bước tra cứu nằm trong luồng phê duyệt thẻ 24/7, không chấp nhận ngừng ngoài kế hoạch, nên **tối thiểu cấp độ 3** (Điều 5 khoản 4 điểm c). Nếu ngân hàng có từ 10 triệu khách thì là **cấp độ 4** (khoản 5 điểm b). Cấp độ lấy theo thành phần cao nhất (khoản 7), nên Qdrant chịu cùng cấp với luồng phê duyệt.
   - **Loại thông tin và mã hoá:** vector là "thông tin cá nhân" (Điều 4 khoản 3, thông tin giao dịch). Tôi xếp thêm vào "thông tin bí mật" theo quy định nội bộ (khoản 4), nên **bắt buộc mã hoá khi lưu và truyền** (Điều 8 khoản 3) và cần phương án chống thất thoát dữ liệu (Điều 8 khoản 4).
   - **Sao lưu (Điều 22):** sao lưu tự động trong 24 giờ, đưa ra nơi khác chậm nhất ngày làm việc kế tiếp, thử khôi phục ít nhất mỗi năm. Index Qdrant còn dựng lại được từ Postgres (build 19,2 s + nạp 26,4 s cho 95K vector, `results/state.json`).
   - **Log (Điều 26):** ghi đăng nhập, thay đổi cấu hình, truy cập dữ liệu, lỗi và hiệu năng; lưu 3 tháng trực tuyến tập trung và 1 năm sao lưu; quản trị viên không sửa được log của chính mình; đồng bộ thời gian. Qdrant không log truy vấn theo người dùng, nên **gateway phải ghi log** từng truy vấn kèm danh tính và chi nhánh.
   - **Tài khoản (Điều 28, 30):** mỗi tài khoản dịch vụ (gateway, `etl_job` có BYPASSRLS) gán một người chịu trách nhiệm và chỉ dùng đúng mục đích; tài khoản quản trị đi qua máy trung gian, có giới hạn thời gian và bị giám sát; phân quyền tối thiểu.
   - **Thêm một hệ thống (Qdrant) phải làm thêm:**
     - tài liệu thiết kế an toàn, kế hoạch và báo cáo kiểm thử được duyệt trước khi lên production (Điều 37);
     - kiểm tra an toàn trước production và định kỳ (Điều 42);
     - tách môi trường production khỏi phát triển và kiểm thử (Điều 20 khoản 3);
     - quy trình vận hành riêng (Điều 20 khoản 1);
     - hệ thống dự phòng thay được hệ chính trong 4 giờ (Điều 49–52).
5. **Rollback** (Điều 41 yêu cầu phương án khôi phục cho mỗi thay đổi).
   - **Cách làm:** triển khai blue–green bằng alias collection của Qdrant. Index mới chạy song song (shadow) và được so recall với exact trên tập canary trước khi chuyển alias. Collection cũ giữ ít nhất 1 chu kỳ đánh giá catch.
   - **Thời gian:** nếu catch giảm, chuyển alias về bản cũ mất **dưới 1 phút**, không phải build. Nếu bản cũ đã bị xoá thì phải dựng lại từ Postgres: 45,6 s cho 95K vector; ngoại suy tuyến tính, cỡ **≥ 13 giờ** cho 100 triệu vector.
   - **Điểm yếu:** catch cần nhãn gian lận, mà nhãn về chậm hàng ngày tới hàng tuần (B3b, B3d). Vì vậy phát hiện sớm phải dựa vào recall và fill trên shadow traffic, rồi xác nhận bằng catch hằng tuần.
6. **Giới hạn của bằng chứng.**
   - PaySim là dữ liệu mô phỏng, 10 chiều; catch đo trên Postgres, chưa đo trên Qdrant.
   - Cohere 768 chiều chỉ là proxy độ khó, không phải vector giao dịch.
   - Đo closed loop nên đánh giá thấp đuôi độ trễ, trong khi luồng thẻ thật là open loop. p99 thật còn cao hơn 42,5 ms.
   - 95K–180K vector nằm gọn trong RAM; ở 100 triệu dòng, index (~33 GB với HNSW, ngoại suy ở B3c) và thời gian rebuild thay đổi bài toán.
   - Mọi số đo đến từ một laptop 4 lõi vật lý chạy Windows, client và DB chung máy, nhiều phép đo chỉ 1 lần (nhiễu QPS ~20%, B2). Lượt đua trượt một phần vì tiến trình client khởi động chậm trên Windows, không do engine.
   - Ghi chú pháp lý là tóm tắt của người soạn lab, không phải tư vấn pháp lý; cần pháp chế xác nhận.

## Ghi chú dùng AI

- Hướng dẫn các bước cần làm từng CP
- Sửa lỗi khi set up
- Cách ghi report
