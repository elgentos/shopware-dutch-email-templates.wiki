If you already have translated templates in your system and you want to pull them out (for easier translation for example), use this query;

```
SELECT content_html, content_plain, mail_template_type.technical_name FROM mail_template_translation INNER JOIN mail_template ON mail_template_translation.mail_template_id = mail_template.id INNER JOIN mail_template_type ON mail_template.mail_template_type_id = mail_template_type.id WHERE mail_template_translation.language_id = (SELECT id FROM language WHERE name = 'Nederlands') ORDER BY technical_name;
```