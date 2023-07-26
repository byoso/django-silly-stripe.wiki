# Overriding the admin

As Django Silly Stripe already needs to override the admin, if you need to, you can find the template used by DSS 
[here](https://github.com/byoso/django-silly-stripe/blob/master/django_silly_stripe/templates/admin/base.html)

or you can just include the DSS initialization button in your own overriden template with this simple code:

**your_template.html**
```html

    {% if user.is_active and user.is_staff %}
      <a href="{% url 'initialize_dss_from_stripe' %}">
        Stripe: get prices & products
      </a>
    {% endif %}

```