# Shops

Shops group products and configure the hosted payment experience. A shop must exist before you can create order-based transactions.

## Shop operations

```python
# List all shops
shops = client.shops.list()

# Create a shop
shop = client.shops.create({
    "name": "Main Store",
    "reference": "store-001",
})

# Get a shop
shop = client.shops.get("shop-id")

# Update a shop
shop = client.shops.update("shop-id", {"name": "Updated Name"})
```

---

## Products

```python
# List products in a shop
products = client.shops.list_products("shop-id")

# Create a product
product = client.shops.create_product("shop-id", {
    "name": "T-Shirt",
    "price": 1500,        # in smallest currency unit
    "currency": "MVR",
    "sku": "TS-001",
    "stock": 100,
})

# Get a product
product = client.shops.get_product("shop-id", "product-id")

# Update a product
product = client.shops.update_product("shop-id", "product-id", {
    "price": 1800,
    "stock": 80,
})

# Update by SKU
product = client.shops.update_product_by_sku("shop-id", {
    "sku": "TS-001",
    "stock": 75,
})

# Delete a product
client.shops.delete_product("shop-id", "product-id")

# Bulk create products
products = client.shops.create_products_batch("shop-id", [
    {"name": "Item A", "price": 500, "currency": "MVR"},
    {"name": "Item B", "price": 750, "currency": "MVR"},
])

# Upload product image
with open("image.jpg", "rb") as f:
    client.shops.upload_product_image("shop-id", "product-id", f.read(), "image.jpg")
```

---

## Categories

```python
# List categories
categories = client.shops.list_categories("shop-id")

# Create a category
category = client.shops.create_category("shop-id", {"name": "Clothing"})

# Update a category
category = client.shops.update_category("shop-id", "category-id", {"name": "Apparel"})

# Delete a category
client.shops.delete_category("shop-id", "category-id")
```

---

## Taxes

```python
# List taxes
taxes = client.shops.list_taxes("shop-id")

# Create a tax
tax = client.shops.create_tax("shop-id", {
    "name": "GST",
    "code": "GST",
    "percentage": 6.0,
    "applyOn": "subtotal",
})

# Delete a tax
client.shops.delete_tax("shop-id", "tax-id")

# Bulk update tax assignments on products
client.shops.update_products_taxes("shop-id", {
    "taxes": [{"taxId": "tax-id", "productIds": ["product-id-1", "product-id-2"]}]
})
```

---

## Order fields

Custom fields shown on the checkout form.

```python
# List order fields
fields = client.shops.list_order_fields("shop-id")

# Create an order field
field = client.shops.create_order_field("shop-id", {
    "label": "Delivery instructions",
    "type": "text",
})

# Update an order field
field = client.shops.update_order_field("shop-id", "field-id", {"label": "Notes"})

# Delete an order field
client.shops.delete_order_field("shop-id", "field-id")
```

---

## Custom fees

```python
# List custom fees
fees = client.shops.list_custom_fees("shop-id")

# Create a custom fee
fee = client.shops.create_custom_fee("shop-id", {
    "name": "Delivery fee",
    "fee": 200,
})

# Update a custom fee
fee = client.shops.update_custom_fee("shop-id", "fee-id", {"fee": 250})

# Delete a custom fee
client.shops.delete_custom_fee("shop-id", "fee-id")
```
 
---

<div align="center">
 
[![← Webhooks](https://img.shields.io/badge/←-Webhooks-grey)](https://github.com/quillfires/bml-connect-python/wiki/Webhooks) [![Customers and Tokenization →](https://img.shields.io/badge/Customers%20and%20Tokenization-→-blue)](https://github.com/quillfires/bml-connect-python/wiki/Customers-and-Tokenization)

</div>