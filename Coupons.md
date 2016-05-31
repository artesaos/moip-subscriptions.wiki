## Coupons

#### Getting all Coupons

```php
use Artesaos\MoIPSubscriptions\Resources\Coupon;

$coupons = Coupon::all();
```

#### Finding a Coupon

```php
use Artesaos\MoIPSubscriptions\Resources\Coupon;

$coupon = Coupon::find('coupon-123');
```

#### Creating a Coupon
```php
use Artesaos\MoIPSubscriptions\Resources\Coupon;

$coupon = new Coupon();

$coupon->code = 'coupon-123';
$coupon->name = 'My Coupon Name';
$coupon->description = 'My Coupon Description';
$coupon->discount = [
    'value' => '1000',
    'type' => 'percent',
];
$coupon->status = 'active';
$coupon->duration = [
    'type' => 'repeating',
    'occurrences' => 12
];
$coupon->max_redemptions = 1000;
$coupon->expiration_date = [
    'year' => '2016',
    'month' => '12',
    'day' => '31',
];

$coupon->save();
```

#### Updating a Coupon

```php
use Artesaos\MoIPSubscriptions\Resources\Coupon;

$coupon = Coupon::find('coupon-123');

$coupon->description = 'New Description';

$coupon->update();
```

#### Activate a Coupon

```php
use Artesaos\MoIPSubscriptions\Resources\Coupon;

$coupon = Coupon::find('coupon-123');

$coupon->activate();
```

#### Inactivate a Coupon

```php
use Artesaos\MoIPSubscriptions\Resources\Coupon;

$coupon = Coupon::find('coupon-123');

$coupon->inactivate();
```