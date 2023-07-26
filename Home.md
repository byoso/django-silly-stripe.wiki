# Django Silly Stripe

## Installation

### In the code

`pip install django-silly-stripe`

`./manage.py migrate`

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
}

```

**urls.py**
```python

urlpatterns = [
    # ...
    path('', include('django_silly_stripe.urls')),  # note that there will be the prefix 'dss/' by default (see 'Default Settings' below)
]
```

### In the admin interface

Once you have created your products (and prices) witin stripe online,
go in the admin interface, and press the big green button
"Stripe: get prices & products" to populate the database with them.


## Default Settings

**settings.py**
```python
# ...
SILLY_STRIPE = {
    # keys (should be imported from environment)
    'DSS_SECRET_KEY': 'sk_xxxxxx'
    'DSS_PUBLIC_KEY': 'pk_xxxxxx',
    'DSS_RESTRICTED_KEY': 'rk_xxxxxx',  # optionnal
    'DSS_WEBHOOK_SECRET': 'wk_xxxxxx',
    'DSS_PREFIX': 'dss/',
    'USE_CHECKOUT': True,
    'SUCCESS_URL': None,  # used after checkout success
    'CANCEL_URL': None,  # used after checkout cancel
    'SUBSCRIPTION_CANCEL': 'PERIOD',  # 'PERIOD' or 'NOW' (beware with 'NOW': no refund)
    'SUBSCRIBE_ONLY_ONCE': True,
}

```

## Endpoints

|URL | Method | Effect |
|-|-|-|
| dss/checkout/ | POST | Build the checkout page and redirect to it |
| dss/webhook/ | POST | Used by stripe to communicate, you should not need it in your code directly |
| dss/subscription_cancel/ | PUT | End the subscription according to the setting 'SUBSCRIPTION_CANCEL' |
