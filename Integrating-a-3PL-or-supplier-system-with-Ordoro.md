Get new orders
==============

First thing's first, [get the new orders](https://devapiverson.docs.apiary.io/#reference/order/order/get) from Ordoro.

```bash
curl --user 'user:pass' https://api.ordoro.com/v3/order?status=awaiting_fulfillment
```

__NOTE__ When an Ordoro is received in Ordoro, we automatically adjust the available on hand, which is written to the cart. Available on hand is the physical on hand quantity minus the ordered quantities.

Ship stuff
==========

Tell Ordoro when you've shipped something by [creating a tracking number](https://devapiverson.docs.apiary.io/#reference/order/orderordernumbershippinginfo/post). `tracking_number` and `carrier_name` and `ship_date` are required, all others are optional.

```bash
curl --user 'user:pass' --header 'content-type: application/json' --request POST https://api.ordoro.com/v3/order/:id/shipping_info --data '{ 
    "tracking_number": "1234-lkjd",
    "cost": 7.00,
    "ship_date": "2019-10-22T04:05:06.123456-06:00",
    "shipping_method": "rail",
    "carrier_name": "DHL",
    "notify_bill_to": false,
    "notify_ship_to": true,
    "notify_cart": true
}' 
```

Once you ship an order, the physical on hand is changed to reflect the amount shipped.

Update inventory levels
=======================

If you need to make a manual adjust to the physical on hand inventory levels, [modify the warehouse at which the inventory is located](http://docs.ordoro.apiary.io/#reference/product/productskuwarehousewarehouseid/put).

```bash
curl --user 'user:pass' --header 'content-type: application/json' --request PUT --data {"on_hand": 69} https://api.ordoro.com/product/:sku/warehouse/:warehouse_id/
```

To set the maximum value for available on hand that will be written to a sales channel, [modify the product](http://docs.ordoro.apiary.io/#reference/product/productsku/put).
```
curl --user 'user:pass' --header 'content-type: application/json' --request PUT --data {"max_export_qty": 69, "cart_id": 68} https://api.ordoro.com/product/:sku/warehouse/:warehouse_id/
```

You can get a list of carts and their IDs by calling [GET carts](http://docs.ordoro.apiary.io/#reference/cart/cart/get).

```bash
curl --user 'user:pass' https://api.ordoro.com/cart/
```

Similarly, you can get a list of warehouses and their IDs by calling [GET warehouse](http://docs.ordoro.apiary.io/#reference/warehouse/warehouse/get).

```bash
curl --user 'user:pass' https://api.ordoro.com/warehouse/
```