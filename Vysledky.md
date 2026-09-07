# Výsledky
Přehled výsledků zobrazuje všechny výsledky v závodě, seskupené podle kategorií. Pořadí kategorií lze upravit v části kategorie.  
Výsledky, které byly upraveny (nebo vytvořeny ručně), jsou označeny `*`.

Pokud u závodníka není zobrazeno místo, závodník má jiný status než validní (nastaveno buď automaticky, nebo manuálně). Status může být jeden z následujících:

* OK – validní
* MP – chybné ražení (pro OB)
* DNS – nestartoval
* DNF – nedokončil
* DSQ – diskvalifikován
* NR – nehodnocen (méně než 2 kontroly u klasiky)
* OVT – překročení limitu
* UNF – neoficiální (nezapočítává se do oficiálních výsledků)

## Export výsledků
Výsledky lze exportovat pomocí dialogu pro export výsledků. Po výběru požadovaného formátu stačí kliknout na tlačítko exportu a poté vybrat cílové umístění a název souboru.

Surová data z vyčítání se používají pro manuální zpracování dat z čipů. Specifikace formátu je definována v sekci [Formáty dat](https://github.com/kolskypavel/ARDF-Manager_mobile/wiki/Formaty_dat).

<img width="426" height="241" alt="wiki_results_01" src="https://github.com/user-attachments/assets/2131b1bd-2f98-49a6-a7d5-9cd9f8ff6646" />
<img width="326" height="341" alt="wiki_results_02" src="https://github.com/user-attachments/assets/c34cc0a9-1895-4736-b92b-9de75cb8dccb" />

## Výsledková služba
Výsledková služba průběžně odesílá výsledky do online služby pro zveřejnění. Výsledek musí být spojen s daným závodníkem, aby mohl být odeslán do výsledkové služby. Pro použití ROBis je třeba nastavit Race API klíč v závodě. Pokud je výsledková služba zapnuta, ikona zezelená.

Vyberte příslušný typ a aktivujte výsledkovou službu. Každých X sekund se všechny neodeslané výsledky odešlou na server a případné chyby se zobrazí. Tlačítko `Odeslat výsledky znovu` automaticky odešle všechny výsledky v závodě znovu. U podporovaných služeb lze manuálně nahrát startovky či konečné výsledky pomocí daných tlačítek. 

<img width="390" height="608" alt="wiki_results_03_cz" src="https://github.com/user-attachments/assets/9a2e3b2b-0481-46f6-81a1-08b38422c9e4" />

Pokud chcete použít jinou službu, kterou zatím program nepodporuje, otevřete příslušný [issue](https://github.com/kolskypavel/Radio-O-Manager/issues) (nebo ještě lépe - implementujte v kódu a otevřete pull request :D).


## Tisk výsledků
Pokud je tisk nastaven a tiskárna připojena, lze výsledky závodu vytisknout pomocí ikony tiskárny. Více informací o tisku najdete [zde](https://github.com/kolskypavel/ARDF-Manager/wiki/Tisk).
