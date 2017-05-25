## Use case

The main feature of the mapping library is to offer a mapping service that manage the mapping logic based on metadata and avoid the developers to have to specify the complete information to achieve the process.

To offer this feature to the library users, the mapper manage will encapsulate the logic of the system as a facade and resolve each parts to reach the result.

### Basic mapping logic

The library offer a generic mapper manager to process the mapping. This manager will receive a set of mapper, and a set of resolvers that select the metadata, mapper and factories to be used accordingly with the given arguments.

The metadatas must be injected from the [loader](./Metadata-loader).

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

#### Mapper resolver

The mapping process must be acheive by a mapper. A set of mapper can be stored by the mapper manager and by this way the one used for the process must be resolved. This process is delegate to a mapper resolver.

#### Factory resolver

When __mapToObject__ method is called, the object become an optional argument. In this case, a set of factory must be encapsulated into the mapper manager to allow the automatic instantiation of it. The factory used for this object will be resolved by the factory resolver.

```php
$manager = new GenericMapperManager();

$manager->addFactory(new MyObjectFactory());
$mappedObject = $manager->mapToObject($dto);

```

> Note
>
> Using factories can lead ambiguous resolution and should be discouraged when using generic DTO

### Linked resources

 * [Metadatas](./Metadatas)
 * [MetadataLoader](./Metadata-loader)
 * [Mapper](./Mapper)