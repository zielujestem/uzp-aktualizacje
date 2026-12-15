# 🌐 UZP – UltraZajebistaPrzeglądarka

**Przeglądarka dla Windows z wbudowaną blokadą reklam, menedżerem haseł i narzędziami „hakerskimi”.**
Działa na silniku Chromium (Microsoft WebView2, ten sam co w Edge), a obok ma własny, eksperymentalny silnik **UZP Engine** (przełączanie: Ctrl+E).

## ⬇️ Pobierz

**[UZP-Setup.exe](https://github.com/zielujestem/uzp-aktualizacje/raw/main/UZP-Setup.exe)**: wersja **3.3** (15.12.2026)

Instalator nie potrzebuje uprawnień administratora. UZP instaluje się tylko dla Ciebie, w `%LOCALAPPDATA%\Programs\UZP`. Później aktualizuje się sam, jednym kliknięciem.

## 🛡️ Czy to bezpieczne? Windows ostrzega!

Windows SmartScreen może pokazać „System Windows ochronił ten komputer”. **Nie oznacza to wirusa.** Tak samo reaguje na każdy program bez płatnego certyfikatu wydawcy, który kosztuje kilkaset euro rocznie, a UZP to projekt hobbystyczny. Żeby uruchomić: **Więcej informacji → Uruchom mimo to**.

Co warto wiedzieć:

- ✅ **Zero telemetrii**: żadnego śledzenia, reklam ani zbierania danych
- ✅ Łączy się tylko ze stronami, które otwierasz, z GitHubem (sprawdzanie aktualizacji, listy filtrów reklam) i z Google, ale tylko jeśli sam włączysz synchronizację
- ✅ Twoje dane (historia, hasła, karty) zostają na Twoim komputerze, zaszyfrowane kontem Windows (DPAPI)
- ✅ Działa bez administratora: nie instaluje sterowników ani usług w tle

### 🔍 Sprawdź, czy plik jest oryginalny

Odcisk SHA-256 aktualnego instalatora (ten sam, który UZP sprawdza przy aktualizacji, zapisany w [update.json](update.json)):

```
ab79e2b69e8a3a846b923d63788f465ffc378e79e7cdf2e7bf61fab5675cebbe
```

Sprawdzisz go w PowerShellu:

```powershell
Get-FileHash .\UZP-Setup.exe -Algorithm SHA256
```

Możesz też wrzucić plik na [VirusTotal](https://www.virustotal.com/), żeby przeskanowało go kilkadziesiąt antywirusów naraz.

## ✨ Co ma

- 🛡️ **Tarcza**: blokuje reklamy i śledzące skrypty (EasyList, uBlock, polskie filtry), sama odrzuca banery cookies, blokuje wyskakujące okna, chroni przed phishingiem
- 🔑 **Menedżer haseł** i 💾 **przenoszenie na inny komputer**: jeden plik `.uzp` zaszyfrowany PIN-em (scrypt + AES-256 + HMAC)
- 🔎 Mądry pasek adresu, 👻 Karta-duch, przypinanie i grupy kart, podział ekranu
- ⬇️ Pobieranie z pauzą, prędkością i SHA-256
- 🎨 Style: Premium, Lawa, Głębia, Chmura, Gamer, Haker i inne + własna tapeta
- 🕵️ Narzędzia: Łowca mediów, edytor strony, CSS Lab, notatki, nagrywanie karty, paleta poleceń, terminal UZP

## 📋 Wymagania

Windows 10 lub 11 (64-bit). Środowisko Microsoft Edge WebView2, które w Windows 11 jest wbudowane; jeśli go brakuje, instalator to powie.

## 📁 Co jest w tym repozytorium

| Plik | Po co |
|---|---|
| `UZP-Setup.exe` | instalator |
| `update.json` | numer najnowszej wersji i odcisk SHA-256: stąd UZP wie, że jest aktualizacja, i sprawdza, czy pobrany plik jest nienaruszony |
| `uzp-wlasne.txt` | dodatkowe reguły blokowania reklam, które UZP pobiera |
