|   |   |   |
|:---:|:---:|:---:|
| [Documentation home](https://github.com/wow-apps/symfony-proxybonanza/wiki/) | Commands | [Usage](https://github.com/wow-apps/symfony-proxybonanza/wiki/Usage) |
|   |   |   |


## Update proxy list from ProxyBonanza:

### Command:

```bash
./bin/console proxybonanza:update
```

### Options:

| Option | Default value | Description |
|:---:|:---:|:---:|---|
| --skip-tests | false | Skip test of every remote proxy |

```bash
./bin/console proxybonanza:update --skip-tests
```

### Preview:

[![Update command preview](http://cdn.wow-apps.pro/proxybonanza/symfony-proxybonanza_command-update.jpg)](http://cdn.wow-apps.pro/proxybonanza/symfony-proxybonanza_command-update.jpg)



## Get random proxy

### Command:

```bash
./bin/console proxybonanza:random
```

### Preview:

[![Update command preview](http://cdn.wow-apps.pro/proxybonanza/symfony-proxybonanza_command-random.jpg)](http://cdn.wow-apps.pro/proxybonanza/symfony-proxybonanza_command-random.jpg)



## Test local proxies

### Command:

```bash
./bin/console proxybonanza:test
```

### Preview:

[![Update command preview](http://cdn.wow-apps.pro/proxybonanza/symfony-proxybonanza_command-test.jpg)](http://cdn.wow-apps.pro/proxybonanza/symfony-proxybonanza_command-test.jpg)



## Show proxies list:

### Command:

```bash
./bin/console proxybonanza:list
```

### Options:

| Option | Default value | Accept values |
|:---:|:---:|:---:|---|
| --show | "all" | [all | remote | local] |

```bash
./bin/console proxybonanza:list --show=remote
```

### Preview:

[![Update command preview](http://cdn.wow-apps.pro/proxybonanza/symfony-proxybonanza_command-list.jpg)](http://cdn.wow-apps.pro/proxybonanza/symfony-proxybonanza_command-list.jpg)