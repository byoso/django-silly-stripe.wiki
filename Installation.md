## Installation

### The code

- install with pip:

`pip install stripe` (5.4.0+)

`pip install django-silly-stripe`

**settings.py**
```python
INSTALLED_APPS = [
    'django_silly_stripe',  # <-- BEFORE admin>

    # ...
]


SILLY_STRIPE = {
    # keys (should be imported from environment)
    'DSS_SECRET_KEY': 'sk_xxxxxx'
    'DSS_PUBLIC_KEY': 'pk_xxxxxx',
    'DSS_RESTRICTED_KEY': 'rk_xxxxxx',  # optionnal
    'DSS_WEBHOOK_SECRET': 'wk_xxxxxx',

    # read 'Default settings' to see more options
}

```
- In a terminal:
`./manage.py migrate`

**urls.py**
```python

urlpatterns = [
    # ...
    # note that there will be the prefix 'dss/' by default (see 'Default Settings' below)
    path('', include('django_silly_stripe.urls')),
]
```

### The admin interface

Once you have created your products (and prices) within stripe online,
go in the admin interface, and press the big green button
"Stripe: get prices & products" to populate the database with them.
