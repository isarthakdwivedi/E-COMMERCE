# GreatKart - Django eCommerce Application

## About The Project
GreatKart is a full-featured eCommerce application built with the **Python Django framework**.  
It includes a wide range of functionalities for both customers and admins:

**Features:**
- Custom user model with profile management (edit profile, profile picture, change password)
- Categories and products management
- Product variations and unlimited image gallery
- Shopping cart with add, remove, increment, decrement features
- Orders and payments management
- Automatic stock reduction and email notifications on order placement
- Order completion page with invoice generation
- Review and rating system with interactive star ratings, including half-star ratings
- Admin dashboard for managing products, categories, orders, and users
- Customer "My Account" area to manage profile, orders, and more

---

## Setup Instructions

    _Your configuration should look something like this:_
    ```sh
    SECRET_KEY=47d)n05#ei0rg4#)*@fuhc%$5+0n(t%jgxg$)!1pkegsi*l4c%
    DEBUG=True
    EMAIL_HOST=smtp.gmail.com
    EMAIL_PORT=587
    EMAIL_HOST_USER=youremailaddress@gmail.com
    EMAIL_HOST_PASSWORD=yourStrongPassword
    EMAIL_USE_TLS=True
    ```
    _Note: If you are using gmail account, make sure to [use app password](https://support.google.com/accounts/answer/185833)_
9. Create database tables
    ```sh
    python manage.py migrate
    ```
10. Create a super user
    ```sh
    python manage.py createsuperuser
    ```
    _GitBash users may have to run this to create a super user - `winpty python manage.py createsuperuser`_
11. Run server
    ```sh
    python manage.py runserver
    ```
12. Login to admin panel - (`http://127.0.0.1:8000/securelogin/`)

13. Add categories, products, add variations, register user, login, place orders and EXPLORE SO MANY FEATURES

