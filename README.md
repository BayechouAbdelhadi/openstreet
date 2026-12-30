# Places by country

One file per country with mosques, churches, synagogues, temples, schools, universities, libraries, theatres,
cinemas and hospitals. `index.json` lists the countries, with the number of places and the file size.

Each line of `CC.tsv.gz` (tab separated) is: OpenStreetMap key (id × 4, plus 0 node, 1 way, 2 relation),
category (0 to 9, in the order above), latitude and longitude in millionths of a degree, radius in metres,
name. A place within about 5 km of a border is in both countries' files.

## Licence

The data is © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), available under the
[Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/). These files are a database
derived from OpenStreetMap and are offered under the same licence. Country borders used to split them come
from Natural Earth (public domain).
