Create react app without vite--
    npx create-react-app my-app
#npx downloads and runs the latest version of create-react-app without installing it globally.

Create react app with vite--
    npm create vite@latest frontend -- --template react
then--
    npm install #for install dependency

#install react packages--
1.	Install react icons->
    npm install react-icons
2.	Install  react router dom---
    npm install react-router-dom
3.	Install bootstrap--
    npm install bootstrap
4.	Install react-tostify---
    npm install react-toastify
5.	Install axios--
    npm install axios
6.	Install react spinner(for loading symbol--)
    npm install react-spinners

Integrate backend(Django) with frontend(React) via django-cors-headers
follow these steps--
1.	Install django-cors-header-->
python -m pip install django-cors-headers
2.	Once that’s done, enable the module in Django. This is done in the installed apps section.
    INSTALLED_APPS = [
    ...
    'corsheaders',
    ...
    ]
3.	Add the middleware classes to listen in on server responses. Middleware classes hook on Django’s  
    request/response processing.
    MIDDLEWARE = [
    ...,
    'corsheaders.middleware.CorsMiddleware',
    'django.middleware.common.CommonMiddleware', ## add above of this middleware
    ...,
    ]
4.	CORS_ALLOWED_ORIGINS: is the list of origins authorized to make requests.
    CORS_ALLOWED_ORIGINS = [
    "http://localhost:5173/" ## react app running url
    ]
for reference: (https://www.stackhawk.com/blog/django-cors-guide/)


Run react app--
    npm start #without vite

    npm run dev #with vite
