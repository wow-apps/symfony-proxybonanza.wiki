|   |   |   |
|:---:|:---:|:---:|
| [Installation](https://github.com/wow-apps/symfony-proxybonanza/wiki/) | [Commands](https://github.com/wow-apps/symfony-proxybonanza/wiki/Commands) | Usage |
|   |   |   |

## Init service

You can initialize ProxyBonanza service to your class via services.yml as argument `wowapps.proxybonanza` or get container:

```php
use WowApps\ProxyBonanzaBundle\Service\ProxyBonanza;

class YourClass
{
    /** @var ProxyBonanza $proxyBonanza */
    $proxyBonanza = $this->getContainer()->get('wowapps.proxybonanza');
}
```