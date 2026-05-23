## QuoteFlow - MVP

### Główny problem
Freelancerzy i małe firmy usługowe tracą czas na ręczne zarządzanie zapytaniami ofertowymi przez e-mail — bez struktury, bez statusów, bez historii. Klienci nie wiedzą na jakim etapie jest ich zapytanie, a wykonawcy gubią się w wątkach mailowych.

### Najmniejszy zestaw funkcjonalności
- Dwa typy kont: Wykonawca (freelancer) i Klient
- Wykonawca tworzy profil z listą oferowanych usług (nazwa, opis, orientacyjna cena)
- Klient przegląda usługi i wysyła brief (opis potrzeby, budżet, termin)
- Klient moze wysłać brief do kilku wykonawców na raz
- Wykonawca odpowiada ofertą (cena, termin realizacji, komentarz) lub odrzuca zapytanie
- Statusy zapytania: oczekujące → oferta wysłana / odrzucone → zaakceptowane
- Powiadomienia in-app o zmianach statusu zapytania
- Panel wykonawcy: lista aktywnych i zakończonych zapytań
- Panel klienta: lista wysłanych zapytań i historia ofert

### Co NIE wchodzi w zakres MVP
- Płatności i integracja ze Stripe
- Wyszukiwarka i marketplace wielu wykonawców (jeden wykonawca = jeden workspace)
- System opinii i ocen
- Powiadomienia e-mail (tylko in-app)
- Kalendarz dostępności wykonawcy
- Aplikacja mobilna (tylko web)
- Zaawansowana analityka i raporty

### Kryteria sukcesu
- Pierwsze działające flow (wyślij brief do jednego lub kilku wykonawców → odpowiedz ofertą → zmień status) gotowe w tydzień pracy po godzinach
- Zarządzanie wysłanymi ofertami
- Kluczowy przepływ pokryty testem E2E (Playwright): klient wysyła brief → wykonawca odpowiada → status zmienia się na "oferta wysłana"