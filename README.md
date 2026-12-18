# Bỏ qua kiểm tra phần cứng & Tự động chạy ISO Windows 11

Script PowerShell giúp bỏ qua toàn bộ bước kiểm tra phần cứng (**TPM 2.0, CPU, RAM, Secure Boot, Storage, UEFI**) khi cài đặt hoặc nâng cấp lên Windows 11, đồng thời tự động gắn (Mount) file ISO và khởi chạy trình cài đặt với tham số `/product server`.

## Cách sử dụng nhanh

Mở **PowerShell (Run as Administrator)** và chạy lệnh sau:

```powershell
irm [https://raw.githubusercontent.com/anhduytan2000-netizen/skip-check-window-11/main/code](https://raw.githubusercontent.com/anhduytan2000-netizen/skip-check-window-11/main/code) | iex
