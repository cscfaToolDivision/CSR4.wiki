## Use case

The goal of the metadata loader is to perform the parsing from any metadata definition format to an unified metadata object.

A second target for the loader is to improve as possible the loading performance. To achieve this, the object is able to cache the result and avoid to parse the same elements each times.

### Basic loading logic

The loader will store a set of parser and will ask them for support capacity when loading. The parsed result will be encapsulated by the loader to be merged when requested.

```php
$loader = new MetadataLoader([$aParser, $anotherParser]);

$loader->load($anyMetadataSet);
$loader->load($anyOtherMetadataSet);
$loader->load($otherOneMetadataSet);

$loader->getMetadatas();
```

### Caching metadata

The loader is able to cache the metadatas after the parsing system. To achieve this, the loader will receive a CacheItemPoolInterface, accordingly with the php fig PSR-6.

```php
$loader = new MetadataLoader([$aParser, $anotherParser], $cachePool);

$loader->setCache($cachePool);
```

The loader will automatically store the result of each loading in a specific item to avoid conflict between metadatas.