[← Alla projekt](https://github.com/Ibrahimorfali)

# Sortering av supportärenden

**Python · scikit-learn · TF-IDF · logistisk regression**

[Källkod och träningsdata](https://github.com/Ibrahimorfali/support-ml) · [Prova modellen offline](https://github.com/Ibrahimorfali/support-ml#prova-utan-installation) · [Alla 48 testfrågor med facit](https://github.com/Ibrahimorfali/support-ml/blob/main/resultat.csv)

> Kortet är aktivt och jag ser 25 % hos fiket men vad ska jag slå in i kassan?

Min modell föreslog **Studentpass**. I facit stod **Rabatt**. Den som skrev frågan hade redan ett aktivt kort och behövde veta vilken kod som skulle användas. Just den typen av miss gjorde det här projektet intressant för mig.

## Så byggde jag modellen

Jag ville se om det gick att sortera svenska supportfrågor med enbart texten i frågan. Jag använde 112 AI-genererade träningsexempel, jämnt fördelade mellan konto, ansökan, studentpass och rabatt.

1. Jag rensade texten och kontrollerade att inga frågor blev identiska efter rensningen.
2. Med TF-IDF gav jag korta teckenföljder olika vikt. Då kunde modellen känna igen delar som återkommer i exempelvis ”kortet” och ”kortets”.
3. Jag tränade en logistisk regression på de märkta frågorna. I en lokal webbdemo går det att ändra en fråga och se hur förslaget påverkas.

## Vad hände när frågorna blev svårare?

| Test | Modellens resultat | Om alla frågor får kategorin Konto |
| --- | --- | --- |
| Grundtest | 32 av 32 rätt | 8 av 32 rätt |
| Talspråk och överlappande ämnen | 13 av 16 rätt | 4 av 16 rätt |

Båda testen använde samma modell. Alla frågor var fiktiva och flera liknade varandra. Därför säger resultaten ännu ganska lite om hur modellen skulle klara verkliga kundärenden.

**Mitt nästa test** skulle vara att låta andra personer skriva frågor, även om ämnen som saknas i träningen. Jag vill se när modellen bör be en människa granska ett ärende.

---

[Nästa projekt · KAMPUS →](https://github.com/Ibrahimorfali/Ibrahimorfali/blob/main/projekt/kampus.md)
