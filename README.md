# DatE-IT webbplats

Ny webbplats och dashboard för **DatE-IT**, arbetsmarknadsmässan för Data, Elektro och Informationsteknik på Chalmers. Jag byggde både den publika sajten och verktyget som föreningen själv redigerar innehållet i.

> Källkoden är privat eftersom den tillhör DatE-IT. Det här repot visar vad sajten gör och hur den är byggd.

**Demo:** [date-it-hemsida.vercel.app](https://date-it-hemsida.vercel.app/sv)

**Stack:** Next.js 16 (App Router), React 19, TypeScript, Payload CMS 3, Postgres, Docker, Vercel. Tester med Playwright och Vitest.

## Vad sajten gör

- **Svenska och engelska.** Alla sidor och allt innehåll finns på båda språken.
- **"Vad letar du efter?"** Studenter väljer exjobb, praktik, sommarjobb, extrajobb, trainee eller jobb och ser direkt vilka utställare som erbjuder det. Kända företag visas först. Fungerar med tangentbord och skärmläsare.
- **Sidor byggda av block.** Föreningen sätter ihop sidor av 20 färdiga block (hero, text, bildgalleri, paket, FAQ, sponsorer, nyheter med flera) utan att röra koden.
- **Nyheter, sponsorer, styrelse och mässinfo** som egna typer i dashboarden, så att mässdatum, plats och meny ändras på ett ställe.
- **Mobilen först.** Sajten används på mässgolvet, så mobilvyn testas lika noga som datorn.

## Dashboarden

- **Roller.** Administratörer ser och ändrar allt. Andra användare kommer bara åt sitt eget konto.
- **Utkast och live-förhandsvisning.** Ändringar syns i förhandsvisningen direkt och publiceras först när man vill.
- **Sidan uppdateras direkt.** När något publiceras byggs berörda sidor om automatiskt, så sajten är snabb utan att visa gammalt innehåll.
- **Bilder** lagras i molnet (Vercel Blob eller S3) i stället för på servern.

## Kvalitet

- **Åtta Playwright-sviter** mot en riktig server: sidorna, layouten, mobilvyn, bilderna, utställarsökningen, dashboarden, CMS-flödet och utkast.
- **Designsystem** med färgroller från loggan och uppmätt kontrast, så att all text klarar tillgänglighetskraven.
- **Driftguide** och Docker Compose för lokal utveckling. Vercel publicerar automatiskt från GitHub.

## Min roll

Jag gjorde allt från designsystemet och prototypen till datamodellen, sajten, dashboarden, testerna och driftsättningen.
