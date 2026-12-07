# Bitbot – Paper-Trade live

Einfache Live-Ansicht der Kraken-Paper-Trades von Bitbot.

**Seite:** https://engobitbot.github.io/Bitbot/

Das ist Spielgeld (Paper-Trading), kein echtes Geld.

Die Seite zeigt oben das Konto (Gesamt und Plus/Minus seit 10.000 $), darunter immer den Bitcoin-Kurs live (Kraken, inkl. Änderung, Hoch/Tief und Mini-Chart mit wählbarem Zeitraum von 24 Stunden bis 10 Minuten), den Status von Bitbot, offene Trades mit Verkaufen-Button, eine kleine Marktübersicht und die letzten geschlossenen Trades.

Die Trade-Daten kommen aus `position.json` neben der Seite (etwa einmal pro Minute). Kurse kommen öffentlich von Kraken (WebSocket und REST), ohne API-Schlüssel.
