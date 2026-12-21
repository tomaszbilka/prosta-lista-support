# Polityka Prywatności — Prosta Lista

**Ostatnia aktualizacja: 21 grudnia 2026**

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
| Nazwy i kolory list, wpisy, opisy, stan wykonania oraz kolejność list i wpisów | Ty i osoby współdzielące listę | wyświetlanie i synchronizacja list |
| Identyfikatory uczestników i autorów wpisów, dane zaproszeń (skrót tokenu, daty ważności i użycia) | system współdzielenia | zarządzanie dostępem i oznaczanie autorstwa |
| Podstawowe znaczniki techniczne (daty utworzenia/modyfikacji) | generowane automatycznie         | synchronizacja i porządkowanie danych                             |
| Dane diagnostyczne (błędy, ostrzeżenia, ślady stosu, stan połączenia i synchronizacji, wersja aplikacji oraz informacje techniczne o urządzeniu i systemie) | automatycznie przy problemach technicznych, także bez awarii | diagnozowanie i usuwanie błędów (Sentry) |
| Adres e-mail, treść wiadomości i ewentualne załączniki | korespondencja z Tobą | pomoc techniczna, obsługa zgłoszeń naruszeń i wniosków dotyczących konta |

**Uwaga dotycząca logowania Apple:** jeśli przy logowaniu wybierzesz opcję „Ukryj mój adres e-mail", zamiast Twojego adresu e-mail otrzymamy adres przekierowujący wygenerowany przez Apple.

### Aparat i ustawienia urządzenia

Dostęp do aparatu jest opcjonalny. Możesz go cofnąć w ustawieniach urządzenia i nadal korzystać z pozostałych funkcji aplikacji. Gdy wybierzesz skanowanie zaproszenia, aplikacja poprosi o dostęp do aparatu. Kod QR jest odczytywany na urządzeniu. Aplikacja nie zapisuje ani nie przesyła zdjęć ani nagrań ze skanera. Do serwera trafia kod zaproszenia w celu sprawdzenia dostępu.

Na urządzeniu zapisujemy ustawienia języka, motywu, stylu, rozmiaru tekstu, haptyki i ekranu startowego oraz wybór opcji „Nie wygaszaj ekranu” dla poszczególnych list. Aplikacja zapamiętuje też czas sprawdzenia aktualizacji oraz wersję i czas odrzucenia powiadomienia o aktualizacji.

### Kontakt i zgłaszanie naruszeń

Jeśli piszesz do nas na **bbdevpl@gmail.com**, otrzymujemy dane zawarte w wiadomości, w tym w załącznikach. Podaj tylko informacje potrzebne do wyjaśnienia sprawy. Nie wysyłaj kodów zaproszeń ani całych list. Zobacz [jak zgłosić naruszenie](./SUPPORT.md#zgłaszanie-naruszeń).

### Czego NIE zbieramy

- danych analitycznych i statystyk użycia — aplikacja nie zawiera narzędzi analityki produktowej,
- danych lokalizacyjnych,
- danych reklamowych — aplikacja nie wyświetla reklam i nie profiluje użytkowników,
- kontaktów, zdjęć z galerii ani nagrań z mikrofonu.

Nie sprzedajemy ani nie udostępniamy danych osobowych w celach marketingowych.

## 3. Podstawa prawna i cel przetwarzania

Dane przetwarzamy na podstawie **art. 6 ust. 1 lit. b RODO** — przetwarzanie jest niezbędne do świadczenia usługi (utrzymania konta oraz przechowywania i synchronizacji Twoich list oraz obsługi współdzielenia na Twoje żądanie). Dane diagnostyczne przetwarzamy w tym samym celu — utrzymania działania aplikacji. W zakresie obsługi żądań związanych z danymi (np. usunięcie konta) podstawą jest wypełnienie obowiązków prawnych (art. 6 ust. 1 lit. c RODO).

## 4. Gdzie przechowujemy dane

Dane konta i list przechowujemy w usłudze **Supabase** (baza danych i system kont) na serwerach zlokalizowanych **w Unii Europejskiej**. Transmisja danych między aplikacją a serwerem jest szyfrowana (TLS/HTTPS). Aplikacja zapisuje też na urządzeniu dane sesji, lokalną kopię list i wpisów oraz zmiany oczekujące na synchronizację.

Na urządzeniu mogą też pozostać dane profilu oczekujące na zapis oraz lokalne kopie zmian, których serwer nie przyjął, wraz z ostatnią znaną wersją wpisu z serwera, jeśli jest dostępna. Możesz przejrzeć i usunąć te kopie w aplikacji. Gdy wybierzesz kopiowanie nazwy lub opisu, wybrany tekst trafi do schowka systemowego.

## 5. Odbiorcy danych

Osoba zalogowana z ważnym zaproszeniem widzi przed dołączeniem nazwę i kolor listy. Serwer przekazuje aplikacji również liczbę uczestników i informację o tym, czy ta osoba już należy do listy. Skanowanie kodu nie powoduje dołączenia. Nowa osoba uzyskuje dostęp do wpisów po wybraniu „Dołącz do listy”. Panel „Dostęp do listy” pokazuje Twoją rolę i łączną liczbę osób, bez ich nazwisk i adresów e-mail.

Właściciel i uczestnicy współdzielonej listy widzą jej treść i mogą ją zmieniać. Każde zaproszenie pozwala jednej osobie dołączyć do listy, dlatego przekaż je tylko wybranej osobie. Uczestnicy mogą też powielić listę na własnym koncie lub wysłać jej treść jako tekst poza aplikację. Cofnięcie dostępu lub usunięcie oryginału nie usuwa tych niezależnych kopii.

W zakresie niezbędnym do działania aplikacji dane przetwarzają:

- **Supabase** — przechowuje dane i obsługuje logowanie (region UE). Przy sprawdzaniu aktualizacji aplikacja pyta o wersję dostępną dla danej platformy (iOS lub Android) i porównuje ją na urządzeniu z wersją zainstalowaną.
- **Sentry** — raporty błędów aplikacji (bez celowego zbierania danych identyfikujących użytkownika),
- **Google i Apple** obsługują logowanie zgodnie z Twoim wyborem. Po wybraniu aktualizacji otwiera się strona aplikacji w Google Play lub App Store. **Google (Gmail)** obsługuje też naszą skrzynkę kontaktową.
- **Expo (EAS Update)** — umożliwia sprawdzanie i pobieranie aktualizacji aplikacji. W tym celu może przetwarzać informacje o wersji aplikacji, platformie i połączeniu sieciowym.

## 6. Okres przechowywania

Dane konta przechowujemy do jego usunięcia. Usunięcie konta obejmuje również listy, których jesteś właścicielem, wraz ze wszystkimi elementami. Pozostali uczestnicy tracą do nich dostęp. Usuwamy też Twoje członkostwo w cudzych listach. Dodane przez Ciebie wpisy na tych listach mogą pozostać widoczne dla ich uczestników.

Gdy usuwasz pojedynczą listę lub wpis, system oznacza je jako usunięte na potrzeby synchronizacji. Po upływie 30 dni od usunięcia najbliższy automatyczny cykl czyszczenia trwale usuwa te dane z bazy.

Kod zaproszenia działa przez 7 dni, chyba że wcześniej zostanie wykorzystany lub unieważniony. Wygaśnięcie kodu nie usuwa automatycznie danych zaproszenia. Cofnięcie udostępniania usuwa zaproszenia i członkostwa dotyczące tej listy.

## 7. Usunięcie konta

Konto możesz usunąć w każdej chwili:

- **w aplikacji**: Ustawienia → ikona konta (w stylu Retro „profil”) → „Usuń konto” → „Usuń”, lub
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

**Last updated: 21 December 2026**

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
| List names and colors, items, notes, completion status, list and item order | You and other list members | displaying and syncing lists |
| Member and item author IDs, invitation details (token hash, expiry and use dates) | sharing system | managing access and indicating authorship |
| Basic technical metadata (created/modified timestamps) | generated automatically           | synchronization and data ordering                  |
| Diagnostic data (errors, warnings, stack traces, connection and sync status, app version and technical details about the device and operating system) | automatically when technical issues occur, even if the app does not crash | troubleshooting and fixing errors (Sentry) |
| Email address, message and any attachments | correspondence with you | providing support, reviewing abuse reports and handling account requests |

**Note on Apple sign-in:** if you choose "Hide My Email" during sign-in, we receive an Apple relay address instead of your personal email address.

### Camera and device settings

Camera access is optional. You can revoke it in your device settings and continue using all other features. When you choose to scan an invitation, the app requests camera access. It reads the QR code on your device. The app does not save or transmit photos or videos from the scanner. It sends the invitation code to the server to verify access.

The device stores your language, theme, style, text size, haptics and start screen preferences, along with the “Keep screen awake” setting for each list. The app also stores when it checked for updates and which update prompt you dismissed and when.

### Support and abuse reports

When you email **bbdevpl@gmail.com**, we receive the information in your message and any attachments. Include only what we need to investigate. Do not send invitation codes or entire lists. See [how to report abuse](./SUPPORT.md#reporting-abuse).

### What We Do NOT Collect

- analytics or usage statistics — the app contains no product analytics tools,
- location data,
- advertising data — the app shows no ads and does not profile users,
- contacts, photos from your library or microphone recordings.

We do not sell or share personal data for marketing purposes.

## 3. Legal Basis and Purpose

We process data under **Art. 6(1)(b) GDPR** — processing is necessary to provide the service (maintaining your account and storing and synchronizing your lists, and enabling sharing at your request). We process diagnostic data for the same purpose — keeping the app working. Handling data-related requests (e.g. account deletion) is based on compliance with legal obligations (Art. 6(1)(c) GDPR).

## 4. Where Data Is Stored

We store account and list data in **Supabase** (database and authentication) on servers located **in the European Union**. Data transmission between the app and the server is encrypted (TLS/HTTPS). The app also stores session data, a local copy of lists and items, and changes waiting to sync on your device.

Your device may also store profile details pending upload and local copies of changes the server did not accept, along with the last known server version of the item when available. You can review and delete these copies in the app. If you choose to copy a name or description, the selected text goes to the system clipboard.

## 5. Data Recipients

A signed-in person with a valid invitation sees the list name and color before joining. The server also returns the member count and whether the person has already joined. Scanning the code alone does not grant access to items. A new member must select “Join list”. The “List access” panel shows your role and the total number of people without displaying their names or email addresses.

The owner and members of a shared list can see and edit its contents. Each invitation lets one person join, so send it only to the intended recipient. Members can duplicate the list in their own accounts or share its contents as text outside the app. Revoking access or deleting the original does not remove these independent copies.

To the extent necessary for the app to function, data is processed by:

- **Supabase** hosts the database and handles authentication (EU region). When checking for updates, the app requests the version available for its platform (iOS or Android) and compares it with the installed version on the device.
- **Sentry** — application error reporting (no intentional collection of user-identifying data),
- **Google and Apple** provide the sign-in option you choose. Selecting the update opens the app page on Google Play or the App Store. **Google (Gmail)** also hosts our support mailbox.
- **Expo (EAS Update)** checks for and delivers app updates. It may process information about the app version, platform and network connection for this purpose.

## 6. Retention Period

We retain account data until you delete your account. When you delete your account, we delete the lists you own and all their items. Other members lose access to those lists. We also remove your membership from lists owned by others. Items you added to those lists may remain visible to their members.

When you delete an individual list or item, the system marks it as deleted for synchronization. The first scheduled cleanup after 30 days permanently removes it from the database.

An invitation code expires after 7 days unless used or revoked earlier. Expiration does not automatically delete the invitation record. Stopping sharing removes invitations and memberships for that list.

## 7. Account Deletion

You can delete your account at any time:

- **in the app**: Settings → account icon (“profile” in Retro style) → “Delete account” → “Delete”, or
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
