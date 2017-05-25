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

#### What about development process ?

During development of feature, it's mandatory to be able to see any changes immediately after the code modification. To enable this feature, the metadata loader can be informed about the debug status of the application. By enabling debug mode, the metadata loader will automatically disable the cache system and return the parsed result of the given metadata.

```php
$loader->setDebug(true);
$loader->setDebug(); // automatically set debug to true
```

The built-in metadata loader is instantiated into production mode, in other word, the debug status is set to false, so the caching system is enabled.

### Linked resources

 * [Metadatas](https://github.com/cscfaToolDivision/CSR4/wiki/Metadatas)