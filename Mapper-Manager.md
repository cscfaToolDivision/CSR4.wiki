## Use case

The main feature of the mapping library is to offer a mapping service that manage the mapping logic based on metadata and avoid the developers to have to specify the complete information to achieve the process.

To offer this feature to the library users, the mapper manage will encapsulate the logic of the system as a facade and resolve each parts to reach the result.

### Basic mapping logic

The library offer a generic mapper manager to process the mapping. This manager will receive a set of mapper, and a set of resolvers that select the metadata, mapper and factories to be used accordingly with the given arguments.

```php
$loader = new MetadataLoader();

// ...

$manager = new GenericMapperManager();

$manager->addMapper(new PropertyAccessMapper());
$manager->setMetadataResolver(new GenericMetadataResolver());
$manager->setMapperResolver(new GenericMapperResolver());
$manager->setFactoryResolver(new GenericFactoryResolver());
$manager->setMetadatas($loader->getMetadata());

$dto = new CSR3GenericDTO();

$mappedObject = $manager->mapToObject($dto, []);
$mappedObject = $manager->mapToDto([], $dto);
```

### The resolvers action

#### Metadata resolver

When the mapping process is engaged, the metadata must be resolved, accordingly to the given arguments to define the properties and data transformers to apply.

> Note
>
> By using specific DTO and receiver objects, the metadata resolvers will be more accurate than using generics one

### Linked resources

 * [Metadatas](https://github.com/cscfaToolDivision/CSR4/wiki/Metadatas)
 * [MetadataLoader](https://github.com/cscfaToolDivision/CSR4/wiki/Metadata-loader)