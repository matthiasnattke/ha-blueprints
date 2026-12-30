<p align="center">
  <img src="https://raw.githubusercontent.com/matthiasnattke/ha-blueprints/main/images/icon.png" alt="" width="96" height="96">
</p>

# Home Assistant Blueprints

Small automations for everyday comfort at home.

| Blueprint | What it does | Import |
|---|---|---|
| **Window open – ventilation reminder** | Push notification when a window has been open for a while and it is cold outside; a second reminder later; the notification disappears when the window closes. Works with contacts and with the “open window detected” sensor of radiator thermostats. | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fmatthiasnattke%2Fha-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fwindow_open_ventilation_reminder.yaml) |
| **High humidity – ventilation reminder** | Push notification when the humidity in a room stays high (kitchen, bathroom); clears itself when the air is dry again. | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fmatthiasnattke%2Fha-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fhumidity_ventilation_reminder.yaml) |
| **Mosquito light guard** | In summer, the lights switch off when the balcony door opens and come back exactly as before when it closes. While the door is open, any light is limited to a low brightness – also when switched on by a scene or a wall switch. | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fmatthiasnattke%2Fha-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fmosquito_light_guard.yaml) |
| **Sensor spike alert** | Notification when a sensor reports an impossible value (e.g. a UV index of 14 for a few seconds), so the long-term statistics can be corrected before the spike becomes the yearly maximum. | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fmatthiasnattke%2Fha-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fsensor_spike_alert.yaml) |
| **Weather station silent – alert** | Push notification when a weather station stops sending, usually because the batteries of the outdoor unit are empty. Tells apart *outdoor unit silent* and *no data at all*, stays quiet at night and disappears when data returns. | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fmatthiasnattke%2Fha-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fweather_station_silence_alert.yaml) |

Requirements: Home Assistant 2025.1 or newer. The ventilation reminders and the weather station alert need the Home Assistant Companion app on a phone.

## Notes

- **Mosquito light guard:** choose single lights, not light groups, so each lamp can be limited on its own. The lights are remembered with a temporary scene and restored when the door closes.
- **Sensor spike alert:** set *Impossible above* to a value the sensor can never really reach where you live (UV index in central Europe: 11). With *Only short spikes* the alert only fires when the value drops again within that time.
- **Weather station silent:** choose an outdoor sensor that reports often (wind speed is ideal). If the station normally sends only every 10 or 15 minutes, set *Silent for at least* well above that. Some integrations mark sensors as unavailable only after a while, so the alert can come later than the set time.

## Deutsch

- **Lüftungs-Erinnerung bei offenem Fenster:** Hinweis aufs Handy, wenn ein Fenster lange offen ist und es draußen kalt ist; verschwindet beim Schließen. Funktioniert auch mit der Fenster-offen-Erkennung von Heizkörperthermostaten.
- **Lüftungs-Erinnerung bei hoher Luftfeuchte:** Hinweis, wenn die Luft in einem Raum länger feucht bleibt.
- **Mückenschutz-Licht:** Im Sommer geht beim Öffnen der Balkontür das Licht aus und beim Schließen wieder an wie vorher; solange die Tür offen ist, leuchtet jede Lampe nur gedimmt.
- **Wetterstation sendet nicht:** Hinweis aufs Handy, wenn die Station nichts mehr sendet, meist wegen leerer Batterien. Unterscheidet Außeneinheit und Totalausfall und verschwindet, sobald wieder Daten kommen.
- **Sensor-Ausreißer melden:** Meldung bei einem unmöglichen Messwert, damit die Statistik korrigiert werden kann.

Die Texte der Benachrichtigungen lassen sich beim Einrichten auf Deutsch ändern.

## License

MIT – see [LICENSE](LICENSE).
