<p align="center"><img src="docs/presentation/images/banner-vi.png" alt="Hermes Remote Hosts: Cho agent Hermes chạy lệnh trên đúng những máy SSH bạn đã đặt tên"></p>

# Hermes Remote Hosts

[English](README.md) · **Tiếng Việt**

Plugin cho [Hermes Agent](https://hermes-agent.nousresearch.com), biến một gateway chạy lâu dài thành điểm điều khiển SSH. Bạn khai báo bí danh máy trong `config.yaml`; agent chạy lệnh, đọc tệp hoặc ghi tệp trên các bí danh đó. Terminal cục bộ của Hermes giữ nguyên. Trạng thái: v0.1.0, bản alpha.

**Showcase**: [tính năng, luồng xử lý, thành phần](docs/presentation/SHOWCASE.vi.md) · **Bài giới thiệu**: [PowerPoint](docs/presentation/hermes-plugin-remote-hosts-vi.pptx), [PDF](docs/presentation/hermes-plugin-remote-hosts-vi.pdf)

<p align="center"><img src="docs/presentation/images/features-vi.png" alt="Bốn công cụ, quyền hẹp: remote_hosts_list; remote_terminal; remote_read_file; remote_write_file"></p>

## Cách hoạt động

<p align="center"><img src="docs/presentation/images/flow-vi.png" alt="Agent yêu cầu → Kiểm tra → Chặn lệnh nguy hiểm → SSH → Trả lời"></p>

## Tính năng

- **Thực thi từ xa tường minh**: mọi thao tác SSH chỉ nhắm vào bí danh đã cấu hình; mô hình không thể tự đặt đích SSH tùy ý
- **Bốn công cụ**: `remote_hosts_list`, `remote_terminal`, `remote_read_file`, `remote_write_file`
- **Đọc và ghi tệp có kiểm soát**: `allow_read` / `allow_write` mặc định tắt; cần `allowed_roots` khác rỗng hoặc `workdir_only: true`
- **Ghi tệp nguyên tử**: ghi đè tệp văn bản bằng helper `python3` từ xa, truyền JSON qua stdin/stdout; giữ nguyên quyền (mode) của tệp cũ
- **Chặn lệnh nguy hiểm**: `remote_terminal` chạy guard lệnh nguy hiểm sẵn có của Hermes với ngữ cảnh SSH; nếu guard không sẵn sàng thì lệnh bị từ chối
- **Kiểm tra nghiêm ngặt**: bí danh, `user`, `host`, cổng, timeout, đường dẫn `workdir`/`allowed_roots` đều được kiểm tra hợp lệ trước khi dùng

## Cài đặt

1. Cài plugin qua Hermes CLI:
   ```bash
   hermes plugins install hitechcloudvn/hermes-plugin-remote-hosts --enable
   ```
   Hoặc, nếu đã cài sẵn:
   ```bash
   hermes plugins enable remote-hosts
   ```
   Hoặc clone thủ công vào thư mục plugin của Hermes:
   ```bash
   git clone https://github.com/hitechcloudvn/hermes-plugin-remote-hosts.git ~/.hermes/plugins/hermes-plugin-remote-hosts
   ```
2. Khởi động lại tiến trình gateway của Hermes sau khi đổi cấu hình plugin hoặc `remote_hosts`.

## Yêu cầu

- `ssh` phải được cài trên máy chạy gateway Hermes.
- Máy chủ từ xa phải có `python3` và `bash`.
- Xác thực bằng khóa SSH phải hoạt động không tương tác. Plugin chạy SSH với `BatchMode=yes`.
- Khóa máy chủ (host key) nên đã có trong `known_hosts` cục bộ khi dùng `strict_host_key_checking: true` - đây là mặc định.

## Cấu hình

Thêm bí danh máy chủ vào `config.yaml`:

```yaml
remote_hosts:
  hosts:
    desktop:
      host: desktop.example.com
      user: deploy
      port: 22
      identity_file: ~/.ssh/id_ed25519
      workdir: ~/projects
      enabled: true
      connect_timeout: 10
      command_timeout: 120
      strict_host_key_checking: true
      allow_read: false
      allow_write: false
      allowed_roots:
        - ~/projects
      workdir_only: false
```

Cũng hỗ trợ dạng viết tắt:

```yaml
remote_hosts:
  hosts:
    homelab: deploy@homelab
```

Máy chủ bị tắt sẽ được bỏ qua:

```yaml
remote_hosts:
  hosts:
    old-box:
      enabled: false
      host: old-box.example.com
      user: deploy
```

## Sử dụng

- `remote_hosts_list()`: liệt kê các bí danh đã bật, không lộ `identity_file` hay tuỳ chọn SSH thô.
- `remote_terminal(host, command, workdir?, timeout?)`: chạy lệnh tiền cảnh bằng `bash -lc` từ xa.
- `remote_read_file(host, path, offset?, limit?)`: đọc văn bản có phân trang theo dòng bằng helper `python3` từ xa; bị tắt trừ khi host có `allow_read: true`.
- `remote_write_file(host, path, content)`: ghi đè nguyên tử tệp văn bản bằng helper `python3` từ xa; bị tắt trừ khi host có `allow_write: true`. Nội dung lớn hơn 200.000 ký tự bị từ chối trước khi chạy SSH.

Công cụ đọc và ghi cũng yêu cầu `allowed_roots` khác rỗng hoặc `workdir_only: true`; truy cập tệp từ xa không bị ràng buộc sẽ bị từ chối.

## Bảo mật

- Mô hình chỉ có thể nhắm vào các bí danh đã cấu hình. Không thể cung cấp đích SSH tùy ý.
- SSH cục bộ được gọi dưới dạng danh sách argv với `shell=False`.
- SSH dùng `BatchMode=yes`, `RequestTTY=no`, `ConnectTimeout`, `ServerAliveInterval`, `ServerAliveCountMax`, và `StrictHostKeyChecking=yes` theo mặc định.
- `user`, `host`, bí danh, cổng, timeout, đường dẫn identity file, `workdir` và `allowed_roots` được kiểm tra hợp lệ trước khi dùng.
- `workdir` và `allowed_roots` phải là đường dẫn từ xa tuyệt đối không phải gốc, hoặc neo theo `~/...` như `~/src`; đường dẫn tương đối, `/` và `~` trần bị từ chối.
- `remote_terminal` chạy guard lệnh nguy hiểm sẵn có của Hermes với ngữ cảnh SSH trước khi thực thi. Nếu guard đó không import được hoặc gặp lỗi, lệnh từ xa bị từ chối thay vì chạy không có bảo vệ.
- `remote_read_file` và `remote_write_file` truyền JSON qua stdin/stdout; nội dung tệp không bị nhúng vào shell.
- `allow_read` và `allow_write` mặc định là `false`.
- `allowed_roots` giới hạn đường dẫn đọc/ghi tệp từ xa và là bắt buộc với công cụ tệp trừ khi đặt `workdir_only: true`. Đây là cơ chế phòng vệ do helper thực thi, không phải sandbox của hệ điều hành.
- `workdir_only: true` giới hạn công cụ tệp trong `workdir` đã cấu hình và tắt ghi đè workdir theo từng lời gọi.
- `remote_write_file` giữ nguyên quyền (mode) của tệp đích hiện có khi thay thế. Siêu dữ liệu khác như chủ sở hữu, nhóm, ACL, thuộc tính mở rộng và mốc thời gian có thể thay đổi.
- Timeout của công cụ bao gồm cả thời gian kết nối SSH và thực thi helper. `remote_terminal(timeout=...)` theo từng lời gọi chỉ có thể hạ `command_timeout` của host, không thể nâng lên. Tiến trình phía máy chủ từ xa có thể tiếp tục chạy nếu tiến trình SSH cục bộ bị kết thúc bởi timeout cục bộ.

Plugin này là ranh giới định tuyến, không phải sandbox. Lệnh từ xa vẫn có mọi quyền mà người dùng SSH có trên máy từ xa; tránh cấu hình tài khoản SSH đặc quyền cao trừ khi chấp nhận rủi ro vận hành một cách có chủ đích.

## Kiểm thử

Cài `pytest` và chạy bộ kiểm thử:

```bash
pip install pytest
python -m pytest -q
```

## Giấy phép

MIT, xem [LICENSE](LICENSE). © 2026 HiTechCloud.VN.

## Kho mã nguồn

[![CI](https://github.com/hitechcloudvn/hermes-plugin-remote-hosts/actions/workflows/ci.yml/badge.svg)](https://github.com/hitechcloudvn/hermes-plugin-remote-hosts/actions/workflows/ci.yml)
[![Release](https://github.com/hitechcloudvn/hermes-plugin-remote-hosts/actions/workflows/release.yml/badge.svg)](https://github.com/hitechcloudvn/hermes-plugin-remote-hosts/actions/workflows/release.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

- GitHub: <https://github.com/hitechcloudvn/hermes-plugin-remote-hosts>
- GitLab: <https://gitlab.com/hitechcloudvn/hermes-plugin-remote-hosts>

## Tài liệu dự án

[Giấy phép](LICENSE) · [Chính sách bảo mật](SECURITY.md) · [Đóng góp](CONTRIBUTING.md) · [Quy tắc ứng xử](CODE_OF_CONDUCT.md) · [Hỗ trợ](SUPPORT.md)
