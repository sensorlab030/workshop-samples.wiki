## Installeer SensorBridge

* [Mac](https://github.com/sensorlab030/sensorbridge-client/releases/download/v1.0.0/SensorBridge.dmg)
* [Windows](https://github.com/sensorlab030/sensorbridge-client/releases/download/v1.0.0/SensorBridge.zip)

## Sensordata verkrijgen

### 1. Sluit de Arduino met het SensorShield aan via USB
Prik ook alvast een sensor in het SensorShield.

### 2. Open SensorBridge
Herstart de applicatie indien deze al gestart was vóór het aansluiten van de Arduino.

### 3. Seriële poort
Selecteer de juiste poort. Mac-gebruikers moeten zoeken naar ‘cu.usbmodem’ en voor Windows-gebruikers is het waarschijnlijk ‘COM’ + een nummer. Je kan ze altijd uitproberen als je het niet zeker weet. Zodra er een waarde binnenkomt op je scherm heb je de goede geselecteerd.

### 4. Setup
Selecteer jouw gewenste data-output.
* Websocket (voor Processing)
* CSV-bestand (voor RAWGraphs)
* JSON-bestand

Voor Websockets is een interval van 20ms ideaal.
Voor CSV en JSON is 100ms geadviseerd.

### 5. Start capture
Zodra je op 'Start capture' drukt wordt er data doorgevoerd. Vergeet niet om de capture te stoppen om je data in een CSV- of JSON-bestand op te slaan.
