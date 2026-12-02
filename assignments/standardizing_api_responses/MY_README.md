# Standardizing REST API Responses

## Files
- `api.py` - the API, updated to use the standard response format and pagination
- `responses.py` - the resusable response helper
- `index.html` - browser page, updated to read the new format
- `requirements.txt` - packages to install
- `tests/test_api.py` - automated tests (pytest + FastAPI TestClient)
- `evidence/pytest_output.txt` - test results (10 passed)

## How to run
Run these from this folder. I use Python 3.12 (`py -3.12`)
1. MongoDB must be running on `localhost:27017`. I run it as the WIndows service `MongoDB`, which starts automatically.
2. Select the database: The default is `noidx_10k`
3. Install packages: `py -3.12 -m pip install -r requirements.txt`
4. Start the API: `py -3.12 api.py`, then open http://127.0.0.1:8000
5. Run the tests: `py -3.12 -m pytest tests -v`

## Response design
Every `/api` endpoint returns its data through `api_response()` in `responses.py`, which builds:

```json
{
    "response_code": 200,
    "error_response": null,
    "data": [ ... ],
    "total_size": 43,
    "size": 10,
    "offset": 20,
    "limit": 10
}
```
`get_products` calls it like this:
```python
return api_response(
    [product_out(doc) for doc in docs],
    total_size=total, offset=offset, limit=limit)
```
The helper calculates `size` from the data, so routes never supply it. It knows nothing about MongoDB.

## Required Questions
**Why a function instead of a class or Pydantic model?**
In my opinion, a function was the simplest option. It works with any data type and doesn't need any setup, on the other hand, a class would add unnecessary complexity without adding anything useful.

**How does it avoid repeated code?**
The response dictionary is built in one place. Every endpoint calls `api_response()`, and every error goes through `error_response()` using the exception handlers so no endpoint is building the format from scratch. The existing `raise HTTPException(...)` lines do not need to change.

**What is the difference between `total_size` and `size`?**
`total_size` is how many records match the query in total, before pagination. `size` is how mnay records are actually in `data` for this page.
Example: a serch matchin 43 products with `limit=10` has `total_size` 43 and `size` 10 on the first page.

**What happens when the offset is past the last record?**
The API returs HTTP 200 with `data: []` and `size: 0`. `total_size` still shows the real match count because it is not an error.

**What would change for PostgreSQL?**
The database code in `api.py` would change:
- The `MongoClient` connection would become a PostgreSQL conection.
-`find().skip().limit()` would become `SELECT ... LIMIT ... OFFSET ...`, and `count_documents()` would become `SELECT COUNT(*)`.
- The `counters` collection and its startup setup would become identity columns or sequences.
- The embedded `cards` array would become its own table.
`Decimal128` would become `NUMERIC`, and `DuplicateKeyError` would become a unique violation error.

`responses.py` and the response format would not change because they know nothing about the database.

## Pagination
`GET /api/products` accepts `limit` (1-100, default 100) and `offset` (>= 0, default 0). Paging happens in the database with `.skip(offset).limit(limit)`. The count uses the same filter as the search. `_id` was added as a final sort key so the order is always the same between pages.

## Error handling
All errors end up in the same response format through exception handlers in `api.py`:
| Status | Cause | Handler |
|--------|-------|---------|
| 400, 404, 409 | `raise HTTPException(...)` in a route | `http_error`|
| 422 | FastAPI request validation | `validation_error`, which adds a `details` list |
| 500 | Any unexpected error | `server_error`, with a generic message and no internal details|

Each handler calls `error_response()`, which calls `api_response()`. Example, product not found:
```json
{
    "response_code": 404,
    "error_response": {"message": "Product 999999 not found"},
    "data": null,
    "total_size": null,
    "size": 0,
    "offset": null,
    "limit": null
}
```

Testing also found that creating a customer with a card number already on file crashed with a 500 (MongoDB unique index on `cards.card_number`). `create_customer` now catches `DuplicateKeyError` and returns a 409 with the standard error format.

## Client-side changes
`index.html` expected a bare array, so it was updated:
- `this.results = data` -> `this.results = data.data`
- Error messages are now read from `data.error_response.message` (and `.details` for validation errors) instead of `data.detail`

## Testing evidence
The full output is in `evidence/pytest_output.txt`. To reproduce it, start MongoDB and run: `py -3.12 -m pytest tests -v`

All 10 tests pass. They cover the 10 required cases plus an invalid request body. Creating a customer and submitting a duplicate email are checked in one test.

All 10 required tests pass (see `test_output.txt`):

| Test | Result |
|------|--------|
| Retrieve products | Standard JSON response |
| `limit=5` | No more than 5 records |
| `offset=5` | Skips first 5 records |
| Search | `total_size` matches the database count |
| Offset beyond records | Empty `data` array |
| One existing product | Dictionary in `data` |
| Nonexistent product | 404 with standard error |
| Invalid pagination | 422 |
| Create customer | 201 with standard response |
| Duplicate email | 409 |
| Invalid request body | 422 with error details |

## Example: product not found
```json
{
    "response_code": 404,
    "error_response": {"message": "Product 999999 not found"},
    "data": null,
    "total_size": null,
    "size": 0,
    "offset": null,
    "limit": null
}

```