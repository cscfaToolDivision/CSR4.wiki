## Use case

The mapper process the mapping from objects to DTO or from DTO to objects, based on the definition of the [metadatas](./Metadatas).

### Basic usage

The library offer a generic property access mapper that allow to acheive the process. This generic mapper implements the __TransformerResolverAwareInterface__ that can receive a TransformerResolver to process the data transformations.

```php
$manager->addMapper(new PropertyAccessMapper());
```

### Data transformation

The data transformation is acheive by the transformers, that must be loaded. The loader is encapsulated into a resolver that manage a set of ones and select one accordingly with the exected transformer.

The library offer a default resolver and a class loader, that load transformer from them classname. 

```php
$transformerResolver = new TransformerResolver();
$transformerResolver->addTransformerLoader(new ClassTransformerLoader());

$mapper = new PropertyAccessMapper();
$mapper->setTransformerResolver($transformerResolver);

$manager->addMapper($mapper);
```

### Linked resources

 * [Mapper manager](./Mapper-Manager.md)
