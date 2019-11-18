## CMS Object
```python
class CMS():
    def __init__(self, vendor):
        if vendor['cms'] == 'shopify':
            self.cms = Shopify(vendor['url'])
```
Example:
```python
cms = CMS({
    "name": "Dixie Mech",
    "url": "https://dixiemech.store",
    "dataname": "dixiemech_store",
    "cms": "shopify",
    "scrape": True,
    "currency": False,
    "uuid": "94adcef3-f143-4aa6-8c59-daf6dfe0cdce"
})

