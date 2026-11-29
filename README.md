# Mẫu báo cáo LaTeX

Báo cáo Simple OS HK261 gồm 9 chương. Nội dung đã viết được giữ lại; các phần thiếu có hướng dẫn TODO trong source LaTeX.

- `report.tex`: file chính; sửa tên môn học, tên báo cáo, giảng viên và sinh viên tại đây.
- `content.tex`: nối các phần theo thứ tự mục lục; không cần sửa khi bổ sung nội dung trong các file có sẵn.
- `sections/`: mỗi mục chính có một file `.tex`; mỗi mục con nằm trong thư mục cùng tên với mục chính. Viết nội dung tại các dòng `% TODO`.
- `graphics/`: chứa hình ảnh; giữ sẵn logo trường `hcmut.png`.
- `refs/references.bib`: thêm tài liệu tham khảo khi cần, rồi bật phần bibliography trong `report.tex`.
- `hcmut-report.cls`, `hcmut-report-vi.cls`: định dạng của trường; file chính hiện dùng `hcmut-report`.
- `codespace.sty`: định dạng mã nguồn tùy chọn.

Biên dịch bằng pdfLaTeX (cần bộ LaTeX hỗ trợ tiếng Việt):

```powershell
pdflatex -interaction=nonstopmode -halt-on-error report.tex
pdflatex -interaction=nonstopmode -halt-on-error report.tex
```

Trong VS Code có LaTeX Workshop, chọn recipe `pdfLaTeX` để biên dịch hai lượt và cập nhật mục lục.

## Cấu trúc nội dung

Tên file bám theo tiêu đề trong báo cáo, dùng chữ không dấu và dấu gạch dưới. File mục chính bắt đầu bằng số chương; file mục con bắt đầu bằng số chương và số mục, ví dụ `03_01_hien_thuc.tex` tương ứng mục 3.1. Mỗi chương có một thư mục cùng tên để chứa các mục con.

- `sections/00_phan_cong_cong_viec_trong_nhom.tex`: Phân công công việc trong nhóm.
- `sections/01_gioi_thieu.tex`: Giới thiệu.
- `sections/02_giao_dien_system_call.tex`: Giao diện system call.
- `sections/03_cpu_scheduler_multilevel_queue_mlq.tex`: CPU Scheduler - Multilevel Queue (MLQ).
- `sections/04_quan_li_bo_nho_tach_biet_user_kernel_space.tex`: Quản lý bộ nhớ và Kernel Isolation.
- `sections/05_multilevel_paging_64_bit_5_level.tex`: Multilevel Paging (64-bit, 5-level).
- `sections/06_co_processor_asynchronous_dma.tex`: Co-processor & Asynchronous DMA.
- `sections/07_synchronization.tex`: Synchronization.
- `sections/08_kiem_thu_tich_hop_va_danh_gia.tex`: Kiểm thử tích hợp và đánh giá hệ thống.
- `sections/09_ket_luan.tex`: Kết luận.

Ví dụ: viết phần hiện thực bộ lập lịch tại `sections/03_cpu_scheduler_multilevel_queue_mlq/03_01_hien_thuc.tex`; phần kết quả tại `sections/03_cpu_scheduler_multilevel_queue_mlq/03_02_ket_qua_mo_phong_va_giai_thich.tex`.

Giữ các lệnh `\section`, `\subsection` và `\input` đã có để đánh số và cập nhật mục lục tự động. Biên dịch file chính `report.tex`.

## Hướng dẫn hoàn thiện HK261

- Đọc [REPORT_CONTENT_PLAN.md](REPORT_CONTENT_PLAN.md) để xem người phụ trách, hình/bảng, test cần có và tình trạng từng mục.
- Các dòng `% TODO` là hướng dẫn trong source, không xuất hiện trong PDF. Những bảng Chưa chạy/Chưa đo là mẫu chưa có kết quả.
- Chương 6 dành cho Co-processor/DMA; Synchronization chuyển sang chương 7, kiểm thử tích hợp ở chương 8, Kết luận ở chương 9.
- Mô tả cũ về môi trường macOS và Kết luận cũ được giữ trong khối `\iffalse ... \fi` để đối chiếu; chỉ công bố lại sau khi có evidence.
- Câu hỏi/trả lời cũ giữ nguyên câu chữ. Nhận định về log/PID, kết quả chạy, allocator và công cụ cần source/tài liệu/log HK261 trước khi duyệt.
- `macOS-style memory layout` là mô hình địa chỉ; không chứng minh nhóm dùng macOS làm host.
- Không điền PASS hoặc VERIFIED chỉ vì LaTeX biên dịch thành công. Ghi lệnh, commit, input, expected/actual và đường dẫn log thật.
