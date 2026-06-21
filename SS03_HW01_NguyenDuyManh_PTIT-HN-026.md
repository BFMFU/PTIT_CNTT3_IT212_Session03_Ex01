Đáp án được chọn: B

Vì sao phương án B tối ưu nhất?

Phương án B đáp ứng đầy đủ 5 thành phần cốt lõi của Prompt:

Thành phần	Nội dung trong phương án B						Vai trò
Role		"Hãy đóng vai trò là một Java Developer chuyên nghiệp"			Xác định chuyên môn của AI, giúp sinh code theo chuẩn lập trình thực tế.
Goal		"Viết class UserService xử lý đăng ký tài khoản (registerUser)"		Nêu rõ mục tiêu cần thực hiện.
Context		"Dự án sử dụng Spring Boot 3.x và Java 17"				Cung cấp bối cảnh kỹ thuật để AI sử dụng đúng công nghệ và cú pháp.
Constraint	Kiểm tra email bằng userRepository.existsByEmail(), 			Xác định các ràng buộc nghiệp vụ bắt buộc phải tuân thủ.
		ném DuplicateEmailException, mã hóa mật khẩu bằng PasswordEncoder	
Format		"Trình bày dưới dạng mã nguồn Java kèm chú thích tiếng Việt rõ ràng"	Quy định định dạng đầu ra mong muốn.

=> Vì chứa đầy đủ cả 5 thành phần nên AI có đủ thông tin để tạo ra kết quả chính xác ngay từ lần đầu, giảm tối đa việc chỉnh sửa thủ công.

Vì sao phương án A chưa tốt?

Thiếu:

Role: Không xác định AI đóng vai trò gì.
Context: Không nêu Java 17, Spring Boot 3.x.
Format: Không yêu cầu chú thích tiếng Việt hay cấu trúc cụ thể.

Hệ quả:

AI có thể sinh code theo phiên bản Spring Boot khác.
Có thể chỉ tạo một hàm đơn giản thay vì một lớp Service hoàn chỉnh.
Thiếu chú thích hoặc không đúng chuẩn OOP.
Vì sao phương án C chưa tốt?

Có:

Goal (tạo hàm đăng ký tài khoản).
Một phần Constraint (check email, ném DuplicateEmailException).
Format cơ bản (code Java).

Thiếu:

Role.
Context (Java 17, Spring Boot 3.x).
Constraint chưa đầy đủ (không yêu cầu mã hóa mật khẩu bằng PasswordEncoder).

Hệ quả:

AI có thể quên bước mã hóa mật khẩu.
Có thể sinh code không phù hợp với phiên bản Spring Boot đang dùng.
Chất lượng và tính chính xác thấp hơn phương án B