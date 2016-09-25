# Gentle Dimmer

This smart app allows users to schedule dimmers for their dimmable light bulbs, and includes the ability to slowly "dim" the color of color-capable lights and temperature of temperature-capable lights.

_[Source for Gentle Dimmer](https://github.com/gladclef/SmartThingsPublic/tree/master/smartapps/smartthings/gentle-dimmer.src)_

## History

Gentle Dimmer is an extension of [[Gentle Wake Up]] by [vlaminck](https://github.com/vlaminck/SmartThingsPublic), with the additional features that [[gladclef|https://github.com/gladclef/SmartThingsPublic]] desired. Many of the features listed below were added by after this extension.

## Features

* nice user interface
* slowly dim lights over a period of time
* virtual controller device enable IFTTT logic with other apps
* start dimming at a given time, or when the hub mode is changed
* start from current value, or from specific value if light is off
* choose colors for color capable lights
* choose temperatures for temperature capable lights
* start from current color or temperature
* individual color/temperature settings available per light
* only start automagically when in one of the selected modes

### Planned, Desired, or Tabled Features

These are features that are either planned for a future release, desired by the developers or the community, or tabled (will not implement) until further notice.

#### Planned Features

* change start time, just for a day
* continue dimming timer if/when dimmers are turned off

#### Desired Features

* individual level settings available per light
* automatic synchronization with alarm clock
* user defined colors
* when something else changes color, temperature, or level, continue dimming from the new values

#### Tabled Features

* intermediate color

## Known Bugs

* does not perfectly replicate temperature in color
* does not start from correct color when set by temperature

## Releases Notes

* 0.9 Many of the features in the list above were added. The feature to set the color to blue or red when dimming starts was replaced by the feature to set the start and end colors. The interface was cluttered a bit to add the new features. Much of the old code was removed, and backwards compatibility was broken to allow for a cleaner code base.