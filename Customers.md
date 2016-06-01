## Customers

#### Find a Customer
```php
use Artesaos\MoIPSubscriptions\Resources\Customer;

$customer = Customer::find('client-12345678910')

```

#### Get all Customers
```php
use Artesaos\MoIPSubscriptions\Resources\Customer;

$customers = Customer::all()

```

#### Creating a Customer
```php
use Artesaos\MoIPSubscriptions\Resources\Customer;

$customer = new Customer();

$customer->code = 'client-12345678910';
$customer->email = 'user@provider.com';
$customer->fullname = 'Fulano da Silva';
$customer->cpf = '12345678909';
$customer->phone_area_code = '11';
$customer->phone_number = '999999999';
$customer->birthdate_day = '11';
$customer->birthdate_month = '02';
$customer->birthdate_year = '1990';
$customer->address = [
    'street' => 'Rua Nome da Rua',
    'number' => '100',
    'complement' => 'Casa',
    'district' => 'Nome do Bairro',
    'city' => 'São Paulo',
    'state' => 'SP',
    'country' => 'BRA',
    'zipcode' => '05015010',
];
$customer->billing_info = [
    'credit_card' => [
        'holder_name' => 'Nome Completo do Cartão',
        'number' => '4111111111111111',
        'expiration_month' => '12',
        'expiration_year'  => '16',
    ]
];

$customer->save();
```

#### Updating a Customer
```php
use Artesaos\MoIPSubscriptions\Resources\Customer;

$customer = Customer::find('client-12345678910')

$customer->phone_area_code = '21';
$customer->phone_number = '888888888';

$customer->update();


```

#### Updating a Customer Credit Card Information
```php
use Artesaos\MoIPSubscriptions\Resources\Customer;

$customer = Customer::find('client-12345678910');

$customer->updateCreditCard('Ciclano Da Silva', '5555666677778884', '11', '22');
