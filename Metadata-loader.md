## Use case

The goal of the metadata loader is to perform the parsing from any metadata definition format to an unified metadata object.

A second target for the loader is to improve as possible the loading performance. To achieve this, the object is able to cache the result and avoid to parse the same elements each times.

### Basic loading logic

The loader will store a set of parser and will ask them for support capacity when loading. The parsed result will be encapsulated by the loader to be merged when requested.

```php
$loader = new MetadataLoader();
$loader->addParser($aParser);
$loader->addParser($anotherParser);

$loader->load($anyMetadataSet);
$loader->load($anyOtherMetadataSet);
$loader->load($otherOneMetadataSet);

$loader->getMetadatas();
```

