# How to use sendgrid mail service in your module

Into "__manifest__.py "file:

Adding mail_service and service_key module to "depends": [...your dependencies, "mail_service", "service_key"]

#Creating a method in your model to send email

 class ModelClass(models.Model):
    
    _name = "model_name"

    #some attributes
    
    #method sends email 
    def call_send_email(self):
        self.env["mail_service"].send_email_with_sendgrid(
            self.env["service_key_configuration"],
            "receiver@gmail.com",
            "mail_title",
            "mail_body_html_or_string",
        )

***

With call_send_email is a function which optional created func and call send_email_with_sendgrid method from
mail_service module. 

You only change receiver@gmail.com by another email that you want to send it

Next, mail_title is title's email

Finally, content of email (body). It can string or html, if you want to use variables into it => using f-string

After all that, using your context you need! (creating a course, updating a course, etc)

***
#Ex

 class CourseName(models.Model):

    _name = "course_name"

    name = fields.Char(string="Course Name", required=True)

    def create_new_course_and_send_email(self):
        self.env["mail_service"].send_email_with_sendgrid(
            self.env["service_key_configuration"],
            "my_test_mail@gmail.com",
            "Welcome my website again",
            """We've updated our courses!""",
        )

    @api.model
    def create(self, vals):
        course_name = super(CourseName, self).create(vals)
        course_name.create_new_course_and_send_email()
        return course_name

With this example, I send email everytime I create a new Course Name

***
Note: the current service key using with name "Mail Service" and it's value is api_key

Thanks for reading! 

