# Django Silly Stripe

## Installation

### The code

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

### The admin interface

Once you have created your products (and prices) witin stripe online,
go in the admin interface, and press the big green button
"Stripe: get prices & products" to populate the database with them.


## Default Settings

**settings.py**
```python
# ...
SILLY_STRIPE = {
    # Basic settings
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
}

```

## Endpoints

|URL* | Method | Name | Effect |
|-|-|-|-|
| **Available Endpoints** |
| dss/checkout/ | POST | dss_checkout | Build the checkout page and redirect to it |
| dss/subscription_cancel/ | PUT | dss_subscription_cancel | End the subscription according to the setting 'SUBSCRIPTION_CANCEL' |
| dss/portal/ | GET | dss_portal | Redirects to stripe personnal portal |
| **Internal endpoints (do not use)**|
| dss/webhook/ | POST | dss_webhook | Used by stripe to communicate, you should not need it in your code directly |
| dss/initialize_dss_from_stripe | GET | initialize_dss_from_stripe | The one used in the admin interface |

*urls: 'dss/' is the default prefix, you can change it in the SILLY_STRIPE settings.

## Use it in your app

### Django classic

In a classic template
**some_page.html**
```html
<script>
// Subscribe button
    let subscribe = document.getElementById('subscribe');
    document.addEventListener('DOMContentLoaded', () => {
    subscribe.addEventListener('click', () => {
        axios({
        method: 'post',
        url: '{% url "dss_checkout" %}',
        data: {
            // the price id should be given via the context of the view,
            // not hard coded like here
            'priceId': 'price_1NT4BqCyzfytDBEqarffvBjA',
        },
        headers: {
            'X-CSRFToken': '{{ csrf_token }}',
        }
        }).then(response => {
        console.log(response.data);
        window.location.href = response.data.url;
        }).catch(error => {
        console.log(error);
        })
    });
    });


// Cancel subscription button
  let cancelSub = document.getElementById('cancel-sub');
  document.addEventListener('DOMContentLoaded', () => {
    cancelSub.addEventListener('click', () => {
      console.log('cancel sub')
      axios({
        method: 'put',
        url: '{% url "dss_subscription_cancel" %}',
        data: {
          'subId': '{{ subscription.id }}',
        },
        headers: {
          'X-CSRFToken': '{{ csrf_token }}',
        }
      }).then(response => {
        console.log(response.data);
        location.reload();
      }).catch(error => {
        console.log(error);
      })
    });
  });


// Get to the client portal
  let portal = document.getElementById('portal');
  document.addEventListener('DOMContentLoaded', () => {
    portal.addEventListener('click', () => {
      console.log('portal')
      axios({
        method: 'get',
        url: "{% url 'dss_portal' %}",
        headers: {
          'X-CSRFToken': '{{ csrf_token }}',
        }
      }).then(response => {
        console.log(response.data);
        window.location.href = response.data.url
      }).catch(error => {
        console.log(error);
      })
    });
  });
</script>

```

### Django with a SPA

Same axios call as with classic Django, but use the headers you need instead of CSRF tokens.

