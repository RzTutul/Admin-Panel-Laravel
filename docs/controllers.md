## Controllers

This application exposes public controller methods for CRUD operations on `contracts`. Controllers live under `App\Http\Controllers`.

### `contractController`

Namespace: `App\Http\Controllers`

Dependencies
- `Illuminate\Http\Request`
- `DB` facade for database access

Public methods

1) `showdata()`
- Route: `GET /contract` (name: `all.contract`)
- Returns: View `layout.contract` with variable `data` containing `contracts` collection
- Purpose: List all contracts

2) `insertData()`
- Route: `GET /insertData`
- Returns: View `layout.insert`
- Purpose: Render create form

3) `addDataInDB(Request $request)`
- Route: `POST /data-added`
- Input fields (from form): `name`, `email`, `phone`, `address`
- Behavior: Inserts a row into `contracts` table and redirects to route `all.contract`

4) `deleteData(int $id)`
- Route: `GET /delete-contract/{id}`
- Behavior: Deletes the `contracts` row by id and redirects to `all.contract`

5) `editData(int $id)`
- Route: `GET /edit-contract/{id}`
- Returns: View `layout.editdata` with variable `edit` holding the contract row
- Purpose: Render edit form

6) `updateContract(Request $request, int $id)`
- Route: `POST /update-contract/{id}`
- Input fields: `name`, `email`, `phone`, `address`
- Behavior: Updates the specified row in `contracts` and redirects to `all.contract`

7) `viewData(int $id)`
- Route: `GET /view-contract/{id}`
- Returns: View `layout.sigleuserdata` with variable `data` holding the contract row
- Purpose: Read-only details view

Validation
- The current implementation does not validate inputs. For production, add form request validation to ensure data integrity and prevent invalid inserts/updates.

Database table
- See `database/migrations/2020_08_12_122749_create_contracts_table.php` for schema:
  - `id` (increments)
  - `name` (string)
  - `email` (string)
  - `phone` (string)
  - `address` (text)
  - `timestamps`

Usage examples

- Create contract (HTTP form): submit `POST /data-added` with body fields `name`, `email`, `phone`, `address`. CSRF token required.
- Update contract: submit `POST /update-contract/{id}` with same fields.
- Delete contract: open `GET /delete-contract/{id}` from the list view.

