[Craft 3 Beta 20](https://github.com/craftcms/cms/blob/develop/CHANGELOG-v3.md#300-beta20---2017-07-07-critical) introduced some breaking changes for existing Craft 3 sites. This guide covers all the breaking changes, in 3 parts:

- [For Sites](#for-sites)
- [Fo Plugins](#for-plugins)
- [For Plugins with Multi-Word Handles](#for-plugins-with-multi-word-handles)

## For Sites

If you have any existing Craft 3 projects, here’s what you need to do to get them on Beta 20+:

1. Make sure that all of your plugins have been updated for Beta 20 compatibility.
2. Go to your terminal and update the Plugin Installer package:

        composer update craftcms/plugin-installer

3. Then update everything else:

        composer update

4. If you have any plugins that were manually installed in your `plugins/` folder, you will need to [reinstall those with Composer](https://github.com/craftcms/docs/blob/master/en/plugin-intro.md#loading-your-plugin-into-a-craft-project).
5. Go to your `config/` folder and make sure that all of your plugin config files are formatted in `kebab-case` to match the new plugin handles (e.g. `elementapi.php` will need to be renamed to `element-api.php`).
6. If you have a post-deploy hook set up with your deployment service that points to the `update/run-pending-migrations` action, update that to point to the new `app/migrate` action (e.g. https://example.com/actions/app/migrate).

## For Plugins

All plugins should make the following changes:

1. Have your plugin require Beta 20+ from `composer.json`:

    ```json
    "require": {
      "craftcms/cms": "^3.0.0-beta.20"
    }
    ```

2. If your plugin defines a template variable, you will need to replace the `defineTemplateComponent()` method in its primary Plugin class with this code:

    ```php
    // Put these at the top of the file:
    use craft\web\twig\variables\CraftVariable;
    use yii\base\Event;

    // ...

    // Put this within your init() method:
    Event::on(CraftVariable::class, CraftVariable::EVENT_INIT, function(Event $event) {
        /** @var CraftVariable $variable */
        $variable = $event->sender;
        $variable->set('componentName', YourVariableClass::class);
    });
    ```

    (Replace `componentName` with whatever you want your variable’s name to be off of the `craft` object. For backwards-compatibility, you might want to go with your old `camelCased` plugin handle.)

3. Make sure your plugin’s changelog is up-to-date (and follows the [guidelines](https://github.com/craftcms/docs/blob/master/en/changelogs-and-updates.md)), and double-check that your plugin’s `changelogUrl` is set correctly. Beta 20 added support for installing plugin updates right from the Control Panel, but it relies on your changelog to know what updates are available.

4. Set the `developerEmail` on your plugin, so Craft knows where to direct the “Send for help” link if one of your plugin’s migrations ever fails. You can do that in the following ways:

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

5. Update your plugin’s README to note that it requires Craft 3 Beta 20+, and if it provides manual installation instructions (via the `plugins/` folder), that can be removed now, since Beta 20+ requires that all plugins be installed with Composer.

6. Finally, be sure to check the Beta 20 [changelog](https://github.com/craftcms/cms/blob/develop/CHANGELOG-v3.md#300-beta20---2017-07-07-critical), as there are a number of removed classes/methods. For the most part they are just meant for internal use, so most plugins shouldn’t be affected, but it’s worth checking anyway.

## For Plugins with Multi-Word Handles

Beta 20 requires plugin handles to be `kebab-cased` rather than `camelCased`. If your plugin handle has multiple “words”, follow these steps:

1. Fix its handle in `composer.json`:

    ```json
    "extra": {
      "handle": "element-api"
    }
    ```

2. If your plugin has any `Craft::t()` calls in its PHP code, or `|t` filters in its templates, those will need to be updated so that their first argument (the message category) matches the new plugin handle:

    ```php
    Craft::t('element-api', 'Some message');
    ```
    ```twig
    {{ "Some message"|t('element-api') }}
    ```
3. If your plugin provides any translations, those files will need to be renamed to match the new plugin handle (e.g. `src/translations/en/element-api.php`).
