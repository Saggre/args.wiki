***

# Option





* Full name: `\Args\UtilityArgument\Option`
* Parent class: [`\Args\UtilityArgument\Block`](./Block.md)



## Properties


### char



```php
protected string $char
```






***

### alternates



```php
protected array $alternates
```






***

### argument



```php
protected ?\Args\UtilityArgument\Argument $argument
```






***

### index



```php
protected ?int $index
```






***

## Methods


### __construct



```php
public __construct(bool $isOptional, bool $isRepeating, ?int $index, string $char, array $alternates = array()): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$isOptional` | **bool** |  |
| `$isRepeating` | **bool** |  |
| `$index` | **?int** |  |
| `$char` | **string** |  |
| `$alternates` | **array** |  |




***

### asGetoptParams



```php
public asGetoptParams(): array
```











***

### hasArgument



```php
public hasArgument(): bool
```











***

### getChar



```php
public getChar(bool $withDash = false): string
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$withDash` | **bool** |  |




***

### getAlternates



```php
public getAlternates(bool $withDashes = false): array
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$withDashes` | **bool** |  |




***

### getAllIdentifiers



```php
public getAllIdentifiers(): array
```











***

### getArgument



```php
public getArgument(): \Args\UtilityArgument\Argument|null
```











***

### setArgument



```php
public setArgument(\Args\UtilityArgument\Argument $argument): void
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$argument` | **\Args\UtilityArgument\Argument** |  |




***

### getIndex



```php
public getIndex(): int|null
```











***

### setIndex



```php
public setIndex(int|null $index): void
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$index` | **int&#124;null** |  |




***


## Inherited methods


### __construct



```php
public __construct(bool $isOptional, bool $isRepeating): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$isOptional` | **bool** |  |
| `$isRepeating` | **bool** |  |




***

### isOptional



```php
public isOptional(): bool
```











***

### setIsOptional



```php
public setIsOptional(bool $isOptional): void
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$isOptional` | **bool** |  |




***

### isRepeating



```php
public isRepeating(): bool
```











***

### setIsRepeating



```php
public setIsRepeating(bool $isRepeating): void
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$isRepeating` | **bool** |  |




***

### getParent



```php
public getParent(): \Args\UtilityArgument\Block
```











***

### setParent



```php
public setParent(\Args\UtilityArgument\Block $parent): void
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$parent` | **\Args\UtilityArgument\Block** |  |




***


***
> Automatically generated from source code comments on 2022-04-24 using [phpDocumentor](http://www.phpdoc.org/) and [saggre/phpdocumentor-markdown](https://github.com/Saggre/phpDocumentor-markdown)
