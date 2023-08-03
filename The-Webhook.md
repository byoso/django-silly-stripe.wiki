Before going further, be sure you defined an url for the webhook in stripe online, and set the webhook key in settings.SILLY_STRIPE (in your 'settings.py').

Django Silly Stripe provides a webhook that is enough for simple subsciptions, it handles only 2 stripe events: "customer.subscription.updated" and "customer.subscription.deleted".

Stripe needs a webhook to handle the events that stripe communicates to your app. As you will probably want to do something in reaction to stripe's incoming datas, you will have 2 options.

## Option 1: keep using the provided webhook, and catch the signals on database changes to do your stuff (easiest for simple needs)

Django Silly Stripe's webhook only write datas in the Subscription model, so you can do like following. In this simple example, the 'User' model have a 'is_subscriber' attribute.

**signal catch example in any models.py or urls.py file**
```python
from django.db.models.signals import post_save, post_delete

from django_silly_stripe.models import Subscription
from django_silly_stripe.helpers import (
    get_subscription_user,
    get_user_subscriptions,
)

# signal on subscription change
def on_subscription_change(sender, instance, **kwargs):
    subscription = instance
    user = get_subscription_user(subscription)
    if get_user_subscriptions(user):
        user.is_subscriber = True
    else:
        user.is_subscriber = False
    user.save()

post_save.connect(on_subscription_change, sender=Subscription)
post_delete.connect(on_subscription_change, sender=Subscription)

```

## Option 2: create and use your own webhook (best choice if you need something more refined)

For that you need first to close the provided webhook within the settings:

**settings.py**
```python
SILLY_STRIPE = {
    # ...
    'USE_WEBHOOK': False,
}

```

**views.py (example)**
```python
import json

import stripe
from django.http import JsonResponse
from django.views.decorators.csrf import csrf_exempt

from django_silly_stripe.models import Subscription


@csrf_exempt
def webhook(request):
    if request.method != 'POST':
        return JsonResponse({"message": "Method not allowed"}, status=405)
    stripe_payload = request.body

    try:
        event = stripe.Event.construct_from(
            json.loads(stripe_payload), stripe.api_key
        )
    except ValueError:
        # Invalid payload
        return JsonResponse({"message": "Invalid payload"}, status=400)

    # Handle the event
    match event.type:
        case "customer.subscription.updated":
            sub_id = event.data.object.id
            if not Subscription.objects.filter(id=sub_id).exists():
                sub = Subscription(
                    id=sub_id,
                    customer=Customer.objects.get(id=event.data.object.customer),
                    product=Product.objects.get(id=event.data.object.plan.product),
                    status=event.data.object.status,
                    start_time=event.data.object.current_period_start,
                    end_time=event.data.object.current_period_end,
                    cancel_at_period_end=event.data.object.cancel_at_period_end,
                )
                sub.save()
                # and do more things...
            else:
                sub = Subscription.objects.get(id=sub_id)
                sub.status = event.data.object.status
                sub.start_time = event.data.object.current_period_start
                sub.end_time = event.data.object.current_period_end
                sub.cancel_at_period_end = event.data.object.cancel_at_period_end
                sub.save()
                # and do more things...

        case "customer.subscription.deleted":
            sub_id = event.data.object.id
            if Subscription.objects.filter(id=sub_id).exists():
                sub = Subscription.objects.get(id=sub_id)
                sub.delete()
                # and do more things...

        case _:
            # print('Unhandled event type {}'.format(event.type))
            pass

    return JsonResponse({"message": "event handeled"}, status=200)
```
Add as many cases as you want, do not forget to route the webhook to an url in your **urls.py** according to the url you gave to stripe on their web interface.