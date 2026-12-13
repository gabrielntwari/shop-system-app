# GNT shop management

A Django application for following stock, purchases, orders, customer credit and expenses through to reporting.

## Explore the application

- [Inventory](inventory) and [purchasing](purchase) track products and incoming stock.
- [Orders](orders), [pro forma documents](proforma) and [credit](credit) cover customer transactions.
- [Expenses](expenses) and [reports](reports) support financial review.
- [Customer portal setup](CUSTOMER_PORTAL_SETUP.md) describes the customer-facing workflow.

## Local development

Use a virtual environment with a Python version supported by the pinned Django release. Set a local `DJANGO_SECRET_KEY` and ensure any `DATABASE_URL` points to a disposable development database. The settings otherwise default to SQLite.

```bash
python -m pip install -r requirements.txt
python manage.py check
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Open [localhost:8000](http://localhost:8000). Test with fictional customers and orders.

## Before deployment

Review [Django settings](config/settings.py), set a unique production secret, disable debug mode and restrict hosts and trusted origins to the deployment domains. Run `python manage.py check --deploy` against production settings. Test account permissions, backups and restores before entering customer data.
