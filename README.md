# Bỏ qua kiểm tra phần cứng & Tự động chạy ISO Windows 11

Script PowerShell giúp bỏ qua toàn bộ bước kiểm tra phần cứng (**TPM 2.0, CPU, RAM, Secure Boot, Storage, UEFI**) khi cài đặt hoặc nâng cấp lên Windows 11, đồng thời tự động gắn (Mount) file ISO và khởi chạy trình cài đặt với tham số `/product server`.
## ⚠️ Lưu ý & Điều kiện bắt buộc

- **Chỉ dành cho ổ cứng SSD:** Không khuyến khích sử dụng trên ổ cứng cơ (HDD) vì Windows 11 đọc/ghi dữ liệu liên tục sẽ gây tình trạng đầy 100% Disk và giật lag nặng.
- **Chỉ áp dụng cho bộ cài Windows 11:** Script này chỉ dùng để gắn (Mount) và chạy file cài đặt từ bộ cài ISO của **Windows 11** (bao gồm bản thường và LTSC), không dùng cho Windows 10 hay các hệ điều hành khác.
- **Giao diện hiển thị chữ "Windows Server":** Do sử dụng tham số `/product server` để vượt qua bước kiểm tra phần cứng, màn hình cài đặt sẽ hiện thông báo cài đặt Windows Server. Đây là hành vi bình thường — hệ thống vẫn sẽ cài đặt đúng phiên bản Windows 11 có trong file ISO.
- **Giữ lại dữ liệu khi nâng cấp:** Nếu muốn nâng cấp trực tiếp mà không mất dữ liệu và ứng dụng cũ, hãy tải file ISO Windows 11 **trùng ngôn ngữ hiển thị** với Windows hiện tại trên máy.

## Cách sử dụng nhanh

Mở **PowerShell (Run as Administrator)** và chạy lệnh sau:

```powershell
irm "https://raw.githubusercontent.com/anhduytan2000-netizen/skip-check-window-11/main/code" | iex
