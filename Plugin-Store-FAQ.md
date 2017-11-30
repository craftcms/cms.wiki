Craft 3 is getting a Plugin Store! It will serve as a directory for all Craft plugins, and a way to purchase licenses for commercial ones. This page serves as a central place to answer common questions we’re getting about it.

**Note:** Nothing in here is completely set in stone. We’ll do our best to keep the FAQ updated as our plans evolve.

## Launch Plan

The Plugin Store will launch in two phases:

**Phase 1** will launch with Craft 3 RC1 on December 5, 2017. You will be able to browse, install, and update Craft plugins from it. The only thing you _won’t_ be able to do is pay for them. Developers are welcome to publish commercial plugins to the store during Phase 1, but they will be given away for free, with a note that the plugin will become commercial when Craft 3 GA launches.

**Phase 2** will launch with Craft 3 GA on April 4, 2018. It will introduce the ability to purchase commercial plugins, and start displaying nag alerts on production sites if any commercial plugins are being used without a proper license.

---

## FAQ

### Where will the store live?

- You will be able to browse, purchase, and install plugins directly within Craft’s Control Panel.
- A public catalog of plugins will be available at plugins.craftcms.com.
- Users will be able to manage their licenses, and developers will be able to manager their plugins, from id.craftcms.com.

### Will free plugins be allowed in the store?

Absolutely!

### Can plugins have different pricing tiers?

Yes, we plan on making it possible for plugins to define multiple “editions”, similar to Craft’s Personal, Client, and Pro editions. Each edition would get its own price point (including a free tier, if desired), and plugins will be able to identify which tier is currently “installed” and toggle which features are available based on that.

### Will plugin developers be able to change their prices?

Yes. If a plugin’s license price changes, it will only affect new license purchases. If a plugin’s renewal price changes, it will affect existing license owners as well.

Free plugins will not be able to become exclusively commercial, though. If a developer wants to start changing for a free plugin, they can either add a commercial _edition_ to the plugin (while keeping the free edition), or discontinue the plugin and launch a new, commercial-only plugin with a new name and new handle.

### Will the store allow free trials?

Yep. Just like Craft Client/Pro trials, Craft will allow any plugin in the store to be installed and used for free, as long as Craft is running from a non-public domain.

### How will licensing work?

When you buy a commercial plugin license, it’s yours to use forever, however access to updates will be cut off after one year, at which point you will have the opportunity to buy another year of updates for a renewal fee.

### How much will the renewal fees cost?

It’s up to the developer, but we will recommend renewal fees to be about 20% of the initial license fee. For example, a plugin that costs $50 should have a $10 renewal fee.

### Will I be able to transfer ownership of a license?

Yep. Initially licenses will be owned by whoever made the purchase, but it will be easy to transfer them to a different account (e.g. your client’s) afterwards.

### Will I be able to transfer licenses to a different site?

Yep. Each plugin license can only be used on a one Craft site at a time, but it will be easy to transfer them to new sites.

### How will plugin support work?

That’s up to plugin developers. But we expect plugin developers will choose to only offer support for licenses that are still receiving updates.

### Will plugin developers be able to gift licenses?

Yes, we plan on making this possible at launch.

### Will plugin developers still be able to sell plugins in third party marketplaces?

Yes, Craft will still allow plugins to be installed that didn’t come from the Plugin Store. If a developer wants to sell their plugin within the Plugin Store _and_ from a third party store, they will need to notify the Plugin Store about new purchases via an API, so customers don’t start receiving license verification errors.

### Will there be bundles?

Yes, eventually, but probably not for launch.

### Will there be bulk discounts?

Yes, eventually, but not until we’ve made it possible to buy licenses in bulk on craftcms.com (rather than just one-off licenses within the Control Panel).