# Welcome to the CSR4 wiki!

This library offer a mapping system to map a DTO properties to an object, or objects to DTO.

### Basic usage

```php
$resolverFactory = new ResolverFactory();
$optionValidator = new ObjectOptionValidator(new PropertyOptionValidator());
$parser = new PhpMetadataParser($resolverFactory, $optionValidator);

$loader = new MetadataLoader();
$loader->addParser($parser);

$loader->load(
    [
        [
            'dto' => CSR3GenericDTO::class,
            'class' => 'array',
            'mapper' => PropertyAccessMapper::class,
            'properties' => [
                [
                    'property' => 'prop1',
                    'target' => 'prop1',
                    'group' => ['group1']
                ],
                [
                    'property' => 'prop2',
                    'target' => 'prop2',
                    'group' => ['group2']
                ]
            ]
        ]
    ]
);

$manager = new GenericMapperManager();

$manager->addMapper(new PropertyAccessMapper());
$manager->setMetadataResolver(new GenericMetadataResolver());
$manager->setMapperResolver(new GenericMapperResolver());
$manager->setFactoryResolver(new GenericFactoryResolver());
$manager->setMetadatas($loader->getMetadata());

$dto = new CSR3GenericDTO();
$dto['prop1'] = 'val1';
$dto['prop2'] = 'val2';

$mappedObject = $manager->mapToObject($dto, []);

var_dump($mappedObject);
// array(2) {
//   ["prop1"]=>
//   string(4) "val1"
//   ["prop2"]=>
//   string(4) "val2"
// }

$manager->mapToDto($dto, $mappedObject);
```

### Linked resources

 * [Metadatas](./Metadatas)
 * [Metadata loader](./Metadata-loader)
 * [Mapper](./Mapper)
 * [Mapper manager](./Mapper-Manager)
