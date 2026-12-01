# Mối Cam – bản mẫu web kết nối vườn cam sành với người mua

Dự án nhóm môn Tư duy thiết kế (UEH). Đề tài: nông hộ trồng cam sành ở Vĩnh Long.

**Xem web:** https://haule31251570098-hash.github.io/moi-cam/
Bản thử: đăng nhập bằng số điện thoại bất kỳ (đủ 10 số), mã xác nhận là `123456`.

## Vấn đề (HMW)

Làm sao chúng ta có thể giúp nông hộ trồng cam sành ở Vĩnh Long kết nối với nhiều người mua nông sản và chốt rõ thỏa thuận trước khi hái, để hạn chế bị ép giá và chủ động được doanh thu?

## Các trang

| Khu | Trang | Ảnh |
|---|---|---|
| Đăng nhập | Đăng nhập bằng số điện thoại, nhập mã, tạo tài khoản (nhà vườn hoặc người mua) | L1–L5 |
| Người mua | Trang chủ theo loại cam, chi tiết vườn (ảnh và giấy lướt ngang), chat với nhà vườn, phiếu chốt hai bên cùng nhập, đơn hàng | M1–M9 |
| Nhà vườn | Trang chủ có danh sách người muốn mua, chi tiết người mua, chat để thỏa thuận, phiếu chốt nhà vườn nhập, đăng vườn, tải giấy chứng nhận | N1–N11 |
| Ảnh thật | Nhà vườn tải ảnh vườn, ảnh trái theo loại, ảnh giấy chứng nhận, người mua thấy trên thẻ vườn và trang chi tiết, bấm để phóng to; gửi ảnh trong chat | A1–A8 |
| Giao dịch | Đề nghị sửa phiếu, nhà vườn xác nhận đã nhận cọc, bấm Đã giao hàng xong, đánh giá sao; quá hạn 48 giờ thì phiếu hủy, những người còn trong danh sách người muốn mua vẫn thấy vườn; trang Tôi, đăng xuất | F1–F10 |
| Quy định | Danh sách và 10 trang: bàn bạc, ký phiếu chốt, xác nhận lần 2, ngày cắt, tiền cọc, bỏ kèo, cách ly thuốc, sự cố, tranh chấp, căn cứ pháp lý | Q00–Q10 |

Ảnh từng trang nằm trong thư mục [`anh/`](anh/), ảnh tổng quan trong [`anh/tong-quan/`](anh/tong-quan/).

## Lưu ý

- Ảnh tải lên được nén và lưu trong trình duyệt của máy đang dùng (localStorage). Người mua và nhà vườn thấy cùng ảnh khi chuyển vai trên cùng một máy; máy khác sẽ không thấy vì bản mẫu chưa có máy chủ.
- Đây là bản mẫu để thử nghiệm với người dùng, không có máy chủ, không gửi tin nhắn hay nhận tiền thật.
- Tên người, vườn, giá, chi phí công hái và xe đều là số mẫu.
- Ảnh vườn và trái trong thư mục `hinh/` do nhóm sưu tầm làm ảnh mẫu (một số ảnh có logo nguồn như cayxanhgianguyen.com, giữ nguyên logo). Ảnh giấy chứng nhận là giấy mô phỏng nhóm tự tạo, có chữ "MẪU – KHÔNG CÓ GIÁ TRỊ", không phải giấy thật.
- Mức cọc 15% và các mốc thời gian (48 giờ, 24 giờ, 12 giờ, 3 giờ, khiếu nại trong 24 giờ) là giả định thiết kế, cần kiểm chứng khi thử nghiệm.
- Số ký trên thẻ vườn là số nhà vườn ước lượng; số chính xác hai bên bàn trong phiếu chốt và tính theo cân thật. Phần cách ly thuốc thay bằng ô nhà vườn cam kết trong phiếu chốt.
- Mối Cam không định giá và không giữ tiền cọc. Căn cứ pháp lý xem trang Quy định số 10 trong web.
