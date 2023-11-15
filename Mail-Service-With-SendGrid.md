# How to use sendgrid mail service in your module

Into "__manifest__.py "file:

Adding mail_service, mail and service_key modules to "depends": [...your dependencies,"mail", "mail_service", "service_key"]

#Creating a method in your model to send email

 class ModelClass(models.Model):
    
    _name = "model_name"

    _inherit = ["mail.thread", "mail.activity.mixin"]

    #some attributes
    
    #method sends email 
    def call_send_email(self,object):
        self.env["mail_service"].send_email_with_sendgrid(
            self.env["service_key_configuration"],
                recipient_email,
                email_cc,
                title,
                subject,
                body,
                description,
                external_link,
                external_text,
                ref_model,
                object,
                email_from
        )

***

With call_send_email is a function which optional created func and call send_email_with_sendgrid method from
mail_service module. 

recipient_email: the email of receiver

email_cc:  More than one receiver, string  seperates by one comma "mail1@gmail.com,mail2@gmail.com,mail3@gmail.com,..."

title: Mail template title

subject: the subject of email

body: your email content that is a html content

description: a description for email

external_link: the link for button which refers to external page , if you don't use button put its value is False

external_text: the text of external_link button, if you don't use button put its value is False 

ref_model: the model that uses mail module 

object: an instance of your model

email_from: the email sender, put its value is "" if you are going to use email of Odoo account!

After all that, using your context you need! (creating a course, updating a course, etc)

***
#Ex

class CourseName(models.Model):

    _name = "course_name"

    _inherit = ["mail.thread", "mail.activity.mixin"]

    name = fields.Char(string="Course Name", required=True)

    def create_new_course_and_send_email(self, course_name):
        self.env["mail_service"].send_email_with_sendgrid(
            self.env["service_key_configuration"],
            "test1@gmail.com",
            "test2@gmail.com,test3@funix.edu.vn",
            "Ban tuyển sinh",
            "Welcome my website again",
            """<div>
            <h2>Hello from my website</h2>
            <h3>We've have updated my course</h3>
            <p>I hope you happy with that</p>
            <strong>Thank you!</strong>
            <div>""",
            "My description",
            "funix.edu.vn",
            "Truy cập thông tin phiên tư vấn trên Portal",
            "test_sendgrid.model_course_name",
            course_name,
            "sender@gmail.com"

    
    @api.model
    def create(self, vals):
        course_name = super(CourseName, self).create(vals)
        course_name.create_new_course_and_send_email(course_name)

        return course_name



With this example, I send email everytime I create a new Course Name

##Adding chatter log to your form views

...

                <form>
                    <sheet>
                        <group>
                            <field name="name"/>
                        </group>
                    </sheet>
            <div class="oe_chatter">
              <field name="activity_ids" />
              <field name="message_follower_ids" groups="base.group_user"/>
              <field name="message_ids" widget="mail_thread"/>
             </div>
                </form>

...


***
Note: the current service key using with name "Mail Service" and it's value is api_key

Thanks for reading! 

