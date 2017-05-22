# Trưởng phòng được phép đọc dữ liệu dự án của tất cả phòng ban nhưng chỉ được phép ghi dữ liệu dự án thuộc phòng của mình.
1. Grant quyền cho người quản trị chính sách này (**lab01**)
2. Tạo policy **ACCESS_DUAN** có cột **OLS_DUAN**
3. Grant role **ACCESS_DUAN_DBA** cho **lab01**
4. Tạo các **level**
5. Tạo các **compartment**
6. Tạo **Group**
7. Áp dụng chính sách cho bảng với **'WRITE_CONTROl, READ_CONTROL, CHECK_CONTROL'**
8. Gán nhãn cho từng dòng trong bảng **duAn** với **level** là **GH** (**Giới hạn**), **Compartment** là phòng ban phụ trách dự án đó và **Group** là chi nhánh của phòng ban của dự án đó.
9. Gán level cho trưởng phòng với **level** là **BM** (**Bảo mật**), **level min** là **GH** (**Giới hạn**), **default** và **row** là **BM**
10. Gán **Compartments** cho từng trưởng phòng với **read_compartments** là tất cả các **compartment**, **write_compartment** là phòng ban mà trưởng phòng đó thuộc về
11. Gán Groups cho từng trưởng phòng **read_groups** là tất cả các **group**, **write_group** là chi nhánh mà trưởng phòng đó thuộc về
