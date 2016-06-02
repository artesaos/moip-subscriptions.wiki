## Cupons de Desconto

Cupons de desconto são uma forma de oferecer promoções ou condições especiais a um cliente.


#### Criando um Cupon
```php
use Artesaos\MoIPSubscriptions\Resources\Coupon;

// Nova instancia da classe Coupon
$coupon = new Coupon();

// O código do cupon
$coupon->code = 'LARAVEL50';

// Nome do Cupon
$coupon->name = 'Laravel Brasil - 50% de Desconto';

// Descrição
$coupon->description = 'Desconto de 50% para os artesãos';

// Configuração do desconto
$coupon->discount = [
    // Desconto de 50% == 5000
    'value' => '5000',
    // Marca o tipo do desconto
    'type' => 'percent',
];

// Marca o cupon como ativo (se omitido gera um aviso, mas active é o padrão)
$coupon->status = 'active';

// Qual limite de uso do cupon?
$coupon->duration = [
    // no exemplo estamos dizendo que o cupon pode ser usado 2 vezes por pelo usuário
    // @todo confirmar os modelos na API oficial
    'type' => 'repeating',
    'occurrences' => 2
];

// E que o cupon não será mais válido após ser usado 1000 vezes (de maneira geral)
$coupon->max_redemptions = 1000;

// Marca a data final para uso do cupon
$coupon->expiration_date = [
    'year' => '2016',
    'month' => '12',
    'day' => '31',
];

// salvamos o cupon :D
$coupon->save();
```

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