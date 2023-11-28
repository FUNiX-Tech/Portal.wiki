## How to use verification middlewares in any module

1. In **manifest.py** , add 'portal_student_management' as dependency.
2. Use middleware as decorator.

```python
# Import middlewares at odoo.addons (this is where all the addons are installed)
# Example below: portal_student_management is module_name, the first middlewares is folder_name, the second middlewares is the file_name
from odoo.addons.portal_student_management.middlewares.middlewares import verify_access_token


class Callmiddleware(http.Controller):
    @http.route('/api/student/feedback',auth='public',methods=['POST'],type='http',cors='*',csrf=False)
    @verify_access_token
    def student_access_token_info(self,*args,**kwargs):
        # middleware will have user_info returned from LMS verification.
        user_info = kwargs['user_info'] # username, email, name

        # .... Logic của controllers
```
