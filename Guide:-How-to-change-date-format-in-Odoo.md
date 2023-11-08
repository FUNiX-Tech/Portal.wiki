## Date format in Odoo
- In Odoo, date handling involves two distinct formats: the server date format, used for internalization operations such as interactions with the database and APIs, and the display date format, which is language-specific.

1. Server date format
- The system date format in Odoo adheres to the ISO 8601 standard, which is YYYY-MM-DD (Year-Month-Day). This format is integral to internal operations, including interactions with the database and APIs. It plays a crucial role in maintaining data consistency and integrity within the system.

- It's essential to understand that altering the system date format directly within the Odoo source code is not advisable. Doing so can introduce complications and conflicts, potentially affecting the functionality of various modules and APIs.

2. Display date format
- The display date format in Odoo is intricately linked to each supported language. For instance, in English (US), the date format often follows MM/DD/YYYY, while in Vietnamese, it adopts DD/MM/YYYY.
- Administrators with system settings access can customize the default display date format associated with specific languages via the language settings.

![](https://res.cloudinary.com/dpizvjzfc/image/upload/v1699420531/bxayyje8ib1qab7ichk3.png)
![](https://res.cloudinary.com/dpizvjzfc/image/upload/v1699420533/mkcnpuaausjqoagsxrjs.png)





