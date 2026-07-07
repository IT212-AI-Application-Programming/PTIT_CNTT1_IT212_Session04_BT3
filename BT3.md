# Bài 3: Đọc hiểu & Dò lỗi qua Prompt (Phát hiện lỗi logic lặp)
## 1. Phân tích lý do Prompt thô dễ bỏ sót lỗi
Việc sử dụng một Prompt chung chung như *"Mã này bị lỗi gì?"* đối với đoạn mã nguồn trên rất dễ khiến AI bỏ sót lỗi, bởi các nguyên nhân sau:
1. **Mã nguồn đúng cú pháp hoàn toàn (Syntax Correctness):** Đoạn mã được viết bằng Java hợp lệ, khai báo vòng lặp chuẩn, trả về đúng kiểu dữ liệu (`Integer`). Khi biên dịch sẽ không gặp bất kỳ lỗi (Compile Error) hay cảnh báo nào.
2. **Không có lỗi khi thực thi (No Runtime Exception):** Các vòng lặp đều giới hạn an toàn dưới `arr.length`, do đó không xảy ra lỗi tràn mảng (IndexOutOfBoundsException). AI thường có xu hướng rà quét các lỗi thực thi (Runtime) kiểu này đầu tiên khi nhận được prompt thô.
3. **Thiếu ngữ cảnh về hành vi mong đợi (Expected Behavior):** AI không tự động biết được rằng bạn đang muốn tìm phần tử trùng lặp "với phần tử khác". Nó chỉ đọc thuật toán và có thể cho rằng việc "tự so sánh phần tử ở vị trí `i` với chính nó tại `j=i`" là hành vi có chủ ý của bạn. Nếu không đưa ra Input và Output mong đợi (Test Case), AI sẽ rất khó "cảm" được lỗi logic biên (Edge Case) này.
---
## 2. Nội dung Prompt Tối ưu mới
Để ép AI tìm ra đúng lỗi logic và tối ưu thuật toán, chúng ta sử dụng Prompt được cấu trúc 5 thành phần sau:
**[Vai trò]** 
Hãy đóng vai trò là một chuyên gia kiểm toán mã nguồn (Code Auditor) dày dặn kinh nghiệm trong Java.
**[Mục tiêu]** 
Nhiệm vụ của bạn là tìm ra lỗi logic trong hàm tìm phần tử trùng lặp, giải thích nguyên nhân và tái cấu trúc (refactor) lại hàm đó để tăng hiệu năng.
**[Ngữ cảnh]** 
Tôi có một hàm tìm phần tử trùng lặp đầu tiên trong mảng số nguyên như sau:
```java
public class DuplicateFinder {
    public static Integer findDuplicate(int[] arr) {
        for (int i = 0; i < arr.length; i++) {
            for (int j = i; j < arr.length; j++) {
                if (arr[i] == arr[j]) {
                    return arr[i];
                }
            }
        }
        return null;
    }
}
```
Hiện tại, khi tôi đưa vào một mảng không hề có phần tử trùng lặp là `int[] arr = {1, 2, 3, 4};`, hàm của tôi chạy và vẫn trả về kết quả là `1` thay vì `null`.
**[Ràng buộc]** 
- Bắt buộc phải giải thích tại sao mảng `{1, 2, 3, 4}` lại khiến đoạn mã hiện tại trả về `1`.
- Khi viết lại hàm, hãy loại bỏ 2 vòng lặp lồng nhau. Bắt buộc phải sử dụng cấu trúc dữ liệu `HashSet` để lưu vết các phần tử đã duyệt qua, giúp giảm độ phức tạp thời gian từ O(N²) xuống O(N).
**[Định dạng]** 
Trình bày nguyên nhân lỗi logic một cách rõ ràng. Sau đó cung cấp mã nguồn Java đã được sửa chữa trong khối mã (markdown code block) kèm theo chú thích giải thích.
---
## 3. Kết quả trả về từ AI (Giải thích & Mã nguồn hoàn chỉnh)
**Giải thích lỗi logic:**
Khi chạy thử với mảng `arr = {1, 2, 3, 4}`, vòng lặp ngoài bắt đầu với `i = 0` (lúc này `arr[i] = 1`). Vòng lặp bên trong lại khởi tạo `j = i`, tức là `j = 0` (lúc này `arr[j] = 1`). 
Ngay trong lần lặp đầu tiên, câu lệnh điều kiện `if (arr[i] == arr[j])` tương đương với `if (1 == 1)` sẽ lập tức trở thành `true`. Hệ quả là hàm sẽ lập tức `return arr[i]` (tức là 1) ngay từ vòng lặp đầu tiên mà không bao giờ kiểm tra các phần tử khác. Việc cho `j` bắt đầu từ `i` khiến phần tử tự so sánh với chính nó. (Cách khắc phục thuật toán cũ là phải cho `j = i + 1`).
**Mã nguồn Java hoàn chỉnh đã tối ưu hóa hiệu năng (O(N)):**
```java
import java.util.HashSet;
import java.util.Set;
public class DuplicateFinder {
    
    public static Integer findDuplicate(int[] arr) {
        // Kiểm tra an toàn cho mảng rỗng hoặc null
        if (arr == null || arr.length == 0) {
            return null;
        }
        // Sử dụng HashSet để theo dõi các phần tử đã duyệt qua (Truy xuất với O(1))
        Set<Integer> seenElements = new HashSet<>();
        // Chỉ cần sử dụng 1 vòng lặp duy nhất (O(N))
        for (int num : arr) {
            // Hàm add() của HashSet trả về false nếu phần tử đã tồn tại trong Set
            // Đây chính là phần tử bị trùng lặp
            if (!seenElements.add(num)) {
                return num; 
            }
        }
        // Trả về null nếu duyệt hết mảng mà không có bất kỳ phần tử nào trùng nhau
        return null;
    }
}
```