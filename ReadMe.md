# euhydi_public
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.10987813.svg)](https://doi.org/10.5281/zenodo.10987813)

Selection of EU-HYDI data for publication on ESDAC and export to csv.

EU-HYDI stands for the **EUropean HYdrological Data Inventory**. It is a dataset of soil hydrological, physical and chemical properties assembled in 2013 in the context of EU FP7 project My Water. It contains data from more than 18000 soil samples contributed by 27 institutions in Europe. The compilation work was led by Mélanie Weynants at the Joint Research Centre of the European Commission (JRC).

We are working towards making the database available under CC-BY license, without success so far. 
Some but not all contributors have agreed to make their data publicly accessible through the [European Soil Data Centre (ESDAC)](https://esdac.jrc.ec.europa.eu) of the JRC. This repository contains the R code to filter the original dataset and extract the data that may be distributed publicly on ESDAC as a set of csv files.

Table: Status of EU-HYDI contributions

|Contributor                                                                                                                    |Access                                                                                                   |Source in HYDI   | N profiles| N samples|
|:------------------------------------------------------------------------------------------------------------------------------|:--------------------------------------------------------------------------------------------------------|:----------------|----------:|---------:|
|Belgium: Earth and Life Institute, UCLouvain                                                                                   |public on ESDAC                                                                                          |Javaux           |         11|        44|
|Belgium: Ghent University                                                                                                      |public on ESDAC                                                                                          |Cornelis         |        120|       241|
|Germany: ZALF Müncheberg                                                                                                       |public on ESDAC                                                                                          |Schindler        |         32|       298|
|Germany: ZALF Müncheberg                                                                                                       |public on ESDAC, also partly as part of [doi:10.18174/odjar.v3i1.15763](https://doi.org/10.18174/odjar.v3i1.15763) |Schindler_HYPRES |         52|       471|
|Hungary: University of Pannonia                                                                                                |public on ESDAC, without geographical coordinates                                                                                          |Mako             |        308|       900|
|Greece: Aristotle University of Thessaloniki                                                                                   |public on ESDAC                                                                                          |Bilas            |        883|      2588|
|Italy: University of Naples Federico II                                                                                        |public on ESDAC                                                                                          |Romano           |        451|       623|
|Italy: University of Naples Federico II                                                                                        |public on ESDAC                                                                                          |Romano_HYPRES    |        155|       216|
|Italy: University of Padova                                                                                                    |public on ESDAC                                                                                          |Morari           |          5|        14|
|Italy: University of Palermo                                                                                                   |public on ESDAC                                                                                          |Iovino           |        375|       417|
|Netherlands: Wageningen University                                                                                             |public on ESDAC                                                                                          |Wosten_HYPRES    |        102|       358|
|Poland: Institute of Agrophysics, Polish Academy of Sciences, Lublin                                                           |public on ESDAC                                                                                          |Lamorski         |        281|       447|
|Portugal: Instituto Nacional de Investigação Agrária e Veterinária                                                             |public on ESDAC                                                                                          |Goncalves        |        330|       697|
|Russian Federation: Moscow State University                                                                                    |public on ESDAC                                                                                          |Shein            |         65|       304|
|Spain: Evenor-Tech                                                                                                             |public on ESDAC                                                                                          |Anaya            |       1081|      3787|
|Sweden: Swedish University of Agricultural Sciences                                                                            |public on ESDAC                                                                                          |Katterer         |        185|      1744|
|Ukraine: National Scientific Center, Institute for Soil Science and Agrochemistry Research named after ON Sokolovskiy, Kharkiv |public on ESDAC                                                                                          |Patyka           |         95|       529|
|United Kingdom: James Hutton Institute                                                                                         |public on ESDAC                                                                                          |Lilly            |         43|       133|
|Slovakia: Soil Fertility Research Institute                                                                                    |public on ESDAC for non commercial use, without geographical coordinates                                 |Houskova_HYPRES  |         14|        58|
|Slovakia: Soil Science and Conservation Research Institute                                                                     |public on ESDAC for non commercial use, without geographical coordinates                                 |Houskova         |         22|        97|
|Austria: Federal Agency for Water Management                                                                                   |public (CC-BY) on Zenodo, as part of [doi:10.5281/zenodo.17801707](https://doi.org/10.5281/zenodo.17801707)       |Strauss          |         68|       204|
|Czechia: Czech University of Life Science in Prague                                                                            |restricted                                                                                               |Matula           |         72|       174|
|France: INRA, Orléans                                                                                                          |restricted                                                                                               |Daroussin        |        123|       352|
|Germany: BGR                                                                                                                   |restricted                                                                                               |Hennings_HYPRES  |        518|      1527|
|Norway: Bioforsk Soil and Environment                                                                                          |restricted                                                                                               |Kvaerno          |        283|      1091|
|Norway: Norwegian Forest and Landscape Institute                                                                               |restricted                                                                                               |Kvaerno          |        109|       325|
|Norway: Norwegian University of Life Sciences                                                                                  |restricted                                                                                               |Kvaerno          |         87|       502|
|Norway: Nowegian Water Resources and Energy Directorate                                                                        |restricted                                                                                               |Kvaerno          |         25|       115|
|United Kingdom: Cranfield University                                                                                           |restricted, contact [landis@cranfield.ac.uk](mailto:landis@cranfield.ac.uk)                              |Cranfield        |        119|       426|

## Additional contributions

New data can be contributed to the database under CC-BY license. Please open an issue in this github repository or contact [ec-esdac@ec.europa.eu](mailto:ec-esdac@ec.europa.eu,panos.panagos@ec.europa.eu?subject=Dataset%20Help%20Desk%20-%20European%20Hydropedological%20Data%20Inventory%20(EU-HYDI)%20database).

## Versioning information
The main version number stands for the data structure. The second level stands for the data content of the full database (including restricted data). It increases if new contributions are added: currently v1.1, would increase v1.(+1) with each change. The third level stands for the public version and is linked to the full version number. 

v1.1.0 was released in 2024, including the following data sources: Javaux, Cornelis, Schindler, Schindler_HYPRES, Mako, Iovino, Wosten_HYPRES, Lamorski, Goncalves, Shein, Katterer, Patyka, Lilly.

v1.1.1 was released in 2026, adding data from the following sources: Bilas, Romano, Romano_HYPRES, Morari, Anaya, Houskova.

## Reference
Weynants, M., Montanarella, L., Tóth, G., Arnoldussen, A., Anaya Romero, M., Bilas, G., Borresen T., Cornelis W., Daroussin J., Gonalves M., Hannam J., Haugen L.E., Hennings V., Houskova B., Iovino M., Javaux M., Keay C.A., Kätterer T., Kvaerno S., Laktinova T., Lamorski K., Lilly A., Mako A., Matula S., Morari F., Nemes A., Patyka N.V., Romano N., Schindler U., Shein E., Slawinski C., Strauss P, Tóth B., Wösten, H. (2013). European HYdropedological data inventory (EU-HYDI). EUR – Scientific and Technical Research series – vol. EUR 26053 EN. Publications Office of the European Union, Luxembourg, GD Luxembourg. https://doi.org/10.2788/5936
    
