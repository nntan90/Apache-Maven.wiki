# 1. Maven là gì?

- Maven là công cụ quản lý và thiết lập tự động 1 dự án phần mềm. Chủ yếu dùng cho các lập trình viên java, nhưng nó cũng có thể được dùng để xây dựng và quản lý các dự án dùng C#, Ruby, Scala hay ngôn ngữ khác.
- Maven phục vụ mục đích tương tự như Apache Ant, nhưng nó dựa trên khái niệm khác và cách hoạt động khác.
- Maven hỗ trợ việc tự động hóa các quá trình tạo dự án ban đầu, thực hiện biên dịch, kiểm thử, đóng gói và triển khai sản phẩm.Được phát triển bằng ngôn ngữ Java cho phép Maven chạy trên nhiều nền tảng khác nhau: Windows, Linux và Mac OS...

# 2. Maven hoạt động như nào?
- Maven dùng khái niệm Project Object Model (POM) để mô tả việc build project, các thành phần phụ thuộc và các module. Nó định nghĩa trước các target cho việc khai báo task, trình biên dịch, đóng gói và thứ tự hoạt động để mọi việc diến ra tốt nhất.
- Trong mỗi project Maven tạo ra một file .pom, trong file này định nghĩa ra những task như task khi chạy test, tas khi build và khi chạy Maven sẽ dựa vào những định nghĩa này để thao tác với project.
- Ví dụ file.pom
https://maven.apache.org/pom.html

# 3. Tại Sao cần Maven?
- Khi một project do nhiều nhóm phát triển ví dụ có 2 team cùng tham gia dự án, 2 team đó ở 2 quốc gia khác nhau vì thế chúng ta luôn cần có một sự liên lạc để thông nhất trong việc lập trình vì thế phải có một cái chuẩn nào đó để tất cả mọi người cùng tuân theo, như trong việc sử dụng những thư viện nào, version của thư viện tất cả những thứ như vậy đều được Maven quản lý.
- Đối với những hệ thống lớn, phức tạp sử dụng nhiều thư viện lại đòi hỏi phải release liên tục cho nên công việc đóng gói (build & deploy), quản lý, nâng cấp và bào trì chúng rất mất thời gian, và lúc đó ta có Maven.

# 4. Cài đặt Maven
https://maven.apache.org/guides/getting-started/windows-prerequisites.html

# 5. Khởi tạo một Project Java bằng Maven
Tạo Project:
`mvn archetype:generate -DgroupId=com.mycompany.app `
    `-DartifactId=my-app `
    `-DarchetypeArtifactId=maven-archetype-quickstart `
    `-DinteractiveMode=false`
Tham số :

groupId: thường đặt theo tên của tổ chức hoặc nhóm tạo ra dự án
artifactId: thường lấy theo tên viết tắt của dự án.
archetypeArtifactId: là loại dự án sẽ được tạo, Maven cung cấp nhiều kiểu mẫu có sẵn cho người dùng lựa chọn khi khởi tạo.
Kết quả: ta sẽ thu được một project với kiến trúc như sau:
![](https://s3-ap-southeast-1.amazonaws.com/kipalog.com/43ea0bfeaa14d3a7444b9d57bc794f4f6759aa44.jpg_v50nozeo9s)