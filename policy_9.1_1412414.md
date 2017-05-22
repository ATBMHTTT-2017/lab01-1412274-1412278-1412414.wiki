# Tạo các thành phần policy
- Đầu tiên gán các quyền cho **lab01** để quản lý **policy**
- Tiếp theo là tạo policy **ACCESS_DUAN** có **OLS_DUAN**
- Gán **role ACCESS_DUAN_DBA** cho **lab01** để quản lý **policy** trên
- Sau đó, tạo các **levels Bí mật cao** (**BMC**) với **9000**, **Bí mật** (**BM**) với **8000**, **Giới hạn** với **7000**, **Thông thường** (**TT**) với **6000**
- Tạo 3 **compartment** là **Nhân sự** (**NS**), **Kế toán** (**KT**), **Kế hoạch** (**KH**)
- Tạo 6 **roup** là **Công ty** (**CT** - là group cha), **Hồ Chí Minh** (**HCM**), **Hà Nội** (**HN**), **Đà Nẵng** (**DN**), **Hải Phòng** (**HP**), **Cần Thơ** (**CTH**)
- Tạo các nhãn tùy theo yêu cầu dữ liệu mình tạo các nhãn khác nhau
- Gán chính sách cho bảng **duAn**