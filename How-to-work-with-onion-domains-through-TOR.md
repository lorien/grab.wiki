Simple example how to work with onion domains through [TOR network](https://www.torproject.org/)
```python
from grab import Grab
import logging

logging.basicConfig(level=logging.DEBUG)

g = Grab(proxy='127.0.0.1:9150', proxy_type='SOCKS5_HOSTNAME', charset='utf-8')

g.go('https://3g2upl4pq6kufc4m.onion/')

print(f"we are here: {g.doc.url}")
print(f"title: {g.doc.select('//title').text()}")
```
Output:
```
DEBUG:grab.network:[01] GET https://3g2upl4pq6kufc4m.onion/ via 127.0.0.1:9150 proxy of type SOCKS5_HOSTNAME
we are here: https://3g2upl4pq6kufc4m.onion/
title: DuckDuckGo — Privacy, simplified.
```