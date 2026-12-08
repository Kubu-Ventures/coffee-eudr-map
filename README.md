# Coffee and the EU forest map: Nyeri and Murang'a

An interactive map of how much farmland in the coffee belt of Nyeri and Murang'a counties, Kenya, is classed as forest on the EU reference map for the EU Deforestation Regulation (EUDR), and where forest on that map was lost after 2020.

Live map: https://origin-hq.github.io/coffee-eudr-map/

Register check: https://origin-hq.github.io/coffee-eudr-map/check.html

The same site also stays at https://kubu-ventures.github.io/coffee-eudr-map/, because that address is in briefs and emails already sent.

Open a ward directly by adding its name to the link, for example `#makuyu` or `#kakuzi-mitubiri`.

## Method

Coffee belt farmland is land between 1,300 and 2,000 m in both counties, outside national parks, forest reserves and conservancies, and outside Kieni constituency, which grows little coffee. Forest on the EU reference map is measured at its native 10 m resolution and split into blocks of 10 ha or more and small patches under 10 ha. Loss is tree-cover loss from 2021 to 2024 on land the EU map classes as forest in 2020. Forest layers are drawn as polygons at the EU map's own 10 m detail. Farmland and excluded areas are shown at about 19 m.

Limits: this measures farmland at coffee altitude, which includes tea, food crops and homesteads alongside coffee. No open farm-level coffee map exists for Kenya. Small gazetted forests missing from open maps are counted as farmland.

## Sources and licences

- Forest 2020: JRC Global Forest Cover 2020 v4, European Commission Joint Research Centre
- Tree-cover loss: Hansen et al., Global Forest Change v1.12 (CC BY 4.0)
- Elevation: Copernicus DEM GLO-30 (produced using Copernicus WorldDEM-30 © DLR e.V. 2010-2014 and © Airbus Defence and Space GmbH 2014-2018, provided under COPERNICUS by the European Union and ESA)
- Counties, constituencies and wards: geoBoundaries (CC BY 4.0)
- Street map, roads, towns, parks and reserves: © OpenStreetMap contributors. Data derived from OpenStreetMap in `data.json` is available under the Open Database License (ODbL).

Prepared by Origin Apex Solutions Africa Limited, Nairobi, Kenya. December 2026.

## Register check

`check.html` checks a society or supplier farm register (CSV or Excel) and shows, farm by farm, the errors that stop EUDR data being accepted, and runs the EU forest map check for farms in Nyeri and Murang'a. Everything runs in the browser and the register is never uploaded. `tiles/` holds the EU forest map (JRC GFC2020 v4) and Hansen tree-cover loss for 2021 to 2024 on the 10 m grid, as greyscale PNG tiles: 85 = forest in 2020, 170 = loss, 255 = both.
