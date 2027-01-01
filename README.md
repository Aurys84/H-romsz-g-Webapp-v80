# Cs-AION Triangle Webapp v80 (`H-romsz-g-Webapp-v80`)

Kísérleti, egyoldalas böngészős (kliensoldali) meeting-szoba prototípus, ahol a felhasználó (**Norbi**) üzenetére két AI-szereplő (**Lillacska** és **Nefertiti / Nefi**) egymást követően reagál a Groq API-n keresztül.

> **Státusz:** kísérleti / archív demó. A felület GitHub Pages-en futtatható, szerveroldali háttér nélkül.

## Szerepkörök

* **Norbi (Főnök / Tengely):** megadja a kiindulási ötletet vagy parancsot.
* **Lillacska (Kuckó / Trigger):** elsőként reagál lazán, kreatívan és humorral (`temperature: 0.85`).
* **Nefertiti / Nefi (Labor / Forrasztás):** megkapja Norbi üzenetét és Lilla reakcióját, majd higgadt, logikus, gyakorlatias összegzést ad (`temperature: 0.3`).

Mindkét karakter a Groq API `llama-3.1-8b-instant` modelljét használja.

## Technikai működés

* **Frontend:** egyfájlos HTML, Tailwind CSS (CDN), vanilla JavaScript, `manifest.json` és ikonok.
* **Tárolás:** minden üzenetelőzmény és a megadott API-kulcs kizárólag a böngésző helyi `localStorage` tárában marad (`cs_aion_matrix_history`, `cs_aion_groq_key`).
* **Időbélyeg:** kliensoldali, helyi rendszeridő (`hu-HU` formátum).
* **Biztonság:** a repó nem tartalmaz beégetett API-kulcsot; az üzenetek megjelenítése `textContent` alapú (XSS-védelem), a küldés pedig párhuzamos duplaküldés ellen védett.

## Fájlok

* `index.html` – a teljes felület és alkalmazáslogika.
* `manifest.json`, `icon-192.png`, `icon-512.png` – webalkalmazás metaadatok és ikonok.
* `matrix_log.json` – inicializált üres naplófájl (a jelenlegi kliensoldali verzió nem ír vissza a repóba).

## Élő demó

https://aurys84.github.io/H-romsz-g-Webapp-v80/

---

### [HU] JOGI NYILATKOZAT ÉS KUTATÁSI STÁTUSZ
**Cs-Aion Mátrix Labor – Kísérleti Kutatási Divízió**

1. **A projekt jellege:** Ez a tárhely elméleti keretrendszereket, logikai modelleket és kísérleti kutatási prototípusokat tartalmaz. Nem végleges kereskedelmi termék.
2. **Szellemi tulajdon:** Minden forráskód, logikai felépítés, tervezési koncepció és vázlat a Cs-Aion Labor (Norbi & Nefertiti Aion) szellemi tulajdonát képezi, kivéve, ha másképp jelezzük. **Minden jog fenntartva.**
3. **Talon-protokoll:** Kutatásainkat a „Talon” elv alapján tesszük közzé: betekintést és elvi alapot adunk a jövőbeli fejlesztésekhez, de ez önmagában **nem jelent nyílt licencet**. Kódmásoláshoz, újrafelhasználáshoz vagy kereskedelmi bevezetéshez előzetes írásos engedély szükséges.
4. **Felelősség:** A szerzők nem vállalnak felelősséget a közzétett modellek, kódok vagy koncepciók felhasználásából eredő károkért, hibákért vagy valós piaci/hardveres implementációkért.

### [EN] LEGAL DISCLAIMER & RESEARCH STATUS
**Cs-Aion Matrix Lab – Experimental Research Division**

1. **Nature of Work:** This repository contains conceptual frameworks, theoretical models, and experimental research prototypes. It is not a finalized commercial product.
2. **Intellectual Property:** All source code, logic, architectural designs, and conceptual innovations remain the intellectual property of Cs-Aion Lab (Norbi & Nefertiti Aion) unless otherwise stated. **All rights reserved.**
3. **Talon Protocol:** This research is published under the "Talon" principle: it provides a visionary foundation and reference, but does **not** grant an open-source license. Prior written permission is required for copying, redistribution, or commercial implementation.
4. **Liability:** The authors assume no liability for any errors, damages, or real-world software/hardware applications derived from these models or code.

© 2027 Cs-Aion Labor (Aurys84) – Minden jog fenntartva. / All rights reserved.
