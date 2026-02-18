# Début des investigations

**Postulat de base**
Nous enquêtons sur un meurtre qui a eu lieu à SQL City le 15 Janvier 2018.



J'ai fait une première requête pour lister les meurtres qui ont eu lieu à SQL City à la date voulue.
```sql
Select * from crime_scene_report where city = 'SQL City' and date = 20180115 and type = 'murder';
```
On prends (Select) les éléments (*) depuis (from) la table des crimes et on filtre (where) avec les colonnes que l'on veut.

Résultat de la requête :
```sql
| date | type | description | city |
| --- | --- | --- | --- |
| 2018-01-15 | murder | Security footage shows that there were 2 witnesses. The first witness lives at the last house on "Northwestern Dr". The second witness, named Annabel, lives somewhere on "Franklin Ave". | SQL City |
```


## Pistes potentienlles

Le résultat de la requête nous indique que les caméras de sécurité on reperé 2 témoins, l'un vivant à la dernière maison de "Northwestern DR" et le second s'appelle Annabel qui vit quelque part à "Franklin Ave". 


### Piste de Mr.X

N'ayant pas son prénom pour le moment j'appelerai le premier témoin Mr.X jusqu'à obtenir son vrai nom. Pour ce faire je dois savoir qui habite la dernière maison de Northwester Dr.

Je liste tout ceux qui habite dans cette rue.
```sql
Select * from person where address_street_name = 'Northwestern Dr';
```
On prends tout les éléments (Select *) de 'person' (from) pour ceux qui habite dans la rue voulue (where).

Résultat de la requête :

```sql
| id | name | license_id | address_number | address_street_name | ssn |
| --- | --- | ---: | ---: | --- | --- |
| 10010 | Muoi Cary |  | 741 | Northwestern Dr | 828638512 |
| 12711 | Norman Apolito |  | 599 | Northwestern Dr | 778264744 |
| 14887 | Morty Schapiro |  | 4919 | Northwestern Dr | 111564949 |
| 15171 | Weldona Penso |  | 311 | Northwestern Dr | 131379495 |
| 17729 | Lasonya Wildey |  | 3824 | Northwestern Dr | 917817122 |
| 18376 | Josh Shi |  | 1091 | Northwestern Dr | 193899001 |
| 19420 | Cody Schiel |  | 3524 | Northwestern Dr | 947110049 |
| 22239 | Dusty Sigafus |  | 1125 | Northwestern Dr | 724386723 |
| 23044 | Val Portlock |  | 3143 | Northwestern Dr | 100593316 |
| 23960 | Kristopher Lagerberg |  | 1392 | Northwestern Dr | 492912529 |
| 25615 | Olevia Morena |  | 812 | Northwestern Dr | 962831331 |
| 26758 | Angelena Billman |  | 629 | Northwestern Dr | 341854756 |
| 28360 | Rashad Cascone |  | 3212 | Northwestern Dr | 838907424 |
| 29608 | Willetta Lurvey |  | 1028 | Northwestern Dr | 843751378 |
| 33415 | Homer Simpson |  | 981 | Northwestern Dr | 871392019 |
| 34155 | Alyson Lazenson |  | 2840 | Northwestern Dr | 991150469 |
| 34352 | Vincenza Burkhardt |  | 2512 | Northwestern Dr | 197913046 |
| 36378 | Freddie Ellzey |  | 3449 | Northwestern Dr | 474117596 |
| 39688 | Abe Roeker |  | 689 | Northwestern Dr | 438969447 |
| 40336 | Fredia Billeter |  | 404 | Northwestern Dr | 108056488 |
| 40760 | Renata Faver |  | 745 | Northwestern Dr | 547572040 |
| 44004 | Alison Eska |  | 2951 | Northwestern Dr | 306417867 |
| 44542 | Ivy Mcgrevey |  | 897 | Northwestern Dr | 988557407 |
| 51114 | Christina Saffell |  | 3055 | Northwestern Dr | 247657547 |
| 51552 | Bonita Knie |  | 1726 | Northwestern Dr | 597137908 |
| 53076 | Boris Bijou |  | 3327 | Northwestern Dr | 401191868 |
| 53699 | Christian Pagano |  | 2585 | Northwestern Dr | 644772304 |
| 53890 | Sophie Tiberio |  | 3755 | Northwestern Dr | 442830147 |
| 54564 | Sammie Sengun |  | 2590 | Northwestern Dr | 848854310 |
| 55130 | Shiloh Huntoon |  | 951 | Northwestern Dr | 826647644 |
| 59307 | Cyril Yongue |  | 2903 | Northwestern Dr | 866057839 |
| 68690 | Yers Modest |  | 3046 | Northwestern Dr | 419238039 |
| 70485 | Andera Kostelecky |  | 1252 | Northwestern Dr | 787423012 |
| 71924 | Laurie Scronce |  | 1418 | Northwestern Dr | 254883636 |
| 72076 | Courtney Bordeaux |  | 1707 | Northwestern Dr | 347966356 |
| 73368 | Torie Thalmann |  | 3697 | Northwestern Dr | 341559436 |
| 75484 | Del Tacderen |  | 607 | Northwestern Dr | 243821337 |
| 81052 | Calvin Czelusniak |  | 1516 | Northwestern Dr | 657531837 |
| 81885 | Kurtis Masuda |  | 2108 | Northwestern Dr | 201272595 |
| 85280 | Donn DUin |  | 540 | Northwestern Dr | 613873810 |
| 87456 | Leonora Wolfsberger |  | 3483 | Northwestern Dr | 565203106 |
| 88423 | Teri Ehrich |  | 1879 | Northwestern Dr | 248637345 |
| 89906 | Diona Kranwinkle |  | 2678 | Northwestern Dr | 278964807 |
| 90397 | Galina Khuu |  | 2183 | Northwestern Dr | 398518185 |
| 93509 | Emmitt Acevedo |  | 3491 | Northwestern Dr | 979073160 |
| 96178 | Coertta Cubie |  | 3631 | Northwestern Dr | 378403829 |
| 96595 | Jonah Toner |  | 2947 | Northwestern Dr | 745853548 |
| 99826 | IVY Kazarian |  | 892 | Northwestern Dr | 208359813 |
```

On regarde le quel habitant à le numéro de rue le plus élevé, ici c'est Morty Schapiro (grâce à Ctrl + f pour aller plus vite) (id = 14887)
j'ai voulu faire une vérification avec cette commande :

```sql

Select name from person where address_street_name = 'Northwestern DR' Order by address_number DESC;
```
Mais celle-ci ne renvoi rien .


On a donc le nom de notre premier témoin
Nous allons vérifier sa transcription.

```sql

Select transcript from interview where person_id = 14887;
```
Ici on prend (Select) la colonne des transcriptions deouis (from) la table interview en filtrant (where) avec l'id de la personne.

Résultat de la requête :

```sql
I heard a gunshot and then saw a man run out. He had a "Get Fit Now Gym" bag. The membership number on the bag started with "48Z". Only gold members have those bags. The man got into a car with a plate that included "H42W".
```

On sait maintenant que Morty est un témoin, nous avons un nouveau suspect sur lequel enquêté.

Celui-ci est un homme faisant ayant un sac de sport appartenant aux membres premium d'une salle de sport, on a également un bout de sa plaque d'immatriculation.


### Piste de Annabel

Nous pouvons également enquêter sur Annabel pour trouver des informations complémentaire.
On sait qu'elle vit quelque part à Franklin Ave
```sql
Select * from person where address_street_name = 'Franklin Ave'
```
Je prends toutes les informations de la table avec le nom d'adresse qui correspond

Résultat de la requête :

```sql
| id | name | license_id | address_number | address_street_name | ssn |
| --- | --- | ---: | ---: | --- | --- |
| 12207 | Wilmer Wolever | 509484 | 139 | Franklin Ave | 636825374 |
| 16371 | Annabel Miller | 490173 | 103 | Franklin Ave | 318771143 |
| 17683 | Johnnie Schee | 968887 | 1277 | Franklin Ave | 815977821 |
| 18651 | Carleen Etoll | 356746 | 22 | Franklin Ave | 193369255 |
| 22636 | Zachary Ybarbo | 768359 | 785 | Franklin Ave | 285346605 |
| 24737 | Gema Nantz | 273410 | 3968 | Franklin Ave | 180545802 |
| 30654 | Clarita Rickels | 418084 | 2254 | Franklin Ave | 714941023 |
| 32264 | Shelby Dezeeuw | 735415 | 1391 | Franklin Ave | 143197463 |
| 33793 | Amado Mattan | 161915 | 99 | Franklin Ave | 125205748 |
| 34592 | Cordell Lindamood | 592762 | 3657 | Franklin Ave | 509890333 |
| 36328 | Domenic Laun | 971080 | 3809 | Franklin Ave | 825329637 |
| 36400 | Noe Pancoast | 895755 | 3443 | Franklin Ave | 732212073 |
| 37616 | Katelyn Schwerin | 430143 | 332 | Franklin Ave | 392365033 |
| 46827 | Bev Billiter | 643591 | 2316 | Franklin Ave | 940192302 |
| 52059 | Jordan Pelton | 686854 | 2786 | Franklin Ave | 676224073 |
| 52075 | Ezra Phy | 928109 | 384 | Franklin Ave | 176404498 |
| 52121 | Yelena Whitler | 427830 | 3185 | Franklin Ave | 115106155 |
| 54817 | Guy Bustard | 213929 | 591 | Franklin Ave | 820850670 |
| 54896 | Patty Wamsley | 688488 | 1097 | Franklin Ave | 725272037 |
| 56142 | William Shiver | 741336 | 1926 | Franklin Ave | 219913461 |
| 57051 | Lavette Koehl | 137365 | 2284 | Franklin Ave | 776046786 |
| 59746 | Ronny Gumbert | 469722 | 3197 | Franklin Ave | 561067477 |
| 60944 | Ricki Bidding | 443364 | 2072 | Franklin Ave | 614976330 |
| 61001 | Laurine Bousman | 197150 | 247 | Franklin Ave | 431360364 |
| 61437 | Colette Hollomon | 661377 | 453 | Franklin Ave | 314956038 |
| 62292 | Isaiah Holsten | 913856 | 747 | Franklin Ave | 995368430 |
| 62520 | Mariah Lepetich | 450447 | 3086 | Franklin Ave | 797745632 |
| 67292 | Renita Roperto | 801041 | 625 | Franklin Ave | 894442480 |
| 69719 | Hope Arzabala | 311724 | 841 | Franklin Ave | 270289620 |
| 70050 | Whitney Herkenratt | 138462 | 3445 | Franklin Ave | 552518972 |
| 75510 | Sebastian Ramnarase | 333188 | 1127 | Franklin Ave | 315716580 |
| 76128 | Ressie Razze | 633497 | 1199 | Franklin Ave | 456366143 |
| 78170 | Graig Summy | 192325 | 3387 | Franklin Ave | 277793306 |
| 78408 | Dante Eschen | 218173 | 3447 | Franklin Ave | 135374633 |
| 78658 | Blake Chrones | 310242 | 2014 | Franklin Ave | 423048084 |
| 78830 | Candice Train | 814779 | 3255 | Franklin Ave | 717570815 |
| 83003 | Wilmer Casella | 672050 | 3564 | Franklin Ave | 569057540 |
| 83754 | Maria Walsh | 201334 | 2716 | Franklin Ave | 121282864 |
| 84531 | Edgar Mendieta | 315790 | 3881 | Franklin Ave | 458847132 |
| 87521 | Moses Ikerd | 638991 | 2283 | Franklin Ave | 797715435 |
| 88966 | Raul Eads | 570927 | 2066 | Franklin Ave | 764132739 |
| 93947 | Omer Andreoni | 605718 | 13 | Franklin Ave | 322594288 |
| 95119 | Hong Lisa | 825828 | 375 | Franklin Ave | 113438176 |
| 97913 | Cameron Dilick | 971988 | 2954 | Franklin Ave | 665147939 |
| 98744 | Jordan Myntti | 256116 | 3104 | Franklin Ave | 876030104 |
```

On voit une seul Annabel Miller (en utilisant Ctrl + f)(id =16371)
On peut aller voir sa transcription également en utilisant la même méthode qu'avec Morty
```sql
Select transcript from interview where person_id = 16371;
```
Ici on prend (Select) la colonne des transcriptions deouis (from) la table interview en filtrant (where) avec l'id de la personne.

Résultat de la requête :
```sql
I saw the murder happen, and I recognized the killer from my gym when I was working out last week on January the 9th.
```
On sait maintenant que le tueur était le 9 Janvier à la salle de sport grâce à Annabel qui l'a reconnu.




# Investigation sur le suspect principal

Nous pouvons déjà regarder qu'elles sont les voitures comprenant 'H42W' dans leur plaque d'immatriculation
```sql
Select * from drivers_license where plate_number like '%H42W%';
```
Je prend tous les éléments de la table drivers_license où le champ de la plaque d'immatriculation contient 'H42W'

Résultat de la requête :
```sql
| id | age | height | eye_color | hair_color | gender | plate_number | car_make | car_model |
| --- | ---: | ---: | --- | --- | --- | --- | --- | --- |
| 183779 | 21 | 65 | blue | blonde | female | H42W0X | Toyota | Prius |
| 423327 | 30 | 70 | brown | brown | male | 0H42W2 | Chevrolet | Spark LS |
| 664760 | 21 | 71 | black | black | male | 4H42WR | Nissan | Altima |
```

Nous avons 2 voitures qui appartiennent à des hommes.
En reprenant le témoignage de Annabel on regarde qui était présent le 9 Janvier à la salle de sport. 

```sql
SELECT DISTINCT m.*
FROM get_fit_now_member AS m
JOIN get_fit_now_check_in AS c
  ON c.membership_id = m.id
WHERE c.check_in_date = 20180109;
```
On récupère les colonnes de la table de check_in, on l'a joint avec la table des membres avec les clés correspondantes, et on filtre les avec les dates.
(Requête généré avec Copilot)

Résultat de la requête :
```sql
| id | person_id | name | membership_start_date | membership_status |
| --- | --- | --- | ---: | --- |
| X0643 | 15247 | Shondra Ledlow | 20170521 | silver |
| UK1F2 | 28073 | Zackary Cabotage | 20170818 | silver |
| XTE42 | 55662 | Sarita Bartosh | 20170524 | gold |
| 1AE2H | 10815 | Adriane Pelligra | 20170816 | silver |
| 6LSTG | 83186 | Burton Grippe | 20170214 | gold |
| 7MWHJ | 31523 | Blossom Crescenzo | 20180309 | regular |
| GE5Q8 | 92736 | Carmen Dimick | 20170618 | gold |
| 48Z7A | 28819 | Joe Germuska | 20160305 | gold |
| 48Z55 | 67318 | Jeremy Bowers | 20160101 | gold |
| 90081 | 16371 | Annabel Miller | 20160208 | gold |
``` 

On a ici la liste des gens présent le 9 Janvier, il nous suffit de faire correspondre les ID des gens présents avec les voitures pour trouver l'idendité du coupable.

```sql
SELECT DISTINCT
  m.id AS member_id,
  m.person_id,
  m.name,
  m.membership_start_date,
  m.membership_status,
  d.id AS license_id,
  d.plate_number,
  d.gender,
  d.car_make,
  d.car_model
FROM get_fit_now_member AS m
JOIN get_fit_now_check_in AS c ON c.membership_id = m.id
JOIN person p ON p.id = m.person_id
JOIN drivers_license d ON d.id = p.license_id
WHERE c.check_in_date = 20180109
  AND d.plate_number LIKE '%H42W%';
```
Sur cette requête on prend les colonnes de la table des membres / du check_in / et des permis de conduires (on rajoutes des alias pour éviter de tout reécrire à chaque fois, on met un distinct pour éviter les doublons) puis on lie les tables entre elles en associants les clés (JOIN pour les table, ON pour les clés).
Enfin, on filtre en fonction des gens présent le 9 janvier et des voitures avec le bout de plaque qui correspond.
(J'ai réaliser plusieurs erreur de frappe dans mes requêtes, j'ai donc fait généré cette requête par Copilote également)

Résultat de la requête :

```sql
| id | person_id | name | membership_start_date | membership_status | license_id | plate_number | gender | car_make | car_model |
| --- | --- | --- | ---: | --- | ---: | --- | --- | --- | --- |
| 48Z55 | 67318 | Jeremy Bowers | 20160101 | gold | 423327 | 0H42W2 | male | Chevrolet | Spark LS |
```

Nous avons donc l'identité du tueur, en plus celui-ci est bien un membre gold de la salle de sport.


# Révélations

Nous pouvons maintenant allé voir la transcription de Jeremy, on utilise la même requête utilisé précédemmet

```sql
Select transcript from interview where person_id = 67318;
```
Ici on prend (Select) la colonne des transcriptions deouis (from) la table interview en filtrant (where) avec l'id de la personne.

Résultat de la requête :

```sql
I was hired by a woman with a lot of money. I don't know her name but I know she's around 5'5" (65") or 5'7" (67"). She has red hair and she drives a Tesla Model S. I know that she attended the SQL Symphony Concert 3 times in December 2017.
```

La transcription du tueur nous révèle que ce dernier à été embauché par une femme, on connait sa taille, sa couleur de cheveux et son modèle de voiture, on sait également qu'elle est déjà allé 3 fois à un concert en Décembre 2017.


# Recherche du commanditaire :

On peut faire une grande requête qui combine tous les éléments que Jeremy nous à donné à propos de celui ou celle qui l'a embauché.

```sql
SELECT p.*
FROM person p
JOIN drivers_license d ON d.id = p.license_id
JOIN (
  SELECT person_id
  FROM facebook_event_checkin
  WHERE (event_name LIKE '%SQL Symphony%' OR event_name LIKE '%SQL Concert%' OR event_name LIKE '%Symphony Concert%')
    AND date BETWEEN 20171201 AND 20171231
  GROUP BY person_id
  HAVING COUNT(*) = 3
) e ON e.person_id = p.id
WHERE d.hair_color = 'red'
  AND d.gender = 'female'
  AND d.car_make = 'Tesla'
  AND d.car_model = 'Model S'
  AND d.height BETWEEN 65 AND 67;
```

On prends les éléments de la table person pour avoir les informations de la commanditaire (Select). 
De plus, on rajoute des alias pour éviter de tout reécrire à chaque fois (p pour person & d pour driver_license).
Ensuite on lie la table des permis pour associer notre filtre sur les infos personnelles de la personne.
On lie ensuite la table des évenements facebook (JOIN ON) avec une sous-requête (avec l'alias e) pour filtrer les concerts (where like pour trouver les concert & BETWEEN AND pour filtrer les concert de Décembre 2017 & GROUP BY pour mettre les informations dans un groupe et vérifier si ce groupe comportorte 3 éléments avec HAVING COUNT).
On filtre ensuite avec les fameuse informations contenu dans le permis de conduire.

Cette dernière requête à aussi été généré avec copilot mais j'ai pris le temps de comprendre chaque morceau.
J'ai encore du mal avec la formation des requête SQL en grande partie à cause de la rigidité de la structure.

Résultat de la requête :

```sql
| id | name | license_id | address_number | address_street_name | ssn |
| --- | --- | --- | --- | --- | --- |
| 99716 | Miranda Priestly | 202298 | Golden Ave | 1883 | 987756388 |
```

On trouve ici notre 2ème coupable qui est Miranda Priestly.

