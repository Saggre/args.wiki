***

# UtilityArgumentString





* Full name: `\Args\UtilityArgumentString`



## Properties


### argumentString



```php
private string $argumentString
```






***

### blocks



```php
private array $blocks
```






***

## Methods


### __construct



```php
public __construct(string $argumentString): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$argumentString` | **string** |  |




***

### findOptionByKey



```php
public findOptionByKey(string $key): \Args\UtilityArgument\Option|null
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **string** |  |




***

### findOptionByArgumentName



```php
public findOptionByArgumentName(string $name): \Args\UtilityArgument\Option|null
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** | Argument name. |




***

### findOperandByName



```php
public findOperandByName(string $name): \Args\UtilityArgument\Option|null
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** | Operand name. |




***

### getOptions



```php
public getOptions(): \Args\UtilityArgument\Option[]
```











***

### explodeStringBlocks

Parse argument string into blocks.

```php
public static explodeStringBlocks(string $argumentString): array
```



* This method is **static**.




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$argumentString` | **string** |  |




***

### sanitizeArgumentString

Sanitize the argument string.

```php
public static sanitizeArgumentString(string $argumentString): string
```



* This method is **static**.




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$argumentString` | **string** |  |




***

### reduceStringBlock



```php
protected static reduceStringBlock(string $stringBlock): array
```



* This method is **static**.




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$stringBlock` | **string** |  |




***

### parseStringBlock



```php
public static parseStringBlock(string $stringBlock, ?int $index = null): \Args\UtilityArgument\Block
```



* This method is **static**.




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$stringBlock` | **string** |  |
| `$index` | **?int** |  |




***

### getArgumentString



```php
public getArgumentString(): string
```











***


***
> Automatically generated from source code comments on 2022-04-24 using [phpDocumentor](http://www.phpdoc.org/) and [saggre/phpdocumentor-markdown](https://github.com/Saggre/phpDocumentor-markdown)
