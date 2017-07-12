[Craft 3 Beta 20](https://github.com/craftcms/cms/blob/develop/CHANGELOG-v3.md#300-beta20---2017-07-07-critical) introduced some breaking changes for existing Craft 3 sites. This guide covers all the breaking changes, in 3 parts:

- [For Sites](#for-sites)
- [For Plugins with Multi-Word Handles](#for-plugins-with-multi-word-handles)
- [For All Plugins](#for-all-plugins)

## For Sites

If you have any existing Craft 3 projects, here’s what you need to do to get them on Beta 20+:

1. If you have any plugins installed that have multiple “words” in their handle (e.g. `elementApi`), make sure that they have been updated for Beta 20 compatibility.
2. Go to your terminal and update the Plugin Installer package:

        composer update craftcms/plugin-installer

3. Then update everything else:

        composer update

4. If you have any plugins that were manually installed in your `plugins/` folder, you will need to [reinstall those with Composer](https://github.com/craftcms/docs/blob/master/en/plugin-intro.md#loading-your-plugin-into-a-craft-project).
5. Go to your `config/` folder and make sure that all of your plugin config files are formatted in `kebab-case` to match the new plugin handles (e.g. `elementapi.php` will need to be renamed to `element-api.php`).
6. If you have a post-deploy hook set up with your deployment service that points to the `update/run-pending-migrations` action, update that to point to the new `app/migrate` action (e.g. https://example.com/actions/app/migrate).

## For Plugins with Multi-Word Handles

Most plugin-facing breaking changes in Beta 20 only affect plugins with multiple “words” in their handles (e.g. `contactForm` or `elementApi`), as Beta 20 requires plugin handles to be `kebab-cased` rather than `camelCased`. If your plugin just uses a single-word handle (e.g. `anchors` or `mailgun`), you can [skip ahead](#for-all-plugins). Otherwise follow these steps:

1. Fix its handle in `composer.json`:

    ```json
    "extra": {
      "handle": "element-api"
    }
    ```

2. Have your plugin require Beta 20+ from `composer.json` as well:

    ```json
    "require": {
      "craftcms/cms": "^3.0.0-beta.20"
    },
    ```

3. If your plugin has any `Craft::t()` calls in its PHP code, or `|t` filters in its templates, those will need to be updated so that their first argument 5. (the message category) matches the new plugin handle:

    ```php
    Craft::t('element-api', 'Some message');
    ```
    ```twig
    {{ "Some message"|t('element-api') }}
    ```
4. If your plugin provides any translations, those files will need to be renamed to match the new plugin handle (e.g. `src/translations/en/element-api.php`).

5. If your plugin defines a template variable, you will need to replace the `defineTemplateComponent()` method in its primary Plugin class with this code:

    ```php
    // Put these at the top of the file:
    use craft\events\DefineComponentsEvent;
    use craft\web\twig\variables\CraftVariable;
    use yii\base\Event;

    // ...

    // Put this within your init() method:
    Event::on(CraftVariable::class, CraftVariable::EVENT_DEFINE_COMPONENTS, function(DefineComponentsEvent $event) {
        $event->components['componentName'] = YourVariableClass::class;
    });
    ```

    (Replace `componentName` with whatever you want your variable’s name to be off of the `craft` object. For backwards-compatibility, you might want to go with your old `camelCased` plugin handle.)

6. Don’t forget to update your plugin’s README to note that it requires Craft 3 Beta 20+, and if it provides manual installation instructions (via the `plugins/` folder), that can be removed now, since Beta 20+ requires that all plugins be installed with Composer.

## For All Plugins

Beta 20 added support for installing plugin updates right from the Control Panel. But it relies on you keeping your [changelog](https://github.com/craftcms/docs/blob/master/en/changelogs-and-updates.md) updated. So now’s a good time to make sure you’ve been doing that, and also make sure your plugin’s `changelogUrl` property is getting set to the correct URL (either from `extra.changelogUrl` in `composer.json`, or a public `$changelogUrl` property in your primary Plugin class).

Beta 20 also makes it possible for users to get in touch with plugin developers directly in the event that an update fails. If you want to allow this, just set the new `developerEmail` property on your plugin, in one of the following ways:

- `support.email` in `composer.json` (recommended)

  ```json
  "support": {
    "email": "you@example.com"
  }
  ```

- `extra.developerEmail` in `composer.json`

  ```json
  "extra": {
    "developerEmail": "you@example.com"
  }
  ```

- The `$developerEmail` property in your primary Plugin class

  ```php
  public $developerEmail = 'you@example.com';
  ```

Finally, be sure to check the Beta 20 [changelog](https://github.com/craftcms/cms/blob/develop/CHANGELOG-v3.md#300-beta20---2017-07-07-critical), as there are a number of removed classes/methods. For the most part they are just meant for internal use, so most plugins shouldn’t be affected, but it’s worth checking anyway.