Phân tích lỗi: gom chuyến theo quận

1. Chạy tay kịch bản (mã hiện tại)
- Chuyến: CX101
- groups: 3 quận đều có ['CX101']
Nhận xét: Các quận dùng chung một list

- Chuyến: CX102
- groups: 3 quận đều có ['CX101', 'CX102']
Nhận xét: List chung tiếp tục được thêm CX102

- Chuyến: CX103
- groups: 3 quận đều có ['CX101', 'CX102', 'CX103']
Nhận xét: Cả 3 quận vẫn bị thay đổi cùng nhau

- Chuyến: CX104
- groups: "Khác": ['CX104']
Nhận xét: CX104 được đưa vào "Khác"

- Chuyến: CX105
- groups: 3 quận đều có ['CX101', 'CX102', 'CX103', 'CX105']
Nhận xét: CX105 được thêm vào list chung

- Chuyến: CX106
- groups: 3 quận đều có ['CX101', 'CX102', 'CX103', 'CX105', 'CX106']
Nhận xét: CX106 tiếp tục được thêm vào list chung

- Chuyến: CX107
- groups: "Khác": ['CX107']
Nhận xét: CX107 ghi đè CX104, làm mất chuyến cũ

2. Vì sao các quận dùng chung list
- dict.fromkeys(districts, []) dùng chung một list cho mọi quận
- Sửa: {district: [] for district in districts}

3. Lỗi của khóa "Khác"
- Gán list mới khiến chuyến cũ bị mất
- Sửa: groups.setdefault("Khác", []).append(code)

4. max(groups, key=len) so sánh gì
- So sánh độ dài tên quận, không phải số chuyến
- Cần so sánh số phần tử trong list của từng quận

5. Quy tắc khi bằng nhau
- Giữ quận xuất hiện trước
- Dùng điều kiện >

6. Độ phức tạp
- Tổng thời gian: O(n + k) trung bình
- n là số chuyến, k là số quận

7. Thứ tự khóa
- Giữ thứ tự quận trong districts
- "Khác" nằm cuối nếu có chuyến ngoài danh sách

8. Bộ dữ liệu thử
- Trường hợp 1: Không có chuyến
Dữ liệu: trips = []
Kết quả mong đợi: Các quận có list rỗng, đông nhất là None
Sau khi sửa: Đạt

- Trường hợp 2: Tất cả chuyến ngoài danh sách
Dữ liệu: CX101 ở Đống Đa, CX102 ở Hoàng Mai
Kết quả mong đợi: "Khác": ['CX101', 'CX102']
Sau khi sửa: Đạt

- Trường hợp 3: Danh sách quận rỗng
Dữ liệu: districts = []
Kết quả mong đợi: Tất cả chuyến nằm trong "Khác"
Sau khi sửa: Đạt

- Trường hợp 4: Hai quận bằng số chuyến
Dữ liệu: Ba Đình và Cầu Giấy mỗi quận có 2 chuyến
Kết quả mong đợi: Chọn Ba Đình
Sau khi sửa: Đạt

- Trường hợp 5: Quận tên dài nhất ít chuyến nhất
Dữ liệu: Hai Bà Trưng có 1 chuyến, Ba Đình có 3 chuyến
Kết quả mong đợi: Chọn Ba Đình
Sau khi sửa: Đạt