Dahomey Gap Rainfall & NDVI Quantile Classification

Script Google Earth Engine (JavaScript) pour agréger annuellement les précipitations IMERG et le NDVI MODIS sur le Dahomey Gap (Côte d'Ivoire, Ghana, Togo, Bénin, Nigeria), classifier en 5 classes par quantiles avec légende intégrée

## Exécution

1.  Copier `script.js` dans l'éditeur Google Earth Engine.

2.  Vérifier les collections et lancer **Run**.

Appel de la zone d'étude à partir d'une collection globale (USDOS). Calling the study area from a global collection (USDOS).

```js
var countryBorder = ee.FeatureCollection('USDOS/LSIB_SIMPLE/2017').filter(ee.Filter.eq('wld_rgn', 'Africa'));
print('CountryBorder', countryBorder);

var africaCountryList = countryBorder.aggregate_array('country_na');

/////// Pour voir la liste des pays à retenir
/////// To see the list of countries to keep

print(africaCountryList, 'Nom des pays africains');
```

![Liste des pays](images/Capture_listes_des_pays.png)

```js
var dahomeyGapCountry = countryBorder.filter(ee.Filter.inList('country_na', ["Cote d'Ivoire", 'Ghana', 
```                                                                      'Togo', 'Benin', 'Nigeria' ]));


Préparation des imageCollection à utiliser

Preparing the imageCollections to use

 Données de pluie
 
 Rainfall data

```js
var yearList = ee.List.sequence(2000, 2021);
```

La première étape est de convertir les collections mensuelles en collection annuelle

The first step is to convert the monthly collections into an annual collection

D'abord la collection des données de précipitations

First, the precipitation data collection

``` js
  var rainCol = ee.ImageCollection("NASA/GPM_L3/IMERG_MONTHLY_V06").select('precipitation')
                         .map(function(img){
                           var start = img.date();
                           var end = start.advance(1, 'month');
                           var hoursInMonth = end.difference(start, 'hours');
                           var yearNum = ee.Number(start.get('year'));
                           return img.multiply(hoursInMonth).copyProperties(img)
                                     .set('year', yearNum);
                        });
 print(rainCol, 'Image Collection de pluie');

  var annualRainCol = ee.ImageCollection.fromImages(yearList.map(function(y){
    var imgsYear = rainCol.filter(ee.Filter.eq('year', y));
    var sumOfImgsYear = imgsYear.sum().clip(dahomeyGapCountry);
  return sumOfImgsYear.set('year', y);
 }));
 print('Annual Rain Col', annualRainCol);
```

Ensuite la collection des données de végétation 

Next, the vegetation data collection

``` js
  var vegetationCol = ee.ImageCollection('MODIS/006/MOD13A2').select('NDVI').map(function(img){
    var date = img.date();
    var yearNum = ee.Number(date.get('year'));
  return img.copyProperties(img).set('year', yearNum);
 });

  var annualNdviCol = ee.ImageCollection.fromImages(yearList.map(function(y){
    var imgsYear = vegetationCol.filter(ee.Filter.eq('year', y));
    var meanOfImgsYear = imgsYear.mean()
                              .clip(dahomeyGapCountry)
                              .divide(10000);
  return meanOfImgsYear.set('year', y);
 }));


  var rainMeanImg = annualRainCol.mean().clip(dahomeyGapCountry);
  var ndviMeanImg = annualNdviCol.mean().clip(dahomeyGapCountry);
```

FONCTION DE CLASSIFICATION PAR QUANTILES ET D'AFFICHAGE DE LA LEGENDE 

QUANTILE CLASSIFICATION FUNCTION AND FOR LEGEND DISPLAYING

``` js
  function percentileClass (imgInput, bandName, legendName) {
    var percentileLimites = [0, 20, 40, 60, 80, 100];

  // Calcul des percentiles sur la zone d'intérêt de l'image
  // Computing percentiles over the area of interest of the image
  var percentiles = imgInput.reduceRegion({
    reducer: ee.Reducer.percentile(percentileLimites),
    geometry: dahomeyGapCountry,
    scale: 500, // Ajuste selon la résolution spatiale des données (en mètres)
              // Adjust according to the spatial resolution of the data (in meters)
    maxPixels: 1e13
  });
 print('Percentiles results', percentiles);
```

 ![](images/Affichage_percentiles.png)
 
 ```js
  // Récupération des valeurs de seuil
  // Retrieving threshold values
  var pDict = percentiles.getInfo();
  var p0 = Number(pDict[bandName + '_p0']).toFixed(2);
  var p20 = Number(pDict[bandName + '_p20']).toFixed(2);
  var p40 = Number(pDict[bandName + '_p40']).toFixed(2);
  var p60 = Number(pDict[bandName + '_p60']).toFixed(2);
  var p80 = Number(pDict[bandName + '_p80']).toFixed(2);
  var p100 = Number(pDict[bandName + '_p100']).toFixed(2);
  
  // Application des conditions pour créer 5 classes (1 à 5)
  // Applying conditions to create 5 classes (1 to 5)
  var classified = imgInput.where(imgInput.lte(Number(p20)), 1)
                           .where(imgInput.gt(Number(p20)).and(imgInput.lte(Number(p40))), 2)
                           .where(imgInput.gt(Number(p40)).and(imgInput.lte(Number(p60))), 3)
                           .where(imgInput.gt(Number(p60)).and(imgInput.lte(Number(p80))), 4)
                           .where(imgInput.gt(Number(p80)), 5);
  
  ////////////////////////////////////////
  
  //// Fonction pour créer la légende à 5 classes
  //// Function to create the 5-class legend
  
  // 1. Titre de la légende
  // 1. Legend title
  var nomLegendPanel = ui.Panel({
    widgets: [ui.Label({
        value: legendName,
        style: {
          fontWeight: 'bold',
          fontSize: '12px',
          margin: '0px 0px 8px 0px'}
      })
    ]
  });
  
  // 2. Miniature verticale (5 blocs de couleurs)
  // 2. Vertical thumbnail (5 color blocks)
  // Utilisation de 'latitude' de 0 à 1 pour la verticalité
  // Using 'latitude' from 0 to 1 for verticality
  var paletteToUse;
  if (bandName == 'NDVI'){
    paletteToUse = ndviPalette;
    } else if (bandName == 'precipitation'){
      paletteToUse = rainPalette;
      }
  var legendThumbnail = ui.Thumbnail({
    image: ee.Image.pixelLonLat().select('latitude').multiply(5).floor(),
    params: {
      bbox: [0, 0, 0.1, 1],
      dimensions: '20x100', // 20px de large sur 100px de haut
                           // 20px wide by 100px high
      min: 0,
      max: 4,
      palette: paletteToUse
    },
    style: {
      margin: '0px 8px 0px 0px'
    }
  });

  // 3. Création des 5 étiquettes de classes
  // 3. Creating the 5 class labels
  // Attention : en 'latitude', 0 est en bas et 1 est en haut.
  // Note: in 'latitude', 0 is at the bottom and 1 is at the top.
  var labelsWidgets = [];
  var classLabels = [p0 + ' - ' + p20,
                     p20 + ' - ' + p40,
                     p40 + ' - ' + p60, 
                     p60 + ' - ' + p80, 
                     p80 + ' - ' + p100];

  classLabels.forEach(function(labelName) {
    labelsWidgets.push(
      ui.Label({
        value: labelName,
        style: {
          margin: '2px 0px',
          fontSize: '11px',
          stretch: 'vertical',
          textAlign: 'left'
        }
      })
    );
  });

  var legendLabelsPanel = ui.Panel({
    widgets: labelsWidgets,
    layout: ui.Panel.Layout.flow('vertical'),
    style: {height: '100px'}
  });

  // 4. Panneau combinant la barre de couleur ET les étiquettes côte à côte
  // 4. Panel combining the color bar AND the labels side by side
  var colorAndLabelsPanel = ui.Panel({
    widgets: [legendThumbnail, legendLabelsPanel],
    layout: ui.Panel.Layout.flow('horizontal')
  });

  // 5. Assemblage final dans un panneau principal
  // 5. Final assembly in a main panel
  var panelForLegend = ui.Panel({
    style: {
      position: 'bottom-left',
      padding: '8px'
    }
  });

  panelForLegend.clear();
  Map.remove(panelForLegend);
  Map.add(panelForLegend);
  panelForLegend.insert(0, nomLegendPanel);
  panelForLegend.insert(1, colorAndLabelsPanel);
  
 //// Résultat renvoyé par la fonction 
 ///// Result return by the function
  return classified.rename('bandName');
}
```

DECLARATION DES PALETTES

PALETTES DECLARATION

``` js
var ndviPalette = ['#D7191C', '#FDAE61', '#FFFFBF', '#A6D96A', '#1A9641'];
var rainPalette =  ['#D7191C', '#F4A582', '#F7F7F7', '#92C5DE', '#0571B0'];
```

EXECUTION DES FONCTIONS POUR OBTENIR LES RASTERS DE PLUIE ET DE VEGETATION 

FUNCTION EXECUTION TO GET RAIN AND VEGETATION RASTER

``` js
var finalRainImg = percentileClass(rainMeanImg, 'precipitation', 'Precipitation (mm)');
var finalNdviImg = percentileClass(ndviMeanImg, 'NDVI', 'Vegetation (NDVI)');
```

/////////////////////////////////////////

AFFICHAGE DES RASTERS DANS L'INTERFACE GRAPHIQUE

DISPLAYING RASTERS IN THE GRAPHICAL INTERFACE

``` js
Map.centerObject(dahomeyGapCountry);

Map.addLayer(dahomeyGapCountry, {color: 'blue', fillColor: '00000000', width: 2}, 'Country Border');

Map.addLayer(finalRainImg, {min:1, max:5, palette: rainPalette}, 'Dahomey Gap Precipitation');

Map.addLayer(finalNdviImg, {min:1, max:5, palette: ndviPalette}, 'Dahomey Gap Vegetation');
```

![Frontières](images/Countries_displayed.png) 

![NDVI](images/NDVI_displayed.png) 

![Précipitations](images/Precipitation_displayed.png)
