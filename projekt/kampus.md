[← Alla projekt](https://github.com/Ibrahimorfali)

# KAMPUS

**React · Node.js · Express · PostgreSQL · Render**

Hur kan en student bläddra bland rabatter redan före ansökan, samtidigt som själva rabattkoden kräver ett giltigt studentpass?

Jag utgick från ett befintligt användarflöde och byggde en fristående prototyp med AI-stöd. Jag valde vilka delar av flödet jag ville prova och testade tjänsten ur både studentens och administratörens perspektiv.

## Dator och mobil

<p>
  <img src="../bilder/kampus-start.jpg" width="74%" alt="Startsidan på dator med sökfält, kategorier och erbjudanden för en besökare som inte loggat in">
  <img src="../bilder/kampus-studentpass.jpg" width="21.4%" alt="Mobilvyn visar ett godkänt studentpass för testpersonen Alex Demo">
</p>

[Startsidan före inloggning](../bilder/kampus-start.jpg) · [Godkänt studentpass i mobilen](../bilder/kampus-studentpass.jpg)

## Från ansökan till studentpass

1. **Studenten** fyller i sina studieuppgifter, bifogar ett exempelintyg och skickar ansökan.
2. **Administratören** granskar uppgifterna och godkänner eller begär en komplettering.
3. **Studenten** ser sitt digitala pass efter godkännandet. När studenten öppnar ett erbjudande kontrollerar servern att passet är godkänt, fortfarande gäller och inte är spärrat.

## Två beslut i samma katalog

Jag ville att den som väljer teknik som intresse skulle se teknikrabatter först. Det räckte med en sorteringsregel. När det gäller åtkomsten till rabattkoder behöver servern däremot kontrollera studentens behörighet vid varje hämtning.

Det hjälpte mig att förstå hur delarna hänger ihop. React visar ansökan, Node.js och Express hanterar beslutet och PostgreSQL sparar beslut och historik i samma transaktion. Om ett steg misslyckas sparas inget av dem.

## Vad jag kontrollerade

I den testade versionen gick 15 av 15 automatiska tester igenom. I ett separat test kunde en gäst se alla 17 exempelrabatter utan att få någon rabattkod.

Ett spärrat pass stoppar nya hämtningar, men en tidigare kopierad kod finns kvar. Ett nästa steg vore att låta en kassör skanna en QR-kod och kontrollera rabatten vid köpet.

Prototypen använder fiktiva uppgifter och simulerade erbjudanden. Källkoden är privat.

---

[Nästa projekt · FokusKompis →](https://github.com/Ibrahimorfali/Ibrahimorfali/blob/main/projekt/fokuskompis.md)
