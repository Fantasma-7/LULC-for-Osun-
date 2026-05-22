# LULC-for-Osun

      
//Add landsat 5 data

var landsat5 = ee.ImageCollection("LANDSAT/LT05/C02/T1_TOA")
            .filterDate('1984-01-01', '1984-12-30')
            .filterMetadata('CLOUD_COVER', 'less_than', 5)
            .filterBounds(AOI)
            .median()
            .clip(AOI)

//set visualization parameters

var vis_params = {
 bands: ['B5', 'B4', 'B3'],
 min: 0,
 max: 3000,
 gamma: 1.4
};

Map.addLayer(landsat5, vis_params, 'landsat5 composite');
Map.centerObject(AOI, 10);    

//Training data
