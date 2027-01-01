<p align="center"><img src="docs/images/banner.png" alt="Headroom" width="100%"></p>
<p align="center"><b>Find de grafikindstillinger i iRacing, der giver den mest rolige kørsel på <i>din</i> pc.</b></p>
<p align="center"><a href="README.md">English</a> · Dansk</p>

<p align="center"><img src="docs/images/features.png" alt="Highlights" width="100%"></p>

<p align="center"><img src="docs/images/demo.gif" alt="Demo" width="860"><br><sub>Headroom under måling i demotilstand: live tal, plan og hvor billedhastigheden dykker. (Eksempeldata.)</sub></p>

Headroom kører korte, ens testrunder, måler hver eneste frame med Intel PresentMon og viser, hvilke grafikindstillinger der koster mest CPU-tid, GPU-tid og ro i billedet. Bagefter kan du bruge det råderum, du har, på det, du selv synes er vigtigt, og ikke mere.

Programmet gætter ikke ud fra en tabel med "de bedste indstillinger". Alt kommer fra målinger på din egen maskine. Derfor virker det lige så godt med en stærk CPU og et svagt grafikkort som omvendt, på én skærm, tre skærme eller i VR.

## Det kan Headroom

- **Måler i stedet for at gætte.** Billedtider fra PresentMon, og støjen mellem to kørsler måles, så små forskelle ikke tages for rigtige.
- **Ens tests hver gang.** Samme bil, bane og vejr. Kør live, eller lad Headroom starte et replay for dig.
- **Skruer op, ikke kun ned.** Målet er en CPU- og GPU-belastning, du selv vælger (fx omkring 90 %), så uudnyttet kraft bruges på pænere grafik.
- **Dine prioriteter.** *What matters most?* Én prik i en trekant (Smoothness, Awareness, Detail) bestemmer, hvad Headroom beskytter, og hvad den må give køb på.
- **Live grafer under målingen.** Hvor dine billeder lander, og hvor lang tid CPU og GPU bruger pr. billede, tegnet live mod dit udgangspunkt. Banekortet og graferne er på samme skærm, og du klikker på en af dem for at gøre den stor.
- **Tre måder at vælge på.** Efter målingerne vælger du, hvad der skal ændres, som Quick pick (Safe, Balanced eller Max smooth), Guided (ét ja eller nej ad gangen) eller hele listen. Graferne følger dit valg, og Headroom husker det.
- **Se hvor langt du er.** Mens Headroom måler, viser siden tid tilbage med store tal, hvilken test der kører lige nu, og de syv trin som én bjælke med et lille felt for hver måling.
- **Grafer du kan aflæse med et blik.** Hvert grafkort viser en bakke af dine billeder, grøn hvor det er godt og rød hvor det er for langsomt, med to speedometre ved siden af: hvor mange billeder der er hurtige nok, og hvor tæt CPU eller GPU er på sin grænse. Dit udgangspunkt står stadig i lilla.
- **Ændr hvad der er vigtigst, mens du vælger.** På Vælg-siden kan du trække i prioritetsprikken, og Headroom laver nye pakker ud fra de samme målinger. I Indstillinger kan du vælge, om siden starter som Quick pick, Guided eller Fuld liste.
- **Kombinationen svarer til det, der blev testet.** De samlede indstillinger bruger præcis de trin, der blev målt (fx MSAA ét trin ned), og 3D-kortet vises under check by driving.
- **Trin ned fra hvor du er, og et målt andet trin.** Står en indstilling allerede på eller under Headroom's sædvanlige første trin, testes næste trin under i stedet. Indstillinger med en tydelig gevinst får et andet målt trin, og på valgsiden skifter du mellem de målte trin med - / +.
- **Rækkevidde pr. indstilling og en rullende plan.** Under "What it costs" har hver indstilling en rækkevidde: hvor langt ned Headroom må teste den (Fra, 1 trin, 2 trin, Auto så længe det betaler sig, eller helt ned) og om finjusteringen må hæve den igen. Headroom foreslår Auto; du kan ændre standarden eller én indstilling. Testsiden viser planen som en rullende tromle (den kørende test forrest, de færdige bagved med resultater), og Vælg-siden viser kun, hvilket trin der blev brugt.
- **Cockpit-kameraet sættes pålideligt.** Headroom læser nu din bil og cockpit-kameragruppen fra iRacing mere tolerant, tjekker at iRacing virkelig skiftede, prøver igen hvis ikke, og tjekker en gang til lige før målingen. Fejler det stadig, siger loggen præcis hvad der manglede.
- **Menu-hjælperen er gjort sikrere.** Hjælperen, der åbner replayet i iRacings menu, trykker ikke længere på vinduets egen luk-knap (det kunne lukke menuen og få alle senere forsøg til at fejle). Viser menuen kun sin vinduesramme, melder den en skærmlæser under kørslen, så siden viser sit indhold; den venter længere på replay-listen, og ved fejl siger loggen, hvad menuen viste.
- **Roligere replay-start.** Et replay, Headroom har set før, åbnes direkte 4 sekunder før grønt lys (uden hop til billede 0 og tilbage). Et nyt replay søges med få hurtige kig på pause i stedet for at spole hurtigt forbi grønt og tilbage igen. Virker søgningen ikke på en pc, bruges den gamle måde.
- **Op virker som Ned.** Under "What it costs" har Op nu Off, 1 trin, 2 trin, Auto og Til toppen, for alle indstillinger eller en ad gangen. Med finjustering slået til tager Headroom flere trin op, en runde ad gangen, så længe der er plads under dine CPU- og GPU-grænser og målet holder, og en indstilling, den før har skåret ned, kan komme et trin op igen. Rettet: en fejl i sessionsoversigten, der kun gjorde, at appen brugte en langsommere læser.
- **Målet vurderes som du kører.** Når der findes en live-omgang at sammenligne med, flytter Headroom målet over på replayet, før den vælger, hvad der skal skrues ned. Et replay, der ser hurtigt ud, får den ikke længere til at vælge ingenting. Menu-hjælperen trykker heller aldrig på menuens egen Close Window-knap.
- **Live-omgangen følger med replayet.** Et replay, du har brugt før, har sin gemte live-omgang med. Startsiden viser det i grønt, og slutchecket er altid én live-omgang. Hvilket replay? viser de brugbare først og skifter til en ny live-omgang med en besked, hvis dit valg ikke kan bruges.
- **Hvem bestemmer, og et mål uden for rækkevidde.** Vælg at fortsætte med de anbefalede valg eller at vælge alt selv, og vælg mellem "så godt som denne PC kan" og "nå mit minimum, ellers sig det". Anbefalede valg har et grønt mærke i alle fire temaer.
- **Hængelås i Hvad det koster.** Lås en indstilling, så Headroom lader den være. En ny bjælke viser kun det trin, der prøves.
- **Lærer CPU og GPU hver for sig.** Faktorerne mellem replay og live læres af dit slutcheck og bruges igen med samme replay.
- **GPU-hukommelse.** En live-bjælke under målingen, en række i før/efter-tabellen, og Headroom hæver ikke en indstilling, der fylder grafikkortets hukommelse over 90 %.
- **Tydeligere slutrapport.** En skala fra "Værre end før" til "Målet nået", en boks om hvad denne PC kan, og i VR en note (et gæt), når det ser ud som om headsettet brugte reprojection, mens den var slået fra.
- **Billedhastighedsgrænse og småting.** Replay-målinger løfter iRacings grænse, overlayet viser Run 1 of 2 i slutchecket, valgte indstillinger bliver efter genstart, tydeligere finjusteringsbeskeder og nye oplæste forklaringer.
- **Mere kompakt Measure-side.** CPU, GPU og GPU-hukommelse står samlet i én smal ramme over hele bredden, den korte status står fed over det trin, der kører, og Mirror the shape er flyttet op, så 3D-kortet er blevet større.
- **Tydeligere søjler i What it costs.** Et farvet bånd med pil viser stykket, Headroom prøver mellem nu og testværdien. En indstilling, du allerede står på, viser næste trin ned som testværdi.
- **Din linje.** Du vælger den billedhastighed, du vil holde (60, 72, 90, 144 Hz ... valgt af Headroom eller af dig, med en strenghed på 95 % i VR og 90 % på skærm). Grafer, finjustering og resultat bedømmes på andelen af billeder, der når din linje; FPS er standardenheden, med en omskifter til millisekunder på CPU- og GPU-graferne, og 1 % low vises kun som information. Finjusteringen hæver kun kvaliteten, så længe andelen holder, og måler en tvivlsom runde igen. Slutchecket sammenligner med en omgang fra samme session (eller en ekstra replay-omgang, med en advarsel om at replay kan belaste GPU'en anderledes). Valgfrit og eksperimentelt: en ny boks på skærmen under Settings.
- **Rettelser i 0.15.31.** En sænket indstilling kunne starte uafkrydset på resultatsiden, så den afsluttende kontrol målte færre ændringer end testen anbefalede; nu er alt anbefalet afkrydset fra start. En gammel PresentMon fra en tidligere kørsel blokerer ikke længere næste måling. CPU/GPU-grafen viser ikke længere en spids ved 0 FPS eller en grå blok til venstre. Resultatsiden bruger de samme grafer som Measure-siden.
- **Klik for at se, og en ny Analysis-fane (0.15.32).** På What Headroom found kan du klikke på en række for at se den ene test mod baseline i grafen (alene, alle afkrydsede samlet, eller alle tests svagt). Final report har nu fanerne Summary og Analysis: Analysis viser hver replay-test mod baseline, eller din egen live-omgang før og efter. Under What now? har valget, der anvender dine afkrydsede ændringer, sin egen Apply-knap og en grøn ramme, når du har brugt den.
- **En demo man kan klikke rundt i (0.15.47).** "Watch a demo" lægger nu en gul ramme og en gul DEMO MODE-bjælke over hele vinduet, så det er tydeligt, at du er i demoen. Du kan klikke frit mellem alle sider (de seks trin samt Settings, What it costs, History og Profiles), mens eksempelmålingen spiller i baggrunden; alle sider har eksempeldata, og ændringer i Settings findes kun inde i demoen. Stop demo afslutter den. Intet gemmes, og der røres ikke ved iRacing.
- **Optagelse af en omgang i et løbs-replay er mere pålidelig (0.15.49).** Headroom leder kun inde i løbsdelen af replayet, går 30 sekunder tilbage hvis den lander efter start/mål-linjen, og gemmer aldrig en måling fra den forkerte del. "Drive a new AI lap first" har nu også "Which laps to record", og speedometrene er fjernet fra Measure-siden (de bliver på de andre sider).
- **Et optaget løb kan altid bruges igen (0.15.48).** Løbet gemmes sammen med replayet, så snart replayet er fundet, så det står på listen, også hvis baseline-målingen på det fejlede; første test på det måler baseline. Tidligere optagelser samles op, når Headroom starter. Et replay, der mangler noget, smider dig ikke længere tilbage til "Drive a new AI lap first": dit valg bliver stående, og en gul note siger, hvad der mangler. "Record a race" hedder nu "Record an online race", og spørgsmålet om online- eller AI-løb er væk. Selvstarten fra 0.15.46 er fjernet: tryk på Start når som helst, med iRacing åben eller et løb på vej, så hopper Headroom med og venter på grønt lys. Demo: målingen spiller bare igen og igen.
- **Starter af sig selv og hopper direkte til din omgang (0.15.46).** Når ingen test kører, og du kommer ind i et løb, der står på startgitteret eller lige er begyndt, starter Headroom testen af sig selv (Settings, slået til som standard; den lukker aldrig iRacing for det og kigger på hvert løb én gang). "Record a race" spørger nu, om det er et officielt online-løb eller et AI-løb, og den anbefalede omgang følger med (alle omgange online, omgang 1 mod AI). Replay-listen viser, hvad der er optaget, og mærker den nyeste replay, en test på omgang N hopper direkte til start/mål-linjen på den omgang og husker hvor, knapperne reagerer med det samme, Setup-siden er hurtigere, og Measure-siden viser tomme grafer og bjælker, mens den venter på dit løb.
- **Optag et løb omgang for omgang og et match quality-tal (0.15.45).** I "Which replay?" er det tredje valg nu "Record a race": vælg Lap 1, Lap 2, Lap 3 eller Record all (en omgang går fra start/mål-linjen til start/mål-linjen; online-løb har som standard alle tre, AI-løb omgang 1). Headroom venter på det grønne lys, siger med en Heart/George-stemme, når hver omgang er gemt, og gemmer hver omgang med sin egen position, så en senere test kan hoppe direkte til start/mål-linjen på den omgang, du vælger. Hver replay får også et Match quality-tal (hvor tæt din pc opfører sig i replayet på din live-omgang, ud fra CPU- og GPU-tiderne), som vises i replay-listen, replay-infoen og resultatsiden, og "Which one matches best?" sammenligner officielle løb med AI-løb, når du har begge slags. Headroom lukker aldrig iRacing, mens du sidder i et live officielt løb (en stemme beder dig lukke det selv; når replayet er gemt, må den lukke det), den gamle overlay er væk (kun den nye boks er tilbage), en ny test starter med en ren tavle, og bane-kortet på Measure-siden tegnes meget sjældnere for at spare CPU.
- **Tydeligere graf-tekster og et mere jævnt vindue (0.15.44).** Mens en test måler, står der before og measuring now i graferne på Measure-siden, og når den er færdig, og på resultatsiden, står der before og after. Headroom standser også ca. et halvt sekund hver få sekund, mens den læser proceslisten under en måling (beskyttede systemprocesser springes over efter første forsøg, og listen læses hver anden gang), så vinduet føles mere jævnt.
- **Replay-springet til løbet kontrolleres (0.15.43).** Headroom læser nu, hvilken session replayet står i efter springet til løbet. Hvis iRacing ignorerede springet, går den til starten af replayet og trykker næste session, til det er løbet. Kan den ikke nå løbet, bliver det gemte sammenligningstal med live-løbet ikke ændret.
- **Officielt løbsreplay kalibreres igen (0.15.42).** Når du genbruger et officielt løbsreplay, bliver sammenligningen mellem dit live-løb og replayet (hvor meget tungere live er) nu regnet om ud fra den nye baseline. Før blev et forkert tal fra en tidligere test i practice eller kvalifikation stående.
- **Officielt løbsreplay hopper til løbet (0.15.41).** Et replay med practice og kvalifikation før løbet startede før med at måle i practice uden andre biler. Headroom gemmer nu, hvor det grønne lys var, og hopper dertil; et ældre løbsreplay hopper til starten af løbssessionen og finder det grønne lys derfra. Løbet slutter, når din egen bil krydser målstregen efter vinderen, boksen Measurement done forsvinder, når næste kørsel starter, fluebenet vises ikke længere som volapyk, løbsbeskederne bruger Heart- og George-stemmerne, og Stream Deck-tippet er fjernet.
- **Officielt løb som benchmark (0.15.40).** Et replay optaget fra et officielt løb forbliver markeret som et. Vælg det under Reuse an earlier replay, så starter testene samme sted i replayet som din live-runde, uden nyt løb og uden ny live-runde. Slutningen af testen giver de samme valg som efter et nyt løb. Officielle løb skifter hver uge, så et løb over 7 dage gammelt får en advarsel: et AI-løb anbefales, og Headroom viser bane, bil og antal biler du skal sætte op. Et tjek i en anden slags løb markeres som løst. Rettet: startpositionen i et lap 2- eller lap 3-løbsreplay blev glemt, når man startede testene i hånden.
- **Pause og Fortsæt gemmer alt (0.15.39).** En pauset test vender tilbage til præcis samme sted: fin-justeringen beholder runde, brugt tid og testede trin, og den valgte linje, positionen i det officielle løb og løbs-slutchecket bliver også gemt. Før blev dele glemt, og tests kunne gentages. Pauser du lige efter et officielt løb, så gem replayet først.
- **Optagelse af officielt løb, hængelåse, margin-badge (0.15.38).** Which replay? har et tredje valg, Record an official race (beta, ikke prøvet i et rigtigt løb endnu): Headroom venter til du er med i et løb, måler selv fra grønt lys, omgang 2 eller omgang 3 og beder dig gemme replayet bagefter. Check by driving kan se dit næste officielle løb selv, eller du kører et AI-løb som dit. Boksen på skærmen viser Waiting, Ready, Measuring, Measurement done og forbindelsesstatus (Reconnecting, Reconnected, Failed to connect). Hængelåse på Set up og What it costs holder en indstilling ude af alle tests. Marginen under headsettets rate har et grønt Recommended-badge og viser Hz-området. En kørsel med under halvdelen af baseline-gennemsnittet måles igen, og resultatsiden siger, at replay-gevinsten kan være lidt mindre live.
- **Boks under hele kørslen, midterste trin, tydeligere resultatside (0.15.37).** Boksen på skærmen vises under hele kørslen og har Test the box og flydende træk. Når to trin begge hjælper (fx 20 biler og så 10), tester Headroom også midten. Resultatsidens graf passer med fliserne, siger med gult hvad der blev bedre, og What now-valgene kan klikkes. 3D-kortet og boksen belaster CPU'en mindre, og problemrapporten viser hver dels CPU-brug og indeholder `ANALYSE-WITH-CLAUDE.md`, en færdig prompt til Claude.
- **Ny boks først, gammel som sikkerhedsnet (0.15.36).** Den nye boks på skærmen bruges først. Kan den ikke starte, svarer den ikke, eller dør den tre gange, skifter Headroom selv tilbage til det gamle nedtællingsvindue, og Settings > Overlay viser, hvilket der bruges. Den gamle fjernes senere.
- **Rettelse: den nye boks starter nu (0.15.35).** Boksens scriptfil blev skrevet med to BOM-tegn og kunne ikke læses af Windows PowerShell. Fejl står nu i problemrapporten.
- **Rettelse: den nye boks på skærmen (0.15.34).** Boksen kunne aldrig hente sine tal (den brugte en adresse, Windows afviser), så den lukkede sig selv. Nu virker den som siden, Settings > Overlay viser, hvilket overlay der bruges, og under en test fører trinnet Measure i menuen dig tilbage fra Settings.
- **Rettelse, VR-margin, trin midt imellem og en fastnældet boks (0.15.33).** Apply skriver ikke længere en højere værdi, du ikke har sat flueben ved (den kunne fortryde nedskruning af MSAA eller bilskygger). I VR har Setup en Margin below the headset's rate (5 % som standard, 2 % eller 10 %) hvor linjen forbliver headsettets rate og billeder fra lidt under tæller med (vist som et bånd på graferne), og en PC, der allerede holder headsettets rate, siger det. Når et mildt trin intet viste, men den ekstreme test gjorde, prøver Headroom også en værdi midt imellem, og Settings > Overlay > Place the box lader dig trække den nye boks hen, hvor du vil (også på en anden skærm), og sømme den fast. På What Headroom found kan testene under Not worth changing også klikkes. Resultater fremhæver det, der er blevet bedre, også når din linje er uden for rækkevidde (Better, goal not reached), og Settings kan åbnes under en test, hvor det, der ville påvirke testen, er nedtonet, og opdateringer er låst.
- **Overskrifter i testlisten.** Listen på Measure-siden siger Testing settings, The combination og Fine-tuning (runde for runde) og drejer selv videre. Overlayet i simulatoren tæller inde i en fine-tuning-runde i stedet for hele planen.
- **Rundekortet rettet på første run.** Kortet på Measure-siden kunne blive en tom grå boks, fordi en tom liste fra Windows PowerShell stoppede opbygningen. Fejl, som ingen fangede, kommer nu i loggen.
- **Fire bjælker på Measure-siden.** CPU over RAM og GPU over GPU memory, med sidste runs memory dæmpet mellem målingerne og CPU/GPU live under den første baseline. En RAM peak-række i før/efter-tabellen. Hover på graferne viser tallene for baseline og dette run.
- **Tilbage til venstre, frem til højre.** På resultatsiderne har bundlinjen vejen tilbage eller ud til venstre (Back, Start over, Cancel test) og vejen videre til højre, med hovedknappen til sidst. Check by driving har én Start the check-knap. Trinnumrene følger siden (Test 5 of 11), og What now? anbefaler ikke længere Thorough-testen.
- **Resultatsiden kan altid nås.** Det store grafkort ruller væk med siden, og en smal oversigtslinje (dit valg, 1 % low, gennemsnit, CPU og GPU) bliver stående øverst, så alle faner nedenunder kan nås.
- **De sidste FPS, af sig selv.** Hvis din kombination mangler få FPS i forhold til målet, kan Headroom selv tilføje de næste indstillinger, der er målt til at hjælpe, og måle igen (op til to ekstra runder, kan slås fra i Indstillinger). Stemmen følger også det lydkort, iRacing bruger, og graferne er glattere og mere detaljerede.
- **Talte forklaringer.** En lille højttalerknap ved hver overskrift: tryk, så forklarer en stemme med få ord, hvad den del gør, også for tallene over banekortet (forklaringerne er på engelsk).
- **Hak bliver vist, ikke skjult.** Et banekort viser, hvor på runden billedhastigheden dykker, og hvor der er hak.
- **What it costs.** En tabel over, hvad hver indstilling koster i CPU-tid, GPU-tid og 1 % low, bygget op af alle dine tests.
- **Lærer af din egen pc.** Tidligere tests styrer rækkefølgen af de næste, og Headroom opdager, når din hardware eller dine drivere ændrer sig.
- **Trygt.** Din indstillingsfil sikkerhedskopieres, før noget ændres. Du vælger selv, hvad der anvendes, og alt kan fortrydes.
- **Skærme og VR.** Én skærm, tre skærme og OpenXR-VR.

## Sådan virker det

1. **Set up** – vælg, hvordan du kører, hvor mange omgange hver måling varer (1, 2 eller 3), hvad der er vigtigst for dig, og hvor grundig testen skal være.
2. **Measure** – Headroom kører runderne og ændrer én indstilling ad gangen.
3. **Choose what to apply** – du får et forslag til ændringer og ser, hvad hver giver og koster.
4. **What Headroom found** – det målte resultat med en farve (grøn: målet er nået, gul: tæt på, rød: under halvdelen af din skærmfrekvens). Sæt flueben ved de ændringer, du vil have, og anvend dem. Dine oprindelige indstillinger ligger stadig i sikkerhedskopi.
5. **Check by driving** – kør én runde med dine oprindelige indstillinger og én med Headrooms, så du selv kan mærke forskellen. Headroom ser selv, når du sidder i bilen.
6. **Final report** – den færdige før-og-efter. Behold Headrooms indstillinger, eller gå tilbage til dine egne.

<p align="center"><img src="docs/images/measuring.png" alt="Måling: live tal og kort over, hvor billedhastigheden dykker" width="900"><br><sub>Under målingen: live tal, planen og et kort over, hvor på runden billedhastigheden dykker. (Eksempeldata.)</sub></p>

<p align="center"><img src="docs/images/costs.png" alt="What it costs" width="900"><br><sub>What it costs: prisen for hver indstilling. (Eksempeldata.)</sub></p>

<p align="center"><img src="docs/images/history.png" alt="Historik" width="900"><br><sub>History: alle tests gemmes, og Headroom fortæller, hvor meget hver tæller med i nye råd. (Eksempeldata.)</sub></p>

## Krav

- Windows 10 eller 11 (64-bit)
- iRacing, kørt mindst én gang på pc'en
- [Intel PresentMon](https://github.com/GameTechDev/PresentMon/releases) (den nyeste installer, der ender på `.msi`)
- Microsoft WebView2 (med i Windows 11 og de fleste Windows 10; Headroom tilbyder at hente det, hvis det mangler)

## Installation

1. Installer Intel PresentMon.
2. Hent `Setup.exe` fra den nyeste udgivelse under [Releases](../../releases/latest).
3. Kør `Setup.exe`, vælg mappe og genveje, og tryk *Install*. Den installeres kun for din bruger og kræver ikke administrator.

> **Advarsler fra Windows.** Headroom er nyt og endnu ikke kodesigneret, så Windows SmartScreen kan vise en blå skærm: "Windows beskyttede din pc". Vælg *Flere oplysninger* og derefter *Kør alligevel*. Blokerer Windows Sikkerhed filen, så sammenlign filens SHA-256 med den, der står i udgivelsesteksten. Kildekoden ligger her i repoet.

## Første gang

Headroom åbner i sit eget vindue og fører dig gennem *Check your machine*. Alt skal være grønt, før du starter.

Er **Permission to measure** rød, så tryk *Grant access*, svar *Ja*, og log ud af Windows og ind igen. Windows lader kun administratorer og medlemmer af gruppen *Performance Log Users* læse billedtider, og uden det kan PresentMon ikke måle. Knappen tilføjer din bruger til den gruppe og ændrer intet andet. Afinstallationen fjerner den igen.

**Hvad tilladelsen er, og hvad den ikke er.** *Performance Log Users* er en standardgruppe i Windows, lavet til programmer, der måler ydelse. Som medlem må din bruger læse billedfrekvens-data på denne pc, ikke mere. Den gør dig ikke til administrator, giver ikke adgang til dine filer, adgangskoder, kamera, mikrofon eller internet, og ændrer ikke iRacing, Windows eller dit antivirus. Den gælder din bruger på den ene pc og virker først, når du har logget ud og ind igen.

Tryk *Run test measurement*. Headroom åbner et lille testvindue og måler på det, så du ved, at hele kæden virker, før du bruger tid på en rigtig test.

## Sådan kører du en test

- Vælg, hvad der er vigtigst, i trekanten, hvor lang hver måling er (1, 2 eller 3 omgange), og hvor grundig testen skal være.
- Vælg måden at måle på: kør hver test selv, start replayet selv, eller lad Headroom starte replayet (automatisk).
- Brug samme bil, bane, vejr og startplads hver gang.
- Når stemmen siger, at den er færdig, forlader du løbet. Headroom lægger dine indstillinger tilbage og viser resultatet.
- For hver anbefalet ændring vælger du at beholde den eller skrue den ned. Headroom måler derefter kombinationen.
- *Thorough* er maksimum: alle indstillinger i din iRacing-fil, som Headroom kender, og op til 60 minutters finjustering.
- Hvert trin i menuen har en højttalerknap, der forklarer trinnet med en kort indtalt besked (lydene hentes første gang, du bruger dem).
- Headroom skal bruge en nyere Intel PresentMon (version 2 eller nyere). Er din for gammel, stopper Headroom testen, siger det, og lader dig fortsætte, når du har opdateret PresentMon.

Efter en test ligger der en HTML-rapport med grafer og en fil, `FOR-CLAUDE.md`, i resultatmappen (`Dokumenter\Headroom\sessions`). Træk filen ind i en samtale med Claude eller en anden assistent, hvis du vil have hjælp til at læse tallene.

## Dine indstillinger er sikre

- Der tages en kopi af din indstillingsfil, før noget ændres. Du kan navngive kopierne, vælge mappe og lægge en tilbage.
- Kun de linjer, testen handler om, ændres. Resten af filen er urørt.
- Lukker du Headroom midt i en test, lægges din fil tilbage ved næste start.
- *Apply* tager endnu en kopi først, og *Undo* lægger den tilbage.

## Privatliv

Headroom arbejder på din pc. Det sender intet nogen steder hen, medmindre du selv slår den valgfri telefonbesked til (slået fra som standard), som kun sender resultatet af en test: ingen hardware og ingen filnavne. Der er ingen konto, ingen licensnøgle og ingen sporing i denne version.

## Fejlfinding

| Problem | Prøv dette |
| --- | --- |
| "Headroom could not start its engine" | Installer igen. Sker det stadig, så se i Windows Sikkerhed → Beskyttelseshistorik, om en fil er blokeret, og skriv navnet på trusselen. |
| PresentMon findes ikke | Installer PresentMon fra linket ovenfor, og tryk *Check again*. |
| "Permission to measure" er rød | Tryk *Grant access*, og log så ud og ind igen. |
| Ingen billeddata | Sørg for, at iRacing kører i samme Windows-session, og tryk *Run test measurement* for at tjekke kæden. |

Tryk **Save problem report** i menuen til venstre for at samle logfilerne i én zip-fil, du kan sende.

## Afinstallation

*Indstillinger → Apps → Installerede apps → Headroom → Afinstaller*, eller *Afinstaller Headroom* i startmenuen. Det fjerner også tilladelsen til at måle.

## Ikke tilknyttet

Headroom er et uafhængigt værktøj. iRacing er et varemærke tilhørende iRacing.com Motorsport Simulations, og Intel og PresentMon tilhører Intel. Ingen af dem har noget med dette projekt at gøre. Headroom ændrer kun dine egne grafikindstillinger. Det simulerer ikke museklik i simulatoren, men styrer iRacings menu ud fra knappernes navne, og i VR kan det trykke på én tast, du selv vælger, til *Recenter VR View*.

## Licens

Gratis til personlig brug. Ophavsret © Anders Daniel Rasmussen, alle rettigheder forbeholdt: Headroom må ikke videredistribueres, sælges eller ændres uden tilladelse. En betalt udgave kan komme senere.
