## Module Learning Project

---

### Config
Để tiện cho test dev local:
```yml
debug_mode = True
# khi submit chấm bài sẽ bỏ qua cập nhật LMS
skip_push_grade_to_lms = True 
# nếu submission cuối cùng passed hoặc chưa chấm thì vẫn nộp bài được
allow_to_submit_freely_multiple_times = True
```

---

### Flow

#### 1.Tạo course và user, enroll vô course

#### 2. Tạo project
Click tạo project > nhập tên và number > click Lưu ở góc trên trái màn hình (nếu không click lưu sẽ không tạo được Nhóm tiêu chí) > Tạo các tiêu chí cùng với nhóm tiêu chí. 

#### 3. Nộp bài

```http
POST http://localhost:8069/api/v1/project/submission
Content-Type: application/json
    
{
    "project_name": "prọject1",
    "email": "user1@example.com", 
    "submission_url": "http://some_storage/file1.zip",
    "submission_note": "Mentor chấm kỹ cho em nhé",
    "course_code": "python001"
}   
```

#### 3. Chấm bài

Vào Submission để chấm bài. 

##### 3.1. Unable to Review
Bài nộp trống, bài nộp sai định dạng, không mở bài được,...
Cần nhập Nhận xét tổng trước > click Unable to Review.

##### 3.1. Các trường hợp khác
- Click từng tiêu chí > chọn kết quả (Passed, Did Not Pass, Incomplete) > Nhập feedback. Lưu ý các trường có dấu * thì không được để trống.
- Sau khi chấm hết các tiêu chí, nhập nhận xét tổng.
- Click submit để xác nhập lưu bài chấm. 

Các trường hợp nút submit chấm bài sẽ bị disable: 
- Chưa nhập Nhận xét tổng. 
- Chưa nhập các trường bắt buộc của các tiêu chí đang trống. 
- Có tiêu chí chưa có kết quả chấm (Not Graded).

Để biết tiêu chí nào đang có feedback bắt buộc bị trống, click save ở góc trái màn hình của màn hình chấm, lúc đó cột **Is Missing** của các tiêu chí sẽ được cập nhật. Checked nghĩa là có feedback bắt buộc bị trống. 

#### 3. Khi click nút chấm bài

Khi xác nhận submit chấm bài, sẽ có request được gửi đến LMS để cập nhật điểm. Kết quả cập nhật LMS sẽ được hiển thị ở **LMS Status**: 
- Idle: chưa gửi request.
- Updated: đã cập nhật điểm LMS thành công. 
- Error: chi tiết lỗi: thất bại.

Nếu request bị thất bại có thể click Re-update LMS Grade để gửi lại request. 

Có thể set `debug_mode = True` và `skip_push_grade_to_lms = True` để bỏ qua bước này cho tiện test ở local nếu không có sẵn LMS. 

Có thể dùng api sau để fetch submission cuối cùng của user: 
```http
POST http://localhost:8069/api/v1/project/user
Content-Type: application/json
    
{
    "project_name": "pj3",
    "email": "user1@example.com", 
    "course_code": "py"
} 
```
Thêm submission_id để lấy submission cũ: 
```http

POST http://localhost:8069/api/v1/project/user
Content-Type: application/json
    
{
    "project_name": "pj3",
    "email": "user1@example.com", 
    "course_code": "py",
    "submission_id": 9
} 
```