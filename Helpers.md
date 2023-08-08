Django Silly Stripe provides a few helpers that you can use in your views

```python
from django_silly_stripe.helpers import (
    user_creates_new_customer,
    get_user_subscriptions,
    get_subscription_user,
    )
```

## user_creates_new_customer(user)
If the user doesn't have yet a customer attached to it, it will create this customer, and attach it to the user.
Returns user

## get_user_subscriptions(user)
If the user have one or more 'active' or 'trialing' subscriptions, it will return a QuerySet of these subscriptions,
otherwise it will return None.

## get_subscription_user(subscription)
If the subscription have a user, it will return the user, otherwise, it will return None.

## dev_log(*args)
Prints the args in the terminal just like would do 'print', but only if, in settings.py, SILLY_STRIPE['PRINT_DEV_LOGS'] == True.