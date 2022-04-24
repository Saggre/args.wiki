***

# ArgumentsFormatter





* Full name: `\Args\Helpers\ArgumentsFormatter`




## Methods


### expandArgs

Expands arguments with equals sign in to their own arguments.

```php
public static expandArgs(array $args): array
```



* This method is **static**.




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$args` | **array** |  |




***

### normalizeArgs

Replaces longhand arguments with their shorthand equivalents.

```php
public static normalizeArgs(array $args, \Args\UtilityArgumentString $map): array
```



* This method is **static**.




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$args` | **array** |  |
| `$map` | **\Args\UtilityArgumentString** |  |




***

### reduceArgs



```php
public static reduceArgs(array $args): array
```



* This method is **static**.




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$args` | **array** |  |




***

### getLastOptionIndex

Get index of the last option argument.

```php
public static getLastOptionIndex(array $args): int|null
```



* This method is **static**.




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$args` | **array** |  |


**Return Value:**

Index of the last option argument or null if none found.



***

### mapOptions



```php
public static mapOptions(array $options): \Args\Loader\InputOption[]
```



* This method is **static**.




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$options` | **array** |  |




***

### mapOperands



```php
public static mapOperands(array $operands, int $offset): \Args\Loader\InputOperand[]
```



* This method is **static**.




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$operands` | **array** |  |
| `$offset` | **int** |  |




***


***
> Automatically generated from source code comments on 2022-04-24 using [phpDocumentor](http://www.phpdoc.org/) and [saggre/phpdocumentor-markdown](https://github.com/Saggre/phpDocumentor-markdown)
