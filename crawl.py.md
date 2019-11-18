## crawl
```python
async def crawl(url, request = None, payload = None, json = None)
```
Examples:
```python
crawl('https://google.com')
```
```python
crawl('https://some-es.server/someendpoint/1/', method = 'POST', json = some_dict)
```