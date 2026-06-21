# Bài 1: Phân tích & Lựa chọn Prompt tối ưu

## 1. Đáp án lựa chọn

**Chọn phương án B.**

Phương án B là prompt tốt nhất vì áp dụng đầy đủ 5 thành phần cốt lõi của một prompt hiệu quả: **Role – Goal – Context – Constraint – Format**. Nhờ đó, AI có đủ thông tin để sinh mã nguồn Java Spring Boot chính xác, đúng nghiệp vụ và đúng định dạng ngay từ lần đầu.

---

## 2. Phân tích phương án B

Phương án B có đầy đủ 5 thành phần:

### Role – Vai trò

Prompt yêu cầu AI **đóng vai trò là Java Developer chuyên nghiệp**. Điều này giúp AI trả lời theo hướng chuyên môn, chú ý đến cấu trúc OOP, cách viết service và chuẩn Spring Boot.

### Goal – Mục tiêu

Prompt nêu rõ nhiệm vụ là **viết class `UserService` xử lý đăng ký tài khoản thông qua hàm `registerUser`**. Mục tiêu cụ thể giúp AI không bị lệch sang controller, repository hoặc viết code quá chung chung.

### Context – Bối cảnh

Prompt cung cấp bối cảnh kỹ thuật: **dự án sử dụng Java 17 và Spring Boot 3.x**. Đây là thông tin quan trọng để AI sinh code phù hợp với phiên bản công nghệ đang dùng.

### Constraint – Ràng buộc

Prompt nêu rõ các ràng buộc bắt buộc:

* Kiểm tra trùng email bằng `userRepository.existsByEmail(email)`.
* Nếu email đã tồn tại thì ném `DuplicateEmailException`.
* Mã hóa mật khẩu bằng `PasswordEncoder` trước khi lưu.

Các ràng buộc này giúp AI không bỏ sót logic nghiệp vụ quan trọng.

### Format – Định dạng

Prompt yêu cầu kết quả là **khối mã nguồn Java**, có **chú thích tiếng Việt rõ ràng ở từng bước logic**. Vì vậy, đầu ra sẽ dễ đọc, dễ hiểu và đúng yêu cầu trình bày.

---

## 3. Vì sao phương án A chưa tốt?

Phương án A:

> "Hãy viết code Java Spring Boot xử lý đăng ký tài khoản người dùng, nhớ mã hóa mật khẩu và kiểm tra xem email đã tồn tại chưa."

Phương án A còn quá chung chung và thiếu nhiều thành phần quan trọng:

* **Thiếu Role:** Không yêu cầu AI đóng vai Java Developer chuyên nghiệp.
* **Goal chưa cụ thể:** Không nói rõ cần viết `UserService` hay hàm `registerUser`.
* **Thiếu Context:** Không nêu Java 17 và Spring Boot 3.x.
* **Constraint chưa đầy đủ:** Không chỉ rõ phải dùng `userRepository.existsByEmail(email)`, `PasswordEncoder` và `DuplicateEmailException`.
* **Thiếu Format:** Không yêu cầu code sạch, chuẩn OOP và chú thích tiếng Việt.

Hệ quả là AI có thể sinh code thiếu cấu trúc, sai exception hoặc không đúng chuẩn yêu cầu.

---

## 4. Vì sao phương án C chưa tốt?

Phương án C:

> "Tôi có một dự án Spring Boot. Hãy tạo hàm đăng ký tài khoản. Ràng buộc là phải check trùng email và ném lỗi DuplicateEmailException. Định dạng là code Java."

Phương án C tốt hơn A nhưng vẫn chưa đầy đủ:

* **Thiếu Role:** Không định hướng AI trả lời như một lập trình viên chuyên nghiệp.
* **Goal chưa rõ:** Chỉ nói tạo hàm đăng ký, chưa yêu cầu class `UserService` và hàm `registerUser`.
* **Context thiếu:** Không nêu Java 17 và Spring Boot 3.x.
* **Constraint thiếu quan trọng:** Không nhắc đến mã hóa mật khẩu bằng `PasswordEncoder`.
* **Format còn sơ sài:** Chỉ yêu cầu code Java, chưa yêu cầu chú thích tiếng Việt và cấu trúc OOP rõ ràng.

Hệ quả là AI có thể bỏ qua bước mã hóa mật khẩu hoặc chỉ viết một hàm rời rạc, chưa đúng yêu cầu nghiệp vụ.

---

## 5. Kết luận

**Phương án B là lựa chọn tối ưu nhất** vì có đầy đủ 5 thành phần: **Role, Goal, Context, Constraint và Format**. Prompt này giúp AI hiểu rõ vai trò, nhiệm vụ, môi trường kỹ thuật, ràng buộc nghiệp vụ và cách trình bày kết quả.

Trong khi đó, phương án A quá chung chung, còn phương án C tuy có một số ràng buộc nhưng vẫn thiếu thông tin quan trọng, đặc biệt là yêu cầu mã hóa mật khẩu bằng `PasswordEncoder`.

Vì vậy, đáp án đúng là: **Phương án B**.
