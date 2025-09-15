## API Usage Guide

This document consolidates how to use the application's public surface area: browser-accessible routes and the stateless API. It includes example requests and expected behaviors.

### Contracts (web)

All routes below are part of the `web` middleware group (CSRF + sessions). Use Blade forms or include the CSRF token in POST requests.

#### List contracts
- Method: GET
- URL: `/contract`
- Response: HTML view `layout.contract` displaying a table of contracts.

Example
```http
GET /contract HTTP/1.1
Host: your-host.example.com
```

#### Create contract (form)
- Method: POST
- URL: `/data-added`
- Body fields: `name`, `email`, `phone`, `address`
- Response: Redirect to `/contract`

cURL example (with CSRF token placeholder)
```bash
curl -X POST https://your-host.example.com/data-added \
  -H "Cookie: XSRF-TOKEN=<csrf_cookie>; laravel_session=<session>" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  --data "name=Alice&email=alice%40example.com&phone=123456789&address=Earth&_token=<csrf_token>"
```

#### Edit contract (form)
- Method: GET
- URL: `/edit-contract/{id}`
- Response: HTML view `layout.editdata` with a populated form.

#### Update contract (form submit)
- Method: POST
- URL: `/update-contract/{id}`
- Body fields: `name`, `email`, `phone`, `address`
- Response: Redirect to `/contract`

#### Delete contract
- Method: GET
- URL: `/delete-contract/{id}`
- Response: Redirect to `/contract`

#### View contract details
- Method: GET
- URL: `/view-contract/{id}`
- Response: HTML view `layout.sigleuserdata` with a single contract's details.

### Authenticated API

Routes under `/api` use the `api` middleware and are typically stateless. Authenticated endpoints require a valid token per your app's authentication setup.

#### Get current API user
- Method: GET
- URL: `/api/user`
- Headers: `Authorization: Bearer <API_TOKEN>`, `Accept: application/json`
- Response: JSON representation of the authenticated user.

Example
```bash
curl -H "Accept: application/json" \
     -H "Authorization: Bearer <API_TOKEN>" \
     https://your-host.example.com/api/user
```

### Notes and caveats
- Inputs are not validated server-side in the current code. Add Request validation to prevent invalid data.
- Use HTTPS in production.
- Consider converting destructive actions to `DELETE` and updates to `PUT/PATCH` if you extend the API with proper REST semantics.

