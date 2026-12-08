# 20.0.0

- Compatibility with Migration Assistant version 20.
- Increased the minimum required Migration Assistant version to ~20.0.

# 14.0.0

- Compatibility with Migration Assistant version 19.
- Increased the minimum required Migration Assistant version to ~19.0.
- Fixes errors when downloading media.
- Fixes errors when migrating category images.
- Fixed a fatal error that broke reading data via the local gateway on Shopware versions below 6.7.8.0.
- Fixed migrated orders getting a currency factor of 0 when Magento stores no conversion rate, for example for orders in the shop's base currency.
- Fixed language migration for locales with a script subtag, such as `zh-Hans-CN`, by falling back to the base locale if the exact locale does not exist.

# 13.0.0

- Compatibility with Migration Assistant version 18.
- Increased the minimum required Migration Assistant version to ~18.0.

# 12.0.0

- Compatibility with Migration Assistant version 17.
- Increased the minimum required Migration Assistant version to ~17.0.

# 11.0.0

- [#34](https://github.com/shopware/SwagMigrationMagento/pull/34) Compatibility with SwagMigrationAssistant version 16 and added error resolution support.
- Removed support for Magento 1.9
- Added new profile for Magento 2.4

# 10.0.0

- MIG-1094 - Compatibility with Shopware 6.7.
- MIG-1094 - Increased the minimum required Shopware version to ~6.7.0.

# 9.0.0

- Moved technical and breaking changes to https://github.com/shopware/SwagMigrationMagento/blob/trunk/UPGRADE.md
- MIG-1039 - Updated country state conversion to use new methods provided by the migration assistant
- MIG-1071 - Optimized identifier lookup by utilizing new methods provided by the migration assistant

# 8.1.0

- MIG-1034 - Fixed country states not being migrated for both customer and order addresses
- MIG-1040 - Media migration now uses the system's temporary directory to download files.

# 8.0.0

- MIG-919 - Raised and support minimum required migration assistant version ~13.0
- MIG-1011 - Ensure database attributes (like stringify fetches) are always set on local gateway connections

# 7.0.0

- NTR - Raised and support minimum required migration assistant version ~12.0

# 6.0.1

- MIG-974 - Added more countries
- MIG-982 - Added support for migration assistant ~11.0

# 6.0.0

- NTR - Support for migration assistant ~10.0

# 5.1.0

- NTR - Support for migration assistant ~7.0

# 5.0.0

- MIG-859 - Update profile for Shopware 6.5

# 4.0.3

- MIG-269 - Fix missing order data for systems where MySQL trigger do not work

# 4.0.2

- MIG-241 - Optimize migration of property group options
- MIG-242 - Optimize customer migration

# 4.0.1

- MIG-230 - Optimize product property relation migration
- MIG-236 - Optimize guest order customer migration

# 4.0.0

- MIG-203 - Shopware 6.4 compatibility

# 3.0.0

- MIG-169 - Fix migration of creation date of product reviews
- MIG-188 - Improves media download stability
- MIG-191 - Improves migration of orders
- MIG-194 - Optimizes sales channel migration

# 2.2.1

- MIG-120 - Solves an issue when loading the pre-mapping
- MIG-168 - Optimized request options

# 2.2.0

- MIG-66 - Improve migration of property product relations
- MIG-101 - Improve migration of sales channels
- MIG-108 - Improve migration of product prices
- MIG-113 - Improve performance of category migration

# 2.1.1

- MIG-86 - Removing the password validation when creating a connection
- MIG-88 - Optimization when checking the media file name
- MIG-89 - Improve migration of languages

# 2.1.0

- MIG-13 - Migrate product reviews without customer
- MIG-70 - Optimized bounding of custom field sets to products

# 2.0.2

- MIG-29 - Solves an issue in pre-mapping when using table prefixes
- MIG-44 - Recognize special prices
- MIG-68 - Optimized rebuilding of container for deactivation and activation of the plugin

# 2.0.1

- MIG-67 - Fix composer requirements

# 2.0.0

- MIG-1 - Improve migration of category, product, manufacturer and property group translation
- MIG-5 - Improve snippet loading of DataSets
- MIG-7 - Fix migration of order deliveries
- MIG-12 - Migrate cross- and up-selling
- MIG-19 - Improve premapping of shipping methods
- MIG-24 - Fix migration of addresses for guest orders
- MIG-25 - Improve migration of variants
- MIG-26 - Improve migration of configurable products from Magento 2

# 1.5.0

- PT-11864 - Improve media file processing
- PT-11923 - Shopware 6.3 compatibility
- PT-11955 - Fixes a problem with saving media

# 1.4.0

- PT-11779 - Split store structure based on store groups to sales channels
- PT-11859 - Improve migration of product properties

# 1.3.5

- PT-11854 - Optimize category fetching query

# 1.3.4

- PT-11778 - Optimize product fetching queries

# 1.3.3

- PT-11787 - Add missing query part for table prefixes

# 1.3.2

- PT-11722 - Improve sales channel and product converter
- PT-11736 - Improve product base data migration
- PT-11764 - Add sorting of pre-mapping values

# 1.3.1

- PT-11658 - Improve customer password encoder for Magento 1

# 1.3.0

- PT-11373 - Implement Magento 2.x migration profile
- PT-11618 - Fix error with too many open database connections
- PT-11642 - Solves an issue when migration orders
- PT-11659 - Solves an issue when migration categories with unnamed root category

# 1.2.1

- PT-11525 - Optimize media migration process

# 1.2.0

- PT-11490 - Improve custom field and property migration
- PT-11533 - Fix guest migrations

# 1.1.2

- PT-11464 - Recognizes basic settings of price management in Magento
- PT-11465 - Fixed incorrect migration of min and max purchase
- PT-11468 - Fix seo url reader for categories
- NTR - Fix query missing table prefix

# 1.1.1

- NTR - Solves an issue with version compatibility

# 1.1.0

- PT-11324 - Migrate product weight
- PT-11347 - Optimize media migration
- PT-11429 - Order categories based on parent (colinmurphy)
- PT-11453 - Optimize category sorting with limit and offset
- NTR - Migrate meta data for products and categories
- NTR - Optimize payment premapping
- NTR - Fix custom field migration of selection type without options

# 1.0.0

- PT-11183 - Migrate customer passwords
- PT-11251 - Use default number range for magento customers
- PT-11245 - Migrate magento attributes & sets as they are
- PT-11244 - Improve category migration performance
- PT-11238 - Migrate guest orders
- PT-10982 - Refactor store view mapping
- PT-11111 - Change plugin icon
- PT-11211 - Do not migrate empty root category
- PT-11217 - Optimize sql queries
- NTR - Improve performance

# 0.9.0

- First version of the Shopware Migration Magento profile for Shopware Migration Assistant
