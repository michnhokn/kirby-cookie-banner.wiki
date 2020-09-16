## isFeatureAllowed()
Checks if a user allowed given feature.
```php
<?php if (isFeatureAllowed('analytics')): ?>
    <h1>Analytics allowed</h1>
<?php endif; ?>
```

## getAllowedFeatures()
Get all allowed features or false if nothing is selected.

## clearAllowedFeatures()
Clear all allowed features.