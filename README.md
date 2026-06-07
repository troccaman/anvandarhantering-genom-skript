# Användarhantering genom skript

Detta projekt innehåller ett Bash-skript för automatiserad användarhantering på Ubuntu Server.

Syftet med projektet är att öva på Bash-skriptning och grundläggande Linux-administration. Arbetet omfattar bland annat filinläsning, argumenthantering, root-kontroll, felmeddelanden till `stderr`, loggning och placering av administrativa skript enligt FHS.

Skriptet använder en CSV-fil som indata och utför användarhantering automatiskt.

## Vad projektet gör

Skriptet `user_mngt`:

- läser in användare från en CSV-fil
- skapar användarnamn automatiskt
- lägger till användare vid operationen `add`
- sätter lösenord för nya användare
- tar bort användare och hemkatalog vid operationen `remove`
- skriver lyckade åtgärder till en loggfil
- kontrollerar att skriptet körs som root
- kontrollerar att exakt ett argument anges
- kontrollerar att argumentet pekar på en vanlig fil

## CSV-format

Indatafilen ska innehålla fyra fält per rad:

```csv
förnamn,efternamn,lösenord,operation
```

Exempel:

```csv
maja,bergstrom,blueberry,add
gustav,holm,harbor,remove
albin,sandberg,snowflake,add
```

Fältet `operation` kan vara:

```text
add
remove
```

## Användarnamn

Användarnamn skapas av de tre första bokstäverna i förnamnet och de tre första bokstäverna i efternamnet.

Exempel:

```text
maja bergstrom → majber
filip nyberg → filnyb
albin sandberg → albsan
```

## Installation

Skriptet är tänkt att placeras i:

```text
/usr/local/sbin/user_mngt
```

Kopiera skriptet dit:

```bash
sudo cp user_mngt /usr/local/sbin/user_mngt
```

Gör skriptet körbart:

```bash
sudo chmod +x /usr/local/sbin/user_mngt
```

## Körning

Kör skriptet med CSV-filen som argument:

```bash
sudo /usr/local/sbin/user_mngt indata.csv
```

Eftersom skriptet skapar och tar bort användarkonton måste det köras med root-rättigheter.

## Loggning

Lyckade operationer loggas till:

```text
/var/log/user_mngt.log
```

Exempel på loggrad:

```text
Add majber
Setting password for majber
Remove albsan
```

## Filer i projektet

```text
user_mngt      Bash-skriptet som hanterar användarna
indata.csv     Exempel på CSV-fil med användare och operationer
loggfil.txt    Exempel på loggutskrift från körning
```

## Felhantering

Skriptet hanterar bland annat följande fel:

- om skriptet inte körs som root
- om inget argument anges
- om fler än ett argument anges
- om argumentet inte är en vanlig fil
- om operationen i CSV-filen inte är `add` eller `remove`
- om en användare inte kan skapas eller tas bort
