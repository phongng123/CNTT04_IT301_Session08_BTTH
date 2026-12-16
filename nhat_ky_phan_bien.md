# Nhật ký giữ – sửa – loại bỏ (Phần C, Mức AI: AI-2)

Họ tên: ...............................  Mã sinh viên: ...............

Quyết định: **giữ** (đúng ở mọi trường hợp biên, giữ nguyên), **sửa** (giữ cách làm của AI, thêm hoặc thay vài dòng), **loại bỏ** (bỏ cách làm của AI, viết lại).
Bằng chứng: tên test `test_em_` em viết, kết quả của test đó với bản của AI (xanh hay đỏ, dòng thông báo của pytest) và với bản em đã sửa.

| Hàm | Trường hợp biên em thử | Test em viết | Kết quả với bản AI | Quyết định | Dòng gây lỗi và cách sửa | Kết quả sau khi sửa |
|---|---|---|---|---|---|---|
| `remove_all` |Xóa các node trùng nhau và xóa node cuối |Kiểm tra xóa các node trùng nhau và xóa node cuối |Chưa kiểm tra bản AI gốc |Sửa |Khi xóa node cuối chưa cập nhật tail và khi xóa liên tiếp có thể bỏ sót node, em thêm điều kiện cập nhật tail và chỉ chuyển prev khi không xóa |Chưa chạy test bổ sung |
| `count_with_prefix` |Bảng tin rỗng và mã có tiền tố KT |Kiểm tra bảng tin rỗng và mã có tiền tố KT |4 test AI có sẵn đều xanh |Giữ |Không thấy lỗi nên giữ nguyên |4 test gốc đạt |
| `oldest` |Bảng tin rỗng |Kiểm tra khi bảng tin rỗng |Chưa kiểm tra bản AI gốc |Sửa |Khi tail là None thì không thể lấy tail.value, em thêm điều kiện trả về None |Chưa chạy test bổ sung |

Kết quả cuối cùng của `python -m pytest -q test_ai_bang_tin.py`: 4 passed

Vì sao 4 test AI viết sẵn đều xanh mà module vẫn sai? Trả lời trong 1-2 câu:

- Vì test có sẵn chưa kiểm tra hết các trường hợp biên, một số lỗi như xóa node cuối hoặc gọi oldest khi bảng tin rỗng chưa được phát hiện

Nếu em dùng AI trong phần này, ghi lại câu lệnh đã gửi và chỗ em không đồng ý với câu trả lời:

- Câu lệnh: Viết ba hàm remove_all, count_with_prefix và oldest cho bảng tin liên kết đơn, hãy đảm bảo cập nhật head, tail và size
- Chỗ không đồng ý và bằng chứng: Em thấy remove_all chưa cập nhật tail khi xóa node cuối và oldest bị lỗi khi bảng tin rỗng, em bổ sung test để kiểm tra các trường hợp này
