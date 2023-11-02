## Module Assignment (Last edited: November 02, 2023)

---

### Config
Need to set the following variables to the odoo config file:
 
```yml
email_from = <sender email> # email used to send grading notification email to students.
lms_submission_notification = <url> # the url that the system will send grading notification requests to
```

and set stmp config values in `email_server_config` module (`email_server_config/data/email_server.xml`)

---

### How to use

#### 1.Create a course > create an assignment and its criteria. 

#### 2. Register a student (module portal_student_management): 
POST http://localhost:8069/api/student/register
Content-Type: application/json

```json
{
    "email": <student's email>,
    "name": <student's name>,
    "password": <student password>,
    "password_confirm": <student password>
}
```

#### 3. Login (submission api will authenticate using access_token from cookie)
POST http://localhost:8069//api/student/login
Content-Type: application/json

```json
{
    "email":  <student's email>,
    "password": <student password>
}
```

#### 4. Enroll a course

POST http://localhost:8069/api/course_management/enroll
Content-Type: application/json

```json
{
    "student_id": <student's id>,
    "course_id": <course's id>
}
```

### 5. Submit your submsision
POST http://localhost:8069/api/v1/assignment/submission
Content-Type: application/json
    
```json
{
    "assignment_id": <assignment's id>, 
    "student_id": <student's id>,
    "submission_url": <submission url>
}
```

Check the result at http://localhost:8069/web#action=90&model=assignment_submission

---

### Grading

Go to http://localhost:8069/web#action=141&model=assignment_submission.  
Click on the submission you'd like to grade. A grading form should pop up.  
Click on a criterion then start grading.  
Make sure that you grade all the criteria. 
Click on the Submit button on the left top conner to save the final result to the submission. This button's only clickable when there is no criterion with "Not Graded".  
If an error occurs while sending a grading notification email or request, a popover should appear at the top right corner of the window.  Please check the error and refresh the page to verify whether the submission result has been saved. Currenlty there's no mechanism to re-send notification emails/requests.  
You can not re-grade a submission.  


```http
POST http://localhost:8069/api/student/register
Content-Type: application/json

{
    "email": <student's email>,
    "name": <student's name>,
    "password": <student password>,
    "password_confirm": <student password>
}
```