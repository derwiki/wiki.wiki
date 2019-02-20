```
>>> loc = dict(origin=dict(lat=42.40872, lng=-71.11102), destination=dict(lat=42.35708, lng=-71.06257))
>>> hash1 = geohash.encode(loc['origin']['lat'], loc['origin']['lng'])
>>> hash2 = geohash.encode(loc['destination']['lat'], loc['destination']['lng'])
>>> geohashes = f'{hash1}{hash2}'.upper()
>>> [geohash.decode(x.lower()) for x in [geohashes[:len(geohashes)//2], geohashes[len(geohashes)//2:]]]
[(42.40871996618807, -71.11101994290948), (42.3570800665766, -71.06256986036897)]
>>> [geohash.decode(hash1), geohash.decode(hash2)]
[(42.40871996618807, -71.11101994290948), (42.3570800665766, -71.06256986036897)]
>>> print(geohashes)
DRT3MB689NKKDRT2YYVGFH52
```