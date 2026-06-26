# Monster Hunter World - Dự Án Việt Hóa

Chào mừng đến với kho lưu trữ mã nguồn và tài nguyên cho dự án Việt Hóa tựa game **Monster Hunter: World** (phiên bản MT Framework).

## 🧰 Công Cụ Yêu Cầu
Dự án này sử dụng cấu trúc và công cụ chuẩn của cộng đồng modding MHW:
- **WorldChunkTool**: Giải nén file gốc của game.
- **Stracker's Loader**: Khởi chạy game với các file được chỉnh sửa (nhằm mục đích test).
- **MHW GMD Editor / Cirilla**: Chỉnh sửa văn bản và lưu lại dưới định dạng gốc `.gmd`.
- **MHWNoChunk**: Đóng gói lại thành file Chunk (`chunkG*.bin`) cho bản phát hành cuối cùng.

## 📁 Cấu Trúc Thư Mục
Dự án sẽ tái tạo lại cấu trúc thư mục `nativePC` của game:
- `/nativePC/common/text/`: Nơi lưu trữ các file text nội dung game.
- `/nativePC/ui/font/`: Chứa các file ảnh (`.tex`) và dữ liệu tọa độ (`.font`) dành cho việc hiển thị tiếng Việt có dấu.
- `/tools/`: Chứa các công cụ hỗ trợ dịch thuật.
- `/docs/`: Tài liệu hướng dẫn quá trình dịch thuật.

## 🚀 Quy Trình Làm Việc
1. Sử dụng MHW GMD Editor để dịch các file text từ thư mục `common`.
2. Kiểm tra lại in-game thông qua `nativePC` (yêu cầu Stracker's Loader).
3. Sau khi test thành công, lưu lại các file đã dịch lên repo này.
4. Khi đạt mốc phát hành, đóng gói bằng MHWNoChunk thành file `chunkG99.bin` và chia sẻ cho cộng đồng.

---
*Dự án được khởi tạo và hỗ trợ quy trình bởi Antigravity AI.*
