## Routes and Endpoints

This project uses Laravel's web and API route groups. Below is a complete inventory of public routes exposed by the application, with their handlers and expected behavior.

### Web routes (session + CSRF)

These routes are defined in `routes/web.php` and use the `web` middleware group.

| Method | Path | Handler | Name | Description |
|---|---|---|---|---|
| GET | `/` | view `layout.loginpage` | — | Shows the login page.
| GET | `/contract` | `contractController@showdata` | `all.contract` | Lists all contracts.
| GET | `/insertData` | `contractController@insertData` | — | Shows the create-contract form.
| POST | `/data-added` | `contractController@addDataInDB` | — | Creates a contract from form fields and redirects to contracts list.
| GET | `/delete-contract/{id}` | `contractController@deleteData` | — | Deletes a contract by id, then redirects to contracts list.
| GET | `/edit-contract/{id}` | `contractController@editData` | — | Shows the edit form for the given contract id.
| POST | `/update-contract/{id}` | `contractController@updateContract` | — | Updates a contract from form fields and redirects to contracts list.
| GET | `/view-contract/{id}` | `contractController@viewData` | — | Shows a read-only view of a single contract.
| GET | `/homepage` | view `layout.homepage` | — | Static home page.
| GET | `/adminpage` | view `layout.admin` | — | Static admin page.
| GET | `/login-page` | view `layout.loginpage` | — | Alias login page.
| GET | `/registerpage` | view `layout.registerpage` | — | Registration page.
| GET | `/contractTable` | view `layout.contracttable` | — | Static contracts table view.

Notes
- All POST routes in the `web` group require a valid CSRF token. Use the provided Blade forms (which include `@csrf`) to submit requests from the browser.
- Route parameters like `{id}` are numeric primary keys of the `contracts` table.

#### Example: Add a contract (browser form)

1) Navigate to `/insertData` and submit the form fields:
- `name` (string)
- `email` (string)
- `phone` (string)
- `address` (text)

On success you will be redirected to `/contract`.

#### Example: Update a contract (browser form)

1) Navigate to `/edit-contract/{id}`
2) Submit the form to `POST /update-contract/{id}` with the same fields as above. You will be redirected to `/contract`.

### API routes (stateless)

These routes are defined in `routes/api.php` and are prefixed with `/api` and use the `api` middleware group.

| Method | Path | Handler | Auth | Description |
|---|---|---|---|---|
| GET | `/api/user` | Closure returning `Request->user()` | `auth:api` | Returns the authenticated API user.

Example (requires a valid API token configured in your app):

```bash
curl -H "Accept: application/json" \
     -H "Authorization: Bearer <API_TOKEN>" \
     https://your-host.example.com/api/user
```

