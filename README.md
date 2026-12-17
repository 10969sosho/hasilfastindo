# Hasil Fastindo · Warehouse operations

Warehouse staff receive goods against purchase orders imported from NAV. A repeat sync needs to bring in supplier updates without overwriting quantities the warehouse has already received.

- [Purchase order synchronization](tests/Feature/NavPurchaseOrderSyncTest.php) covers the initial import and a second sync after local receiving.
- [Item serials](tests/Feature/ItemSerialTest.php) covers serial generation, lookup by scan, and updates during picking.
- [Warehouse picks](tests/Feature/NavWarehousePickTest.php) shows the list and detail views used to inspect a pick.

The application uses Laravel. See the [route definitions](routes/web.php) for the screens behind these workflows.

Built with [Laravel](https://laravel.com/). The [framework](https://github.com/laravel/framework) is MIT-licensed.
