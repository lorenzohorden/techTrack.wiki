Welkom bij mijn Wiki! Hierin kun je een aantal dingen vinden.


## Tech onderzoek

Voor mijn tech onderzoek heb ik de volgende vraag bedacht:

Kan ik de data beter client side ophalen of server side?

Ik heb de onderstaande bronnen bekeken:

* https://nextjs.org/docs/14/app/building-your-application/data-fetching/patterns

* https://www.reddit.com/r/node/comments/g18sbw/server_side_vs_client_side_api_fetch/


En ik ben tot de volgende conclusie gekomen:

Server side data ophalen is veiliger voor het bewaren van je gegevens (API key vooral). Het kost wel meer bandbreedte om constant data heen en weer te sturen. Als je data client side ophaalt is de kans groot dat je snel over je API limiet heen gaat (dat is vooral belangrijk met mijn API). De meeste developers halen hun data op via de server. Ook is het een goed idee om je data server side op te halen, omdat je op die manier al je data kunt opschonen in een keer in plaats van dat je het elke keer opnieuw moet opschonen. Anders krijgt de gebruiker een langzamere ervaring en dat is slecht voor de user experience.

