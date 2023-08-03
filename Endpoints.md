
## Endpoints

**Available Endpoints**
|URL* | Method | data | Name | Effect |
|-|-|-|-|-|
| dss/checkout/ | POST | priceId | dss_checkout | Build the checkout page and redirect to it |
| dss/subscription_cancel/ | PUT | subId | dss_subscription_cancel | End the subscription according to the setting 'SUBSCRIPTION_CANCEL' |
| dss/portal/ | GET | - | dss_portal | Redirects to stripe personnal portal |

**Internal endpoints (just for information, you should not use them directly)**

|URL* | Method | Name | Effect |
|-|-|-|-|
| dss/webhook/ | POST | dss_webhook | Used by stripe to communicate, you should not need it in your code directly |
| dss/initialize_dss_from_stripe | GET | initialize_dss_from_stripe | The one used in the admin interface |

*urls: 'dss/' is the default prefix, you can change it in the SILLY_STRIPE settings.
