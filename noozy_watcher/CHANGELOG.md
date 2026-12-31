# 1.0.16

- Předává mezi PC a telefonem i plán tisku, který sis na PC poskládal sám.

# 1.0.15

- Nová stránka Watcheru: tiskárny jako karty se stavem, průběhem tisku, teplotami a cívkami. Zásuvku přiřadíš přímo
  u tiskárny klepnutím na dlaždici, na které je vidět, kolik zrovna odebírá.
- Tiskárna se umí vypnout i po delší nečinnosti, nejen po dotištění. Zapíná se v Noozy u tiskárny (Nastavit hlídání,
  Vypínat tiskárnu sama) a funguje i při vypnutém PC. Vypne se až po vychladnutí.
- Záznam má vlastní stránku.

# 1.0.14

- Zásuvky: na stránce Watcheru přiřadíš tiskárně chytrou zásuvku, která měří spotřebu, a čidlo teploty a vlhkosti. Noozy
  na PC i v telefonu pak ukáže příkon, kolik elektřiny vzal který tisk a kolik celá dílna, a zásuvku umí vypnout a zapnout.
- Vypnutí tiskárny, která netiskne, proběhne hned. Když tiskne, Noozy se nejdřív zeptá.
- Na přání vypne tiskárnu po dotištění, až vychladne. Zapíná se v Noozy u každé tiskárny zvlášť, samo nic nevypíná.
- Upozornění, když tiskárna topí a netiskne nebo když zásuvka během tisku přestane odpovídat. V Noozy jde přidat i mez
  příkonu a doba, po kterou smí stát zapnutá bez práce.
- Nové události pro automatizace, začínají na `plug_`.
- Watcher k tomu potřebuje přístup k Home Assistantu. Co s ním dělá, je v dokumentaci v části Zásuvky.
- Bambu Lab: jednotka AMS HT se dřív ztratila, teď se její slot ukazuje.
- Nová verze dat (42) kvůli Noozy na PC 1.1.0 a v telefonu 1.0.0. Aktualizuj všechno společně, jinak se spojení
  pozastaví, dokud nemají stejnou verzi.

# 1.0.13

- Nová entita Údržba po termínu: kolik úkonů na tiskárnách čeká a které to jsou. Úkony a jejich intervaly se nastavují
  v Noozy na PC nebo v telefonu.
- Nová verze dat kvůli Noozy na PC 1.0.94 a v telefonu 0.929. Aktualizuj všechno společně, jinak se spojení pozastaví,
  dokud nemají stejnou verzi.

# 1.0.12

- Watcher spuštěný dřív než Mosquitto se k Home Assistantu připojí sám, restart už není potřeba.
- Entita cívky, kterou jsi sundal při vypnutém Watcheru, z Home Assistantu zmizí. Staré nedostupné entity z dřívějška
  je potřeba jednou smazat ručně.
- Nové entity: Dochází filament, Sklad celkem, Spotřeba tento měsíc, Spojení s PC a poslední tisk každé tiskárny.
- Nové volby: jazyk entit, hranice „dochází“, co posílat, vlastní MQTT broker a stav tiskáren jiných než Bambu.
- Nové blueprinty: tisk hotový, dochází filament, tisky čekají na odečet. „Málo filamentu“ má hotový text zprávy.
- Stránka Watcheru nesmaže vložený párovací odkaz.

# 1.0.11

- Nová verze dat kvůli Noozy na PC 1.0.85 a v telefonu 0.923. Aktualizuj všechno společně, jinak se spojení pozastaví, dokud nemají stejnou verzi.

# 1.0.10

- Když má Noozy na PC nebo v telefonu jinou verzi než Watcher, stránka Watcheru napíše, co je potřeba aktualizovat.
  Data jsou v pořádku, po aktualizaci se spojení obnoví samo.
- Drobné opravy chyb.

# 1.0.9

- Drobné opravy chyb.

# 1.0.8

- Patří k Noozy s databází 38 (kalibrace filamentu podle tiskárny a trysky). Aktualizuj spolu s Noozy na PC
  a v telefonu, jinak se spolu nespojí.

# 1.0.7

- Patří k Noozy s databází 37 (střed náplně u refillu). Aktualizuj spolu s Noozy na PC a v telefonu, jinak se
  spolu nespojí.

# 1.0.6

- Tisk, který Watcher viděl celý, odečte Noozy po zapnutí počítače samo, i když AMS přepnul na záložní cívku.
- `print_finished` obsahuje i sloty a cívky, ze kterých se tisklo.
- Během tisku Bambu drží Watcher jedno spojení a jen poslouchá. Tiskárnu to zatěžuje méně a zachytí se každé
  přepnutí AMS.

# 1.0.5

- Watcher si pamatuje sloty, ze kterých se během tisku tisklo. Když AMS přepne na záložní cívku, Noozy se při odečtu
  zeptá, které cívky se dotiskly.

# 1.0.4

- Tisk poslaný z Orcy se už nezapíše dvakrát nebo třikrát.
- Soubor, který se do tiskárny jen nahrál a netiskl, se nenabízí jako tisk.
- Změny stavu tiskárny jsou vidět v záznamu na stránce Watcheru.

# 1.0.3

- Databáze 36. Aktualizuj spolu s Noozy v počítači.

# 1.0.2

- Databáze 35. Aktualizuj spolu s Noozy v počítači.

# 1.0.1

- Po zapnutí počítače se Watcher připojí do 10 s, dřív to mohlo trvat i minutu.

# 1.0.0

- První verze: Bambu, Klipper/Moonraker, OctoPrint, PrusaLink, Creality a Elegoo.
