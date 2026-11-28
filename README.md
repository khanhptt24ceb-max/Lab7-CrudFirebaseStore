# Lab 7: CRUD Cơ Sở Dữ Liệu Firebase (Cloud Firestore)

Ứng dụng Android quản lý danh sách khóa học (**Course**) sử dụng **Kotlin**, **Jetpack Compose** và **Firebase Cloud Firestore**.

## Các chức năng chính (CRUD)
- **Create (`MainActivity.kt`):** Nhập thông tin khóa học (`courseName`, `courseDuration`, `courseDescription`) và thêm mới lên collection `Courses` của Cloud Firestore.
- **Read (`CourseDetailsActivity.kt`):** Đọc danh sách khóa học từ Cloud Firestore và hiển thị bằng `LazyColumn`.
- **Update (`UpdateCourse.kt`):** Chọn khóa học từ danh sách để chỉnh sửa thông tin và cập nhật lại Document trên Cloud Firestore theo `courseID`.
- **Delete (`UpdateCourse.kt`):** Xóa khóa học khỏi Cloud Firestore theo `courseID`.

## Cấu trúc mã nguồn chính
- `app/src/main/java/com/example/firebaseproject/Course.kt`: Data class `Course`
- `app/src/main/java/com/example/firebaseproject/MainActivity.kt`: Giao diện & xử lý thêm khóa học
- `app/src/main/java/com/example/firebaseproject/CourseDetailsActivity.kt`: Giao diện & xử lý hiển thị danh sách khóa học
- `app/src/main/java/com/example/firebaseproject/UpdateCourse.kt`: Giao diện & xử lý cập nhật / xóa khóa học
