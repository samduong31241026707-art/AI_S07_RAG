# Đề tài S07 — Thực nghiệm truy xuất Okapi BM25 cho hệ thống RAG (Nhóm 14 — UEH)

Kho mã nguồn và dữ liệu thực nghiệm cho báo cáo học phần **Nhập môn Trí tuệ nhân tạo** (`26C1INF50904202`), Đại học Kinh tế TP. Hồ Chí Minh (UEH), giảng viên hướng dẫn **TS. Hồ Thị Thanh Tuyến**.

- **Tên đề tài:** Sinh tăng cường truy xuất (RAG) tạo câu trả lời của LLM dựa trên tài liệu (`S07`)
- **Nhóm thực hiện:** Nhóm 14 (Dương Hoàng Sâm, Tiêu Lâm Định Quốc, Triệu Nguyễn Huỳnh Khang)

---

## 1. Phạm vi mã nguồn và nguồn tham chiếu BM25

Notebook trong kho này bám sát yêu cầu **Mục II.4 của đề tài S07**: xây dựng hệ thống truy xuất gọn nhẹ bằng **Okapi BM25**, đánh giá **HitRate@k** và **Recall@k** trên 4 cấu hình (`E1–E4`: 2 kích thước đoạn `150` / `300` từ × 2 giá trị `Top-3` / `Top-5`), vẽ 2 biểu đồ và trích danh sách ca truy xuất thiếu để phân tích lỗi.

### Nguồn tham chiếu thuật toán và mã nguồn
- **Cơ sở công thức toán học và tham số mặc định ($k_1 = 1,5$, $b = 0,75$):** Robertson, S., & Zaragoza, H. (2009). *The Probabilistic Relevance Framework: BM25 and Beyond*. Foundations and Trends in Information Retrieval, 3(4), 333–389.
- **Thư viện cài đặt lõi mã nguồn mở:** [`rank-bm25`](https://github.com/dorianbrown/rank_bm25) phiên bản `0.2.2` (lớp `BM25Okapi`) của Dorian Brown (2020), giấy phép **Apache License 2.0**.
- **Phần nhóm tự triển khai:** Bộ tách từ tiếng Việt chuẩn Unicode NFC giữ dấu và bảo toàn ký hiệu thuật toán (`A*`, `IDA*`, `MA*`, `SMA*`, `Alpha-Beta`), các hàm kiểm thử đơn vị (`check()`) tham khảo phong cách bài thực hành môn học, vòng lặp đánh giá 4 cấu hình và vẽ biểu đồ.

*(Các nội dung ngoài phạm vi lập trình truy xuất được thực hiện minh bạch: ví dụ tính toán số `RAG-Sequence` so với `RAG-Token` ở Mục 3.4 báo cáo được giải tay từng bước từ 3 điểm BM25 thực nghiệm của câu `Q04`; đối chứng 10 câu hỏi trên ChatGPT được thực hiện trực tiếp trên giao diện web và lưu kết quả tại `outputs/nhat_ky_doi_chung_llm.xlsx`.)*

---

## 2. Cấu trúc thư mục

```text
ueh-ai-nhom14-s07-rag/
├── README.md
├── requirements.txt
├── notebooks/
│   └── BM25_RAG_S07_Nhom14_Run.ipynb          # Notebook 6 ô mã nguồn chạy Okapi BM25 (kèm kết quả đã chạy)
├── data/
│   ├── kho_150_tu.csv                         # Kho dữ liệu tiếng Việt chia đoạn ~150 từ (41 đoạn)
│   ├── kho_300_tu.csv                         # Kho dữ liệu tiếng Việt chia đoạn ~300 từ (22 đoạn)
│   ├── bo_20_cau_hoi_chuan.csv                # Bộ 20 câu hỏi đánh giá kèm mã đoạn chuẩn
│   ├── Quản lý kho dữ liệu.xlsx               # Danh mục 6 nguồn học liệu mở tiếng Việt và giấy phép
│   ├── Bộ 20 câu hỏi.xlsx                     # Bản Excel bộ 20 câu hỏi và đáp án tham chiếu
│   └── Báo cáo kiểm tra chất lượng dữ liệu.md # Báo cáo kiểm tra chất lượng dữ liệu
└── outputs/
    ├── ket_qua_truy_xuat.csv                  # Nhật ký 80 lượt truy xuất (4 cấu hình × 20 câu)
    ├── bang_danh_gia_chi_so.xlsx              # Bảng tổng hợp HitRate@k, Recall@k và theo 4 nhóm câu hỏi
    ├── nhat_ky_doi_chung_llm.xlsx             # Nhật ký đối chứng trực tiếp 10 câu trên ChatGPT (12/12/2026)
    └── charts/
        ├── hinh_2_1_quy_trinh_rag.png         # Hình 2.1: Sơ đồ quy trình 6 bước RAG và điểm lỗi
        ├── hinh_4_1_so_sanh_E1_E4.png         # Hình 4.1: So sánh HitRate@k và Recall@k (E1–E4)
        └── hinh_4_2_recall_theo_nhom.png      # Hình 4.2: Recall@k theo 4 nhóm câu hỏi
```

---

## 3. Tóm tắt kết quả thực nghiệm BM25 (20 câu hỏi)

| Cấu hình | Kích thước đoạn | Top-k | HitRate@k | Recall@k | Số câu đủ bằng chứng |
|---|---:|---:|---:|---:|---:|
| **E1** | 150 từ (41 đoạn) | 3 | 100,00% | 85,42% | 13/20 |
| **E2** | 150 từ (41 đoạn) | 5 | 100,00% | 93,33% | 17/20 |
| **E3** | 300 từ (22 đoạn) | 3 | 100,00% | 95,83% | 18/20 |
| **E4** | 300 từ (22 đoạn) | 5 | 100,00% | 98,33% | 19/20 |

---

## 4. Hướng dẫn chạy lại

### Chạy trên Google Colab (khuyến nghị)
1. Mở `notebooks/BM25_RAG_S07_Nhom14_Run.ipynb` bằng Google Colab.
2. Tải 3 tệp trong `data/` (`kho_150_tu.csv`, `kho_300_tu.csv`, `bo_20_cau_hoi_chuan.csv`) lên thanh Tệp bên trái.
3. Chọn **Thời gian chạy → Chạy tất cả** (*Runtime → Run all*).

### Chạy cục bộ (VS Code / Jupyter)
```bash
pip install -r requirements.txt
jupyter notebook notebooks/BM25_RAG_S07_Nhom14_Run.ipynb
```
