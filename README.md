# Contact Form Project

A simple HTML contact form built to demonstrate proper form structure, accessibility, and browser validation.  
This project simulates a backend submission by wiring inputs correctly, even though no real server is connected.

## ✨ Features
- `<form>` element with `action` set to a placeholder URL and `method="post"`.
- Real `<label>` elements paired with inputs using `for` and `id`.
- Required fields with browser validation (`required`, `type="email"`, `minlength`).
- Semantic grouping with `<fieldset>` and `<legend>` for radio inputs.
- Clear submit button (`<button type="submit">Send</button>`).

## 📋 Form Fields
- **Full Name** — text input, required  
- **Email Address** — email input, required  
- **Subject** — select dropdown with 3+ options  
- **Message** — textarea, required, with `minlength`  
- **How did you hear about us?** — radio group inside `<fieldset>`  
- **Newsletter Subscription** — optional checkbox  
- **Submit Button** — sends the form

## 🛠️ Validation
- Browser-level validation ensures required fields are filled and email format is correct.
- `minlength` applied to textarea for better UX.
- Note: These checks are **not** a security boundary — server-side validation would still be required in a real backend.

## 🌐 Metadata
- `<title>` set for the page  
- `<meta charset="UTF-8">` for encoding  
- `<meta name="viewport" content="width=device-width, initial-scale=1.0">` for responsiveness  

## 🚀 Usage
Open the HTML file in any modern browser. Fill out the form and click **Send**.  
The form will attempt to submit to the placeholder action URL.

---
## Project URL: https://roadmap.sh/projects/contact-form