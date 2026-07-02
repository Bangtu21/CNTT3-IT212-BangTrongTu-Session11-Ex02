1. Phân tích lỗ hổng promt cũ
- Không xác định rõ vai trò (Role) cho AI nên AI chỉ giải thích theo cách chung chung.
- Không nêu mục tiêu (Task) cụ thể là phân tích nghiệp vụ, ánh xạ biến và sinh Javadoc chuẩn.
- Không cung cấp ngữ cảnh (Context) của dự án nên AI không biết ý nghĩa nghiệp vụ của các biến.
- Không có ràng buộc (Constraints) về cách đặt tên biến, cách giải thích logic hoặc chuẩn tài liệu cần sinh ra.
- Không quy định định dạng đầu ra (Output Format) nên kết quả có thể lẫn giữa giải thích, nhận xét và mã nguồn.
- AI dễ suy diễn sai ý nghĩa của các biến a, b, c do thiếu thông tin nghiệp vụ.
- Comment được sinh ra thường quá ngắn hoặc quá kỹ thuật, không phù hợp với ngôn ngữ nghiệp vụ của dự án.
2. Prompt tối ưu
- Đóng vai Senior Java Developer kiêm System Analyst có kinh nghiệm bảo trì hệ thống E-commerce.
- Mục tiêu: Phân tích đoạn mã nguồn Java được cung cấp, giải thích chính xác nghiệp vụ đang xử lý và sinh tài liệu giúp đội ngũ bảo trì dễ dàng hiểu được logic của chương trình.
- Ngữ cảnh:
  - Đây là một hàm tính toán chiết khấu được viết bởi developer cũ đã nghỉ việc. 
  - Tên biến trong mã nguồn không có ý nghĩa nghiệp vụ.
- Theo tài liệu dự án:
  - b = 1 tương ứng khách hàng Silver 
  - b = 2 tương ứng khách hàng Gold 
  - c biểu thị trạng thái có voucher miễn phí vận chuyển (Free Shipping Voucher) 
  - Mục tiêu của đội phát triển là hiểu chính xác nghiệp vụ trước khi tiến hành refactor.
- Rằng buộc:
  - Không thay đổi logic xử lý hiện có. 
  - Giải thích rõ ý nghĩa nghiệp vụ của từng biến. 
  - Phân tích từng nhánh điều kiện quan trọng. 
  - Sinh Javadoc chuẩn cho phương thức. 
  - Thêm comment inline cho các đoạn logic phức tạp. 
  - Sử dụng ngôn ngữ nghiệp vụ E-commerce. 
  - Nếu phát hiện logic có thể gây hiểu nhầm thì ghi chú rõ trong comment. 
  - Không được tự ý suy đoán thêm yêu cầu ngoài dữ liệu được cung cấp.
- Định dạng đầu ra:
  1. Phần giải thích nghiệp vụ của hàm. 
  2. Bảng ánh xạ biến sang ý nghĩa nghiệp vụ. 
  3. Mã nguồn Java đầy đủ đã được bổ sung Javadoc. 
  4. Comment inline cho các dòng logic quan trọng. 
  5. Chỉ sử dụng markdown và code block Java.
3. AI sinh ra
   Giải thích nghiệp vụ
   Hàm thực hiện tính toán mức chiết khấu cho khách hàng.
   Khách hàng Silver (b = 1) nhận mức giảm giá thấp hơn khách hàng Gold (b = 2).
   Nếu khách hàng sở hữu voucher miễn phí vận chuyển (c = true) thì được cộng thêm ưu đãi.
   Tổng giá trị chiết khấu được trả về dưới dạng số tiền giảm giá.
   Bảng ánh xạ biến
   Biến	Ý nghĩa nghiệp vụ
   a	Giá trị đơn hàng
   b	Hạng khách hàng
   c	Voucher miễn phí vận chuyển
   d	Giá trị chiết khấu
   Mã nguồn Java đã được bổ sung Javadoc và Comment
   public class DiscountCalculator {

   /**
    * Tính toán giá trị chiết khấu cho đơn hàng.
    *
    * <p>Quy tắc nghiệp vụ:</p>
    * <ul>
    *     <li>Khách hàng Silver (b = 1) được giảm 5% giá trị đơn hàng.</li>
    *     <li>Khách hàng Gold (b = 2) được giảm 10% giá trị đơn hàng.</li>
    *     <li>Nếu có voucher miễn phí vận chuyển thì cộng thêm 20.000 VNĐ ưu đãi.</li>
    * </ul>
    *
    * @param a giá trị đơn hàng
    * @param b hạng khách hàng
    *          (1 = Silver, 2 = Gold)
    * @param c trạng thái voucher miễn phí vận chuyển
    * @return tổng giá trị chiết khấu
      */
      public double cD(double a, int b, boolean c) {

      double d = 0;

      // Kiểm tra khách hàng Silver
      if (b == 1) {
      d = a * 0.05;
      }

      // Kiểm tra khách hàng Gold
      if (b == 2) {
      d = a * 0.10;
      }

      // Nếu khách hàng có voucher miễn phí vận chuyển
      // thì cộng thêm ưu đãi cố định 20.000 VNĐ
      if (c) {
      d += 20000;
      }

      return d;
      }
      }