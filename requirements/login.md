# Feature: Login

## Scenario: Successful login
1. User navigates to the home page (no login required)
   - https://demo-web-playwright.vercel.app/
2. Redirects to the login page (/login.html)
3. User fill in data with admin role
   - Username: admin
   - Password: admin123
4. User clicks the sign in button
   - Call API to authenticate the user
5. User is redirected to the dashboard page (/dashboard.html)
6. Should display `2 pending request(s)` on the dashboard page


## API specification

### POST api/login
* POST https://demo-web-playwright.vercel.app/api/login
```
{
  "username": "admin",
  "password": "admin123"
}
```

* Response with 200 OK:
```
{
  "status": "success",
  "message": "Login successful"
}
```

* Response with 401 Unauthorized:
```
{"message":"Invalid username or password"}
```