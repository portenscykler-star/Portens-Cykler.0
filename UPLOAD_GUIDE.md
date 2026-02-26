# Guide til at uploade Portens Cykler til Simply

## Filer der skal uploades:
- ✅ index.html
- ✅ styles.css
- ✅ script.js

## Metode 1: Via Simply's File Manager (Nemmest)

1. **Log ind på Simply**
   - Gå til din Simply kontrolpanel
   - Log ind med dine credentials

2. **Find File Manager**
   - Gå til "Filer" eller "File Manager"
   - Naviger til din domain's root mappe (oftest `public_html` eller `www`)

3. **Upload filerne**
   - Upload alle 3 filer: `index.html`, `styles.css`, `script.js`
   - Sørg for at `index.html` ligger i roden (ikke i en undermappe)

4. **Tjek**
   - Gå til din domain i browseren
   - Hjemmesiden skulle nu være live!

## Metode 2: Via FTP (Hvis du har FTP adgang)

1. **FTP Oplysninger fra Simply**
   - FTP server: (fås fra Simply kontrolpanel)
   - Brugernavn: (dit Simply brugernavn)
   - Password: (dit Simply password)
   - Port: 21 (standard)

2. **Brug FTP program**
   - Brug FileZilla (gratis) eller lignende
   - Forbind til din server
   - Upload alle 3 filer til `public_html` eller `www` mappen

## Vigtigt:
- ✅ Alle 3 filer skal være i samme mappe
- ✅ `index.html` skal være i roden (ikke i undermappe)
- ✅ Filnavnene skal være præcist: `index.html`, `styles.css`, `script.js`
- ✅ Efter upload, vent et par minutter før du tjekker

## Test efter upload:
1. Gå til din domain: `http://din-domain.dk` eller `https://din-domain.dk`
2. Tjek at alle sektioner vises korrekt
3. Test kontaktformularen
4. Test mobilmenu (på telefon)

## Hvis noget ikke virker:
- Tjek at alle filer er uploadet
- Tjek at filnavnene er korrekte (ingen store/små bogstaver fejl)
- Tjek at `index.html` ligger i roden
- Ryd browser cache (Ctrl+Shift+R eller Cmd+Shift+R)

