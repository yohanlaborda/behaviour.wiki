## Usage @Behaviour

To comply with the `@Behaviour` annotation rule, we must indicate in the public method the annotation with the test file.

### `@Behaviour("filePath")`

```php
<?php

declare(strict_types=1);

class Service
{
    /**
     * @Behaviour("service.feature")
     */
    public function execute(): void
    {
    }
}
```