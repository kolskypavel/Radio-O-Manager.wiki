# Závodníci
Tento fragment umožňuje rychlou správu závodníků v závodě. Tabulka má čtyři různé pohledy:
- Přehled
- Startovka
- Na trati
- V cíli

Některé pohledy skrývají nebo zobrazují určité sloupce. Pohled **V cíli** je seřazen podle času načtení čipu, pohled **Na trati** podle vylosovaného startovního času závodníka. Pokud má závodník nastavený vylosovaný čas, aplikace automaticky vypočítá aktuální čas běhu a zbývající čas do konce jeho časového limitu.

<img width="427" height="412" alt="wiki_competitors_00" src="https://github.com/user-attachments/assets/1904f689-45a5-43bb-ba77-f1b74e125b95" />

## Ruční úprava
Povinné údaje jsou jméno, příjmení a unikátní startovní číslo (automaticky se přiřadí, pokud není nastaveno). SI čip není nutné zadávat, ale pokud je uveden, musí být jedinečný. Pokud je připojena čtečka SI čipů a čip byl načten, jeho číslo lze automaticky vložit kliknutím na ikonu na konci řádku.

<img width="396" height="593" alt="wiki_competitors_01" src="https://github.com/user-attachments/assets/c0825cb8-a0b4-40ba-b5b6-7bdc971b9044" />

## Import ze souboru
Import závodníků funguje podobně jako import kategorií, pomocí dialogu pro import dat. Vyber vhodný formát a otevři požadovaný soubor kliknutím na tlačítko Import. Po zobrazení náhledu prvních pěti záznamů a kontrole validity klikni na OK – závodníci se automaticky naimportují. Pokud kategorie uvedená v souboru zatím neexistuje, bude vytvořena.

## Automatické přiřazení kategorií
Pokud máš závodníky s uvedeným rokem narození, ale bez kategorie (např. po importu), můžeš jim automaticky přiřadit věkovou kategorii. K tomu musí mít kategorie nastavený maximální věk.

Klikni na tlačítko **Automaticky přiřadit kategorie** a otevře se potvrzovací dialog. Ujisti se, že máš správně uvedené pohlaví u závodníků, protože tento krok nelze vrátit zpět. Kliknutím na OK se kategorie přiřadí.

## Smazání všech závodníků
Pokud chceš ze závodu smazat všechny závodníky, klikni na příslušnou možnost v menu. Ujisti se, že víš, co děláš – tento krok **nelze vrátit zpět**! Po potvrzení dialogu budou všichni závodníci ze závodu odstraněni.
