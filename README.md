# M-j-ro-n-kov-na-t-ma-zapojen-LED-p-sk-v-kuchyni.-

Zadání: 
1. Cíl vašeho ročníkového projektu. Můžete jej popsat i ve stylu zadání.
2. Zdokumentovat současný stav: fotky, videa, stručný popis, schémata, současná podoba programu... (záleží na tom, jaký máte projekt). Pokud zpracováváte zakázku, nebo zadání od firmy, vynechte knowhow a další citlivé informace. V tomto případě je dobré konzultovat se zadavatelem.
3. Pokud pracujete v týmu (připomínám, že předem musím schválit, jinak projekt neuznám), tak uveďte členy.
4. Citace, viz výše. (V mém případě doporučit literární zdroje (doporučený zdroj, z kterého se lze učit))

---

# Ročníkový projekt – LED osvětlení kuchyně

## 1. Úvod

Pro svůj ročníkový projekt jsem si vybral téma z oblasti elektrotechniky. Rozhodl jsem se vytvořit LED osvětlení pod kuchyňskou poličku, které slouží k lepšímu osvětlení pracovní plochy.

Cílem bylo vytvořit funkční a estetické osvětlení, které bude jednoduše ovladatelné pomocí klasického vypínače. K napájení jsem použil LED pásek na 12 V DC a odpovídající napájecí zdroj.

Při realizaci jsem řešil především vedení kabeláže, umístění napájecího zdroje, instalaci LED pásku a bezpečnost celého zapojení.

## 2. Použité komponenty

K realizaci jsem použil:

| Komponenta | Parametry / využití |
|---|---|
| LED napájecí zdroj | LPV5-12-36, 12 V DC, 36 W |
| LED pásek | 12 V DC, přibližně 20 W |
| Krycí lišta | Zakrytí a ochrana LED pásku |
| Elektrické vodiče | Propojení jednotlivých částí |
| Klasický vypínač | Zapínání a vypínání osvětlení |

## 3. Princip zapojení

Osvětlení funguje na principu převodu síťového napětí 230 V AC na stejnosměrné napětí 12 V DC.

Po zapnutí klasického vypínače je napájen LED zdroj, který převede síťové napětí na 12 V DC. Toto napětí je následně přivedeno k LED pásku, který začne svítit.

Zjednodušené schéma zapojení:

```text
230 V AC
    |
    v
Klasický vypínač
    |
    v
LED zdroj LPV5-12-36
    |
    v
12 V DC
    |
    v
LED pásek (20 W)
```

## 4. Postup realizace

### 4.1 Příprava

Nejdříve jsem si naplánoval, kam LED osvětlení umístím a kudy povedu kabeláž. Rozhodl jsem se využít spodní část kuchyňské poličky, aby světlo dobře osvětlovalo pracovní plochu.

Také jsem vybral vhodné místo na poličce pro umístění napájecího zdroje.

### 4.2 Vedení kabeláže

Za kuchyňskou poličkou jsem vytvořil otvor pomocí vrtačky, kterým jsem následně protáhl potřebnou kabeláž směrem k napájecímu zdroji.

Při vrtání bylo nutné dávat pozor na případné skryté elektrické rozvody a další vedení ve stěně.

Kabeláž jsem vedl tak, aby nebyla zbytečně viditelná a nepřekážela při používání kuchyně.

### 4.3 Instalace napájecího zdroje

Na poličku jsem umístil napájecí zdroj LPV5-12-36. Ten slouží k převodu napětí 230 V AC na 12 V DC, které potřebuje použitý LED pásek.

Zdroj má maximální výkon 36 W, zatímco LED pásek má přibližný příkon 20 W. Zdroj tedy není zatěžován na maximální výkon a má dostatečnou výkonovou rezervu.

Při umístění jsem dbal na to, aby měl zdroj dostatečné podmínky pro chlazení a nebyl vystaven vlhkosti.

### 4.4 Instalace LED pásku

Od napájecího zdroje jsem následně vedl kabeláž pod poličku, kde jsem nainstaloval LED pásek.

Samotný pásek jsem schoval do krycí lišty, která ho chrání před prachem a mechanickým poškozením. Zároveň zlepšuje vzhled celé instalace a pomáhá rovnoměrněji rozptylovat světlo.

Při zapojování bylo nutné dodržet správnou polaritu, tedy propojit kladný a záporný pól odpovídajících vodičů.

### 4.5 Kontrola a vyzkoušení

Po dokončení instalace jsem zkontroloval zapojení, upevnění LED pásku a stav kabeláže.

Následně jsem osvětlení vyzkoušel pomocí klasického vypínače a ověřil, že LED pásek správně svítí.

## 5. Bezpečnost práce

Při práci s elektřinou je nutné dodržovat bezpečnostní pravidla. I když LED pásek pracuje pouze s napětím 12 V DC, napájecí zdroj je připojen k síťovému napětí 230 V AC.

Základní bezpečnostní pravidla:

- Před prací na elektrickém zapojení vždy odpojit napájení.
- Ověřit beznapěťový stav vhodnou měřicí pomůckou.
- Nikdy nemanipulovat s odkrytými vodiči pod napětím.
- Používat nepoškozené a správně dimenzované vodiče.
- Zajistit kvalitní izolaci všech spojů.
- Dodržovat správnou polaritu na straně 12 V DC.
- Zabránit zkratování vodičů.
- Nepřetěžovat napájecí zdroj.
- Zajistit dostatečné chlazení zdroje.

Důležité je také upozornit, že zásahy do pevné elektroinstalace 230 V, například zapojení vypínače nebo síťového vstupu zdroje, musí provádět osoba s odpovídající odbornou způsobilostí.

Při vrtání je potřeba dávat pozor na skryté elektrické kabely a potrubí. Doporučuje se také používat ochranné brýle.

## 6. Základní výpočty

Pro výpočet elektrického výkonu používáme vzorec:

**P = U × I**

Kde:
- P je výkon ve wattech (W).
- U je napětí ve voltech (V).
- I je proud v ampérech (A).

Použitý LED pásek má přibližný příkon 20 W a napájecí napětí 12 V.

Výpočet proudu:

I = P / U

I = 20 / 12

**I ≈ 1,67 A**

Napájecí zdroj má maximální výkon 36 W a maximální výstupní proud 3 A. Pro použitý LED pásek je tedy výkonově dostačující.

## 7. Video ukázka

[[▶ Přehrát / stáhnout video LED osvětlení]([[[led-osvetleni.mp4](https://github.com/Hanusda1/M-j-ro-n-kov-na-t-ma-zapojen-LED-p-sk-v-kuchyni.-/releases/download/Video-LEDky/led-osvetleni.mp4)](https://github.com/Hanusda1/M-j-ro-n-kov-na-t-ma-zapojen-LED-p-sk-v-kuchyni.-/releases/download/v1.0/led-osvetleni.mp4)](https://github.com/Hanusda1/M-j-ro-n-kov-na-t-ma-zapojen-LED-p-sk-v-kuchyni.-/releases/download/Video-LEDky/led-osvetleni.mp4))](https://github.com/Hanusda1/M-j-ro-n-kov-na-t-ma-zapojen-LED-p-sk-v-kuchyni.-/releases/download/Video-LEDky/led-osvetleni.mp4)

## 8. Výsledek a závěr

Výsledkem projektu je funkční LED osvětlení pod kuchyňskou poličkou, které lze ovládat pomocí klasického vypínače.

Podařilo se mi vést kabeláž tak, aby byla co nejméně viditelná, umístit napájecí zdroj a nainstalovat LED pásek do ochranné krycí lišty.

Při realizaci jsem získal praktické zkušenosti s LED osvětlením, napájecími zdroji, vedením kabeláže a základními elektrickými výpočty.

Zároveň jsem si uvědomil důležitost dodržování bezpečnostních pravidel při práci s elektrickým proudem.

S výsledkem jsem spokojený, protože jsem vytvořil praktické osvětlení, které má každodenní využití v domácnosti.

# 9. Doporučená literatura a užitečné zdroje

Pokud by si někdo chtěl vytvořit podobné LED osvětlení, může využít následující zdroje:

1. **MEAN WELL – Technická dokumentace napájecího zdroje**
   - [Oficiální datasheet řady LPV-35](https://www.meanwell.com/Upload/PDF/LPV-35/LPV-35-SPEC.PDF)
   - Technické parametry, zapojení a bezpečnostní informace o napájecím zdroji.

2. **LED pásky – princip fungování a výběr**
   - [LEDVANCE](https://www.ledvance.com/)
   - Informace o LED osvětlení, světelných zdrojích a jejich použití.

3. **LED osvětlení a napájecí zdroje**
   - [TME – Elektronické součástky](https://www.tme.eu/cz/)
   - Technické parametry LED pásků, napájecích zdrojů a potřebného příslušenství.

4. **Bezpečnost při práci s elektřinou**
   - [TIČR – Technická inspekce České republiky](https://www.ticr.eu/)
   - Informace o bezpečnosti elektrických zařízení a odborné způsobilosti.

5. **Základy elektrotechniky**
   - Ohmův zákon, elektrický výkon, napětí a proud.
   - Výukové materiály z hodin elektrotechniky.
