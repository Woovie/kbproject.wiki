## Shopify object
```python
def __init__(self, url)
```
Examples:
```python
shopify = Shopify('https://dixiemech.store')
```
## Shopify.load
Loads the data from the Shopify object into `self.products`
```python
async def load()
```
## Shopify.parse
Parses the loaded in products and reformats them to my own standard, then storing them in `self.vendor.products`
```python
async def parse()
```