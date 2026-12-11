# Dvě úrovně backtestu: Databázové jádro vs. simulace živé infrastruktury

Přechod strategie z historického backtestu do ostrého provozu bývá jedním z nejčastějších zdrojů tichých chyb v algoritmickém tradingu. Databázový backtest je jednorázový dávkový výpočet nad statickou tabulkou, zatímco živá strategie je stavový proces běžící v nekonečné smyčce nad reálným proudem dat. Stačí posunutý index, odlišná agregace svíčky na přelomu seance nebo kolize příkazů v OMS a produkční systém neobchoduje to, co bylo validováno ve výzkumu.

Teoreticky ideální řešení – mít jeden kód pro backtest i živý trh – v kvantitativním výzkumu naráží na výpočetní limity. Nad kompletní distribuovanou infrastrukturou nelze vyhodnotit statisíce hypotéz ani řádně zmapovat parametrický prostor. Tento výzkum dokumentuje dvoustupňovou architekturu testování, která oba světy odděluje a na konci ověřuje jejich 1:1 shodu.

![Architektura dvou úrovní backtestu](https://cichra-quant.cz/assets/architektura-dve-urovne-backtestu.webp)

### Klíčové principy architektury:

- **Databázová laboratoř (Úroveň 1 – Rychlost a determinismus):** Výzkumný engine nad lokální DuckDB databází (`tape_<tf>`) se zkompilovanou Numba JIT smyčkou. Pět let dat na CME futures (ES) vyhodnotí za méně než sekundu se stoprocentním bit-exact determinismem, což umožňuje masivní testování, optimalizaci i testy stability na posunutých timeframech.
- **Simulace produkčního stacku (Úroveň 2 – Bez zásahu do kódu):** Vlastní simulátor trhu a burzy (`sc_market_simulator`) nahrazuje Sierra Chart na totožných lokálních UDP a ZeroMQ rozhraních s identickým 58bajtovým binárním protokolem. Přibližně dvacet oddělených procesů (`market_data_engine`, `DataBoard`, `strategy_engine`, `OMS`, dvouvrstvý Risk Management a centrální `database_engine` v izolovaném `SIM` režimu) tak obchoduje historická data bez možnosti poznat, že nejde o živou burzu.
- **Dva režimy přehrávání (Turbo Replay vs. 1:1 Mirror):** *Turbo Multi-Year Replay* komprimuje svíčky nejdetailnějšího timeframu v portfoliu na 4 syntetické ticky s konzervativním pořadím extrémů a synchronizačním bracket handshakem pro rychlý audit parity napříč lety. *1:1 Wall-Clock Mirror* přemapovává surová ticková data (`tape_base`) na aktuální systémový čas PC včetně 100ms latence u tržních příkazů.
- **Nedeterminismus distribuovaných systémů:** Rozbor toho, proč opakované běhy nad sítí nezávislých procesů přinášejí drobné odchylky (plánování OS, fronty, souběhy více strategií) a jak tento mechanismus slouží k včasnému odhalení *race conditions* ještě před ostrým nasazením.

### Kompletní technický rozbor a srovnání dat

Kompletní popis obou vrstev, ukázku přemapování historického času na systémové hodiny, přehledovou srovnávací tabulku i reálné porovnání šesti produkčních strategií (databázový benchmark vs. živý simulátor v R-násobcích) najdete v celém výzkumu na mém webu.

🔗 **[Přečíst kompletní výzkum na cichra-quant.cz](https://cichra-quant.cz/posts/vektorovy-backtest-vs-simulace-ziveho-systemu/)**
