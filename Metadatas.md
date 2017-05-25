## Use case

Mapping a DTO to an object aim to allow a mapping from properties that not are named as the target property or to an object that not already exist in the runtime context. It's also possible to map data with an unconformity state regarding the receiver object validity.

In this feature context the CSR4 metadatas allow to specify a large set of configuration regarding the mapping flow to perform. This metadata system is needed to perform the right matching between DTO and mapped object regardless to the user but accordingly between the classes or instances of the given elements and the metadata specifications.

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
            'factory' => YourFactory::class,
            'properties' => [
                [
                    'property' => 'prop1',
                    'target' => 'prop1',
                    'transformer' => 'trim',
                    'group' => ['group1']
                ],
            ]
        ]
    ]
);

$loader->getMetadatas();
```

___The resolver factory and option validator :___

These objects are in charge of validate the objects and object properties metadata structure. They are needed by the PhpMetadataParser.

___The PHP metadata parser :___

The php metadata parser is the default metadata parser of the library. It is able to parse a given array to transform it into metadata objects, usable by the other pieces of the system.

Each parser is able to guess it's support capability for the given metadata format.

___The Metadata Loader :___

The metadata loader is a container of multiple parsers. When the load method is called, the loader ask each parser for support and use the one that is more obvious to parse the given elements.

[Learn more about MetadataLoader.](https://github.com/cscfaToolDivision/CSR4/wiki/Metadata-loader)

### The PHP metadata format

The more basic usage of the metadata loading is to use native php array to load metadata. the loader accept an array of object metadata as input. Each object metadata will contain a set of properties mapping.

In the given example, the complete structure is exposed.

```php
// ObjectMetadata level
[
    'dto' => <string>,        // A scalar string value. This element is required
    'class' => <string>,      // A scalar string value. This element is required
    'mapper' => <string>,     // A scalar string value. This element is optional
    'factory' => <string>,    // A scalar string value. This element is optional
    'properties' => <array>   // An array of properties level. This element is optional
];

// PropertyMetadata level
[
    'property' => <string>,     // A scalar string value. This element is required
    'target' => <string>,       // A scalar string value. This element is required
    'transformer' => <string>,  // A scalar string value. This element is optional
    'group' => <array>,         // An array of scalar string. This element is optional
];
```

___ObjectMetadata level :___
 * __dto :__ define the dto class to select the current metadata when mapping. It used jointly with the class element.
 * __class :__ define the object class to select the current metadata when mapping. It used jointly with the dto element.
 * __mapper :__ define the mapper class to use for complete the mapping. When define, the mappers will consider that they are dedicated when theyr class match the given one.
 * __factory :__ define the factory to use when no objet are provided to complete the mapping. As the apper element, the factories will consider that they are dedicated if them class match the given one.
 * __properties :__ define the properties to map to.

___PropertyMetadata level :___
 * __property :__ define the DTO property name to use during the mapping process. It's used jointly with the target element.
 * __target :__ define the object proeprty name to use during the mapping process. It's used jointly with the property element.
 * __transformer :__ define the transformer name to use during the mapping process to transform the data.
 * __group :__ define a set of group for the property. This set is used to ignore the mapping of the property when this set does not match the set of group specify during the mapping process. 

### Linked resources

 * [MetadataLoader](https://github.com/cscfaToolDivision/CSR4/wiki/Metadata-loader)