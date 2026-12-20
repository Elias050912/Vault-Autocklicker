# Vault AutoClick (Fabric, Minecraft Java 26.3)

Clientseitige Mod: Du zielst mit einem Trial Key in der Hand auf einen Vault.
Sobald das angezeigte Item in deiner Liste steht (Standard: Heavy Core), klickt die Mod automatisch Rechtsklick.

## Bauen
Voraussetzung: JDK 25 und Gradle 9.6 oder neuer (oder ein Gradle-Wrapper).
    gradle build
Die fertige Mod liegt danach in build/libs/vault-autoclick-1.0.0+26.3.jar
(nicht die -sources.jar). In den mods-Ordner kopieren, dazu Fabric Loader 0.19.5+ und Fabric API 0.165.0+26.3.

## Einstellen
Nach dem ersten Start: config/vault-autoclick.json
- enabled: Mod an/aus
- requireKeyInHand: nur mit Trial Key in der Hand klicken
- targetItems: Liste von Item-IDs, z. B. ["minecraft:heavy_core", "minecraft:enchanted_golden_apple"]
- cooldownTicks: Pause zwischen Klicks (20 = 1 Sekunde)
Aenderungen greifen nach einem Neustart des Spiels.
