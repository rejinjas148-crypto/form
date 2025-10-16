📝 Project Overview

This project is a simple and elegant Contact Form built using HTML, CSS (Bootstrap), and JavaScript.
It allows users to submit a message and then redirects them to a Thank You page after successful form validation.
Perfect for portfolios, business websites, or WordPress-integrated static pages.

🧩 Features

✅ Fully responsive and mobile-friendly design
✅ Clean and modern UI using Bootstrap 5
✅ Client-side form validation using JavaScript
✅ Smooth redirect to “Thank You” page
✅ Prevents empty or invalid submissions

📁 File Structure
📦 contact-form-project
├── index.html          → Main contact form page
├── thankyou.html       → Confirmation (Thank You) page
└── README.md           → Project documentation

💻 How It Works

Open index.html in your browser.

Fill in your name, email, and message.

The form uses JavaScript to validate inputs:

All fields must be filled.

Email must be in a valid format (e.g., user@example.com
).

Upon successful submission, the user is redirected to thankyou.html.

The Thank You page displays a success message and prevents users from going back to the form accidentally.

🧠 Technologies Used

HTML5 – Structure and layout

CSS3 (Bootstrap 5) – Styling and responsiveness

JavaScript (ES6) – Form validation and redirect

🚀 How to Run

Download or clone this repository:

git clone https://github.com/your-username/contact-form-project.git


Open the folder and double-click index.html to run locally.

Fill out the form and hit Send Message — you’ll be redirected to thankyou.html.

🧰 Customization

Change the gradient colors in the <style> section for a new look.

Update the redirect link inside JavaScript:

window.location.href = "thankyou.html";


Replace thankyou.html with any custom page or URL (for example, a deployed site).

🌟 Future Enhancements

Connect to a backend (Flask/PHP) for real email sending.

Add reCAPTCHA for spam prevention.

Include animations or success pop-ups.