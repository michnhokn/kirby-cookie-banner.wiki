## How to translate the modal
Translating the cookie modal is implemented with Kirbys [Custom language variables](https://getkirby.com/docs/guide/languages/custom-language-variables).
Right now there are six predefined variables which are used: `title`, `text`, `essentialText`, `denyAll`, `acceptAll` and `save`. This plugin currenty provides an english and german [translation](https://github.com/michnhokn/kirby3-cookie-banner/blob/3b5f3ce906e10eabd26f1e1532f2b7becd3963a0/index.php#L11-L28) for these variables.

If you dont use Kirbys language option you can customize the cookie modal texts by changing change the following values in config.php:
```php
return [
    'michnhokn.cookie-banner.content' => [
        'title' => '🍪 Cookie Einstellungen',
        'text' => '...',
        'essentialText' => '...',
        'denyAll' => '...',
        'acceptAll' => '...',
        'save' => '...',
    ]   
];

```

## Override or add new languages
To add your own language variables or overwrite the existing ones, the [multi language feature](https://getkirby.com/docs/guide/languages/introduction#enabling-the-multi-lang-feature-in-the-panel) must be enabled.
```php
// site/config/config.php
<?php

return [
    'languages' => true,
];
```
Then it is possible to edit the [variables](https://getkirby.com/docs/guide/languages/custom-language-variables) in the corresponding language file. An example for the Spanish language:
```php
// site/languages/es.php
<?php

return [
  'code' => 'es',
  'default' => true,
  'direction' => 'ltr',
  'locale' => 'es_ES',
  'name' => 'Spanish',
  'translations' => [
    'michnhokn.cookie-banner.title' => 'Configuración de las galletas',
    'michnhokn.cookie-banner.text' => 'Utilizamos cookies para proporcionarle la mejor experiencia posible. También nos permiten analizar el comportamiento de los usuarios para mejorar constantemente el sitio web para usted.  (link: politica-de-privacidadtext: Política de privacidad)',
    'michnhokn.cookie-banner.essentialText' => 'Esencial',
    'michnhokn.cookie-banner.denyAll' => 'Rechazar todo',
    'michnhokn.cookie-banner.acceptAll' => 'Acepta todo',
    'michnhokn.cookie-banner.save' => 'Guardar la configuración',

    // custom features translation
    'custom.cookie-modal.analytics' => 'Analítica'
  ]
];
```