# Polityka Prywatności — Prosta Lista

**Ostatnia aktualizacja: 12 grudnia 2026**

Niniejsza Polityka Prywatności opisuje, w jaki sposób aplikacja mobilna **Prosta Lista** („aplikacja", „my") przetwarza dane osobowe użytkowników.

> Prosta Lista to nowa wersja aplikacji publikowanej wcześniej pod nazwą „Vox App". Niniejsza polityka zastępuje w całości poprzednią politykę prywatności.

---

## 1. Administrator danych

Administratorem danych osobowych jest:

**Tomasz Bilka** (bbdev.pl)
Kontakt: **bbdevpl@gmail.com**

## 2. Jakie dane zbieramy

Do korzystania z aplikacji potrzebujesz konta. Podanie danych wymaganych do logowania jest dobrowolne, ale bez nich nie możesz korzystać z aplikacji. Współdzielenie list jest opcjonalne. Przetwarzamy wyłącznie dane niezbędne do jej działania:

| Dane                                                          | Źródło                           | Cel                                                               |
| ------------------------------------------------------------- | -------------------------------- | ----------------------------------------------------------------- |
| Adres e-mail                                                  | logowanie Google lub Apple       | identyfikacja konta, kontakt w sprawach konta                     |
| Imię i nazwisko lub nazwa wyświetlana (jeśli dostępne) | Google lub Apple | obsługa profilu użytkownika |
| Identyfikator użytkownika                                     | dostawca logowania / system kont | powiązanie Twoich danych z Twoim kontem                           |
| Nazwy list, elementy, opisy i stan odhaczenia | Ty i osoby współdzielące listę | wyświetlanie i synchronizacja list |
| Identyfikatory uczestników i autorów wpisów, dane zaproszeń (skrót tokenu, daty ważności i użycia) | system współdzielenia | zarządzanie dostępem i oznaczanie autorstwa |
| Podstawowe znaczniki techniczne (daty utworzenia/modyfikacji) | generowane automatycznie         | synchronizacja i porządkowanie danych                             |
| Dane diagnostyczne (błędy, ostrzeżenia, ślady stosu, wersja aplikacji oraz informacje techniczne o urządzeniu i systemie) | automatycznie przy problemach technicznych, także bez awarii | diagnozowanie i usuwanie błędów (Sentry) |

**Uwaga dotycząca logowania Apple:** jeśli przy logowaniu wybierzesz opcję „Ukryj mój adres e-mail", zamiast Twojego adresu e-mail otrzymamy adres przekierowujący wygenerowany przez Apple.

### Aparat i ustawienia urządzenia

Dostęp do aparatu jest opcjonalny. Możesz go cofnąć w ustawieniach urządzenia i nadal korzystać z pozostałych funkcji aplikacji. Gdy wybierzesz skanowanie zaproszenia, aplikacja poprosi o dostęp do aparatu. Kod QR jest odczytywany na urządzeniu. Aplikacja nie zapisuje ani nie przesyła zdjęć ani nagrań ze skanera. Do serwera trafia kod zaproszenia w celu sprawdzenia dostępu.

Wybór ekranu startowego, stylu i rozmiaru tekstu zapisujemy lokalnie na urządzeniu.

### Czego NIE zbieramy

- danych analitycznych i statystyk użycia — aplikacja nie zawiera narzędzi analityki produktowej,
- danych lokalizacyjnych,
- danych reklamowych — aplikacja nie wyświetla reklam i nie profiluje użytkowników,
- kontaktów, zdjęć z galerii ani nagrań z mikrofonu.

Nie sprzedajemy ani nie udostępniamy danych osobowych w celach marketingowych.

## 3. Podstawa prawna i cel przetwarzania

Dane przetwarzamy na podstawie **art. 6 ust. 1 lit. b RODO** — przetwarzanie jest niezbędne do świadczenia usługi (utrzymania konta oraz przechowywania i synchronizacji Twoich list oraz obsługi współdzielenia na Twoje żądanie). Dane diagnostyczne przetwarzamy w tym samym celu — utrzymania działania aplikacji. W zakresie obsługi żądań związanych z danymi (np. usunięcie konta) podstawą jest wypełnienie obowiązków prawnych (art. 6 ust. 1 lit. c RODO).

## 4. Gdzie przechowujemy dane

Dane konta i list przechowujemy w usłudze **Supabase** (baza danych i system kont) na serwerach zlokalizowanych **w Unii Europejskiej**. Transmisja danych między aplikacją a serwerem jest szyfrowana (TLS/HTTPS).

## 5. Odbiorcy danych

Zalogowana osoba z ważnym zaproszeniem może przed dołączeniem zobaczyć nazwę listy i liczbę uczestników. Dostęp do wpisów uzyskuje po dołączeniu. Na liście uczestników aplikacja nie wyświetla imion, nazwisk ani adresów e-mail.

Właściciel i uczestnicy współdzielonej listy widzą jej treść i mogą ją zmieniać. Każde zaproszenie pozwala jednej osobie dołączyć do listy, dlatego przekaż je tylko wybranej osobie. Jeśli wysyłasz listę jako tekst, odbiorca otrzymuje niezależną kopię. Cofnięcie dostępu nie usuwa tej kopii.

W zakresie niezbędnym do działania aplikacji dane przetwarzają:

- **Supabase** — hosting bazy danych i uwierzytelnianie (region UE),
- **Sentry** — raporty błędów aplikacji (bez celowego zbierania danych identyfikujących użytkownika),
- **Google i Apple** — obsługują logowanie i sprawdzanie dostępności aktualizacji w odpowiednim sklepie. Przy sprawdzaniu wersji sklep otrzymuje identyfikator aplikacji i może otrzymać dane połączenia, takie jak adres IP.
- **Expo (EAS Update)** — umożliwia sprawdzanie i pobieranie aktualizacji aplikacji. W tym celu może przetwarzać informacje o wersji aplikacji, platformie i połączeniu sieciowym.

## 6. Okres przechowywania

Dane konta przechowujemy do jego usunięcia. Usunięcie konta obejmuje również listy, których jesteś właścicielem, wraz ze wszystkimi elementami. Pozostali uczestnicy tracą do nich dostęp. Usuwamy też Twoje członkostwo w cudzych listach. Dodane przez Ciebie wpisy na tych listach mogą pozostać widoczne dla ich uczestników.

Gdy usuwasz pojedynczą listę lub wpis, system oznacza je jako usunięte na potrzeby synchronizacji. Po upływie 30 dni od usunięcia najbliższy automatyczny cykl czyszczenia trwale usuwa te dane z bazy.

Zaproszenie wygasa po 7 dniach, chyba że wcześniej zostanie wykorzystane lub unieważnione.

## 7. Usunięcie konta

Konto możesz usunąć w każdej chwili:

- **w aplikacji**: Ustawienia → ikona konta → „Usuń konto", lub
- **mailowo**: szczegóły w instrukcji [Usuwanie konta](./DELETE_ACCOUNT.md).

## 8. Twoje prawa

Zgodnie z RODO masz prawo do: dostępu do swoich danych, ich sprostowania, usunięcia, ograniczenia przetwarzania, przenoszenia danych oraz wniesienia sprzeciwu. Masz również prawo wnieść skargę do organu nadzorczego (w Polsce: Prezes Urzędu Ochrony Danych Osobowych, uodo.gov.pl).

W celu realizacji swoich praw skontaktuj się z nami: **bbdevpl@gmail.com**.

## 9. Dzieci

Aplikacja nie jest kierowana do dzieci i nie zbiera świadomie danych osób poniżej 13. roku życia.

## 10. Zmiany niniejszej polityki

O zmianach polityki poinformujemy, publikując nową wersję pod tym adresem i aktualizując datę „Ostatnia aktualizacja". Istotne zmiany zakomunikujemy dodatkowo w aplikacji.

## 11. Kontakt

Pytania dotyczące niniejszej polityki: **bbdevpl@gmail.com**

---

# Privacy Policy — Prosta Lista

**Last updated: 12 December 2026**

This Privacy Policy describes how the **Prosta Lista** mobile application ("the app", "we") processes users' personal data.

> Prosta Lista is the new version of the application previously published as "Vox App". This policy fully replaces the previous privacy policy.

---

## 1. Data Controller

The data controller is:

**Tomasz Bilka** (bbdev.pl)
Contact: **bbdevpl@gmail.com**

## 2. What Data We Collect

You choose whether to provide the required sign-in information. Without it, you cannot use the app. Sharing lists is optional. We process only the data necessary for it to work:

| Data                                                   | Source                            | Purpose                                            |
| ------------------------------------------------------ | --------------------------------- | -------------------------------------------------- |
| Email address                                          | Google or Apple sign-in           | account identification, account-related contact    |
| Full name or display name (if available) | Google or Apple | managing your profile |
| User identifier                                        | sign-in provider / account system | linking your data to your account                  |
| List names, items, descriptions and checked states | You and other list members | displaying and syncing lists |
| Member and item author IDs, invitation details (token hash, expiry and use dates) | sharing system | managing access and indicating authorship |
| Basic technical metadata (created/modified timestamps) | generated automatically           | synchronization and data ordering                  |
| Diagnostic data (errors, warnings, stack traces, app version and technical details about the device and operating system) | automatically when technical issues occur, even if the app does not crash | troubleshooting and fixing errors (Sentry) |

**Note on Apple sign-in:** if you choose "Hide My Email" during sign-in, we receive an Apple relay address instead of your personal email address.

### Camera and device settings

Camera access is optional. You can revoke it in your device settings and continue using all other features. When you choose to scan an invitation, the app requests camera access. It reads the QR code on your device. The app does not save or transmit photos or videos from the scanner. It sends the invitation code to the server to verify access.

Your start screen, style and text size preferences are stored locally on your device.

### What We Do NOT Collect

- analytics or usage statistics — the app contains no product analytics tools,
- location data,
- advertising data — the app shows no ads and does not profile users,
- contacts, photos from your library or microphone recordings.

We do not sell or share personal data for marketing purposes.

## 3. Legal Basis and Purpose

We process data under **Art. 6(1)(b) GDPR** — processing is necessary to provide the service (maintaining your account and storing and synchronizing your lists, and enabling sharing at your request). We process diagnostic data for the same purpose — keeping the app working. Handling data-related requests (e.g. account deletion) is based on compliance with legal obligations (Art. 6(1)(c) GDPR).

## 4. Where Data Is Stored

We store account and list data in **Supabase** (database and authentication) on servers located **in the European Union**. Data transmission between the app and the server is encrypted (TLS/HTTPS).

## 5. Data Recipients

A signed-in user with a valid invitation can see the list name and member count before joining. They can access items once they join. The member list does not display names or email addresses.

The owner and members of a shared list can see and edit its contents. Each invitation lets one person join, so send it only to the intended recipient. When you send a list as text, the recipient gets a separate copy. Revoking access does not delete that copy.

To the extent necessary for the app to function, data is processed by:

- **Supabase** — database hosting and authentication (EU region),
- **Sentry** — application error reporting (no intentional collection of user-identifying data),
- **Google and Apple** provide sign-in and app store update checks. During an update check, the store receives the app identifier and may receive connection details such as your IP address.
- **Expo (EAS Update)** checks for and delivers app updates. It may process information about the app version, platform and network connection for this purpose.

## 6. Retention Period

We retain account data until you delete your account. When you delete your account, we delete the lists you own and all their items. Other members lose access to those lists. We also remove your membership from lists owned by others. Items you added to those lists may remain visible to their members.

When you delete an individual list or item, the system marks it as deleted for synchronization. The first scheduled cleanup after 30 days permanently removes it from the database.

Invitations expire after 7 days unless used or revoked earlier.

## 7. Account Deletion

You can delete your account at any time:

- **in the app**: Settings → account icon → "Delete account", or
- **by email**: see the [Account deletion](./DELETE_ACCOUNT.md) instructions.

## 8. Your Rights

Under the GDPR you have the right to: access your data, rectify it, erase it, restrict processing, data portability, and object to processing. You also have the right to lodge a complaint with a supervisory authority (in Poland: the President of the Personal Data Protection Office, uodo.gov.pl).

To exercise your rights, contact us at: **bbdevpl@gmail.com**.

## 9. Children

The app is not directed at children and does not knowingly collect data from anyone under 13 years of age.

## 10. Changes to This Policy

We will announce changes by publishing a new version at this address and updating the "Last updated" date. Material changes will additionally be communicated in the app.

## 11. Contact

Questions about this policy: **bbdevpl@gmail.com**
