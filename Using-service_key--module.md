## Module Service Key saves Name-Value pair (ex: API_NAME-API_VALUE)

#Rules of name:
- At least 6 characters 
- UPPERCASE 
- Can contain (0-9), (A-Z), (Underscore _ ), but other special characters are not 
- Each word, separating by underscore _ (EX: MAIL_SERVICE, URL_BASE, PORTAL_API, PORTAL_URL...)
- Name must be unique

#How to get the saved values

 In your depends [...your depends module, "service_key"]
-  value = self.env["service_key_configuration"].get_api_key_by_service_name(KEY_NAME)

  (KEY_NAME that you named)

- If you in controller, using this way

  env = http.request.env 

  service_key_config = env["service_key_configuration"].sudo()

  value = service_key_config.get_api_key_by_service_name(KEY_NAME)
 
=> Using this value in your module.

   Thanks for reading!