# Kế hoạch hoàn thiện báo cáo Simple OS HK261

Đây là kế hoạch viết và kiểm chứng, không phải biên bản kiểm thử OS. Mã nguồn Simple OS, đề bài gốc và log/testbench HK261 chưa có trong các file LaTeX đã kiểm tra; mô tả kỹ thuật cần đối chiếu trước khi công bố.

## Quy ước tình trạng

- `TODO`: chưa viết, mới có khung/hướng dẫn.
- `DRAFT`: đã có bản thảo, cần nhóm rà soát.
- `NEEDS EVIDENCE`: cần source, tài liệu hoặc log để xác nhận nhận định.
- `READY FOR REVIEW`: tác giả đã viết và gắn đủ nguồn, chờ review.
- `VERIFIED`: chỉ dùng sau kiểm chứng có evidence; hiện không có mục nào được gán trạng thái này.

## Mục lục mới

1. Giới thiệu
2. Giao diện system call
3. CPU Scheduler - Multilevel Queue (MLQ)
4. Quản lý bộ nhớ và Kernel Isolation
5. Multilevel Paging (64-bit, 5-level)
6. Co-processor & Asynchronous DMA
7. Synchronization
8. Kiểm thử tích hợp và đánh giá hệ thống
9. Kết luận

## Kế hoạch theo mục

Chapter | Section | Nội dung cần viết | Thành viên | Hình/Bảng cần có | Test cần có | Tình trạng
--- | --- | --- | --- | --- | --- | ---
Không đánh số | [Phân công nhóm](sections/00_phan_cong_cong_viec_trong_nhom.tex) | Giữ nguyên bảng thành viên và mức đóng góp; nhóm tự xác nhận mức phân công | Cả nhóm | Bảng phân công hiện có | Không áp dụng cho kiểm thử OS | DRAFT
1 | [1.1. Tổng quan về Simple OS](sections/01_gioi_thieu/01_01_tong_quan_ve_simple_os.tex) | Đặt phạm vi HK261 và giới thiệu đủ các thành phần trước khi đi vào hiện thực. CPU, Loader, Scheduler, Kernel, Memory Manager, Co-processor và DMA; phân biệt mục tiêu thiết kế với chức năng đã kiểm chứng. | Trần Nguyễn Việt Hưng; Đặng Tiến Đạt | Đối chiếu sơ đồ tổng thể ở mục 1.4. Bảng ánh xạ thành phần - vai trò - file mã nguồn, bổ sung sau khi có source. | Dẫn tới test tích hợp ở chương 8; chỉ gắn kết quả khi có log. | NEEDS EVIDENCE
1 | [1.2. Luồng xử lý của hệ thống (System Datapath)](sections/01_gioi_thieu/01_02_luong_xu_ly_cua_he_thong_system_datapath.tex) | Bổ sung nhánh DMA bất đồng bộ vào datapath hiện có. CPU gửi yêu cầu DMA rồi có thể tiếp tục thực thi nếu thiết kế cho phép; Co-processor truyền dữ liệu; completion/callback là một nhánh riêng. | Trần Nguyễn Việt Hưng; Đặng Tiến Đạt | Sequence Diagram hoặc Timeline CPU - DMA; giữ sơ đồ LOAD/SCHEDULE làm ngữ cảnh. Bảng sự kiện gồm request ID, CPU/thread, thời điểm submit và completion nếu có công cụ đo. | Log chứng minh có hoạt động CPU giữa submit và completion; thử yêu cầu không hợp lệ và shutdown. | NEEDS EVIDENCE
1 | [1.3. Môi trường phát triển (Development Environment)](sections/01_gioi_thieu/01_03_moi_truong_phat_trien.tex) | Đã điền môi trường Ubuntu Linux trên VMware, VS Code, C/C++, GCC/G++, Makefile, pthread, Verilator và quản lý phiên bản Git/GitHub theo mô tả người dùng. Phân biệt môi trường phát triển với macOS-style memory layout. | Trần Nguyễn Việt Hưng; Đặng Tiến Đạt | Lệnh make os/make dma và các thư mục src/include/input, os/run.sh được nêu như nguồn; chưa thêm phiên bản công cụ hoặc số liệu build. | Chưa chạy lại build Simple OS trong lần biên tập này. | DRAFT
1 | [1.4. Kiến trúc tổng thể của Simple OS](sections/01_gioi_thieu/01_04_kien_truc_tong_the.tex) | Hướng dẫn trình bày kiến trúc toàn hệ thống đã đối chiếu mã nguồn. Vai trò Loader, Scheduler, CPU, Kernel, Memory Manager, Co-processor/DMA Controller; luồng điều khiển và luồng dữ liệu. | Trần Nguyễn Việt Hưng; Đặng Tiến Đạt; Nguyễn Phúc Vĩnh | BẮT BUỘC sơ đồ kiến trúc tổng thể, chú thích từng đường giao tiếp, kiểu địa chỉ và chiều dữ liệu; chưa tạo hình nếu chưa kiểm tra source. Bảng thành phần - giao diện - loại địa chỉ - nguồn bằng chứng. | Trace một truy cập CPU và một DMA request trên cùng bộ nhớ; đối chiếu ownership và validation. | TODO
2 | [2.1. Hiện thực](sections/02_giao_dien_system_call/02_01_hien_thuc.tex) | Giải thích đường đi system call và các ranh giới validation. Dispatch syscall, syscall 17 và memory operation; PID passing, ownership và error status. | Trần Nguyễn Việt Hưng | Sequence Diagram user library - syscall dispatcher - kernel handler. Bảng syscall/operation, tham số, điều kiện hợp lệ và lỗi trả về theo code. | Syscall đúng/sai, invalid PID/VMA, size/address ngoài giới hạn và copy hai chiều User/Kernel. | TODO
2 | [2.2. Kết quả mô phỏng và giải thích](sections/02_giao_dien_system_call/02_02_ket_qua_mo_phong_va_giai_thich.tex) | Đã bổ sung đầu vào sc1, log có dòng OBS và phân tích testcase os_syscall_list. Giữ các quan sát os_syscall/os_sc và phân biệt kết quả chức năng với exact match của snapshot cũ. | Trần Nguyễn Việt Hưng | Log thực nghiệm và bảng giải thích Loader, dispatch, danh sách syscall, mã trả về và kết thúc. | os_syscall_list đạt chức năng liệt kê syscall 0 theo log do người dùng cung cấp; chưa kết luận các kiểm thử syscall 17/isolation đạt. | DRAFT
2 | [2.3. Trả lời câu hỏi](sections/02_giao_dien_system_call/02_03_tra_loi_cau_hoi.tex) | Bảo toàn nguyên văn nội dung đã viết và bổ sung nguồn kiểm chứng. Giữ toàn bộ câu hỏi, câu trả lời, bảng và nhận định cũ để nhóm rà soát. | Trần Nguyễn Việt Hưng | Giữ các hình đã có; không lấy ảnh học kỳ trước làm kết quả hiện tại. Giữ các bảng cũ, thêm nguồn khi nhóm có evidence. | Kiểm tra những ca được bản thảo viện dẫn; chưa có log thì chưa coi là đã chạy. | NEEDS EVIDENCE
3 | [3.1. Hiện thực](sections/03_cpu_scheduler_multilevel_queue_mlq/03_01_hien_thuc.tex) | Mô tả thuật toán MLQ theo cấu trúc và quy tắc của source cuối. MLQ ready queue, priority levels, time quantum, queue rotation, CPU preemption và re-enqueue. | Trần Văn Minh Triết | Sơ đồ luân chuyển queue và trạng thái tiến trình. Priority, quota/slot, quantum và quy tắc chuyển queue; chỉ điền công thức đã thấy trong code. | Cùng/khác priority, queue rỗng, hết slot, preemption, nhiều CPU dispatch đồng thời. | DRAFT
3 | [3.2. Kết quả mô phỏng và giải thích](sections/03_cpu_scheduler_multilevel_queue_mlq/03_02_ket_qua_mo_phong_va_giai_thich.tex) | Testcase sched_0.ram1MiB: một CPU, quantum 2, bốn tiến trình priority 4/0. Đã phân tích lựa chọn ưu tiên, Round Robin và hoàn tất. | Trần Văn Minh Triết | Trích đoạn log, sơ đồ thứ tự lệnh được dựng từ OBS và bảng PID/priority/PC/số lệnh/mốc hoàn tất. | 52 lệnh trả rc=0, PC liên tiếp; thứ tự kết thúc 3-4-1-2. Đạt chức năng theo log người dùng cung cấp; không suy ra độ trễ thực từ nhãn Time slot. | DRAFT
3 | [3.3. Trả lời câu hỏi](sections/03_cpu_scheduler_multilevel_queue_mlq/03_03_tra_loi_cau_hoi.tex) | Bảo toàn nguyên văn nội dung đã viết và bổ sung nguồn kiểm chứng. Giữ toàn bộ câu hỏi, câu trả lời, bảng và nhận định cũ để nhóm rà soát. | Trần Văn Minh Triết | Giữ các hình đã có; không lấy ảnh học kỳ trước làm kết quả hiện tại. Giữ các bảng cũ, thêm nguồn khi nhóm có evidence. | Kiểm tra những ca được bản thảo viện dẫn; chưa có log thì chưa coi là đã chạy. | NEEDS EVIDENCE
4 | [4.1. Hiện thực](sections/04_quan_li_bo_nho_tach_biet_user_kernel_space/04_01_hien_thuc.tex) | Tổ chức mô tả quản lý bộ nhớ và Kernel Isolation thành bốn tiểu mục. Virtual layout, user allocation, kernel allocation và copy qua ranh giới User/Kernel. | Nguyễn Phúc Vĩnh; Trần Đình Ý; Trần Nguyễn Việt Hưng | Sơ đồ layout và ranh giới ownership. Bảng vùng nhớ và quyền truy cập; không tự điền base/limit. | Kết nối các nhánh hiện thực với bộ test ở mục 4.2. | DRAFT
4 | [4.1.1. Tổ chức không gian địa chỉ và các cấu trúc quản lý bộ nhớ](sections/04_quan_li_bo_nho_tach_biet_user_kernel_space/04_01_hien_thuc.tex) | Giải thích layout thực tế và phân loại allocation. Small, Medium, Large VMA; base/limit và tiêu chí phân loại kích thước; macOS-style layout nếu đề và code hỗ trợ. | Nguyễn Phúc Vĩnh | Sơ đồ các dải địa chỉ và ranh giới User/Kernel. VMA, base, limit, size class, quy tắc ownership, nguồn code. | Biên Small/Medium/Large, VMA overlap và vượt limit. | DRAFT
4 | [4.1.2. Quản lý bộ nhớ User (User-Space Memory Management)](sections/04_quan_li_bo_nho_tach_biet_user_kernel_space/04_01_hien_thuc.tex) | Mô tả API user và liên kết VMA/region/frame. VMA, Region Table, physical frame allocation, address translation và validation. | Nguyễn Phúc Vĩnh; Trần Đình Ý | Sơ đồ allocation/read/write/free ở user space. API, tham số, quyền truy cập, lỗi và thay đổi metadata. | Allocate/free/read/write hợp lệ, invalid region, frame exhaustion và rollback. | DRAFT
4 | [4.1.3. Cấp phát và quản lý bộ nhớ Kernel (Kernel Memory Allocation)](sections/04_quan_li_bo_nho_tach_biet_user_kernel_space/04_01_hien_thuc.tex) | Trình bày allocator kernel của phiên bản cuối. Kernel Region metadata, vòng đời allocation và cleanup khi lỗi. | Trần Nguyễn Việt Hưng; Trần Đình Ý | Luồng allocator và vùng metadata kernel. Đối tượng cấp phát, kích thước, owner, lỗi, cleanup và bằng chứng. | Kernel allocation/free, kích thước không hợp lệ, thiếu frame, cấp phát lặp và cleanup. | DRAFT
4 | [4.1.4. Kernel Isolation và sao chép dữ liệu giữa User–Kernel](sections/04_quan_li_bo_nho_tach_biet_user_kernel_space/04_01_hien_thuc.tex) | Làm rõ truy cập và sao chép an toàn giữa hai không gian. Region bounds checking, PID-based ownership, các đường read/write User và Kernel, truy cập bị từ chối. | Trần Nguyễn Việt Hưng; Nguyễn Phúc Vĩnh | Sequence Diagram hai chiều User-to-Kernel và Kernel-to-User. Ma trận caller/owner - vùng nguồn/đích - quyền - expected denial. | Invalid region, out-of-bounds, unauthorized PID, copy hợp lệ hai chiều và rollback. | DRAFT
4 | [4.2. Kết quả mô phỏng và giải thích](sections/04_quan_li_bo_nho_tach_biet_user_kernel_space/04_02_ket_qua_mo_phong_va_giai_thich.tex) | Testcase m1s_standalone chạy riêng input/proc/m1s: cấp phát 300/100 byte, free, cấp phát 100 byte tiếp theo và thu hồi các vùng còn lại. | Trần Nguyễn Việt Hưng; Nguyễn Phúc Vĩnh; Trần Đình Ý | Cấu hình, chương trình sáu lệnh, bảng PC/lệnh/ý nghĩa và trích đoạn log. | PID 1 có PC 0–5, sáu lệnh đều rc=0, kết thúc bình thường; xác nhận cấp phát sau free thành công, chưa xác định tái sử dụng frame nào. | DRAFT
4 | [4.3. Trả lời câu hỏi](sections/04_quan_li_bo_nho_tach_biet_user_kernel_space/04_03_tra_loi_cau_hoi.tex) | Bảo toàn nguyên văn nội dung đã viết và bổ sung nguồn kiểm chứng. Giữ toàn bộ câu hỏi, câu trả lời, bảng và nhận định cũ để nhóm rà soát. | Trần Đình Ý; Nguyễn Phúc Vĩnh | Giữ các hình đã có; không lấy ảnh học kỳ trước làm kết quả hiện tại. Giữ các bảng cũ, thêm nguồn khi nhóm có evidence. | Kiểm tra những ca được bản thảo viện dẫn; chưa có log thì chưa coi là đã chạy. | NEEDS EVIDENCE
5 | [5.1. Hiện thực](sections/05_multilevel_paging_64_bit_5_level/05_01_hien_thuc.tex) | Trình bày MM64 từ cấu trúc bảng trang đến swapping và overhead. Five-level paging, translation, faults/swapping và chi phí bộ nhớ. | Nguyễn Phúc Vĩnh; Trần Đình Ý | Sơ đồ page-table walker và luồng swap. Thông số kiến trúc, kích thước entry/table, số bảng thực cấp phát. | Chọn một VA hợp lệ và fault case có log; xem mục 5.2. | DRAFT
5 | [5.1.1. Tổ chức bảng trang năm cấp](sections/05_multilevel_paging_64_bit_5_level/05_01_hien_thuc.tex) | Giải thích cấu trúc năm cấp thực tế. PGD, P4D, PUD, PMD, PT, Virtual Page Number, Page Offset và Page Table Entry. | Nguyễn Phúc Vĩnh | Sơ đồ cây bảng trang và phân tách bit từ tài liệu/source HK261. Tên cấp, số entry, entry size, index bits và nguồn xác nhận. | VA ở biên index/page; sparse allocation; tạo bảng khi cần. | DRAFT
5 | [5.1.2. Ánh xạ và chuyển đổi địa chỉ](sections/05_multilevel_paging_64_bit_5_level/05_01_hien_thuc.tex) | Mô tả Page Table Walker từ VA đến PA. Present, Dirty, Swapped bits và các nhánh hợp lệ/không hợp lệ. | Nguyễn Phúc Vĩnh | Một sơ đồ translation có địa chỉ mẫu lấy từ log thật. VA, index từng cấp, PTE, FPN/PA và trạng thái; chưa đo thì để trống. | Translation hợp lệ, PTE không present, swapped, VA sai và cập nhật Dirty. | DRAFT
5 | [5.1.3. Xử lý trang không hiện diện và hoán đổi trang](sections/05_multilevel_paging_64_bit_5_level/05_01_hien_thuc.tex) | Liên kết quản lý frame với xử lý page fault và swap. Frame allocation, victim selection, swap-in/swap-out và page-table updates. | Trần Đình Ý; Nguyễn Phúc Vĩnh | Flowchart fault và vòng đời physical frame. Trước/sau: frame, victim, swap location, PTE và quyền sở hữu. | Frame exhaustion, page fault, swap-in/out, hết swap, lỗi giữa chừng và rollback. | DRAFT
5 | [5.1.4. Chi phí bộ nhớ bảng trang và khả năng quan sát](sections/05_multilevel_paging_64_bit_5_level/05_01_hien_thuc.tex) | Hướng dẫn đo chi phí bảng trang và chi phí translation. Số bảng thực cấp phát, bytes sử dụng, memory accesses và trade-off của nhiều cấp. | Nguyễn Phúc Vĩnh; Trần Đình Ý | Đồ thị overhead theo workload khi có dữ liệu đo, chưa tạo đồ thị giả. Số bảng từng cấp, số byte, số lần truy cập; công thức và nguồn dữ liệu. | Sparse/dense workload và memory-constrained; lặp test với cấu hình kiểm soát. | DRAFT
5 | [5.2. Kết quả mô phỏng và giải thích](sections/05_multilevel_paging_64_bit_5_level/05_02_ket_qua_mo_phong_va_giai_thich.tex) | Testcase walk trên phiên bản 97ce20d, MM64, trang 4096 byte; thiết lập và duyệt PGD[1]/P4D[2]/PUD[3]/PMD[4]/PT[5] tới frame 7. | Nguyễn Phúc Vĩnh; Trần Đình Ý | Bảng chỉ số/offset/frame, mã tạo VA, các lời gọi và assert, log PASS. | Theo kết quả người dùng cung cấp: mọi assert thành công và mã kết thúc 0; đạt ánh xạ/tra cứu năm cấp. Không bổ sung thống kê bộ nhớ hoặc số lần truy cập. | DRAFT
5 | [5.3. Trả lời câu hỏi](sections/05_multilevel_paging_64_bit_5_level/05_03_tra_loi_cau_hoi.tex) | Bảo toàn nguyên văn nội dung đã viết và bổ sung nguồn kiểm chứng. Giữ toàn bộ câu hỏi, câu trả lời, bảng và nhận định cũ để nhóm rà soát. | Nguyễn Phúc Vĩnh; Trần Đình Ý | Giữ các hình đã có; không lấy ảnh học kỳ trước làm kết quả hiện tại. Giữ các bảng cũ, thêm nguồn khi nhóm có evidence. | Kiểm tra những ca được bản thảo viện dẫn; chưa có log thì chưa coi là đã chạy. | NEEDS EVIDENCE
6 | [6.1. Tổng quan về Co-processor và DMA](sections/06_co_processor_asynchronous_dma/06_01_tong_quan_co_processor_va_dma.tex) | Giới thiệu vai trò Co-processor và DMA trong đúng mô hình Simple OS. DMA Controller; CPU-driven copy so với DMA-driven copy; DMA đồng bộ và bất đồng bộ. | Đặng Tiến Đạt | Sơ đồ vai trò CPU, DMA Controller và bộ nhớ dựa trên source. CPU-driven/DMA-driven: công việc CPU, đường dữ liệu, cơ chế completion. | Trace cùng một tác vụ copy qua các cơ chế được code hỗ trợ. | DRAFT
6 | [6.2. Kiến trúc Asynchronous DMA](sections/06_co_processor_asynchronous_dma/06_02_kien_truc_asynchronous_dma.tex) | Hướng dẫn mô tả cấu trúc xử lý request bất đồng bộ. DMA request, job queue, worker/Co-processor, submission, completion và callback/thông báo. | Đặng Tiến Đạt | BẮT BUỘC sơ đồ luồng request/queue/engine/memory/completion có nguồn xác nhận. Thành phần, owner, trạng thái request, API và thời điểm đổi trạng thái. | Submit một/nhiều request, hàng đợi rỗng/đầy nếu có, lỗi request và completion. | DRAFT
6 | [6.3. Luồng hoạt động DMA bất đồng bộ](sections/06_co_processor_asynchronous_dma/06_03_luong_hoat_dong_dma_bat_dong_bo.tex) | Làm rõ sự chồng lấp CPU execution và DMA processing. Request lifecycle, CPU tiếp tục chạy nếu thiết kế cho phép, transfer, completion event và cập nhật trạng thái. | Đặng Tiến Đạt; Trần Nguyễn Việt Hưng | Sequence Diagram hoặc Timeline CPU và Co-processor; dữ liệu thời gian phải lấy từ log. Request ID, thread, submit/start/end/completion và log tương ứng. | Chứng minh có công việc CPU giữa submit và completion; request thất bại; CPU kết thúc khi DMA còn chạy. | DRAFT
6 | [6.4. Hardware-Software Integration](sections/06_co_processor_asynchronous_dma/06_04_hardware_software_integration.tex) | Hướng dẫn mô tả liên kết simulator C/C++ với RTL DMA. Phần software, phần RTL, Verilator, control/status và hoàn tất request. | Đặng Tiến Đạt | Sơ đồ ranh giới C/C++ - Verilator - RTL và các tín hiệu có thật. ADDR_WIDTH, DATA_WIDTH, control/status, đơn vị và trích dẫn file/dòng; để TODO khi chưa có nguồn. | Testbench reset/request/completion, dữ liệu biên và lỗi giao tiếp được hỗ trợ. | DRAFT
6 | [6.5. System Bus and Memory Addressing](sections/06_co_processor_asynchronous_dma/06_05_system_bus_and_memory_addressing.tex) | Phân biệt CPU Addressing và DMA Addressing qua System Bus. CPU VA qua MMU sang PA; DMA bus/physical address theo simulator; ownership và address validation. | Đặng Tiến Đạt; Nguyễn Phúc Vĩnh | BẮT BUỘC sơ đồ so sánh hai luồng truy cập, ghi kiểu địa chỉ trên từng cạnh. VA/PA/bus address, owner, bounds, đơn vị kích thước và quy tắc kiểm tra. | Bus address hợp lệ/sai, vượt vùng, ownership sai và cùng vùng nhớ CPU/DMA. | DRAFT
6 | [6.6. Kết quả mô phỏng DMA](sections/06_co_processor_asynchronous_dma/06_06_ket_qua_mo_phong_dma.tex) | Trình bày hai lần chạy dma_testbench với length=512 và length=1024, cùng nguồn 0x1000 và đích 0x2000. | Đặng Tiến Đạt; Trần Nguyễn Việt Hưng | Hai trích đoạn log và bảng tổng hợp thông báo hoàn tất, dữ liệu trước/sau. | Chỉ hai testcase người dùng cung cấp; tám byte đầu đích khớp nguồn, nguồn giữ nguyên. Chưa có đối chiếu toàn vùng hoặc phép đo thời gian. | DRAFT
6 | [6.7. Đánh giá và hạn chế](sections/06_co_processor_asynchronous_dma/06_07_danh_gia_va_han_che.tex) | Hướng dẫn đánh giá lợi ích và giới hạn của mô hình DMA. Queueing overhead, memory contention, callback latency, chức năng chưa hoàn thiện và giới hạn simulator. | Đặng Tiến Đạt; Trần Nguyễn Việt Hưng | Timeline hoặc đồ thị khi có phép đo, nêu điều kiện đo. Chức năng, bằng chứng, lợi ích, overhead và hạn chế; không tự điền số liệu. | Các workload kiểm soát CPU/DMA và request liên tiếp; lặp đo nếu bàn về latency/throughput. | DRAFT
7 | [7.1. Hiện thực](sections/07_synchronization/07_01_hien_thuc.tex) | Đã điền năm tiểu mục theo nội dung người dùng: pthread, queue_lock, mmvm_lock/kmm_lock và thứ tự lấy khóa, Timer/condition variable, spinlock DMA và giới hạn đồng bộ. | Trần Nguyễn Việt Hưng; Đặng Tiến Đạt; Trần Đình Ý | Mô tả phạm vi bảo vệ, hàng đợi 32 phần tử, acquire/release và các đường xử lý cụ thể. | Chưa bổ sung kết quả kiểm thử; cần đối chiếu phiên bản của mô tả shutdown/Co-processor với chương 6. | DRAFT
7 | [7.2. Kết quả mô phỏng và giải thích](sections/07_synchronization/07_02_ket_qua_mo_phong_va_giai_thich.tex) | Testcase sync_user_memory trên 97ce20d: tám tiến trình, bốn CPU, cấp phát/ghi/đọc/free đồng thời, năm lượt chạy. | Trần Nguyễn Việt Hưng; Đặng Tiến Đạt; Trần Đình Ý | Cấu hình, chương trình mẫu, tiêu chí PASS, hai trích đoạn log và bảng kết quả năm lượt. Code/log dùng centeredverbatim. | Theo bảng người dùng cung cấp: mỗi lượt 272 lệnh, 64 lần đọc đúng, 8 tiến trình kết thúc, 4 CPU dừng; 5/5 PASS. Tổng 1360 lệnh và 320 lần đọc. | DRAFT
7 | [7.3. Trả lời câu hỏi](sections/07_synchronization/07_03_tra_loi_cau_hoi.tex) | Bảo toàn nguyên văn nội dung đã viết và bổ sung nguồn kiểm chứng. Giữ toàn bộ câu hỏi, câu trả lời, bảng và nhận định cũ để nhóm rà soát. | Trần Nguyễn Việt Hưng; Đặng Tiến Đạt | Giữ các hình đã có; không lấy ảnh học kỳ trước làm kết quả hiện tại. Giữ các bảng cũ, thêm nguồn khi nhóm có evidence. | Kiểm tra những ca được bản thảo viện dẫn; chưa có log thì chưa coi là đã chạy. | NEEDS EVIDENCE
7 | [7.4. Phân tích các vùng tới hạn](sections/07_synchronization/07_04_phan_tich_cac_vung_toi_han.tex) | Lập ma trận tài nguyên, threads và cơ chế bảo vệ cần xác nhận. Invariant, ownership, lock ordering, mutex/condition hoặc cơ chế khác; phân biệt hiện thực với đề xuất. | Trần Nguyễn Việt Hưng; Đặng Tiến Đạt; Trần Đình Ý | Sơ đồ quan hệ lock/resource hoặc lock-order graph dựa trên code. Bảng năm cột dưới đây; Verification status chưa kiểm chứng cho mọi hàng. | Stress concurrent access và shutdown, theo dõi invariant và tình huống lỗi; ghi cách tái lập. | TODO
8 | [8.1. Môi trường và phương pháp kiểm thử](sections/08_kiem_thu_tich_hop_va_danh_gia/08_01_moi_truong_va_phuong_phap_kiem_thu.tex) | Định nghĩa quy trình kiểm thử có thể tái lập. Host/build environment, simulator, cấu hình test, tiêu chí PASS/FAIL và giới hạn phép đo. | Trần Nguyễn Việt Hưng; Đặng Tiến Đạt | Sơ đồ quy trình test; ảnh environment output khi có. OS, kiến trúc, phiên bản tool, command, seed/cấu hình, log path và oracle. | Build/test trên môi trường thật; thiết lập timeout và cleanup khi cần. | TODO
8 | [8.2. Tổng hợp các kịch bản kiểm thử](sections/08_kiem_thu_tich_hop_va_danh_gia/08_02_tong_hop_cac_kich_ban_kiem_thu.tex) | Tạo test matrix bao phủ từng phân hệ và giao tiếp. Coverage theo chức năng, boundary, error path, concurrency và integration. | Trần Nguyễn Việt Hưng; Trần Văn Minh Triết; Nguyễn Phúc Vĩnh; Trần Đình Ý; Đặng Tiến Đạt | Sơ đồ coverage nếu có ích sau khi lập matrix. Matrix tám phân hệ bên dưới, bổ sung Test ID/command/log thực tế trước khi đánh giá. | MLQ, syscall, MM64, isolation, swapping, DMA, synchronization và full OS. | TODO
8 | [8.3. Kết quả kiểm thử tích hợp](sections/08_kiem_thu_tich_hop_va_danh_gia/08_03_ket_qua_kiem_thu_tich_hop.tex) | Dành chỗ tổng hợp kết quả thực tế và phân tích lỗi. Expected/actual, oracle, lỗi thật và thay đổi thứ tự log do scheduling đồng thời. | Trần Nguyễn Việt Hưng | Log và hình mô phỏng từ lần chạy thật; chỉ thêm includegraphics sau khi ảnh tồn tại. Bảng kết quả dưới đây; thêm hàng theo test matrix và dẫn tới log thô. | Toàn bộ matrix 8.2; chạy lại ca lỗi và ca concurrent nếu cần. | TODO
8 | [8.4. Hạn chế và hướng cải thiện](sections/08_kiem_thu_tich_hop_va_danh_gia/08_04_han_che_va_huong_cai_thien.tex) | Tổng hợp chức năng thiếu và vấn đề phát hiện khi integration. Giới hạn simulator, phụ thuộc build, đồng bộ, memory model và hạn chế bằng chứng. | Trần Nguyễn Việt Hưng; Đặng Tiến Đạt; Nguyễn Phúc Vĩnh | Sơ đồ hoặc trace lỗi chỉ khi giúp giải thích vấn đề đã có evidence. Hạn chế, phạm vi ảnh hưởng, bằng chứng, owner và hướng xử lý. | Regression cho từng lỗi đã sửa; đề xuất test còn thiếu nhưng không tự đánh dấu hoàn tất. | TODO
8 | [8. Kết luận](sections/09_ket_luan.tex) | Đã viết theo nội dung người dùng cung cấp: tổng kết các phân hệ, tích hợp RTL DMA qua Verilator, kỹ năng C/C++/pthread/Git và các thách thức cần tiếp tục hoàn thiện. | Trần Nguyễn Việt Hưng | Không thêm hình hoặc số liệu mới. Giữ thuật ngữ system call thống nhất. | Không bổ sung kết quả kiểm thử hoặc khẳng định mọi vấn đề đồng bộ đã được giải quyết. | DRAFT

## Phần được bảo toàn và phần cần xác nhận

- Giữ toàn bộ 7 câu hỏi, câu trả lời và bảng trong 5 file Q&A; chương Synchronization chỉ đổi số/label và đường dẫn.
- Giữ nguyên bảng phân công, thông tin bìa/thành viên, class, logo và cấu hình trang.
- Giữ phần chính Giới thiệu; mô tả macOS đã sửa để không đánh đồng layout với OS phát triển. Bản bị thay thế được giữ trong khối iffalse để đối chiếu.
- Kết luận cũ từng được giữ trong khối iffalse; hiện đã thay bằng nội dung Kết luận mới do người dùng cung cấp, hiển thị ở chương 8 của bản báo cáo hiện hành.
- Cần tài liệu/source cho syscall 17, PID passing, VMA layout, loại allocator, PTE/bit layout, ADDR_WIDTH/DATA_WIDTH, bus addressing và cơ chế notification/shutdown.
- Cần log HK261 cho PID/time slot/context, data integrity, CPU-DMA overlap, counters, completion, race/deadlock và mọi khẳng định đã chạy thành công.
- Không có hình kiến trúc hay includegraphics mới trỏ tới file chưa tồn tại; mọi sơ đồ mới chỉ là TODO chờ source.

## Danh sách file mới

- `sections/01_gioi_thieu/01_04_kien_truc_tong_the.tex`
- `sections/06_co_processor_asynchronous_dma.tex`
- `sections/06_co_processor_asynchronous_dma/06_01_tong_quan_co_processor_va_dma.tex`
- `sections/06_co_processor_asynchronous_dma/06_02_kien_truc_asynchronous_dma.tex`
- `sections/06_co_processor_asynchronous_dma/06_03_luong_hoat_dong_dma_bat_dong_bo.tex`
- `sections/06_co_processor_asynchronous_dma/06_04_hardware_software_integration.tex`
- `sections/06_co_processor_asynchronous_dma/06_05_system_bus_and_memory_addressing.tex`
- `sections/06_co_processor_asynchronous_dma/06_06_ket_qua_mo_phong_dma.tex`
- `sections/06_co_processor_asynchronous_dma/06_07_danh_gia_va_han_che.tex`
- `sections/07_synchronization/07_04_phan_tich_cac_vung_toi_han.tex`
- `sections/08_kiem_thu_tich_hop_va_danh_gia.tex`
- `sections/08_kiem_thu_tich_hop_va_danh_gia/08_01_moi_truong_va_phuong_phap_kiem_thu.tex`
- `sections/08_kiem_thu_tich_hop_va_danh_gia/08_02_tong_hop_cac_kich_ban_kiem_thu.tex`
- `sections/08_kiem_thu_tich_hop_va_danh_gia/08_03_ket_qua_kiem_thu_tich_hop.tex`
- `sections/08_kiem_thu_tich_hop_va_danh_gia/08_04_han_che_va_huong_cai_thien.tex`
- `REPORT_CONTENT_PLAN.md`

## File đã chỉnh sửa

- `README.md`
- `content.tex`
- `report.tex`
- `sections/01_gioi_thieu.tex`
- `sections/01_gioi_thieu/01_01_tong_quan_ve_simple_os.tex`
- `sections/01_gioi_thieu/01_02_luong_xu_ly_cua_he_thong_system_datapath.tex`
- `sections/01_gioi_thieu/01_03_moi_truong_phat_trien.tex`
- `sections/02_giao_dien_system_call/02_01_hien_thuc.tex`
- `sections/02_giao_dien_system_call/02_02_ket_qua_mo_phong_va_giai_thich.tex`
- `sections/02_giao_dien_system_call/02_03_tra_loi_cau_hoi.tex`
- `sections/03_cpu_scheduler_multilevel_queue_mlq/03_01_hien_thuc.tex`
- `sections/03_cpu_scheduler_multilevel_queue_mlq/03_02_ket_qua_mo_phong_va_giai_thich.tex`
- `sections/03_cpu_scheduler_multilevel_queue_mlq/03_03_tra_loi_cau_hoi.tex`
- `sections/04_quan_li_bo_nho_tach_biet_user_kernel_space.tex`
- `sections/04_quan_li_bo_nho_tach_biet_user_kernel_space/04_01_hien_thuc.tex`
- `sections/04_quan_li_bo_nho_tach_biet_user_kernel_space/04_02_ket_qua_mo_phong_va_giai_thich.tex`
- `sections/04_quan_li_bo_nho_tach_biet_user_kernel_space/04_03_tra_loi_cau_hoi.tex`
- `sections/05_multilevel_paging_64_bit_5_level/05_01_hien_thuc.tex`
- `sections/05_multilevel_paging_64_bit_5_level/05_02_ket_qua_mo_phong_va_giai_thich.tex`
- `sections/05_multilevel_paging_64_bit_5_level/05_03_tra_loi_cau_hoi.tex`

## File/thư mục đã di chuyển

- `sections/06_synchronization/` -> `sections/07_synchronization/`
- `sections/06_synchronization.tex` -> `sections/07_synchronization.tex`
- `sections/07_ket_luan.tex` -> `sections/09_ket_luan.tex`
- `sections/06_synchronization/06_01_hien_thuc.tex` -> `sections/07_synchronization/07_01_hien_thuc.tex`
- `sections/06_synchronization/06_02_ket_qua_mo_phong_va_giai_thich.tex` -> `sections/07_synchronization/07_02_ket_qua_mo_phong_va_giai_thich.tex`
- `sections/06_synchronization/06_03_tra_loi_cau_hoi.tex` -> `sections/07_synchronization/07_03_tra_loi_cau_hoi.tex`

## Kiểm tra bộ khung

- Kiểm tra tĩnh: 41 file section được gọi đúng một lần; 9 chương có thứ tự 1-9, 31 subsection, 8 subsubsection, 61 label duy nhất; không thiếu input, label trùng, reference hỏng hoặc môi trường LaTeX chưa đóng.
- Bảo toàn: 7 câu hỏi/trả lời trong 5 file Q&A; chỉ đổi label của Synchronization khi chuyển chương. Class, logo, bảng thành viên, style và cấu hình VS Code giữ nguyên byte.
- report.tex chỉ thêm điều khiển pageanchor trước/sau phần mở đầu để tránh trùng đích liên kết khi đặt lại số trang; thông tin bìa và định dạng trang giữ nguyên.
- pdfLaTeX chạy hai lượt thành công (exit code 0), tạo report.pdf 25 trang. Mục lục sinh ra có đủ chương 1-9.
- Đã render và xem toàn bộ 25 trang; các bảng mới không tràn dòng. Không còn Overfull/Underfull, undefined reference, duplicate destination hoặc yêu cầu chạy lại ở lượt cuối.
- Giới hạn môi trường: log có 4 thông báo “ignored error: Infinite glue shrinkage found in box being split” tại các bảng dài. Bản gốc được dựng riêng từ snapshot cũng có đúng 4 thông báo này. Bản render được kiểm tra; không sửa class hoặc viết lại Q&A để che thông báo.
- MiKTeX còn cảnh báo chưa nạp hyphenation Vietnamese và shell escape bị tắt; không có ảnh EPS mới hoặc lệnh ngoài cần chạy. Không thay cài đặt hệ thống.
- Chỉ kiểm tra cấu trúc và biên dịch tài liệu LaTeX; chưa build/chạy/kiểm thử Simple OS, DMA hoặc RTL. Không mục nội dung nào được gán VERIFIED và không test nào được điền PASS.

## Nội dung DMA đã bổ sung

- Nguồn: `C:\Users\LENOVO\Downloads\DMA_report.docx`, tài liệu do người dùng cung cấp ngày 29/11/2026; mục 1.1 về cơ chế bất đồng bộ và mục 1.2 về Bus Addressing.
- Các mục 6.1–6.5 đã được biên tập theo bố cục chương 6. Mục 6.7 tổng hợp lợi ích về thiết kế và các điều kiện/giới hạn cần kiểm chứng. Những mục này là DRAFT, chưa được đối chiếu trực tiếp với mã nguồn Simple OS/RTL.
- Hai sơ đồ được trích nguyên từ ảnh nhúng trong Word, lưu tại `graphics/dma/luong_hoat_dong_dma.jpeg` và `graphics/dma/cpu_dma_bus_addressing.jpeg`, dùng ở mục 6.3 và 6.5.
- Chuẩn hóa tên semaphore thành `g_q_sem` theo phần khởi tạo; tài liệu gốc có một chỗ ghi `g_q_mem`. Cần đối chiếu tên trong source khi review.
- Mục 6.6 đã thay bảng testcase dự kiến bằng đúng hai kết quả dma_testbench (512 và 1024 byte) do người dùng cung cấp. Cả hai log có DMA completed và tám byte đầu đích khớp nguồn; chưa có đối chiếu toàn vùng hoặc số liệu thời gian.

- Kiểm tra tài liệu sau cập nhật kết quả: đã biên dịch pdfLaTeX, xem ảnh render hai testcase, bảng tổng hợp và mục lục. PDF có 39 trang; không có Overfull box hoặc tham chiếu chưa giải quyết. Không chạy lại testbench; phần phân tích dựa trên hai log người dùng cung cấp.

## Kết quả syscall được bổ sung

- Testcase `os_syscall_list` sử dụng `input/proc/sc1` gồm `20 1` và `syscall 0`; cấu hình chạy gán lại độ ưu tiên thành 15.
- Log do người dùng cung cấp ghi nhận PID 1 được dispatch trên CPU 0, in hai mục `0-sys_listsyscall` và `17-sys_memmap`, trả `rc=0` tại PC 0 và kết thúc bình thường. Dòng `[OBS]` do chương trình quan sát bổ sung khi kiểm thử.
- Mục 2.2.2 kết luận đạt chức năng liệt kê syscall. Phần đối chiếu snapshot cũ được cập nhật để phân biệt chức năng với việc khớp nguyên văn output. Chưa có ngày chạy, mã commit hay lệnh chạy cụ thể cho log mới; không tự bổ sung các dữ kiện này.
- Kiểm tra tài liệu sau bổ sung syscall: đã biên dịch pdfLaTeX và xem ảnh render mục 2.2 cùng mục lục; PDF có 39 trang, không có Overfull box hoặc tham chiếu chưa giải quyết. Không chạy lại OS; kết luận của testcase liệt kê dựa trên log người dùng cung cấp.

## Nội dung hiện thực MLQ được bổ sung

- Mục 3.1 được viết theo nội dung người dùng cung cấp: 140 mức ưu tiên (0–139), hàng đợi `mlq_ready_queue`, FIFO kết hợp Round Robin, các hàm `enqueue()`, `dequeue()`, `get_proc()`, `put_proc()`, ngân sách `slot[prio] = MAX_PRIO - prio`, cấp lại ngân sách và mutex bảo vệ hàng đợi.
- Đã gộp hai đoạn mở đầu trùng ý. Đây là bản thảo mô tả hiện thực, không bổ sung kết quả kiểm thử hoặc kết luận loại bỏ starvation.
- Kiểm tra tài liệu: đã biên dịch pdfLaTeX, xem ảnh render mục 3.1 và mục lục; PDF có 38 trang, không có Overfull box hoặc tham chiếu chưa giải quyết. Đã bỏ lệnh input mục 6.7 DMA vì tệp tương ứng không còn trong workspace. Không chạy kiểm thử bộ lập lịch.


## Kết quả lập lịch được bổ sung

- Nguồn: cấu hình và log sched_0.ram1MiB do người dùng cung cấp. Log đầy đủ được lưu tại `logs/scheduler/sched_0.ram1MiB.log`; hình `graphics/mlq/sched_0_instruction_order.tex` được dựng từ thứ tự OBS và ranh giới dispatch.
- Đã kiểm tra 52 dòng OBS, tất cả rc=0; PID 1/2/4 có PC 0–14 (15 lệnh), PID 3 có PC 0–6 (7 lệnh). Thứ tự hoàn tất: PID 3, 4, 1, 2. Không chạy lại OS và chưa có commit/lệnh chạy/ngày chạy cho log này.

- Kiểm tra tài liệu sau bổ sung mục 3.2: đã biên dịch pdfLaTeX, xem ảnh render cấu hình, log, sơ đồ, bảng và mục lục. PDF có 41 trang, không có Overfull box hoặc tham chiếu chưa giải quyết. Sơ đồ có 28 lượt dispatch và tổng 52 lệnh, được đối chiếu với log đã lưu.

## Nội dung quản lý bộ nhớ được bổ sung

- Nguồn: `C:\Users\LENOVO\.codex\attachments\d1300f91-ed2a-45dc-aaa7-2493c459f8e8\Pasted text.txt` do người dùng cung cấp.
- Mục 4.1 đã được điền đủ bốn tiểu mục theo tài liệu: tổ chức địa chỉ và cấu trúc quản lý, bộ nhớ User, cấp phát Kernel, Kernel Isolation và sao chép User–Kernel. Bảng Small/Medium/Large được chuyển sang bảng LaTeX, giữ các địa chỉ và ngưỡng kích thước như nguồn.
- Giữ các mô tả giới hạn về giải phóng Region, kiểm tra quyền sở hữu trên đường syscall vật lý, rollback sao chép và đồng bộ với DMA. Không bổ sung kết quả kiểm thử hoặc đánh dấu VERIFIED.
- Kiểm tra tài liệu sau bổ sung mục 4.1: đã biên dịch pdfLaTeX, xem ảnh render bốn tiểu mục, bảng địa chỉ và mục lục; PDF có 44 trang, không có Overfull box hoặc tham chiếu chưa giải quyết. Đã đối chiếu đủ 59 tên hàm/cấu trúc/địa chỉ viết dạng code với nội dung gốc. Không chạy kiểm thử OS.

## Kết quả cấp phát và thu hồi vùng nhớ được bổ sung

- Mục 4.2 sử dụng cấu hình, chương trình và log `m1s_standalone` do người dùng cung cấp. Đã gộp cấu hình bị lặp trong tin nhắn; log đầy đủ được lưu tại `logs/memory/m1s_standalone.log` với xuống dòng/khoảng trắng được chuẩn hóa.
- Đã đối chiếu đủ sáu dòng OBS của PID 1, PC liên tiếp 0–5 và mọi rc=0. Chương trình cấp phát 300 byte ở Region 0, 100 byte ở Region 1, free Region 0, cấp phát 100 byte ở Region 2, rồi free Region 2 và 1.
- Kết luận đạt chuỗi cấp phát–thu hồi dựa trên log; không chạy lại OS, không suy ra mọi frame được trả ngay hoặc xác nhận tái sử dụng cùng địa chỉ vật lý.
- Kiểm tra tài liệu sau bổ sung mục 4.2: đã biên dịch pdfLaTeX, xem ảnh render cấu hình, bảng sáu lệnh, log và phần phân tích cùng mục lục. PDF có 45 trang, không có Overfull box hoặc tham chiếu chưa giải quyết. Cấu hình xuất hiện một lần, sáu kết quả OBS được giữ đủ.

## Nội dung hiện thực phân trang năm cấp được bổ sung

- Mục 5.1 được điền theo nội dung người dùng cung cấp: MM64 với 57 bit địa chỉ có ý nghĩa, năm cấp PGD/P4D/PUD/PMD/PT, chỉ số 9 bit và offset 12 bit, trang 4096 byte, các hàm thao tác PTE/ánh xạ và đường xử lý thiếu trang/swap FIFO.
- Đã định dạng hai công thức PA = FPN × 4096 + (VA mod 4096) và M_PT = N_tables × 512 × sizeof(addr_t). Chi phí một bảng 4096 byte được nêu theo addr_t 64-bit như nguồn.
- Giữ phạm vi công thức không bao gồm metadata và giới hạn về bộ đếm thống kê. Không thêm phép đo, không chạy lại OS và không đánh dấu kiểm thử đạt khi chưa có log.
- Kiểm tra tài liệu sau bổ sung mục 5.1: đã biên dịch pdfLaTeX, xem ảnh render bốn tiểu mục, hai công thức và mục lục; PDF có 47 trang, không có Overfull box hoặc tham chiếu chưa giải quyết. Đã kiểm tra các tên hàm chính và công thức 512 × 8 = 4096 byte cho một bảng. Không chạy kiểm thử OS.

## Kết quả duyệt bảng trang năm cấp được bổ sung

- Mục 5.2 được điền bằng testcase `walk` trên phiên bản `97ce20d` theo nội dung người dùng cung cấp, thay hai bảng thống kê chưa có số liệu. Log PASS được giữ tại `logs/memory/walk.log`.
- Dữ liệu: chỉ số 1/2/3/4/5, offset 0 và frame 7. Đã kiểm tra biểu thức dựng địa chỉ cho đúng các trường chỉ số và offset. Giữ bốn bước: pte_set_fpn, duyệt con trỏ từng cấp, assert present/FPN và so sánh pte_get_entry với PT[5].
- Kết quả mọi assert thành công và mã kết thúc 0 là thông tin người dùng cung cấp; không chạy lại test hoặc xác minh commit từ kho mã nguồn trong lần biên tập này. Không suy ra kết quả swapping hay số liệu hiệu năng từ testcase walk.
- Kiểm tra tài liệu sau bổ sung mục 5.2: đã biên dịch pdfLaTeX, xem ảnh render bảng dữ liệu, biểu thức VA, các bước/assert, log PASS và mục lục. PDF có 48 trang, không có Overfull box hoặc tham chiếu chưa giải quyết. Mục lục được chỉnh khoảng cách dòng để giữ trong hai trang.

## Căn giữa các khối code và log

- Đã bổ sung môi trường `centeredverbatim` trong `report.tex` bằng fancyvrb/BVerbatim để căn giữa toàn khối theo độ rộng dòng dài nhất, giữ thụt dòng bên trong và cỡ chữ đang dùng.
- Đã chuyển đủ 16 khối verbatim trong năm tệp kết quả chương 2–6. Đối chiếu trước/sau xác nhận nội dung cùng khoảng trắng trong từng khối không đổi.
- Đã biên dịch pdfLaTeX, xem ảnh render toàn bộ 11 trang chứa các khối code/log và hai trang mục lục. PDF có 48 trang, không có Overfull box hoặc tham chiếu chưa giải quyết.

## Nội dung hiện thực đồng bộ được bổ sung

- Mục 7.1 đã thay TODO bằng năm tiểu mục đúng nội dung người dùng cung cấp: môi trường nhiều luồng, bảo vệ MLQ, quản lý/sao chép bộ nhớ, Timer và hàng đợi DMA, phạm vi bảo vệ và giới hạn hiện tại.
- Giữ các tên mutex, condition variable, API và nhận định giới hạn của bản thảo. Không chạy lại OS hoặc bổ sung kết quả thực nghiệm.
- Cần đối chiếu phiên bản source giữa chương 6 và mục 7.1.5: chương 6 mô tả semaphore chờ tác vụ và shutdown rút cạn queue/join, còn nội dung 7.1 vừa cung cấp mô tả Co-processor lặp liên tục và chưa có shutdown/join tương ứng. Chưa tự sửa kết luận kỹ thuật ở hai chương khi chưa có source xác nhận.
- Kiểm tra tài liệu sau bổ sung mục 7.1: đã biên dịch pdfLaTeX, xem ảnh render năm tiểu mục và các trang mục lục. PDF có 51 trang, không có Overfull box hoặc tham chiếu chưa giải quyết. Đã kiểm tra đủ năm tiêu đề và các tên khóa/hàm chính trong nội dung cung cấp; chưa kiểm thử OS.

## Kết quả đồng bộ bộ nhớ User được bổ sung

- Mục 7.2 được điền đủ mục tiêu, cấu hình, chương trình, phương pháp, log, kết quả và kết luận testcase `sync_user_memory` trên phiên bản `97ce20d` theo nội dung người dùng cung cấp.
- Đã đối chiếu phép tính 34 lệnh/tiến trình, 272 lệnh và 64 lần đọc/lượt, tổng năm lượt 1360 lệnh và 320 lần đọc. Mười dòng READ được cung cấp khớp quy tắc value = 20 + PID + vòng đọc tính từ 0.
- Hai trích đoạn được lưu tại `logs/synchronization/sync_user_memory.reads_excerpt.log` và `logs/synchronization/sync_user_memory.completion_excerpt.log`. Bảng 5/5 PASS và số lượng đầy đủ là số liệu người dùng cung cấp; không có toàn bộ log năm lượt và không chạy lại OS khi biên tập.
- Giữ định dạng căn giữa code/log bằng centeredverbatim. Không suy rộng testcase thành bằng chứng không còn mọi race condition hoặc deadlock của toàn hệ thống.
- Kiểm tra tài liệu sau bổ sung mục 7.2: đã biên dịch pdfLaTeX, xem ảnh render bốn trang nội dung, hai bảng, năm khối code/log căn giữa và mục lục. PDF có 53 trang, không có Overfull box hoặc tham chiếu chưa giải quyết. Đã đối chiếu bảy tiêu đề, năm dòng kết quả PASS và hai trích đoạn với dữ liệu đã lưu.

## Môi trường phát triển được bổ sung

- Mục 1.3 được viết lại theo nội dung người dùng cung cấp: Ubuntu Linux trong VMware, VS Code, C/C++, Makefile với GCC/G++, pthread, Verilator, lệnh make os/make dma, Git/GitHub và Pull Request.
- Giữ phần giải thích macOS-style memory layout là mô hình địa chỉ ảo Small/Medium/Large, tách khỏi hệ điều hành phát triển thực tế. Bản thảo ẩn cũ mô tả macOS làm host được thay bằng nội dung mới.
- Đã thêm lệnh input của mục 1.3 vào sections/01_gioi_thieu.tex vì chương Giới thiệu hiện chỉ nạp mục 1.1 và 1.2. Không thêm lại mục 1.4.
- Các thông tin môi trường là dữ kiện người dùng cung cấp; không tự thêm số phiên bản công cụ hoặc kết quả chạy build Simple OS.
- Kiểm tra tài liệu sau bổ sung mục 1.3: đã biên dịch pdfLaTeX, xem ảnh render hai trang chứa nội dung và mục lục; PDF có 54 trang, không có Overfull box hoặc tham chiếu chưa giải quyết. Đã kiểm tra lệnh input để mục 1.3 xuất hiện thực tế trong PDF.

## Bỏ chương kiểm thử tích hợp khỏi bản báo cáo hiện hành

- Theo yêu cầu người dùng, đã bỏ lệnh input `sections/08_kiem_thu_tich_hop_va_danh_gia.tex` trong `content.tex`. Giữ nguyên các tệp của phần kiểm thử tích hợp trong workspace để có thể dùng lại.
- Bản báo cáo hiện hành gồm tám chương; Kết luận tự động được đánh số 8. Tệp Kết luận vẫn có tên `sections/09_ket_luan.tex` và giữ label cũ để không làm hỏng tham chiếu mã nguồn.
- Những dòng kế hoạch lịch sử của chương kiểm thử tích hợp ở trên không còn mô tả nội dung đang được nạp vào PDF.

- Kiểm tra sau khi bỏ chương: đã biên dịch pdfLaTeX, xác nhận tiêu đề Kiểm thử tích hợp và đánh giá hệ thống không còn trong PDF/mục lục và Kết luận mang số 8. Đã xem các trang mục lục cùng trang cuối; PDF có 51 trang, không có Overfull box hoặc tham chiếu chưa giải quyết.

## Kết luận được hoàn thiện

- Đã thay TODO và bản thảo ẩn cũ trong `sections/09_ket_luan.tex` bằng bốn đoạn Kết luận do người dùng cung cấp.
- Giữ số chương tự động là 8 theo bố cục hiện hành, dù tiêu đề trong nội dung gửi có ghi 9. Giữ tên tệp và label cũ để không ảnh hưởng tham chiếu.
- Dùng tên giao diện system call theo yêu cầu thống nhất thuật ngữ trước đó. Không bổ sung số liệu hay kết quả kiểm thử ngoài nội dung cung cấp.
- Kiểm tra phần Kết luận: đã biên dịch pdfLaTeX, xem trang cuối và mục lục; Kết luận hiển thị đầy đủ bốn đoạn ở chương 8. PDF có 50 trang, không có Overfull box hoặc tham chiếu chưa giải quyết. Giữ các thay đổi đang có của người dùng ở những phần khác.
