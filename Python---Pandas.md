# Read Json file to DataFrame and Plot

```
import pandas as pd
import pylab

filename='source.json'
df = pd.read_json(filename)
num_entries = len(df)

# print statistics
print("\nMEAN\n", df.mean())
print("\nMEDIAN\n", df.median())

# may be needed to make plots show
pylab.ion()

# plot histogram. Use log y-scale when needed
df.hist(column='lat', bins=200)
df.hist(column='depth', bins=200, log=True)

# scatterplot (great for geographic plots!)
df.plot.scatter(x='lon', y='lat', s=1, title='All Locations')

# filter stuff!
dist_to_coast = 1
depth = -10
filter = (df['distToCoast'] < dist_to_coast) & (df['depth'] > depth_threshold)
include = df.loc[filter]
exclude = df.loc[~filter]

# show two datasets in same scatterplot
ax = include.plot.scatter(x='lon', y='lat', s=1, title='Combined plot', color='b')
exclude.plot.scatter(x='lon', y='lat', s=1, title='Combined plot', color='r', ax =ax)

# if running a script use input() to block until exit
input("Press Enter to exit...")
```