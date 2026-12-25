# The Blog Zone

A blogging web application built with Django, where users can register, write formatted blog posts, manage their own posts and read posts by category.

Developed as a mini project for the Bachelor of Engineering in Computer Science and Engineering (VTU, 2023–2024).

## Features

- User registration and login using Django’s authentication system
- Rich text editor (bold, italic, underline, lists, font size and font style)
- Create, view, edit and delete your own blog posts
- Browse posts across 12 categories, including Technology, Travel, Food, Health and Sports
- Django admin panel to search, filter and manage posts

## Tech Stack

| Layer    | Technology |
|----------|------------|
| Backend  | Python, Django 5 |
| Database | SQLite |
| Frontend | HTML, CSS, JavaScript, Django Templates |

## Project Structure

```
blogproject/
├── blogapp/            # Models, views, forms, URLs, templates and static files
│   ├── migrations/
│   ├── static/
│   └── templates/
├── blogproject/        # Project settings and root URLs
└── manage.py
```

## Getting Started

**Prerequisite:** Python 3.10 or later.

1. Clone the repository
   ```bash
   git clone https://github.com/<your-username>/<your-repo>.git
   cd <your-repo>
   ```
2. Create and activate a virtual environment
   ```bash
   python -m venv venv
   venv\Scripts\activate        # Windows
   source venv/bin/activate     # macOS / Linux
   ```
3. Install Django
   ```bash
   pip install "django>=5.0,<6.0"
   ```
4. Set up the database
   ```bash
   python manage.py migrate
   ```
5. Create an admin account
   ```bash
   python manage.py createsuperuser
   ```
6. Start the server
   ```bash
   python manage.py runserver
   ```

Open http://127.0.0.1:8000/ for the app and http://127.0.0.1:8000/admin/ for the admin panel.

## Known Limitations

- Pages are not protected with `login_required`, and editing or deleting does not check post ownership.
- The Logout button returns to the home page without ending the session.
- The phone number is validated at registration but not saved.
- Blog content is displayed as raw HTML without sanitisation.
- The settings are for development only (`DEBUG = True`, secret key in the source code).

## Future Improvements

- Restrict editing and deleting to the post’s author
- Fix logout and add a user profile to store phone numbers
- Sanitise blog content
- Add search, comments and pagination
