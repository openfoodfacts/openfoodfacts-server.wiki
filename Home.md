Welcome to the openfoodfacts-server wiki!

### Localization opportunities in the code
* Nutrients: https://github.com/openfoodfacts/openfoodfacts-server/blob/master/lib/ProductOpener/Food.pm#L1087
* Field matching for the platform: https://github.com/openfoodfacts/openfoodfacts-server/blob/master/lib/ProductOpener/Images.pm#L461
* Ingredient cutting pattern: https://github.com/openfoodfacts/openfoodfacts-server/blob/master/lib/ProductOpener/Ingredients.pm#L154
* Portion in conversion script: https://github.com/openfoodfacts/openfoodfacts-server/blob/master/lib/ProductOpener/ImportConvert.pm#L1812
* Weight: https://github.com/openfoodfacts/openfoodfacts-server/blob/master/lib/ProductOpener/ImportConvert.pm#L681
* Column normalization: https://github.com/openfoodfacts/openfoodfacts-server/blob/master/lib/ProductOpener/Producers.pm#L481
* Column names: https://github.com/openfoodfacts/openfoodfacts-server/blob/master/lib/ProductOpener/Producers.pm#L544
* Disabling stopwords that are also part of an ingredient: https://github.com/openfoodfacts/openfoodfacts-server/blob/e40d26d0fd0700540557a90db914132b2857bb3c/lib/ProductOpener/Tags.pm#L711
* Accentuation rules: https://github.com/openfoodfacts/openfoodfacts-server/blob/de28f6345b43ad676a05e7f855423f7bffe085d7/lib/ProductOpener/Store.pm#L83
* Normalization rules: https://github.com/openfoodfacts/openfoodfacts-server/blob/8cc89f7897f673b7d0546993b433b7ef347df6d0/lib/ProductOpener/Config_off.pm#L104
* GS1 country specific labels: https://github.com/openfoodfacts/openfoodfacts-server/blob/197dc3cb2ea298f58d04bc1458e5f7c408546707/lib/ProductOpener/GS1.pm#L270
* Baby Food brands: https://github.com/openfoodfacts/openfoodfacts-server/blob/8cc89f7897f673b7d0546993b433b7ef347df6d0/lib/ProductOpener/DataQualityFood.pm#L68
* Baby milk detection: https://github.com/openfoodfacts/openfoodfacts-server/blob/8cc89f7897f673b7d0546993b433b7ef347df6d0/lib/ProductOpener/DataQualityFood.pm#L405
* Mixed ingredient list detection: https://github.com/openfoodfacts/openfoodfacts-server/blob/8cc89f7897f673b7d0546993b433b7ef347df6d0/lib/ProductOpener/DataQualityFood.pm#L761
* Organic detection: https://github.com/openfoodfacts/openfoodfacts-server/blob/8cc89f7897f673b7d0546993b433b7ef347df6d0/lib/ProductOpener/DataQualityFood.pm#L905
* Ingredient parsing suffixes https://github.com/openfoodfacts/openfoodfacts-server/issues/3617#issuecomment-643627106
### Candidates for templatization
* https://github.com/openfoodfacts/openfoodfacts-server/blob/2bbf140acdca42311029971968a8fd05a3f11fb4/lib/ProductOpener/Users.pm#L207