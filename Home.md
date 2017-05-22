-- Câu 3 - BTVN#1: Chỉ trưởng phòng được phép cập nhật và thêm thông tin vào dự án

Gán Role R_TRUONG_PHONG (đã tạo ở câu 2) cho những User trưởng phòng.
Tiếp đó, dùng cơ chế bảo mật DAC cấp quyền cập nhật và thêm thông tin dự án cho Role R_TRUONG_PHONG
GRANT INSERT, UPDATE ON DU_AN TO R_TRUONG_PHONG;