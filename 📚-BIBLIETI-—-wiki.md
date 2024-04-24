### Centre d'Interès:
El centre dinterès de la pàgina web senfoca per transmetre una sensació de frescor, naturalitat i vitalitat. Volem que els visitants se sentin immersos en un ambient refrescant i relaxant, com estar envoltats de natura. Disseny minimalista i espaiós, amb molt d'espai en blanc per crear una sensació d'amplitud i frescor. Elements visuals orgànics i suaus, com a formes arrodonides i línies suaus, per reflectir la naturalitat.

## Look&Feel:
### Paleta de colors:
#59B468:

![image](https://github.com/martimiranda/BibliotecaClErMi/assets/119882400/b0fe84ee-5fb6-4f76-a06e-d8abfe63f89e)

#E1F2E4:

![image](https://github.com/martimiranda/BibliotecaClErMi/assets/119882400/ec7441a3-9aaf-4303-a9c9-aa2f6da160e8)

#556958:

![image](https://github.com/martimiranda/BibliotecaClErMi/assets/119882400/3f39160e-a1d6-4702-9d25-ee8428bb6534)

#FCFF82:

![image](https://github.com/martimiranda/BibliotecaClErMi/assets/119882400/30793b23-bd75-4e1e-baac-17f4d12eeb32)

Pels errors, hem escollit aquest vermell (#E02222):

![image](https://github.com/martimiranda/BibliotecaClErMi/assets/119882400/91c5a0af-3809-4815-82d5-791f03e518a6)

## Fonts:
Fonts netes i llegibles, com _Urbanist_ o _Roboto_.

![image](https://github.com/martimiranda/BibliotecaClErMi/assets/119882400/30fcf8a8-9069-4361-aefe-c7f40ce1f2b2)
***
![image](https://github.com/martimiranda/BibliotecaClErMi/assets/119882400/5262f1b7-79e6-439a-b676-679a3a03ebc4)

## Wireframes
Cliqueu [aquí](https://www.figma.com/file/3GkzdQiepxqDOMOikh47iz/BIBLIETI?type=design&node-id=0%3A1&mode=design&t=0HlDcDt61986z8pt-1) per veure el _Wireframe_ i el disseny.

## Base de dades:

Podeu trobar la taula en [aquest arxiu](https://github.com/martimiranda/BibliotecaClErMi/blob/eescrich/biblioteca/biblioApp/models.py).
1. La taula "Role" emmagatzema els diferents rols que poden tenir els usuaris al sistema, com ara "Estudiant" o "Professor".
2. El "UserProfile" conté informació personal dels usuaris com el nom, cognoms, data de naixement, a més de detalls específics com el centre al qual pertanyen i el cicle que estan cursant.
3. La taula "Item" representa objectes del catàleg i inclou detalls genèrics com el títol, el tipus de material i la signatura.
4. Els "Books" representen llibres i tenen informació addicional com l'autor, la data d'edició, ISBN, etc.
5. Els "CDs" són similars als llibres, però per a CDs de música, incloent detalls com l'autor, data d'edició, discografia, etc.
6. Els "Dispositius" són una altra categoria d'ítems, per a dispositius electrònics com tauletes o ordinadors, i emmagatzemen la marca i el tipus de dispositiu.
7. Les "ItemCopies" representen còpies específiques d'un ítem, amb detalls com l'estat de disponibilitat i un identificador únic.
8. Les "Reserves" guarden informació sobre les reserves fetes pels usuaris per a còpies específiques d'ítems.
9. Els "Préstecs" registren els préstecs de còpies d'ítems als usuaris, incloent la data de sol·licitud i la data de devolució.
10. Les "Peticions" permeten als usuaris fer sol·licituds de diversos tipus, amb una descripció de la petició.
11. Finalment, els "Logs" enregistren esdeveniments importants del sistema, com ara accions dels usuaris o errors, amb detalls com el nivell de registre, el títol i la descripció.