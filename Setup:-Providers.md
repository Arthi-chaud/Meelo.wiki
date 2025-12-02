## Enabling Providers

In the `settings.json`, if the `provider` object does not contain a provider's settings, this provider will be disabled. For example:

```json
// In settings.json
{
  //... Other properties
  "providers": {
    "provider1": {}, // Provider 1 is enabled
    // 'provider 2' was not specified, it is therefore disabled
    "provider3": {
      // Provider 3 is enabled
      "apiKey": "" // Other property of provider 3
    }
  }
}
```

If a provider is disabled, no call to its service will be done.

Refer to [this table](https://github.com/Arthi-chaud/Meelo/wiki/Providers) to see the available providers and their configuration

**Warning**: Meelo heavily relies on Wikidata to optimize the metadata fetching. It is used if, and only if the MusicBrainz Provider is enabled. It is not possible to use one without the other. 

*Note*: If MusicBrainz is enabled, we might make requests to [AcoustID](https://acoustid.org)'s API to match songs using audio fingerprints (No data will be submitted).