## Vendor object
vendor is a dict structure
```python
class Vendor():
    def __init__(self, vendor):
        self.products = []
        self.name = vendor['name']
        self.url = vendor['url']
        self.scrape = vendor['scrape']
        self.dataname = vendor['dataname']
        self.uuid = vendor['uuid']
        self.cms = None
```
Example:
```python
vendor = Vendor({
    "name": "Dixie Mech",
    "url": "https://dixiemech.store",
    "dataname": "dixiemech_store",
    "cms": "shopify",
    "scrape": True,
    "currency": False,
    "uuid": "94adcef3-f143-4aa6-8c59-daf6dfe0cdce"
})
```