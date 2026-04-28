Code hiện tại
public String saveEmployee(
@Valid @ModelAttribute("employee") EmployeeDto employee,
Model model,
BindingResult bindingResult)
.
Spring nhìn thấy:
1. validate employee
2. phát hiện lỗi
3. tìm BindingResult kế bên object cần validate
4. nhưng kế bên lại là Model
5. nên Spring cho rằng không có nơi chứa lỗi validation
6. và ném:
MethodArgumentNotValidException
=> trả ra:
400 Bad Request


Vì sao HR thấy trang trắng
Do exception xảy ra trước khi chạy vào đoạn này
if (bindingResult.hasErrors()) {
return "employee-form";
}
nên câu lệnh đó không bao giờ được thực thi.