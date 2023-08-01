# SPA additionnal views
If you are using the setting `SILLY_STRIPE = {'AUTO_SET': 'SPA'}`

You can access to some additonnnal views, that you still have to route in your urls.

```python
from django_silly_stripe.views import (
    get_plans,
)
```

## get_plans
- method: get
- authentincation not required
- returns a JSON list of all the prices with their attached products nested in.