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
<?= js('media/plugins/michnhokn/cookie-banner/cookie-modal.js', ['async' => true, 'defer' => true]) ?>
```

## 📝 Setup your features
Basically the Feature `Essential` is always included. Further features can be configured as follows in the `config.php` under `site/config/`.
```php
<?php
// site/config/config.php

return [
    'michnhokn.cookie-banner' => [
        'features' => [
            'analytics' => 'Analytics',
            'mapbox' => 'Mapbox',
            ...
        ]
    ]
];
```
[Learn more](https://getkirby.com/docs/guide/configuration) about the `config.php`.

## 🔭 Intercept changes to the cookie settings
Each time a user confirms the cookie settings, the event `cookies:saved` is triggered on the `<body>` tag.
This event can be intercepted for example as follows:
```javascript
// with umbrellajs.com

u('body').on('cookies:saved', event => {
    console.log('Saved cookie features:', event.detail);
})

// Example output (array)
// Saved cookie features: ['essential', 'analytics', 'mapbox']
```

## ☎ Calling the cookie modal
To recall the cookie modal to change settings, the modal listens for the event `cookies:update` on the `<body>` tag. For example, clicking on a button can reopen the modal:
```html
// with umbrellajs.com

<button onclick="u('body').trigger('cookies:update')">Edit cookie settings</button>
```

## 💾 How the cookies are stored
The cookie `cookie_status` is set for the cookie modal. This contains a comma separated list of the selected features. For example:
```
essential,analytics,mapbox
```