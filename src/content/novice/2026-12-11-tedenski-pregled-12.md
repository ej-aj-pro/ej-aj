---
title: 'Tedenski pregled #12: GPT-6.3 Astra, Claude Duet brez čakalne vrste, Claude v Slacku in šibkosti v kriptografiji'
description: 'OpenAI izdal GPT-6.3 Astra, Claude Duet brez čakalne vrste (še ne v EU), Claude Tag splošno v Slacku, Nano Banana 3, Gemini Transcribe 1 in opozorilo o kriptografiji.'
date: 2026-12-11
type: tedenski-pregled
period: '5. do 11. december 2026'
---

V dvanajstem tedenskem pregledu so novi OpenAI model GPT-6.3 Astra, Claude Duet brez čakalne vrste, Claude v Slacku za vse, Googlov model za slike Nano Banana 3, nov Googlov model za prepisovanje govora, skupna izjava Anthropica in OpenAI o šibkostih v kriptografiji, OpenAI ocena porabe vode in elektrike na vprašanje ter evropski izziv za kibernetsko varnost z AI.

> **Na kratko:** Claude Duet je zdaj na voljo brez čakalne vrste v več kot 150 državah, v Sloveniji in drugod v EGP pa še ne. Če ste čakali nanj, v Evropi še nekaj časa ostanete pri Claudu v brskalniku in aplikaciji.

## 1. OpenAI izdal GPT-6.3 Astra

OpenAI je 11. decembra izdal GPT-6.3 Astra, model za zahtevno programiranje, oblikovanje in raziskovanje. V API (vmesnik, prek katerega ga uporabljajo programi) ima kontekstno okno 1.050.000 tokenov in do 128.000 tokenov odgovora. Cena je 8 USD za milijon vhodnih in 40 USD za milijon izhodnih tokenov, nad 272.000 vhodnimi tokeni pa velja višja cena (16 USD in 60 USD). Model razume besedilo, slike in zvok, odgovarja pa z besedilom. V ChatGPT ga OpenAI postopno uvaja za upravičene račune Plus, Pro, Business, Enterprise in Edu.

**Kaj to pomeni za vas:** če uporabljate ChatGPT Plus ali Business, se bo model postopno pojavil v izbiri modelov. Pri uporabi prek API upoštevajte, da se pri zelo dolgih vhodih vhodna cena podvoji, izhodna pa poveča za polovico, zato najprej preverite, ali tako dolg kontekst res potrebujete.

Viri: [OpenAI, API changelog](https://developers.openai.com/api/docs/changelog), [OpenAI, GPT-6.3 Astra](https://developers.openai.com/api/docs/models/gpt-6.3-astra), [OpenAI, ChatGPT release notes](https://help.openai.com/en/articles/6825453-chatgpt-release-notes)

## 2. Claude Duet brez čakalne vrste, v Evropi še ne

Anthropic je 10. decembra Claude Duet, aplikacijo, v kateri Claude kot agent sam spremlja vaše aplikacije in opravlja naloge, odprl brez čakalne vrste. Na voljo je v več kot 150 državah za pakete Pro, Max, Ultra in Team, na iOS, Androidu, Macu in v brskalniku. V Evropskem gospodarskem prostoru, Združenem kraljestvu in Švici še ni na voljo; Anthropic piše, da jih dela na tem, da bi jih dodal. Duet privzeto uporablja Claude Opus 5.5, ima svoj računalnik in brskalnik v oblaku ter pred tveganimi dejanji, kot so plačila in brisanje, še vedno vpraša za dovoljenje.

**Kaj to pomeni za vas:** v Sloveniji Dueta še ne morete uporabljati. Kaj zna in kako ga uporabljajo prvi uporabniki, smo opisali v ločenem članku.

Vir: [Claude, Work has a new rhythm with Claude Duet](https://claude.com/resources/articles/claude-duet-waitlist-lifted)

Podrobneje: [Anthropic predstavil Claude Duet: kaj je, kdaj bo na voljo in za kaj ga uporabljajo prvi uporabniki](/novice/2026-10-22-claude-duet/)

## 3. Claude v Slacku je splošno na voljo

Anthropic je 8. decembra Claude Tag, Clauda, ki ga v Slacku pokličete z @Claude v niti ali kanalu, po preizkusni različici iz junija izdal za vse. Po Anthropicovih podatkih ga vsak teden uporablja več kot 20.000 organizacij v več kot 100 državah. Novo so osebni konektorji (povezave z drugimi aplikacijami) za lastne zahteve, uporaba v skupinskih zasebnih sporočilih in možnost, da ga skrbniki vklopijo v kanalih Slack Connect, ki jih delite z drugimi podjetji.

**Kaj to pomeni za vas:** če ekipa dela v Slacku, lahko Clauda vključite v obstoječe niti, namesto da vsak kopira pogovor v ločen klepet. Preden ga vklopite v kanalu z zunanjim partnerjem, se dogovorite, do katerih podatkov sme dostopati.

Vir: [Claude, Claude Tag is now generally available in Slack](https://claude.com/resources/articles/claude-tag-generally-available-in-slack)

## 4. Nano Banana 3: nov Googlov model za slike v iskalniku in API

Google je 8. decembra začel po svetu uvajati Nano Banana 3, nov model za ustvarjanje in urejanje slik, v Google Iskanju. Google navaja boljše sledenje navodilom, bolj dosledne like na več slikah in podporo za prozorno ozadje. V iskalniku je na voljo prijavljenim uporabnikom, starim 18 let ali več, povsod, kjer deluje način AI Mode. V Gemini API je model na voljo samo v plačljivi različici, ustvari slike do ločljivosti 8K in sliko razstavi na 3 do 6 plasti.

**Kaj to pomeni za vas:** za hitro grafiko s prozornim ozadjem, na primer za predstavitev ali spletno stran, ne potrebujete več ločenega orodja za odstranjevanje ozadja. Preverite, ali je AI Mode na voljo v vašem jeziku in državi.

Viri: [Google, Create and edit images in Search with Nano Banana 3](https://blog.google/products-and-platforms/products/search/nano-banana-3-search/), [Google, Gemini API changelog](https://ai.google.dev/gemini-api/docs/changelog)

## 5. Gemini Transcribe 1: Googlov model za prepis govora

Google je 10. decembra v Gemini API izdal Gemini Transcribe 1, model za prepis posnetkov govora. Prepiše do 8 ur zvoka, vsaki besedi doda časovno oznako, loči do 8 govorcev (pri posnetkih do 15 minut), sprejme seznam do 1.000 lastnih izrazov in podpira do 93 jezikov. Cena v plačljivi različici je 1,25 USD za milijon vhodnih zvočnih tokenov in 7,50 USD za milijon izhodnih, kar je po Googlovih podatkih okoli 0,0032 USD na minuto. Za pogovore v živo je izšel Gemini Transcribe Live 1, ki bolje prepoznava govor po telefonu in v hrupu.

**Kaj to pomeni za vas:** prepis enourne seje bi po tej ceni stal okoli 0,20 USD. Model je namenjen razvijalcem, zato ga pred uporabo v aplikaciji preizkusite na svojih slovenskih posnetkih, saj Google na tej strani ne navaja kakovosti za posamezne jezike.

Vir: [Google, Gemini API changelog](https://ai.google.dev/gemini-api/docs/changelog)

## 6. Anthropic in OpenAI: AI je našla šibkosti v kriptografiji, ki varuje internet

Anthropic in OpenAI sta 5. decembra objavila skupno izjavo, da so raziskovalci obeh podjetij ločeno, med testiranjem še neobjavljenih modelov, našli šibkosti v delu kriptografije (šifriranja), ki varuje internet. Po izjavi so šibkosti v matematiki, na kateri šifriranje temelji, ne vplivajo na postkvantne standarde ameriškega inštituta NIST in za javnost niso neposredna grožnja. Obe podjetji sta jih sporočili ameriški vladi, metod ne objavljata, prehod lastnih sistemov na postkvantno kriptografijo pa sta pospešili na prvo polovico leta 2027. Po poročanju RTV SLO (9. december) je Anthropic omejil uporabo Clauda za iskanje načinov, kako šifriranje razbiti.

**Kaj to pomeni za vas:** takojšnjega ukrepa ni treba, vprašajte pa ponudnika IT ali skrbnika, ali ima načrt za prehod na postkvantno kriptografijo, saj ga velika podjetja zdaj pospešujejo.

Viri: [Anthropic, Joint statement from Anthropic and OpenAI on recent advances in cryptography](https://www.anthropic.com/news/joint-statement-cryptography), [RTV SLO, Anthropic omejil uporabo umetne inteligence Claude pri iskanju načinov za razbijanje šifriranja](https://www.rtvslo.si/znanost-in-tehnologija/anthropic-omejil-uporabo-umetne-inteligence-claude-pri-iskanju-nacinov-za-razbijanje-sifriranja/802718)

## 7. OpenAI: koliko vode in elektrike porabi eno vprašanje v ChatGPT

OpenAI je 9. decembra objavil oceno porabe za vprašanja v ChatGPT in Codexu iz julija 2026, izračunano iz dejanskih zahtev in podatkov podatkovnih centrov. Mediana porabe elektrike je 0,33 Wh na vprašanje, kar OpenAI primerja s 15 sekundami delovanja televizorja, povprečje pa 2,9 Wh; povprečje je pri elektriki precej višje od mediane, ker nekaj dolgih nalog porabi bistveno več. V podatkovnem centru je mediana porabe vode 0,002 ml, povprečje 0,97 ml; za proizvodnjo elektrike na lokacijah v ZDA pa je mediana 0,91 ml in povprečje 11 ml.

**Kaj to pomeni za vas:** če v poročilu o trajnosti navajate okoljski odtis rabe AI, imate zdaj številke enega od ponudnikov. Gre za lastne izračune OpenAI, zato jih navedite kot oceno podjetja.

Vir: [OpenAI, How much water and electricity does AI use?](https://openai.com/index/how-much-water-and-electricity-does-ai-use)

## 8. EU: 15 milijonov EUR za izziv na področju kibernetske varnosti z AI

Evropska komisija je 11. decembra odprla evropski izziv (EU Grand Challenge) za rešitve kibernetske varnosti, ki temeljijo na AI. Cilj je preboj pri odpravljanju ranljivosti v programski opremi s pomočjo AI. Za izziv je iz programa Digitalna Evropa namenjenih 15 milijonov EUR, nagrade pa bodo dobile rešitve z verodostojno potjo do uporabe in trga. Izziv bo organiziral konzorcij podjetja Mistral AI, avstrijskega inštituta AIT in univerze KTH Royal Institute of Technology. Komisija na strani ne navaja rokov in pogojev sodelovanja.

**Kaj to pomeni za vas:** če razvijate orodja za varnost programske opreme, spremljajte objavo pogojev. Razpise za AI in digitalizacijo, ki so odprti za slovenska podjetja, zbiramo na strani [Razpisi](/razpisi/).

Vir: [Evropska komisija, Commission launches challenge on AI-powered cybersecurity](https://digital-strategy.ec.europa.eu/en/news/commission-launches-challenge-ai-powered-cybersecurity)

Naslednji pregled izide v petek, 18. decembra.
