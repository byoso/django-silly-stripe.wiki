
## Use it in your app

### Django classic

In a classic template

**some_page.html**
```html
<script>
// Subscribe button (with checkout)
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
        document.location.reload();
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

The portal can also be created in a simpliest way:

**some_page.html**
```html

<form method="GET" action="{% url 'dss_portal' %}">
  <button type="submit">Go to my portal</button>
</form>

```

### Django with a SPA
Be sure Django Silly Stripe is configured for an 'SPA' and not on the default 'CLASSIC':

**settings.py**

```python
SILLY_STRIPE = {
    # ...
    'AUTO_SET': 'SPA',
    # ...
}
```

**Axios calls**

```js

// Subscribe button (with checkout)
      axios({
        method: 'post',
        url: 'dss/checkout/',
        data: {
            'priceId': priceId,
        },
        headers: {
            'Authorization': "Token " + this.$store.state.token,
        }
      }).then(response => {
        console.log(response.data);
        window.location.href = response.data.url;
      }).catch(error => {
        console.log(error);
      })


// Cancel subscription button
axios({
    method: 'put',
    url: 'dss/subscription_cancel/',
    data: {
      'subId': 'sub_xxxxxxxxxxxx',
    },
    headers: {
      'Token': 'token_xxxxxxx',
    }
}).then(response => {
    console.log(response.data);
    location.reload();
}).catch(error => {
    console.log(error);
})


// Get to the client portal
      axios({
        method: 'get',
        url: "dss/portal/",
        headers: {
          'Authorization': "Token " + this.$store.state.token,
        }
      })
      .then(response => {
        console.log(response.data);
        window.location.href = response.data.url
      })
      .catch(error => {
        console.log(error);
      })
```

