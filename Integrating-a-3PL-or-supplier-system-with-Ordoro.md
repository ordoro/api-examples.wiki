Get new orders
==============

First thing's first, [get the new orders](http://docs.ordoro.apiary.io/#reference/order/order/get) from Ordoro.

```bash
curl --user 'user:pass' https://api.ordoro.com/order/?status=new
```

__NOTE__ When an Ordoro is received in Ordoro, we automatically adjust the available on hand, which is written to the cart. Available on hand is the physical on hand quantity minus the ordered quantities.

[Create a shipment](http://docs.ordoro.apiary.io/#reference/order/orderorderidcreateshipment/post) for each order, which will change the order status to `in_process`. It will also create a shipment object to which you'll attach your tracking information.

```bash
curl --user 'user:pass' --header 'content-type: application/json' --request POST https://api.ordoro.com/order/:id/create_shipment/
```

This will create a shipment object that would fulfill all the lines of the order. If you need to send several shipments for an order, you'll need to [modify the quantity of the shipment lines](http://docs.ordoro.apiary.io/#reference/shipment/shipmentshipmentidlineshipmentlineid/put) of the first shipment created and create additional shipments.

```bash
curl --user 'user:pass' --header 'content-type: application/json' --data {"quantity": 0} --request PUT https://api.ordoro.com/shipment/:id/line/:line_id

curl --user 'user:pass' --header 'content-type: application/json' --request POST https://api.ordoro.com/order/:id/create_shipment/
```

Ship stuff
==========

Tell Ordoro when you've shipped something by [creating a tracking number](http://docs.ordoro.apiary.io/#reference/shipment/shipmentshipmentidtracking/post). `tracking` and `vendor` are required, all others are optional.

```bash
curl --user 'user:pass' --header 'content-type: application/json' --request POST --data {"notify_cart":true,"ship_date":"2015-12-28T17:03:00-06:00","tracking":{"vendor":"other","tracking":"slow","shipping_method":"fast","cost":"5"}} https://api.ordoro.com/shipment/:id/tracking/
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