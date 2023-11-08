## Multi-lang support in Odoo
- Odoo offers robust multilingual support, allowing you to provide translations for text strings used in various modules, each modules can export a **.po** file extension (portable format) which is used in software localization and internalization to store translations of text strings. 
- An Odoo user which has administrative to access to settings will have the ability to export an PO file of a module in a specified language. Here's a step-by-step guide on how to enable and utilize this feature:

1. Ensure that the Odoo user has administrative privileges, granting them access to the system settings. This is necessary to export .po files for translation.
![Assign settings right to Odoo user](https://res.cloudinary.com/dpizvjzfc/image/upload/v1699418292/fx6txgsipywzqh96mv0o.png)
2. Navigate to the Language settings within Odoo and activate the languages you intend to support.
![Activate languages](https://res.cloudinary.com/dpizvjzfc/image/upload/v1699418292/su1hdbnkeoubt28ve52n.png)
3. Export .po files for the specific modules you want to translate. This export generates a portable format file (.po) containing the text strings to be translated.
![Export .po file of modules](https://res.cloudinary.com/dpizvjzfc/image/upload/v1699418292/aqxhg2u0jgfgdsdael8k.png)
4. Utilize specialized translation software such as Poedit to facilitate the translation process. These tools are designed for working with .po files, streamlining the translation workflow.
![poedit](https://res.cloudinary.com/dpizvjzfc/image/upload/v1699418293/bzif8rad3pccx4tastvp.png)
5. Inside the module's directory, create an "i18n" folder if it doesn't already exist, and move the translated .po file into this folder, named it as **vi.po**.
7. Finally, navigate to your Odoo user preferences and select the desired language. You will now observe the translated text strings in your preferred language throughout the system.
![](https://res.cloudinary.com/dpizvjzfc/image/upload/v1699418292/o5ownh08bf7cbyylpd4b.png)