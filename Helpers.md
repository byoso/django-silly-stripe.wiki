Django Silly Stripe provides 2 helpers that you can use in your views

```python
from django_silly_stripe import (
    user_creates_new_customer,
    get_user_subscriptions,
    )
```

## user_creates_new_customer(user)
If the user doesn't have yet a customer attached to it, it will create this customer, and attach it to the user.
Returns user

## get_user_subscriptions(user)
If the user have one or more 'active' or 'trialing' subscriptions, it will return a QuerySet of these subscriptions,
otherwise it will return None.