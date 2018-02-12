## Get Vincenty distance between points

Coordinate order is latitude, longitude
```
from geopy.distance import vincenty
print(vincenty((25.26, 12.45), (25.2645, 12.45)).m)
```
