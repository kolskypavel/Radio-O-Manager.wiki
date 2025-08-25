# Kategorie
Kategorie jsou definovány podle věku a pohlaví, nicméně závodníky je možné zařadit do jakékoli kategorie. Kategorie lze přidat ručně, importovat ze souboru nebo vytvořit z dat načtených ze čtečky. Každá kategorie má své kontroly a může mít i další vlastnosti (typ závodu, délka, převýšení, pásmo), které se liší od závodu (např. jedna kategorie může běžet jinou disciplínu než ostatní).

## Ruční úprava
Jediným povinným parametrem každé kategorie je její název, který musí být v rámci závodu jedinečný. Ostatní parametry (délka, převýšení, maximální věk...) jsou volitelné, ale mohou být zobrazeny ve výsledcích. Závodníci mohou být do kategorií také přiřazeni automaticky podle pohlaví a věku.

<img width="415" height="582" alt="wiki_categories_00" src="https://github.com/user-attachments/assets/4fd8cc21-9422-452c-9e65-e74414bec19c" />

### Kontroly
Kontroly se zadávají jako SI kódy oddělené mezerami. Divácká kontrola (používaná ve sprintu) se označuje `!` (např. `36!`), maják se označuje `B` (např. `99B`). Označení divácké lze použít pouze u sprintového závodu.

* Příklad klasika: `31 32 33 34 35 99B`
* Příklad sprint: `31 32 36! 41 42 43 99B`
* Příklad orientační běh: `121 189 293 211 121 100`

Každý vstup je validován a při chybách jsou zobrazeny podrobné chybové zprávy.

## Import ze souboru
Kategorie lze importovat ze souboru, a to pomocí formátu specifikovaného v sekci Formáty dat.  
1. Otevřete dialog pro import dat v nabídce a zvolte možnost kategorií a datový formát.  
2. Klikněte na tlačítko „Importovat“, vyberte soubor s kategoriemi a potvrďte.  
3. Data budou zobrazena v náhledu, kliknutím na OK potvrdíte import.

Kategorie se stejným názvem **budou přepsány daty ze souboru!**

<img width="456" height="259" alt="wiki_categories_01" src="https://github.com/user-attachments/assets/9344489a-6276-451c-8d4a-0484e5b3fb84" />
<img width="401" height="370" alt="wiki_categories_02" src="https://github.com/user-attachments/assets/27889c0c-e22a-41b5-a8e6-180ff542cca6" />

## Vytvoření standardních kategorií
ARDF Manager podporuje vytváření kategorií na základě předdefinovaných pravidel. V současné době jsou podporovány předvolby kategorií IARU a české kategorie. Stačí kliknout na „Vytvořit standardní kategorie“ v nabídce a vybrat požadovanou předvolbu – kategorie budou automaticky vytvořeny.

<img width="430" height="227" alt="wiki_categories_03" src="https://github.com/user-attachments/assets/9df60d52-16f4-4570-a3db-c79895a9175f" />
<img width="397" height="235" alt="wiki_categories_04" src="https://github.com/user-attachments/assets/6a9a3272-9ea7-45f7-a92b-3168bc0de96e" />

## Správa aliasů
Každý SI kód může mít svůj vlastní alias (např. F1). Alias musí být jedinečný. Použití aliasů ve výsledcích lze zapnout nebo vypnout v globálním nastavení.  
Aliasové názvy se spravují v dialogu „Správa aliasů“, který je dostupný ve fragmentu kategorie.

<img width="399" height="225" alt="wiki_categories_05" src="https://github.com/user-attachments/assets/271ee11e-78fd-41e7-a85f-5ea181bbd8ac" />
<img width="416" height="407" alt="wiki_categories_06" src="https://github.com/user-attachments/assets/4772b465-f006-4e97-836e-7591736198eb" />

## Změna pořadí kategorií
Pořadí kategorií ve výsledcích a exportech můžete změnit pomocí šipek nahoru a dolů vpravo u každé kategorie.

<img width="446" height="129" alt="wiki_categories_07" src="https://github.com/user-attachments/assets/928a6b06-1e07-4305-8196-b110c0418a61" />
