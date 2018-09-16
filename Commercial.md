## Gas station
1. /creategasstation [price] to set the position of buying gasstation menu and price.
2. Go into business table and get the latest id
3. Command /setbusbuyermenu [id] to set shopping menu place.
4. Restart server
5. /setgasstationfillingpos [id] [radius](suggestion 15)
6. /setgasstationcamdata [id] [viewangle](suggestion 12)

If you don't want to player to buy it,set a 99999999 price or hide the management sigh in db. 

## Clothing shop
1. /createclothingshop [price] to set the position of buying clothing shop menu and price.Go into db's business table and get the latest id
2. /setbusbuyermenu [id] to set shopping menu place.
3. Restart server
4. /setchbuyerstandcoord id to set the standing place when customer buying clothes.
5. Find a place that you can see your charactor when changing clothes and /setchcamdata id to set camera.

Causion: The "id" of your clothingshop in "clothingshop" db table MUST BE THE SAME as in "business" one.

## Cheapcar dealership

1. /createcheapcardealership [price] on place you want to make car shop management.
2. get the latest id,and /setbusbuyermenu [id] to set buyer's menu place.
3. Restart server
4. /setccardealernewcarcoord [id] to set the buyer viewpoint(can see in 1st viewpoint).

## Barbershop
1. /createbarbershop [price] on place you want to make barbershop management.
2. get the latest id,and /setbusbuyermenu [id] to set buyer's menu place.
3. Restart server
4. Find a place that can see your charactor standing there to set /setbscamdata [id]