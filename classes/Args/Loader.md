***

# Loader





* Full name: `\Args\Loader`



## Properties


### map



```php
protected \Args\UtilityArgumentString $map
```






***

### options



```php
private array $options
```






***

### operands



```php
private array $operands
```






***

## Methods


### __construct



```php
public __construct(\Args\UtilityArgumentString $map): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$map` | **\Args\UtilityArgumentString** |  |




***

### getInputElementForBlock



```php
public getInputElementForBlock(\Args\UtilityArgument\Block $block): ?\Args\Loader\InputElement
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$block` | **\Args\UtilityArgument\Block** |  |




***

### getOpt



```php
public getOpt(string $key, mixed $default = null): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **string** |  |
| `$default` | **mixed** |  |




***


***
> Automatically generated from source code comments on 2022-04-24 using [phpDocumentor](http://www.phpdoc.org/) and [saggre/phpdocumentor-markdown](https://github.com/Saggre/phpDocumentor-markdown)
