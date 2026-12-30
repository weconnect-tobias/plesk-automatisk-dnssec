# Automatisk DNSSEC för Plesk

Plesk-tillägg som inför och sköter DNSSEC för `.se`- och `.nu`-domäner. Det signerar domänerna i Plesk, publicerar CDS så att registret lägger in DS av sig självt, och stänger av DNSSEC i rätt ordning så att ingen domän slutar fungera på vägen.

*A Plesk extension that signs .se and .nu domains, publishes CDS records and safely turns DNSSEC off again. The interface is in Swedish.*

![Översikten i Plesk med läget för varje domän](bilder/oversikt.png)

## Varför det behövs

Plesk kan signera en domän, men DS-posten måste sedan in hos registret. Internetstiftelsen hämtar den automatiskt för `.se` och `.nu` om zonen innehåller CDS. På servrar där BIND sköter signeringen med `auto-dnssec` publiceras ingen CDS av sig själv.

Att stänga av är känsligare. Försvinner signaturerna medan DS finns kvar hos registret slutar domänen att fungera för alla som validerar DNSSEC. Tillägget upptäcker när någon stänger av DNSSEC i Plesk, signerar tillfälligt igen med samma nycklar och väntar tills DS är borta.

## Funktioner

- **Översikt** med läget för varje domän, vad som händer härnäst och vilka domäner som behöver åtgärd.
- **Automatisk signering** med ECDSA P-256, med ett tak för antalet nya domäner per timme.
- **CDS** publiceras först när alla namnservrar har samma signerade zon.
- **Säker avstängning**, även när en kund stänger av DNSSEC direkt i Plesk.
- **Åtgärder per domän:** kontrollera, slå på, stäng av, undanta och ta över från en annan Plesk-server.
- **Händelselogg** över allt som har ändrats.
- **Uppdatering med en knapp**, eller automatiskt varje natt. Bara paket med giltig signatur installeras.

Bara administratören ser tillägget. Kunderna använder Plesks vanliga DNSSEC-sida.

## Krav

- Plesk Obsidian 18.0.60 eller senare på Linux. Utvecklat för Ubuntu 24.04 med BIND 9.18.
- Plesk-servern är DNS-master.
- Tilläggen **Plesk DNSSEC** och **Slave DNS Manager**.
- `bind9-dnsutils`, `bind9-utils` och Python 3.
- Slavservrar som svarar över TCP.

## Installation

Kopiera adressen till zip-filen i den [senaste versionen](https://github.com/weconnect-tobias/plesk-automatisk-dnssec/releases/latest) och kör på Plesk-servern:

```
sudo plesk bin extension --install-url ADRESS
```

Inget ändras i DNS vid installationen. Öppna **Automatisk DNSSEC** i Plesks vänstermeny och gör så här:

1. Ange dina egna namnservrar under **Inställningar**. Förvalet är Websprings, och domäner med andra namnservrar hoppas över.
2. Välj några få domäner att börja med.
3. Tryck på **Kontrollera alla** i översikten. Det visar vad som skulle hända utan att ändra något.
4. Slå på schemat. Skriptet körs då varje timme.

Registret lägger in DS efter drygt tre dygn. Läget hos registret går att följa på [cds.registry.se](https://cds.registry.se).

> [!WARNING]
> Vänta med den domän som dina egna namnservrar ligger under. Ett fel där kan påverka alla domäner som använder dem. Undanta den i översikten tills resten fungerar.

## Avstängning och DS

När DNSSEC stängs av tar tillägget bort CDS och lägger in TXT-posten `_dnssec-avsluta` med värdet `ta-bort-ds`. DS måste sedan tas bort hos registret via registraren. Det gör du för hand, eller med ett eget skript som letar efter TXT-posten. Tre timmar efter att DS är borta stängs signeringen av.

Den som ångrar en avstängning som gjordes i Plesk tar bort TXT-posten innan DS är borta. Då behålls DNSSEC.

## Från kommandoraden

Allt arbete görs av skriptet `cds-dnssec`, som även går att köra för hand:

```
sudo cds-dnssec                    # visa läget, ändra ingenting
sudo cds-dnssec --kor              # gör det som behövs
sudo cds-dnssec --bara DOMÄN       # visa bara en domän
sudo cds-dnssec --sla-pa DOMÄN
sudo cds-dnssec --stang-av DOMÄN
```

Inställningar, undantag och kopior av nycklar ligger i `/etc/cds-dnssec`. Loggen visas med `sudo journalctl -u cds-dnssec`.

## Uppdatering och avinstallation

Tillägget söker efter nya versioner här på GitHub och visar en knapp när det finns en. Varje version är signerad, och paket med fel signatur, fel kontrollsumma eller ett äldre versionsnummer installeras inte.

Avinstalleras tillägget försvinner bara gränssnittet. Skriptet och schemat är kvar med flit, eftersom en signerad domän annars kan sluta fungera om någon stänger av DNSSEC i Plesk. Stoppa schemat så här när inga domäner längre är signerade:

```
sudo systemctl disable --now cds-dnssec.timer cds-dnssec-snabb.timer cds-dnssec-snabb.path
```

## Källkod

Källkoden är läsbar i varje paket. Packa upp zip-filen för att granska den. Gränssnittet är PHP och JavaScript, och skriptet är Python utan externa beroenden.
