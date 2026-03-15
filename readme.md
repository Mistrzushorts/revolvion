# REVOLVION — README

## O grze

Revolvion to gra idle/incremental stworzona przez **Mistrzu Shorts**. Gra polega na obracaniu kolorowych kół, zbieraniu mnożników i przechodzeniu przez kolejne warstwy prestige w drodze do nieskończoności.

---

## Mechanika podstawowa

Gra posiada 10 kolorowych kół (Red, Orange, Yellow, Lime, Cyan, Blue, Purple, Pink, White, Silver). Każde koło kręci się z określoną prędkością mierzoną w okrążeniach na sekundę. Po każdym okrążeniu koło dodaje do swojego mnożnika wartość `multGainPerLap`. Wynik punktowy za każde okrążenie liczony jest ze wzoru:

```
scorePerLap = (mult_Red × mult_Orange × ... × mult_Silver × prestigeMult) ^ prestigeExp
```

Koła odblokowuje się stopniowo — każde następne pojawia się gdy poprzednie zostanie zakupione.

---

## Ulepszenia kół

Każde koło ma poziomy od 1 do maksymalnego (domyślnie 100, rośnie z ascensionami). Koszt każdego kolejnego poziomu rośnie wykładniczo ze stałą skalowania charakterystyczną dla danego koła. Wyższy poziom = wyższa prędkość = więcej okrążeń = szybszy wzrost mnożnika.

---

## Ascension

Gdy koło osiągnie maksymalny poziom, pojawia się przycisk **Ascend**. Ascension:
- Resetuje poziom koła do 5
- Zwiększa `multGainPerLap` tego koła — bazowo każda ascension mnoży przyrost mnożnika przez 10
- Podnosi maksymalny poziom o 10
- Lekko zwiększa koszt skalowania

Ascension Power widoczny w statystykach pokazuje łączną siłę wszystkich wykonanych ascensionów.

---

## Prestige

Prestige jest dostępny gdy spełnione są **dwa warunki jednocześnie**:
- Score przekracza aktualny próg: `1.337e6 × 10^liczbaPrestigy`
- Score jest co najmniej 10 razy większy niż rekord poprzedniego prestige

Prestige resetuje: score, poziomy kół, ascensiony, łączne okrążenia, wydane monety.

Prestige **nie resetuje**: czasu gry, osiągnięć, Time Flux, liczby prestige'ów.

Po prestige gracz otrzymuje:

**Prestige Exponent** (wzór):
```
jeśli log10(score) ≤ 10 → exp = 1.0
dl = max(0, log10(log10(score)) - 1.0)
exp = 1.0 + 0.4543 × dl^0.7
```
Przy 1e308 daje ~1.60, rośnie ciągle bez twardego cap.

**Prestige Mult** (wzór):
```
jeśli log10(score) ≤ 6.126 → mult = 1
x = log10(score) - 6.126
log10(mult) = 1.0868 × x^0.613
```
Przy 1e7 daje ~×10, przy 1e308 daje ~×1e36, rośnie ciągle.

Tabela referencyjna:

| Score | Exp | Mult |
|---|---|---|
| 1.337e6 | 1.000 | ×1 |
| 1e7 | 1.000 | ×10 |
| 1e20 | 1.196 | 1e5.4 |
| 1e50 | 1.354 | 1e11 |
| 1e100 | 1.454 | 1e17.6 |
| 1e308 | 1.600 | 1e36 |
| 1e1000 | 1.738 | 1e74.7 |

---

## Time Flux

Time Flux (TF) to zasób gromadzony gdy gracz jest offline — domyślnie 6 minut TF za każdą godzinę nieobecności, pojemność 1 godzina.

**Game Speed:**
- ×1 — normalny czas, bez zużycia TF
- ×2 — gra 2× szybciej, zużywa 1 sekundę TF na sekundę rzeczywistą
- ×3 — gra 3× szybciej, zużywa 2 sekundy TF na sekundę rzeczywistą

**Time Warp** — gracz może wydać zgromadzony TF aby pominąć określoną ilość czasu gry.

**Ulepszenia TF:**
- Double TF Capacity — podwaja pojemność zasobnika
- Increase TF Gain — zwiększa prędkość gromadzenia TF ×1.8 za poziom

**Kliknięcia** — kliknięcie przycisku 235 razy daje 6 minut TF. Po sukcesie pojawia się 6-minutowy cooldown.

---

## Osiągnięcia

Gra posiada 6 osiągnięć. Każde odblokowane osiągnięcie daje ×1.01 do wszystkich `multGainPerLap`. Najedź kursorem (lub przytrzymaj na telefonie) na kafelek osiągnięcia aby zobaczyć warunek odblokowania.

| # | Nazwa | Warunek |
|---|---|---|
| #001 | Pierwsze kroki | Zdobądź 100 punktów |
| #002 | Poważna sprawa | Zdobądź 5,000,000 punktów |
| #003 | Elite | Zdobądź 1.337e13 punktów |
| #004 | Nice. | Zdobądź 6.969e69 punktów |
| #005 | Googol | Zdobądź 1e100 punktów |
| #006 | Kres możliwości | Zdobądź 1.79e305 punktów |

---

## Hotkeys (klawiatura)

| Klawisz | Akcja |
|---|---|
| **B** | Kup jedno ulepszenie dla każdego koła na które stać |
| **M** | Kup maksymalnie ile się da dla wszystkich kół |
| **A** | Ascenduj wszystkie koła będące na maksymalnym poziomie |

---

## Zapis gry

Gra zapisuje się automatycznie co 30 sekund do localStorage przeglądarki. W zakładce **Options** dostępne są:
- **Manual Save** — natychmiastowy zapis
- **Export** — eksport save'a jako string Base64 (do skopiowania/przechowania)
- **Import** — wczytanie save'a z Base64
- **Hard Reset** — całkowite skasowanie postępu

---

## Formatowanie liczb

Gra używa własnego systemu skrótów:

```
K M B T Qa Qi Sx Sp Oc No Dc UDc DDc ... Vg UVg DVg ... Tg ... Qd ... Qt ... Se ... St ... Og ... Nn ... NNn
```

Sufiksy pokrywają zakres od 1e3 do 1e303. Powyżej 1e303 wyświetlana jest notacja naukowa (np. `1.23e450`).

---

## Postęp do Infinity

Pasek na dole ekranu pokazuje postęp do wartości 1.8e308 (maksimum liczby zmiennoprzecinkowej JavaScript). Wzór: `log10(score) / 308.255 × 100%`. Przy score = 1e154 pasek wynosi ~50%, przy 1e77 wynosi ~25%.

---

## Wymagania techniczne

Gra działa jako pojedynczy plik HTML — nie wymaga instalacji, serwera ani połączenia z internetem. Kompatybilna z każdą nowoczesną przeglądarką (Chrome, Firefox, Safari, Edge). Działa na telefonie — interfejs automatycznie przełącza się na layout mobilny przy szerokości ekranu ≤600px.

---

## Wersja

**1.0** — Revolvion, autor: Mistrzu Shorts# REVOLVION — README

## O grze

Revolvion to gra idle/incremental stworzona przez **Mistrzu Shorts**. Gra polega na obracaniu kolorowych kół, zbieraniu mnożników i przechodzeniu przez kolejne warstwy prestige w drodze do nieskończoności.

---

## Mechanika podstawowa

Gra posiada 10 kolorowych kół (Red, Orange, Yellow, Lime, Cyan, Blue, Purple, Pink, White, Silver). Każde koło kręci się z określoną prędkością mierzoną w okrążeniach na sekundę. Po każdym okrążeniu koło dodaje do swojego mnożnika wartość `multGainPerLap`. Wynik punktowy za każde okrążenie liczony jest ze wzoru:

```
scorePerLap = (mult_Red × mult_Orange × ... × mult_Silver × prestigeMult) ^ prestigeExp
```

Koła odblokowuje się stopniowo — każde następne pojawia się gdy poprzednie zostanie zakupione.

---

## Ulepszenia kół

Każde koło ma poziomy od 1 do maksymalnego (domyślnie 100, rośnie z ascensionami). Koszt każdego kolejnego poziomu rośnie wykładniczo ze stałą skalowania charakterystyczną dla danego koła. Wyższy poziom = wyższa prędkość = więcej okrążeń = szybszy wzrost mnożnika.

---

## Ascension

Gdy koło osiągnie maksymalny poziom, pojawia się przycisk **Ascend**. Ascension:
- Resetuje poziom koła do 5
- Zwiększa `multGainPerLap` tego koła — bazowo każda ascension mnoży przyrost mnożnika przez 10
- Podnosi maksymalny poziom o 10
- Lekko zwiększa koszt skalowania

Ascension Power widoczny w statystykach pokazuje łączną siłę wszystkich wykonanych ascensionów.

---

## Prestige

Prestige jest dostępny gdy spełnione są **dwa warunki jednocześnie**:
- Score przekracza aktualny próg: `1.337e6 × 10^liczbaPrestigy`
- Score jest co najmniej 10 razy większy niż rekord poprzedniego prestige

Prestige resetuje: score, poziomy kół, ascensiony, łączne okrążenia, wydane monety.

Prestige **nie resetuje**: czasu gry, osiągnięć, Time Flux, liczby prestige'ów.

Po prestige gracz otrzymuje:

**Prestige Exponent** (wzór):
```
jeśli log10(score) ≤ 10 → exp = 1.0
dl = max(0, log10(log10(score)) - 1.0)
exp = 1.0 + 0.4543 × dl^0.7
```
Przy 1e308 daje ~1.60, rośnie ciągle bez twardego cap.

**Prestige Mult** (wzór):
```
jeśli log10(score) ≤ 6.126 → mult = 1
x = log10(score) - 6.126
log10(mult) = 1.0868 × x^0.613
```
Przy 1e7 daje ~×10, przy 1e308 daje ~×1e36, rośnie ciągle.

Tabela referencyjna:

| Score | Exp | Mult |
|---|---|---|
| 1.337e6 | 1.000 | ×1 |
| 1e7 | 1.000 | ×10 |
| 1e20 | 1.196 | 1e5.4 |
| 1e50 | 1.354 | 1e11 |
| 1e100 | 1.454 | 1e17.6 |
| 1e308 | 1.600 | 1e36 |
| 1e1000 | 1.738 | 1e74.7 |

---

## Time Flux

Time Flux (TF) to zasób gromadzony gdy gracz jest offline — domyślnie 6 minut TF za każdą godzinę nieobecności, pojemność 1 godzina.

**Game Speed:**
- ×1 — normalny czas, bez zużycia TF
- ×2 — gra 2× szybciej, zużywa 1 sekundę TF na sekundę rzeczywistą
- ×3 — gra 3× szybciej, zużywa 2 sekundy TF na sekundę rzeczywistą

**Time Warp** — gracz może wydać zgromadzony TF aby pominąć określoną ilość czasu gry.

**Ulepszenia TF:**
- Double TF Capacity — podwaja pojemność zasobnika
- Increase TF Gain — zwiększa prędkość gromadzenia TF ×1.8 za poziom

**Kliknięcia** — kliknięcie przycisku 235 razy daje 6 minut TF. Po sukcesie pojawia się 6-minutowy cooldown.

---

## Osiągnięcia

Gra posiada 6 osiągnięć. Każde odblokowane osiągnięcie daje ×1.01 do wszystkich `multGainPerLap`. Najedź kursorem (lub przytrzymaj na telefonie) na kafelek osiągnięcia aby zobaczyć warunek odblokowania.

| # | Nazwa | Warunek |
|---|---|---|
| #001 | Pierwsze kroki | Zdobądź 100 punktów |
| #002 | Poważna sprawa | Zdobądź 5,000,000 punktów |
| #003 | Elite | Zdobądź 1.337e13 punktów |
| #004 | Nice. | Zdobądź 6.969e69 punktów |
| #005 | Googol | Zdobądź 1e100 punktów |
| #006 | Kres możliwości | Zdobądź 1.79e305 punktów |

---

## Hotkeys (klawiatura)

| Klawisz | Akcja |
|---|---|
| **B** | Kup jedno ulepszenie dla każdego koła na które stać |
| **M** | Kup maksymalnie ile się da dla wszystkich kół |
| **A** | Ascenduj wszystkie koła będące na maksymalnym poziomie |

---

## Zapis gry

Gra zapisuje się automatycznie co 30 sekund do localStorage przeglądarki. W zakładce **Options** dostępne są:
- **Manual Save** — natychmiastowy zapis
- **Export** — eksport save'a jako string Base64 (do skopiowania/przechowania)
- **Import** — wczytanie save'a z Base64
- **Hard Reset** — całkowite skasowanie postępu

---

## Formatowanie liczb

Gra używa własnego systemu skrótów:

```
K M B T Qa Qi Sx Sp Oc No Dc UDc DDc ... Vg UVg DVg ... Tg ... Qd ... Qt ... Se ... St ... Og ... Nn ... NNn
```

Sufiksy pokrywają zakres od 1e3 do 1e303. Powyżej 1e303 wyświetlana jest notacja naukowa (np. `1.23e450`).

---

## Postęp do Infinity

Pasek na dole ekranu pokazuje postęp do wartości 1.8e308 (maksimum liczby zmiennoprzecinkowej JavaScript). Wzór: `log10(score) / 308.255 × 100%`. Przy score = 1e154 pasek wynosi ~50%, przy 1e77 wynosi ~25%.

---

## Wymagania techniczne

Gra działa jako pojedynczy plik HTML — nie wymaga instalacji, serwera ani połączenia z internetem. Kompatybilna z każdą nowoczesną przeglądarką (Chrome, Firefox, Safari, Edge). Działa na telefonie — interfejs automatycznie przełącza się na layout mobilny przy szerokości ekranu ≤600px.

---

## Wersja

**1.0** — Revolvion, autor: Mistrzu Shorts