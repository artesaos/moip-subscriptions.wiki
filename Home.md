### Install

```
composer require artesaos/moip-subscriptions
```

### Configuration

After installing it as a dependency, all you need to do in order to start using is just configure your credentials:

The last 

```php

use Artesaos\MoIPSubscriptions\MoIPSubscriptions;

$token = '0011001100110011001100110011';
$key = '10101010101010101010010101010101010';
$production = false;

// 
MoIPSubscriptions::setCredentials($token, $key, $production);
```

### Basic Usage / Handling Errors:

Each Resource on this package can be used almost the same way, if there are any custom methods, those are going to be covered on it's own documentation page.


```php

// let's use Plan as example:

use Artesaos\MoIPSubscriptions\Resources\Plan;

$plan = Plan::find('plan123');

// notice i'm using a negative value
$plan->amount = -2200;

$plan->save();

if (!$plan->hasErrors()) {
    foreach($plan->getErrors()->all() as $error) {
        echo $error;
    }
}
// O valor deve ter apenas números - MA14
```