
## Default Settings

**settings.py**
```python
# ...
SILLY_STRIPE = {
    # Basic settings
    'AUTO_SET': 'CLASSIC',  # 'CLASSIC' or 'SPA', choose 'SPA' if you're using Django Rest Framework
    'DSS_SECRET_KEY': 'sk_xxxxxx',
    'DSS_PUBLIC_KEY': 'pk_xxxxxx',
    'DSS_RESTRICTED_KEY': 'rk_xxxxxx',  # optionnal
    'DSS_WEBHOOK_SECRET': 'wk_xxxxxx',
    'DSS_PREFIX': 'dss/',
    # Endpoints
    'USE_CHECKOUT': True,
    'USE_SUBSCRIPTIONS_CANCEL': True,
    'USE_WEBHOOK': True,
    'USE_PORTAL': True,
    # Checkout settings
    'SUCCESS_URL': 'https://example.com/checkout_success',
    'CANCEL_URL': 'https://example.com/checkout_cancel',
    # Subscriptions settings
    'SUBSCRIPTION_CANCEL': 'PERIOD',  # 'PERIOD' or 'NOW' (beware with 'NOW': no refund)
    'SUBSCRIBE_ONLY_ONCE': True,
    # Portal settings
    'PORTAL_BACK_URL': 'https://example.com/back_from_portal',
    # Misc
    'PRINT_DEV_LOGS': False,  # set to True to have some datas in console
}

```