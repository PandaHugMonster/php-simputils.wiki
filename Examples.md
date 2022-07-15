# Common features

## basics
[\spaf\simputils\basic](https://github.com/PandaHugMonster/php-simputils/blob/main/src/basic.php)


Example:
```php
  PHP::init();
  pd('Proverka', 12, 45.55, ['here', 'it', 'goes'], bx(['test1', 'test2']));
  // After this point nothing will be executed (unless die was explicitly disabled)
```

Output:
```
  Proverka
  12
  45.55
  Array
  (
    [0] => here
    [1] => it
    [2] => goes
  )
  spaf\simputils\models\Box Object
  (
    [0] => test1
    [1] => test2
  )
```

To override the `pd()` with own callback:
```php
  PHP::init([
    'redefinitions' => [
      InitConfig::REDEF_PD => function (...$args) {
        $args = bx($args);
        echo "Ho Ho Ho / {$args} / Gooli Gooli Gooli";
        // Return nothing or false to dynamically disable "die" part
        return true;
      }
    ]
  ]);

  pd('test1', 'test2', 'test3', now());
  // At this point nothing will be executed, because callback is returning TRUE.
```

Output:
```
  Ho Ho Ho / ["test1","test2","test3","2022-07-04 04:31:12.510651"] / Gooli Gooli Gooli
```