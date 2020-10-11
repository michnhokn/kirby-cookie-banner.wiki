## isFeatureAllowed()
Checks if a user allowed a feature (e.g. Google Analytics).
```php
<?php if (isFeatureAllowed('analytics')): ?>
    <!-- Global site tag (gtag.js) - Google Analytics -->
    <script async src="https://www.googletagmanager.com/gtag/js?id=UA-XXXXXXXX-X"></script>
    <script>
        window.dataLayer = window.dataLayer || [];
        function gtag(){dataLayer.push(arguments);}
        gtag('js', new Date());
        gtag('config', 'UA-XXXXXXXX-X');
    </script>
<?php endif; ?>
```

## getAllowedFeatures()
Get all allowed features or false if nothing is selected.

## clearAllowedFeatures()
Clear all allowed features.