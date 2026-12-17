# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 08
- **Họ tên:** Võ Thanh Điền
- **Lớp:** CNTT5    
- **Link repository:** https://github.com/IT301-CTDLGT-VoThanhDien/HCM_K25_CNTT5_CTDL_GT_H01
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** ChatGPT
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:** https://chatgpt.com/share/6b234d3d-474c-83ec-aaed-aa92b3e5d188

## 4.6. Đơn giặt rời hàng chờ

> Chấm trực tiếp trên file cleanpro/hang_doi.py (phương thức roi_hang).

- [ ] roi_hang

## 4.7. Kiểm thử roi_hang với pytest

> Hai hàm test chấm trực tiếp trên file cleanpro/test_roi_hang.py.

### Kết quả chạy python -m pytest -q test_roi_hang.py

```text
..                                                                                                                          [100%]
2 passed in 0.06s

```

## 4.8. Kiểm chứng và phân tích

### a) Kết quả chạy python kiem_chung.py

```text
TH1. Hàng rỗng, gọi roi_hang("DG-111")
   roi_hang trả False; to_list() = []; size() = 0; head is None: True; tail is None: True
TH2. Hàng chỉ có DG-111, đơn giặt đó rời hàng
   roi_hang trả True; to_list() = []; size() = 0; head is None: True; tail is None: True
TH3. Hàng DG-111, DG-222, DG-333; đơn giặt cuối rời hàng, sau đó thêm DG-444
   roi_hang trả True; to_list() = ['DG-111', 'DG-222']; size() = 2; head is None: False; tail is None: False
   Sau khi thêm DG-444: to_list() = ['DG-111', 'DG-222', 'DG-444']; size() = 3; head is None: False; tail is None: False
TH4. Hàng DG-111, DG-222; gọi roi_hang("DG-999") (không có trong hàng)
   roi_hang trả False; to_list() = ['DG-111', 'DG-222']; size() = 2; head is None: False; tail is None: False

```

| Trường hợp | Đúng/Sai so với Mục 4.6 | Nếu Sai: chỗ sai |
|---|---|---|
| TH1. Hàng rỗng | | |
| TH2. Hàng chỉ có 1 đơn giặt, đơn giặt đó rời hàng | | |
| TH3. Đơn giặt cuối rời hàng, sau đó thêm 1 đơn giặt mới | | |
| TH4. Mã đơn giặt không có trong hàng | | |

### b) Độ phức tạp của roi_hang

| Bước | Độ phức tạp (xấu nhất) | Lý do (một câu) |
|---|---|---|
| Tìm node có giá trị value | | |
| Gỡ node khỏi hàng (đã biết node đó và node đứng trước) | | |

Đổi sang danh sách liên kết đôi, độ phức tạp của cả roi_hang có giảm không? Vì sao?

- Không thay đổi. Nếu đổi từ danh sách liên kết đơn sang danh sách liên kết đôi thì độ phức tạp thời gian của cả phương thức roi_hang() trong trường hợp xấu nhất vẫn là O(n). Dù sử dụng danh sách liên kết đơn hay đôi vẫn phải tìm kiếm node theo giá trị. Do đó, cả hai đều có độ phức tạp tìm kiếm là O(n).
