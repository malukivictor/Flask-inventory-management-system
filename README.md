# Flask Inventory Management System

A small REST API built with Flask that manages a product inventory, with a
command-line interface. Product details can be fetched from the
OpenFoodFacts API. Prices are in Kenya Shillings (KES).

## Files

- `app.py` - Flask routes
- `data.py` - mock inventory (a Python list, resets when the server restarts)
- `openfoodfacts.py` - OpenFoodFacts API client
- `cli.py` - command-line interface
- `requirements.txt` - Python dependencies

## Requirements

- Python 3.9 or newer
- Internet access (only needed for OpenFoodFacts lookups)

Commands below use `python3`. On Windows, use `python` instead.

## Setup

```
git clone https://github.com/malukivictor/Flask-inventory-management-system.git
cd Flask-inventory-management-system
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
python3 -m pip install -r requirements.txt
```

On Ubuntu/WSL, if creating the virtual environment fails, run
`sudo apt install python3-venv` first and try again.

## Run

You need two terminals. In **each** one, go to the project folder and activate
the virtual environment (`source .venv/bin/activate`). If you skip this in the
second terminal, `python3 cli.py` fails with `ModuleNotFoundError: requests`.

Terminal 1: start the server (it runs at http://127.0.0.1:5000):

```
python3 app.py
```

Terminal 2: start the CLI:

```
python3 cli.py
```

If the CLI prints "Server unreachable.", the server in Terminal 1 is not
running.

If the CLI fails with `ModuleNotFoundError: No module named 'requests'`, the
virtual environment is not active or the packages were not installed. Activate
it and run `python3 -m pip install -r requirements.txt` again.

## Routes

- `GET /inventory` - returns all items (200)
- `GET /inventory/<id>` - returns one item (200), or 404
- `POST /inventory` - adds an item (201). Send JSON with `price`, optional
  `stock`, and either a `barcode` or a `product` with a `product_name`.
  Returns 400 for invalid input, or 502 if OpenFoodFacts is unreachable
- `PATCH /inventory/<id>` - updates price, stock or product details (200),
  or 400 / 404
- `DELETE /inventory/<id>` - removes an item (200), or 404
- `GET /search?barcode=...` or `GET /search?name=...` - looks a product up on
  OpenFoodFacts without changing the inventory (200), or 404 / 400 / 502

If POST receives a barcode, the product name, brand and ingredients are
fetched from OpenFoodFacts. If the barcode is not found there, the product
details you sent are used instead.

## Item format

```
{
  "id": 1,
  "status": 1,
  "barcode": "61600101",
  "price": 65.0,
  "stock": 120,
  "product": {
    "product_name": "Fresh Milk 500ml",
    "brands": "Brookside",
    "ingredients_text": "Pasteurised whole milk"
  }
}
```

## CLI menu

1. View all items
2. View one item
3. Add an item (by barcode or by hand)
4. Update price or stock
5. Delete an item
6. Find a product on OpenFoodFacts and add it to the inventory
0. Quit

To try the OpenFoodFacts lookup, add an item with the barcode `6111246721278`.