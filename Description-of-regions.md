# Table of Content

  - [Optional Arrangements of Internal
    Regions](#optional-arrangements-of-internal-regions)
      - [Houghton_2001](#houghton)
      - [IMACLIM](#imaclim)
      - [Kyoto](#kyoto)
      - [Raupach_2007](#raupach)
      - [RCP_5reg](#rcp5)
      - [RCP_10reg](#rcp10)
      - [RECCAP1](#reccap)
      - [SRES_4reg](#sres4)
      - [SRES_11reg](#sres11)
      - [GTAP7](#gtap-regions)

While `OSCAR` produces strictly global diagnostics of its variables,
internally it depends on the regional distribution of emissions. `OSCAR`
comes built with a number of different options for regional aggregation.
These can be set using the `mod_region` keyword argument in the `OSCAR`
constructor.

# Optional Arrangements of Internal Regions

A visual representation of the correspondence between the internal model
regions and their geographic locations can be found in the maps below.

## Houghton_2001

![image](graphics/Houghton-globe.png)

## IMACLIM

![image](graphics/IMACLIM-globe.png)

## Kyoto

![image](graphics/Kyoto-globe.png)

## Raupach_2007

![image](graphics/Raupach*-globe.png)

## RCP_5reg

![image](graphics/RCP5-globe.png)

## RCP_10reg

![image](graphics/RCP10*-globe.png)

## RECCAP1

![image](graphics/RECCAP*-globe.png)

## SRES_4reg

![image](graphics/SRES4-globe.png)

## SRES_11reg

![image](graphics/SRES11-globe.png)

# GTAP7

These larger regions are all constructed as aggregates of finer-scale
regions defined in the Global Trade Analysis Project (GTAP) version
7\[1\]. For reference, the GTAPv7 regions, and how they relate to
`OSCAR` region options, are tabulated below.

|      |                                     |      |                                  |                                  |                |                     |                              |                       |             |                        |                     |
| ---- | ----------------------------------- | ---- | -------------------------------- | -------------------------------- | -------------- | ------------------- | ---------------------------- | --------------------- | ----------- | ---------------------- | ------------------- |
| Code | Country                             | GTAP | SRES4                            | SRES11                           | RECCAP\*       | Raupach\*           | Houghton                     | IMACLIM               | Kyoto       | RCP5                   | RCP10\*             |
| AUS  | Australia                           | 1    | OECD Countries (1990)            | Pacific OECD                     | Oceania        | D1                  | Pacific Developing Countries | Pacific OECD          | Annex B     | OECD Countries (1990)  | Pacific OECD        |
| NZL  | New Zealand                         | 2    | OECD Countries (1990)            | Pacific OECD                     | Oceania        | D1                  | Pacific Developing Countries | Pacific OECD          | Annex B     | OECD Countries (1990)  | Pacific OECD        |
| XOC  | Rest of Oceania                     | 3    | Asia                             | Pacific Asia                     | Oceania        | D2                  | Pacific Developing Countries | Rest of Asia          | Non-Annex B | OECD Countries (1990)  | Pacific OECD        |
| CHN  | China                               | 4    | Asia                             | Centrally Planned Asia and China | China          | China               | China                        | China                 | Non-Annex B | Asia                   | China               |
| HKG  | Hong Kong                           | 5    | Asia                             | Centrally Planned Asia and China | China          | China               | China                        | Rest of Asia          | Non-Annex B | Asia                   | China               |
| JPN  | Japan                               | 6    | OECD Countries (1990)            | Pacific OECD                     | China          | Japan               | Pacific Developing Countries | Pacific OECD          | Annex B     | OECD Countries (1990)  | Pacific OECD        |
| KOR  | Korea                               | 7    | Asia                             | Pacific Asia                     | China          | D1                  | Pacific Developing Countries | Pacific OECD          | Non-Annex B | Asia                   | Rest of Asia        |
| TWN  | Taiwan                              | 8    | Asia                             | Centrally Planned Asia and China | China          | D1                  | Pacific Developing Countries | Rest of Asia          | Non-Annex B | Asia                   | China               |
| XEA  | Rest of East Asia                   | 9    | Asia                             | Centrally Planned Asia and China | China          | D2                  | China                        | Rest of Asia          | Non-Annex B | Asia                   | China               |
| KHM  | Cambodia                            | 10   | Asia                             | Centrally Planned Asia and China | Southeast Asia | D3                  | South and Southeast Asia     | Rest of Asia          | Non-Annex B | Asia                   | Rest of Asia        |
| IDN  | Indonesia                           | 11   | Asia                             | Pacific Asia                     | Southeast Asia | D2                  | South and Southeast Asia     | Rest of Asia          | Non-Annex B | Asia                   | Rest of Asia        |
| LAO  | Lao People's Democratic Republic    | 12   | Asia                             | Centrally Planned Asia and China | Southeast Asia | D3                  | South and Southeast Asia     | Rest of Asia          | Non-Annex B | Asia                   | Rest of Asia        |
| MMR  | Myanmar                             | 13   | Asia                             | Pacific Asia                     | Southeast Asia | D3                  | South and Southeast Asia     | Rest of Asia          | Non-Annex B | Asia                   | Rest of Asia        |
| MYS  | Malaysia                            | 14   | Asia                             | Pacific Asia                     | Southeast Asia | D2                  | South and Southeast Asia     | Rest of Asia          | Non-Annex B | Asia                   | Rest of Asia        |
| PHL  | Philippines                         | 15   | Asia                             | Pacific Asia                     | Southeast Asia | D2                  | South and Southeast Asia     | Rest of Asia          | Non-Annex B | Asia                   | Rest of Asia        |
| SGP  | Singapore                           | 16   | Asia                             | Pacific Asia                     | Southeast Asia | D1                  | South and Southeast Asia     | Rest of Asia          | Non-Annex B | Asia                   | Rest of Asia        |
| THA  | Thailand                            | 17   | Asia                             | Pacific Asia                     | Southeast Asia | D2                  | South and Southeast Asia     | Rest of Asia          | Non-Annex B | Asia                   | Rest of Asia        |
| VNM  | Vietnam                             | 18   | Asia                             | Pacific Asia                     | Southeast Asia | D2                  | South and Southeast Asia     | Rest of Asia          | Non-Annex B | Asia                   | Rest of Asia        |
| XSE  | Rest of Southeast Asia              | 19   | Asia                             | Pacific Asia                     | Southeast Asia | D3                  | South and Southeast Asia     | Rest of Asia          | Non-Annex B | Asia                   | Rest of Asia        |
| BGD  | Bangladesh                          | 20   | Asia                             | South Asia                       | South Asia     | D3                  | South and Southeast Asia     | Rest of Asia          | Non-Annex B | Asia                   | India               |
| IND  | India                               | 21   | Asia                             | South Asia                       | South Asia     | India               | South and Southeast Asia     | India                 | Non-Annex B | Asia                   | India               |
| PAK  | Pakistan                            | 22   | Asia                             | South Asia                       | South Asia     | D2                  | South and Southeast Asia     | Rest of Asia          | Non-Annex B | Asia                   | India               |
| LKA  | Sri Lanka                           | 23   | Asia                             | South Asia                       | South Asia     | D2                  | South and Southeast Asia     | Rest of Asia          | Non-Annex B | Asia                   | India               |
| XSA  | Rest of South Asia                  | 24   | Asia                             | South Asia                       | South Asia     | D3                  | South and Southeast Asia     | Rest of Asia          | Non-Annex B | Asia                   | India               |
| CAN  | Canada                              | 25   | OECD Countries (1990)            | North America                    | North America  | D1                  | North America                | Canada                | Annex B     | OECD Countries (1990)  | Northern America    |
| USA  | United States of America            | 26   | OECD Countries (1990)            | North America                    | North America  | United States       | North America                | United States         | Annex B     | OECD Countries (1990)  | Northern America    |
| MEX  | Mexico                              | 27   | Africa Latin America Middle East | Latin America and the Caribbean  | North America  | D2                  | South and Central America    | Rest of Latin America | Non-Annex B | Latin America          | Latin America       |
| XNA  | Rest of North America               | 28   | OECD Countries (1990)            | Western Europe                   | North America  | D1                  | Europe                       | Rest of Latin America | Non-Annex B | OECD Countries (1990)  | Western Europe      |
| ARG  | Argentina                           | 29   | Africa Latin America Middle East | Latin America and the Caribbean  | South America  | D2                  | South and Central America    | Rest of Latin America | Non-Annex B | Latin America          | Latin America       |
| BOL  | Bolivia                             | 30   | Africa Latin America Middle East | Latin America and the Caribbean  | South America  | D2                  | South and Central America    | Rest of Latin America | Non-Annex B | Latin America          | Latin America       |
| BRA  | Brazil                              | 31   | Africa Latin America Middle East | Latin America and the Caribbean  | South America  | D2                  | South and Central America    | Brazil                | Non-Annex B | Latin America          | Latin America       |
| CHL  | Chile                               | 32   | Africa Latin America Middle East | Latin America and the Caribbean  | South America  | D2                  | South and Central America    | Rest of Latin America | Non-Annex B | Latin America          | Latin America       |
| COL  | Colombia                            | 33   | Africa Latin America Middle East | Latin America and the Caribbean  | South America  | D2                  | South and Central America    | Rest of Latin America | Non-Annex B | Latin America          | Latin America       |
| ECU  | Ecuador                             | 34   | Africa Latin America Middle East | Latin America and the Caribbean  | South America  | D2                  | South and Central America    | Rest of Latin America | Non-Annex B | Latin America          | Latin America       |
| PRY  | Paraguay                            | 35   | Africa Latin America Middle East | Latin America and the Caribbean  | South America  | D2                  | South and Central America    | Rest of Latin America | Non-Annex B | Latin America          | Latin America       |
| PER  | Peru                                | 36   | Africa Latin America Middle East | Latin America and the Caribbean  | South America  | D2                  | South and Central America    | Rest of Latin America | Non-Annex B | Latin America          | Latin America       |
| URY  | Uruguay                             | 37   | Africa Latin America Middle East | Latin America and the Caribbean  | South America  | D2                  | South and Central America    | Rest of Latin America | Non-Annex B | Latin America          | Latin America       |
| VEN  | Venezuela                           | 38   | Africa Latin America Middle East | Latin America and the Caribbean  | South America  | D2                  | South and Central America    | Rest of Latin America | Non-Annex B | Latin America          | Latin America       |
| XSM  | Rest of South America               | 39   | Africa Latin America Middle East | Latin America and the Caribbean  | South America  | D2                  | South and Central America    | Rest of Latin America | Non-Annex B | Latin America          | Latin America       |
| CRI  | Costa Rica                          | 40   | Africa Latin America Middle East | Latin America and the Caribbean  | Other          | D2                  | South and Central America    | Rest of Latin America | Non-Annex B | Latin America          | Latin America       |
| GTM  | Guatemala                           | 41   | Africa Latin America Middle East | Latin America and the Caribbean  | Other          | D2                  | South and Central America    | Rest of Latin America | Non-Annex B | Latin America          | Latin America       |
| NIC  | Nicaragua                           | 42   | Africa Latin America Middle East | Latin America and the Caribbean  | Other          | D2                  | South and Central America    | Rest of Latin America | Non-Annex B | Latin America          | Latin America       |
| PAN  | Panama                              | 43   | Africa Latin America Middle East | Latin America and the Caribbean  | Other          | D2                  | South and Central America    | Rest of Latin America | Non-Annex B | Latin America          | Latin America       |
| XCA  | Rest of Central America             | 44   | Africa Latin America Middle East | Latin America and the Caribbean  | Other          | D2                  | South and Central America    | Rest of Latin America | Non-Annex B | Latin America          | Latin America       |
| XCB  | Caribbean                           | 45   | Africa Latin America Middle East | Latin America and the Caribbean  | Other          | D2                  | South and Central America    | Rest of Latin America | Non-Annex B | Latin America          | Latin America       |
| AUT  | Austria                             | 46   | OECD Countries (1990)            | Western Europe                   | Europe         | Europe              | Europe                       | Europe                | Annex B     | OECD Countries (1990)  | Western Europe      |
| BEL  | Belgium                             | 47   | OECD Countries (1990)            | Western Europe                   | Europe         | Europe              | Europe                       | Europe                | Annex B     | OECD Countries (1990)  | Western Europe      |
| CYP  | Cyprus                              | 48   | OECD Countries (1990)            | Western Europe                   | Europe         | Europe              | North Africa and Middle East | Europe                | Annex B     | Reforming Countries    | Reforming Countries |
| CZE  | Czech Republic                      | 49   | Reformed Countries               | Central and Eastern Europe       | Europe         | Europe              | Europe                       | Europe                | Annex B     | Reforming Countries    | Reforming Countries |
| DNK  | Denmark                             | 50   | OECD Countries (1990)            | Western Europe                   | Europe         | Europe              | Europe                       | Europe                | Annex B     | OECD Countries (1990)  | Western Europe      |
| EST  | Estonia                             | 51   | Reformed Countries               | Former Soviet Union              | Europe         | Former Soviet Union | Former Soviet Union          | Europe                | Annex B     | Reforming Countries    | Reforming Countries |
| FIN  | Finland                             | 52   | OECD Countries (1990)            | Western Europe                   | Europe         | Europe              | Europe                       | Europe                | Annex B     | OECD Countries (1990)  | Western Europe      |
| FRA  | France                              | 53   | OECD Countries (1990)            | Western Europe                   | Europe         | Europe              | Europe                       | Europe                | Annex B     | OECD Countries (1990)  | Western Europe      |
| DEU  | Germany                             | 54   | OECD Countries (1990)            | Western Europe                   | Europe         | Europe              | Europe                       | Europe                | Annex B     | OECD Countries (1990)  | Western Europe      |
| GRC  | Greece                              | 55   | OECD Countries (1990)            | Western Europe                   | Europe         | Europe              | Europe                       | Europe                | Annex B     | OECD Countries (1990)  | Western Europe      |
| HUN  | Hungary                             | 56   | Reformed Countries               | Central and Eastern Europe       | Europe         | Europe              | Europe                       | Europe                | Annex B     | Reforming Countries    | Reforming Countries |
| IRL  | Ireland                             | 57   | OECD Countries (1990)            | Western Europe                   | Europe         | Europe              | Europe                       | Europe                | Annex B     | OECD Countries (1990)  | Western Europe      |
| ITA  | Italy                               | 58   | OECD Countries (1990)            | Western Europe                   | Europe         | Europe              | Europe                       | Europe                | Annex B     | OECD Countries (1990)  | Western Europe      |
| LVA  | Latvia                              | 59   | Reformed Countries               | Former Soviet Union              | Europe         | Former Soviet Union | Former Soviet Union          | Europe                | Annex B     | Reforming Countries    | Reforming Countries |
| LTU  | Lithuania                           | 60   | Reformed Countries               | Former Soviet Union              | Europe         | Former Soviet Union | Former Soviet Union          | Europe                | Annex B     | Reforming Countries    | Reforming Countries |
| LUX  | Luxembourg                          | 61   | OECD Countries (1990)            | Western Europe                   | Europe         | Europe              | Europe                       | Europe                | Annex B     | OECD Countries (1990)  | Western Europe      |
| MLT  | Malta                               | 62   | OECD Countries (1990)            | Western Europe                   | Europe         | Europe              | Europe                       | Europe                | Annex B     | Reforming Countries    | Reforming Countries |
| NLD  | Netherlands                         | 63   | OECD Countries (1990)            | Western Europe                   | Europe         | Europe              | Europe                       | Europe                | Annex B     | OECD Countries (1990)  | Western Europe      |
| POL  | Poland                              | 64   | Reformed Countries               | Central and Eastern Europe       | Europe         | Europe              | Europe                       | Europe                | Annex B     | Reforming Countries    | Reforming Countries |
| PRT  | Portugal                            | 65   | OECD Countries (1990)            | Western Europe                   | Europe         | Europe              | Europe                       | Europe                | Annex B     | OECD Countries (1990)  | Western Europe      |
| SVK  | Slovakia                            | 66   | Reformed Countries               | Central and Eastern Europe       | Europe         | Europe              | Europe                       | Europe                | Annex B     | Reforming Countries    | Reforming Countries |
| SVN  | Slovenia                            | 67   | Reformed Countries               | Central and Eastern Europe       | Europe         | Europe              | Europe                       | Europe                | Annex B     | Reforming Countries    | Reforming Countries |
| ESP  | Spain                               | 68   | OECD Countries (1990)            | Western Europe                   | Europe         | Europe              | Europe                       | Europe                | Annex B     | OECD Countries (1990)  | Western Europe      |
| SWE  | Sweden                              | 69   | OECD Countries (1990)            | Western Europe                   | Europe         | Europe              | Europe                       | Europe                | Annex B     | OECD Countries (1990)  | Western Europe      |
| GBR  | United Kingdom                      | 70   | OECD Countries (1990)            | Western Europe                   | Europe         | Europe              | Europe                       | Europe                | Annex B     | OECD Countries (1990)  | Western Europe      |
| CHE  | Switzerland                         | 71   | OECD Countries (1990)            | Western Europe                   | Europe         | D1                  | Europe                       | Europe                | Annex B     | OECD Countries (1990)  | Western Europe      |
| NOR  | Norway                              | 72   | OECD Countries (1990)            | Western Europe                   | Europe         | D1                  | Europe                       | Europe                | Annex B     | OECD Countries (1990)  | Western Europe      |
| XEF  | Rest of EFTA                        | 73   | OECD Countries (1990)            | Western Europe                   | Europe         | D1                  | Europe                       | Europe                | Annex B     | OECD Countries (1990)  | Western Europe      |
| ALB  | Albania                             | 74   | Reformed Countries               | Central and Eastern Europe       | Other          | D2                  | Europe                       | Europe                | Non-Annex B | Reforming Countries    | Reforming Countries |
| BGR  | Bulgaria                            | 75   | Reformed Countries               | Central and Eastern Europe       | Other          | D2                  | Europe                       | Europe                | Non-Annex B | Reforming Countries    | Reforming Countries |
| BLR  | Belarus                             | 76   | Reformed Countries               | Former Soviet Union              | Russia         | Former Soviet Union | Former Soviet Union          | CEI                   | Non-Annex B | Reforming Countries    | Reforming Countries |
| HRV  | Croatia                             | 77   | Reformed Countries               | Central and Eastern Europe       | Other          | D2                  | Europe                       | Europe                | Annex B     | Reforming Countries    | Reforming Countries |
| ROU  | Romania                             | 78   | Reformed Countries               | Central and Eastern Europe       | Other          | D2                  | Europe                       | Europe                | Annex B     | Reforming Countries    | Reforming Countries |
| RUS  | Russian Federation                  | 79   | Reformed Countries               | Former Soviet Union              | Russia         | Former Soviet Union | Former Soviet Union          | CEI                   | Annex B     | Reforming Countries    | Reforming Countries |
| UKR  | Ukraine                             | 80   | Reformed Countries               | Former Soviet Union              | Russia         | Former Soviet Union | Former Soviet Union          | CEI                   | Annex B     | Reforming Countries    | Reforming Countries |
| XEE  | Rest of Eastern Europe              | 81   | Reformed Countries               | Former Soviet Union              | Other          | Former Soviet Union | Former Soviet Union          | Europe                | Non-Annex B | Reforming Countries    | Reforming Countries |
| XER  | Rest of Europe                      | 82   | Reformed Countries               | Central and Eastern Europe       | Other          | D2                  | Europe                       | Europe                | Non-Annex B | Reforming Countries    | Reforming Countries |
| KAZ  | Kazakhstan                          | 83   | Reformed Countries               | Former Soviet Union              | Other          | Former Soviet Union | Former Soviet Union          | CEI                   | Non-Annex B | Reforming Countries    | Reforming Countries |
| KGZ  | Kyrgyzstan                          | 84   | Reformed Countries               | Former Soviet Union              | Other          | Former Soviet Union | Former Soviet Union          | CEI                   | Non-Annex B | Reforming Countries    | Reforming Countries |
| XSU  | Rest of Former Soviet Union         | 85   | Reformed Countries               | Former Soviet Union              | Other          | Former Soviet Union | Former Soviet Union          | CEI                   | Non-Annex B | Reforming Countries    | Reforming Countries |
| ARM  | Armenia                             | 86   | Reformed Countries               | Former Soviet Union              | Other          | Former Soviet Union | Former Soviet Union          | CEI                   | Non-Annex B | Reforming Countries    | Reforming Countries |
| AZE  | Azerbaijan                          | 87   | Reformed Countries               | Former Soviet Union              | Other          | Former Soviet Union | Former Soviet Union          | CEI                   | Non-Annex B | Reforming Countries    | Reforming Countries |
| GEO  | Georgia                             | 88   | Reformed Countries               | Former Soviet Union              | Other          | Former Soviet Union | Former Soviet Union          | CEI                   | Non-Annex B | Reforming Countries    | Reforming Countries |
| IRN  | Iran                                | 89   | Africa Latin America Middle East | Middle East and North Africa     | Other          | D2                  | North Africa and Middle East | Middle East           | Non-Annex B | Middle East and Africa | Middle East         |
| TUR  | Turkey                              | 90   | OECD Countries (1990)            | Western Europe                   | Other          | D2                  | North Africa and Middle East | Europe                | Non-Annex B | OECD Countries (1990)  | Western Europe      |
| XWS  | Rest of Western Asia                | 91   | Africa Latin America Middle East | Middle East and North Africa     | Other          | D2                  | North Africa and Middle East | Middle East           | Non-Annex B | Middle East and Africa | Middle East         |
| EGY  | Egypt                               | 92   | Africa Latin America Middle East | Middle East and North Africa     | Africa         | D2                  | North Africa and Middle East | Africa                | Non-Annex B | Middle East and Africa | Africa              |
| MAR  | Morocco                             | 93   | Africa Latin America Middle East | Middle East and North Africa     | Africa         | D2                  | North Africa and Middle East | Africa                | Non-Annex B | Middle East and Africa | Africa              |
| TUN  | Tunisia                             | 94   | Africa Latin America Middle East | Middle East and North Africa     | Africa         | D2                  | North Africa and Middle East | Africa                | Non-Annex B | Middle East and Africa | Africa              |
| XNF  | Rest of North Africa                | 95   | Africa Latin America Middle East | Middle East and North Africa     | Africa         | D2                  | North Africa and Middle East | Africa                | Non-Annex B | Middle East and Africa | Africa              |
| NGA  | Nigeria                             | 96   | Africa Latin America Middle East | Sub-Saharan Africa               | Africa         | D2                  | Tropical Africa              | Africa                | Non-Annex B | Middle East and Africa | Africa              |
| SEN  | Senegal                             | 97   | Africa Latin America Middle East | Sub-Saharan Africa               | Africa         | D3                  | Tropical Africa              | Africa                | Non-Annex B | Middle East and Africa | Africa              |
| XWF  | Rest of Western Africa              | 98   | Africa Latin America Middle East | Sub-Saharan Africa               | Africa         | D3                  | Tropical Africa              | Africa                | Non-Annex B | Middle East and Africa | Africa              |
| XCF  | Rest of Central Africa              | 99   | Africa Latin America Middle East | Sub-Saharan Africa               | Africa         | D3                  | Tropical Africa              | Africa                | Non-Annex B | Middle East and Africa | Africa              |
| XAC  | Rest of South Central Africa        | 100  | Africa Latin America Middle East | Sub-Saharan Africa               | Africa         | D3                  | Tropical Africa              | Africa                | Non-Annex B | Middle East and Africa | Africa              |
| ETH  | Ethiopia                            | 101  | Africa Latin America Middle East | Sub-Saharan Africa               | Africa         | D3                  | Tropical Africa              | Africa                | Non-Annex B | Middle East and Africa | Africa              |
| MDG  | Madagascar                          | 102  | Africa Latin America Middle East | Sub-Saharan Africa               | Africa         | D3                  | Tropical Africa              | Africa                | Non-Annex B | Middle East and Africa | Africa              |
| MWI  | Malawi                              | 103  | Africa Latin America Middle East | Sub-Saharan Africa               | Africa         | D3                  | Tropical Africa              | Africa                | Non-Annex B | Middle East and Africa | Africa              |
| MUS  | Mauritius                           | 104  | Africa Latin America Middle East | Sub-Saharan Africa               | Africa         | D3                  | Tropical Africa              | Africa                | Non-Annex B | Middle East and Africa | Africa              |
| MOZ  | Mozambique                          | 105  | Africa Latin America Middle East | Sub-Saharan Africa               | Africa         | D3                  | Tropical Africa              | Africa                | Non-Annex B | Middle East and Africa | Africa              |
| TZA  | Tanzania                            | 106  | Africa Latin America Middle East | Sub-Saharan Africa               | Africa         | D3                  | Tropical Africa              | Africa                | Non-Annex B | Middle East and Africa | Africa              |
| UGA  | Uganda                              | 107  | Africa Latin America Middle East | Sub-Saharan Africa               | Africa         | D3                  | Tropical Africa              | Africa                | Non-Annex B | Middle East and Africa | Africa              |
| ZMB  | Zambia                              | 108  | Africa Latin America Middle East | Sub-Saharan Africa               | Africa         | D3                  | Tropical Africa              | Africa                | Non-Annex B | Middle East and Africa | Africa              |
| ZWE  | Zimbabwe                            | 109  | Africa Latin America Middle East | Sub-Saharan Africa               | Africa         | D2                  | Tropical Africa              | Africa                | Non-Annex B | Middle East and Africa | Africa              |
| XEC  | Rest of Eastern Africa              | 110  | Africa Latin America Middle East | Sub-Saharan Africa               | Africa         | D2                  | Tropical Africa              | Africa                | Non-Annex B | Middle East and Africa | Africa              |
| BWA  | Botswana                            | 111  | Africa Latin America Middle East | Sub-Saharan Africa               | Africa         | D2                  | Tropical Africa              | Africa                | Non-Annex B | Middle East and Africa | Africa              |
| ZAF  | South Africa                        | 112  | Africa Latin America Middle East | Sub-Saharan Africa               | Africa         | D2                  | Tropical Africa              | Africa                | Non-Annex B | Middle East and Africa | Africa              |
| XSC  | Rest of South African Customs Union | 113  | Africa Latin America Middle East | Sub-Saharan Africa               | Africa         | D2                  | Tropical Africa              | Africa                | Non-Annex B | Middle East and Africa | Africa              |
| XXA  | Antartica                           | 114  | 0                                | 0                                | Other          | 0                   | 0                            | 0                     | Non-Annex B | 0                      | 0                   |

1.  <https://www.gtap.agecon.purdue.edu/databases/regions.asp?Version=7.211>
