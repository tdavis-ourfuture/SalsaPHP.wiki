
##Installation

The easiest way is to use Composer. Add this to your composer.json:

```
{
    "repositories": [
        {
            "type": "vcs",
            "url": "https://github.com/tdavis-ourfuture/SalsaPHP.git"
        }
    ],
    "minimum-stability": "dev",
    "require": {
        "SalsaPHP": "master"
    }
}
```

Then install via:

```
composer.phar install
```

To use the bindings, either user Composer's autoload:

```
require_once('vendor/autoload.php');
```