## 🔧 Prepare your template
To include the cookie modal the `cookie-modal` snippet must be placed before the closing `</body>` tag.
```php
<?php snippet('cookie-modal', ['assets' => true]) ?>
```
If you want to include the required assets for yourself you can just place the snippet without any variables and include the assets on your own.
```php
<?php snippet('cookie-modal') ?>
```
```php
// CSS
<?= css('media/plugins/michnhokn/cookie-banner/cookie-modal.css') ?>

// JavaScript
<?= js('media/plugins/michnhokn/cookie-banner/cookie-modal.js', ['defer' => true]) ?>
```
The cookie modal works with a Promise Polyfill also in Internet Explorer (11).

I recommend  [https://github.com/taylorhakes/promise-polyfill](https://github.com/taylorhakes/promise-polyfill)

## 📝 Setup your features
Basically the Feature `Essential` is always included. Its text can be edited by changing the [language variable](https://github.com/michnhokn/kirby3-cookie-banner/wiki/02-Translate-the-modal#override-or-add-new-languages). Further features can be configured as follows in the `config.php` under `site/config/`. By default you should use language variables as value for the features. If you dont use Kirbys [multi language feature](https://getkirby.com/docs/guide/languages/introduction#enabling-the-multi-lang-feature-in-the-panel) you can just the displayed title in here.
```php
<?php
// site/config/config.php

return [
    'michnhokn.cookie-banner' => [
        'features' => [
            'analytics' => 'custom.cookie-modal.analytics',
            'mapbox' => 'custom.cookie-modal.mapbox',
            ...
        ]
    ]
];
```
[Learn more](https://getkirby.com/docs/guide/configuration) about the `config.php`.

You can also setup your features in the template:
```php
<?php snippet('cookie-modal', [
  'assets' => true,
  'features' => ['mapbox' => 'custom.cookie-modal.mapbox'],
]) ?>
```
In this way, the features can also be edited via the panel.

## 🔭 Intercept changes to the cookie settings
Each time a user confirms the cookie settings, the event `cookies:saved` is triggered on the `<body>` tag.
This event can be intercepted for example as follows:
```javascript
const $body = document.querySelector('body');
$body.addEventListener('cookies:saved', function(event) {
  console.log('Saved cookie features:', event.detail);
})

// Example output (array)
// Saved cookie features: ['essential', 'analytics', 'mapbox']
```

If you looking for a better way to load scripts right away, have a look at the PR from @prookie:
https://github.com/michnhokn/kirby3-cookie-banner/pull/11

## ☎ Calling the cookie modal
To recall the cookie modal to change settings, the modal listens for the event `cookies:update` on the `<body>` tag. For example, clicking on a button can reopen the modal:
```html
<button id="edit-cookie">Edit Cookie Settings</button>
<script>
  document.querySelector('#edit-cookie').addEventListener('click', function() {
    const event = document.createEvent('HTMLEvents');
    event.initEvent('cookies:update', true, false);
    document.querySelector('body').dispatchEvent(event);
  });
</script>
```

## 💾 How the cookies are stored
The cookie `cookie_status` is set for the cookie modal. This contains a comma separated list of the selected features. For example:
```
essential,analytics,mapbox
```