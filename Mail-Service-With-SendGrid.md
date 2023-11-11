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
            "receiver@gmail.com",
            "mail_title",
            "mail_body_html_or_string",
            object
        )

***

With call_send_email is a function which optional created func and call send_email_with_sendgrid method from
mail_service module. 

You only change receiver@gmail.com by another email that you want to send it

Next, mail_title is title's email

Content of email (body). It can string or html, if you want to use variables into it => using f-string (passing variable)

Finally, object  is using method send mail. (class instance)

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
            "test@gmail.com",
            "Welcome my website again",
            """<div>
            <h2>Hello from my website>
            <h3>We've have updated my course</h3>
            <p>I hope you happy with that</p>
            <strong>Thank you!</strong>
            <div>""",
            course_name,
        )
    
    @api.model
    def create(self, vals):
        course_name = super(CourseName, self).create(vals)
        course_name.create_new_course_and_send_email(course_name)

        return course_name



With this example, I send email everytime I create a new Course Name

- Title: Welcome my website again

- Receiver: test@gmail.com

- Mail Content: 
          <div>
            <h2>Hello from my website>
            <h3>We've have updated my course</h3>
            <p>I hope you happy with that</p>
            <strong>Thank you!</strong>
          <div>

-Object: course_name

#Adding chatter log to your form views

   <record id="view_course_name_form" model="ir.ui.view">
            <field name="name">course_name.form</field>
            <field name="model">course_name</field>
            <field name="arch" type="xml">
                <form>
                    <sheet>
                        <group>
                            <field name="name"/>
                        </group>
                    </sheet>
           <!--Your chatter log -->
            <div class="oe_chatter">
              <field name="activity_ids" />
              <field name="message_follower_ids" groups="base.group_user"/>
              <field name="message_ids" widget="mail_thread"/>
             </div>  
           <!--Your chatter log -->
                </form>
            </field>
    </record>

***
Note: the current service key using with name "Mail Service" and it's value is api_key

Thanks for reading! 

