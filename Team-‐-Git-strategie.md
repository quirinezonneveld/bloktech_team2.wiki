# Gebruik van branches
Wij hebben als eerste de main code, hier werken we niet direct in. We hebben aan het begin van het project een Dev branch gemaakt waar we onze code steeds naartoe mergen. Vanaf de Dev branch maken we per functionaliteit een nieuwe branch. Dit vinden wij dan namelijk handiger voor als je nog oude code wilt terugvinden. Op die manier mergen we namelijk ook vaker waardoor andere teamleden sneller een stuk code weer hebben dat ze misschien nodig hebben. <br>
De hoeveelheid commiten verscheelt per teamlid, sommigen commiten alleen net voordat ze gaan pushen naar de branch en andere commiten meerdere keren tussendoor om even wat voortgang op te slaan.
<br>
Voor het commiten, pushen en pullen van code gebruikt elk teamlid GitHub Desktop. Dit vonden wij het handigste werken omdat het een mooie middenweg is tussen onze Visual Studio Code en Github. 

# Structuur van commit messages
Beschrijf hoe jullie commit messages schrijven.
Wij besteden geen extra aandacht aan de commit messages. Over het algemeen geven we een korte samenvatting van wat er ongeveer gebeurt is in die branch. Vooral bij de branches waarin we gewoon wat kleine fixes hebben geven we niet veel detail over welke kleine dingetjes hebben aangepast.

# Werkwijze voor mergen
Beschrijf bijvoorbeeld hoe jullie branch protection gebruiken en hoe jullie omgaan met pull requests en code reviews.
Zodra iemand een pull request heeft aangemaakt om naar de Dev te mergen, zorgen we ervoor dat altijd iemand anders de pull request accepteert, op die manier heeft er altijd een extra set ogen naar gekeken. Als er merge conflicts zijn wordt er samen tussen diegene die pull request heeft aangemaakt en diegene die hem nakijkt, gekeken naar de conflicten en lossen ze samen op. <br>
Zodra er een grotere branch wordt gemerged naar de Dev, checken we de Dev altijd even op functionaliteit en stijl. Er gaat namelijk meestal nog wel wat fout bij het mergen. Deze kleine veranderingen om het te fixen, pushen we dan meestal wel direct naar de Dev.
<br>
We hebben in ieder geval tussendoor een keer naar de main gemerged, dit zodat het aan het einde niet al te veel conflicten op zou leveren. 