Geowidget is and android widget that allows visualisation , inspection and manipulation of geospatial data
View geospatial features
Edit geospatial features
View details on geospatial features
Offline support

This widget implements [kujaku mapview](https://github.com/onaio/kujaku) (which implements [Mapbox](https://docs.mapbox.com/android/maps/overview/)). Kujaku is a japanese word meaning peacock

Geowidget can offer more features like drawing polygons and estimate size of a map section.

It 
1. Allows customisation
2. Use tiles from different tile servers eg. Digital Globe for Reveal
3. Supports GeoJSON
4. Extendable

## How to set it up
1. Add the library as a dependency
```gradle
 implementation('io.ona.kujaku:library:0.9.0') {
        exclude group: 'com.android.volley'
        exclude group: 'stax', module: 'stax-api'
    }
```
1. Available on Maven Central
1. Get a Mapbox token
1. Set the Mapbox token in code
1. Add the kujaku widget to your view
   * Setup the style to use
   * Satellite
   * City
   * Satellite + City
   * Custom style
 

## XML set up
```xml <?xml version="1.0" encoding="utf-8"?>
<org.smartregister.reveal.view.RevealMapView xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:id="@+id/geoWidgetMapView"
    android:layout_width="0dp"
    android:layout_height="0dp"
    android:layout_weight="1"
    android:paddingBottom="3dp"
    app:locationClient="android_gps_client"
    app:mapbox_uiRotateGestures="false" />
```



## Sample Json configs
Below is a sample JSON Config to use geowidget (Some tags and blocks are subject to change based on need basis)

```json
{
  "title": "Register Structure",
  "display_back_button": true,
  "no_padding": true,
  "fields": [
    {
      "key": "structure",
      "type": "geowidget",
      "v_zoom_max": {
        "value": "16.5",
        "err": "Please zoom in to add a point"
      }
    },
    {
      "key": "selectedOpAreaLabel",
      "type": "label",
      "text": "Selected Operational Area",
      "read_only": false,
      "hint_on_text": false,
      "text_color": "#000000",
      "openmrs_entity_parent": "",
      "openmrs_entity": "",
      "openmrs_entity_id": ""
    },
    {
      "key": "selectedOpAreaName",
      "type": "label",
      "text": "",
      "read_only": false,
      "hint_on_text": true,
      "text_color": "#000000",
      "openmrs_entity_parent": "",
      "openmrs_entity": "",
      "openmrs_entity_id": ""
    },
    {
      "key": "structureType",
      "openmrs_entity_parent": "",
      "openmrs_entity": "",
      "openmrs_entity_id": "",
      "type": "native_radio",
      "label": "Type of Structure",
      "options": [
        {
          "key": "Residential Structure",
          "text": "Residential Structure"
        },
        {
          "key": "Mosquito Collection Point",
          "text": "Mosquito Collection Point"
        },
        {
          "key": "Larval Breeding Site",
          "text": "Larval Breeding Site"
        },
        {
          "key": "Potential Area of Transmission",
          "text": "Potential Area of Transmission"
        }
      ],
      "value": "Residential Structure",
      "v_required": {
        "value": true,
        "err": "Please specify Type of structure"
      }
    },
    {
      "key": "physicalType",
      "openmrs_entity_parent": "",
      "openmrs_entity": "",
      "openmrs_entity_id": "",
      "type": "native_radio",
      "label": "Location Physical Type",
      "options": [
        {
          "key": "Home",
          "text": "Home"
        },
        {
          "key": "Hut",
          "text": "Hut"
        }
      ],
      "value": "Home",
      "relevance": {
        "step1:structureType": {
          "type": "string",
          "ex": "equalTo(., \"Residential Structure\")"
        }
      }
    },
    {
      "key": "structureName",
      "openmrs_entity_parent": "",
      "openmrs_entity": "",
      "openmrs_entity_id": "",
      "type": "edit_text",
      "hint": "Name of structure",
      "edit_type": "name"
    },
    {
      "key": "zoom_level",
      "type": "hidden",
      "openmrs_entity_parent": "",
      "openmrs_entity": "",
      "openmrs_entity_id": ""
    },
    {
      "key": "valid_operational_area",
      "type": "hidden",
      "openmrs_entity_parent": "",
      "openmrs_entity": "",
      "openmrs_entity_id": ""
    }
  ]
}
``` 

## Code setup
Please follow this guide to implement code set up and feed it with data
[Code set up and feed geowidget with data](https://gist.github.com/ekigamba/233fef5e63e19f41458123f9dbd0ffe9#how-to-feed-it-data)