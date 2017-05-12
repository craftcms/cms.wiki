We will be launching an official Plugin Store ([#808](https://github.com/craftcms/cms/issues/808)) along with Craft 3 GA, which will serve as a directory for all Craft plugins, and a way to purchase subscription licenses for commercial ones. This page serves as a central place to answer common questions we’re getting about it.

---

### Will free plugins be allowed in the store?

Absolutely!

### Will the store allow free trials?

Yep. Just like Craft Client/Pro trials, Craft will allow any plugin in the store to be installed and used for free, as long as Craft is running from a non-public domain.

### Subscription sux! Why not allow one-time purchases?

From our perspective, one-time pricing for CMS plugins just isn’t sustainable in the long run. There will always be changes that need to be made, to keep it compatible with the platform, browsers, and other plugins, and to fix bugs and security vulnerabilities (let alone customer support). Keeping up with all of this can be tough, and time consuming, and can easily lead to burnout.

We want to give plugin developers the best chance at running a sustainable business that we can, and _in general_ we think that subscription pricing is the best model. So that’s what we’re launching with.

### What happens if a subscription lapses?

Everything will continue to work (including updates), but the Control Panel will notify users about the lapsed subscription (either in a nag alert across the top, or maybe just from the Updates utility).

### Why not just prevent access to updates when a subscription lapses?

Plugin updates will be handled by Composer, so we can’t put a stop to them. But even if we _could_, we think it’s irresponsible to ever prevent access to updates, because there’s a chance one of those updates may fix a security vulnerability, and keeping people up-to-date with the latest security fixes is much more important than making sure everyone is all paid up.

### Will there be bulk discounts?

Each plugin will get to choose its pricing tiers, with the general idea that the more licenses you have for a plugin, the cheaper it will get to use it.

We will probably let plugin developers choose the specifics, but a general format that seems to work well in the WordPress ecosystem is:

| Number of licenses | Cost  |
| ------------------ | ----- |
| 1                  | $X    |
| 2-5                | $1.5X |
| 6-25               | $2.5X |

_Examples: [WooCommerce Subscriptions](https://woocommerce.com/products/woocommerce-subscriptions/), [WooCommerce Bookings](https://woocommerce.com/products/woocommerce-bookings/), [Gravity Forms](http://www.gravityforms.com/purchase-gravity-forms/), [Restrict Content Pro](https://restrictcontentpro.com/pricing/), [Sugar Event Calendar](https://pippinsplugins.com/products/sugar-event-calendar/), [iThemes Security Pro](https://ithemes.com/security/)._