<p align="center"><img src="images/banner-vi.png" alt="Hermes Remote Hosts"></p>

# Showcase: Hermes Remote Hosts

[English](SHOWCASE.md) · **Tiếng Việt** · [Về README](../../README.vi.md)

Cho agent Hermes chạy lệnh trên đúng những máy SSH bạn đã đặt tên.

Tải về: [PowerPoint](hermes-plugin-remote-hosts-vi.pptx) · [PDF](hermes-plugin-remote-hosts-vi.pdf)

## Vì sao không đưa thẳng ssh cho agent

| Trước đây | Với dự án này |
| --- | --- |
| Agent có thể kết nối tới địa chỉ nó tự nghĩ ra | Agent chỉ chọn được bí danh do con người cấu hình |
| Truy cập tệp qua SSH thường là được hết hoặc không | Đọc và ghi đều tắt cho tới khi bạn mở, và chỉ trong thư mục đã định |
| Một lệnh sai trên máy chủ rất tốn kém | Bộ chặn lệnh nguy hiểm của Hermes chạy trước, nếu lỗi thì không chạy gì |

## Bốn công cụ, quyền hẹp

<img src="images/features-vi.png" alt="remote_hosts_list; remote_terminal; remote_read_file; remote_write_file">

## Khi gọi remote_terminal

<img src="images/flow-vi.png" alt="Agent yêu cầu → Kiểm tra → Chặn lệnh nguy hiểm → SSH → Trả lời">

## Kho gồm những gì

| Thành phần | Nhiệm vụ |
| --- | --- |
| plugin.yaml, __init__.py | Khai báo plugin và đăng ký công cụ |
| tests/test_remote_hosts.py | Unit test cho phần kiểm tra, công cụ và bộ chặn |
| pyproject.toml | Thông tin gói |
| .github/workflows/ | CI, xuất bản gói và phát hành |

## Kết nối máy đầu tiên

1. Thử đăng nhập bằng khoá: ssh -o BatchMode=yes deploy@web1.example.com
2. Cài plugin và thêm một bí danh vào config.yaml
3. Khởi động lại gateway rồi yêu cầu remote_hosts_list

```bash
hermes plugins install \
  hitechcloudvn/hermes-plugin-remote-hosts --enable

# config.yaml
remote_hosts:
  hosts:
    web1:
      host: web1.example.com
      user: deploy
      workdir: ~/app
      workdir_only: true
      allow_read: true
```

## Những gì plugin không bảo vệ

- **Là ranh giới định tuyến, không phải sandbox.** Lệnh có mọi quyền của tài khoản SSH; đừng cấu hình tài khoản quyền cao
- **Yêu cầu phía máy từ xa.** Có python3 và bash, đăng nhập bằng khoá không hỏi mật khẩu
- **Timeout cục bộ.** Tiến trình có thể vẫn chạy trên máy từ xa sau khi ssh cục bộ bị dừng

## Xem trước bài giới thiệu

[<img src="images/deck-vi.png" alt="Xem trước bài giới thiệu">](hermes-plugin-remote-hosts-vi.pdf)
