# Django Silly Stripe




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

