## Use case

The main feature of the mapping library is to offer a mapping service that manage the mapping logic based on metadata and avoid the developers to have to specify the complete information to achieve the process.

### Basic loading logic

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

### Linked resources

 * [Metadatas](https://github.com/cscfaToolDivision/CSR4/wiki/Metadatas)
 * [MetadataLoader](https://github.com/cscfaToolDivision/CSR4/wiki/Metadata-loader)