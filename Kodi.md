### load components
_(homeassistant_media_player)_
```
external_components:
  - source:
      type: git
      url: https://github.com/landonr/homeThing
      ref: main
    refresh: 0s
    components: [homeThing]
  - source:
      type: git
      url: https://github.com/landonr/esphome-components
      ref: main
    refresh: 0s
    components: [
      homeassistant_component,
      homeassistant_media_player
    ]
```

### set up media player
```
media_player:
  - platform: homeassistant_media_player
    name: Kodi
    entity_id: "media_player.kodi_desktop" ## replace with your home assistant entity id
    id: media_player_kodi
    type: kodi
```