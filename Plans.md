### Plans

#### Finding a Plan
```php
use Artesaos\MoIPSubscriptions\Resources\Plan;

$plan = Plan::find('plan101');
```

#### Getting All Plans
```php
use Artesaos\MoIPSubscriptions\Resources\Plan;

$plans = Plan::all();
```

#### Creating a Plan

```php
use Artesaos\MoIPSubscriptions\Resources\Plan;

$plan = new Plan();

$plan->code = 'plan101';
$plan->name = 'Plano Especial';
$plan->description = 'Descrição do Plano Especial';
$plan->amount = 990; 
$plan->setup_fee = 500; 
$plan->max_qty = 1;
$plan->interval = [
    'length' => 1,
    'unit' => 'MONTH'
];
$plan->billing_cycles = 12;
$plan->trial = [
    'days' => 30,
    'enabled' => true,
    'hold_setup_fee' => true,
];
$plan->payment_method = 'CREDIT_CARD';

$plan->save();
```

#### Activating a Plan
```php
use Artesaos\MoIPSubscriptions\Resources\Plan;

$plan = Plan::find('plan101');
$plan->activate();
```

#### Inactivating a Plan
```php
use Artesaos\MoIPSubscriptions\Resources\Plan;

$plan = Plan::find('plan101');
$plan->inactivate();
```

#### Changing a Plan
```php
use Artesaos\MoIPSubscriptions\Resources\Plan;

$plan = Plan::find('plan101');

$plan->description = 'Nova Descrição do Plano Especial';

$plan->update();
```
