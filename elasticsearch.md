ElasticSearch object
```python
def __init__(self, url, endpoint = None)
```
Example:
```python
elastic_object = ElasticSearch('https://some-es.server', )
```
GET from the given ElasticSearch object, endpoint not required.
```python
async def list(self, endpoint = None):```
```
Example:
```python
list(endpoint = 'products/')
```

POST to the given ElasticSearch object at the specified endpoint.
```python
async def store(self, endpoint, data):
```
Example:
```python
store('products/', ['stuff', 'stuff again', 2, False])
```