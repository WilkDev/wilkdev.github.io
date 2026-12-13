---
layout: main/main_containder
component: main_home
lang: pl
permalink: /pl/

# {page} ELEMENTS
TITLE: Strona główna
META:
 description: Szymon Wilk aka WilkDev, programista z Krakowa specjalizujący się w Pythonie, systemach backendowych, aplikacjach webowych, REST API, usługach chmurowych oraz rozwiązaniach opartych na sztucznej inteligencji. Poznaj moje projekty, doświadczenie, wykształcenie i kompetencje techniczne.

# LANDING
LANDING:
 title: Cześć, jestem Szymon i jestem programistą.
 context: |
  Tworzę systemy backendowe, aplikacje webowe, API oraz rozwiązania oparte na sztucznej inteligencji. Poznaj moje projekty, doświadczenie i umiejętności techniczne.
# ABOUT
ABOUT: 
 title: O mnie
 context: |
  Mam na imię Szymon, jestem programistą z Krakowa, który ma doświadczenie w tworzeniu systemów backendowych, aplikacji webowych, API oraz rozwiązań wykorzystujących sztuczną inteligencję.

  W swojej pracy zajmuję się m.in. programowaniem w Pythonie, tworzeniem REST API, bazami danych, usługami chmurowymi, technologiami frontendowymi oraz aplikacjami wykorzystującymi modele językowe (LLM). Lubię pracować na różnych warstwach aplikacji i przekładać złożone wymagania na niezawodne, łatwe w utrzymaniu oraz przyjazne dla użytkownika rozwiązania.

  Moje wykształcenie łączy informatykę z tworzeniem gier, co dało mi solidne podstawy techniczne, a jednocześnie rozwinęło moje zainteresowanie aplikacjami interaktywnymi, kreatywnym rozwiązywaniem problemów oraz doświadczeniem użytkownika.

  Swobodnie poznaję nowe technologie i dostosowuję się do różnych projektów — zarówno w obszarze backendu, frontendu, aplikacji full-stack, integracji rozwiązań opartych na AI, jak i innych wyzwań związanych z tworzeniem oprogramowania.

COMMERCIAL:
  title: Projekty komercyjne
  children:
   - title: Programista Fullstack
     company: ArmsLength AI
     started: 12.2023
     ended: 04.2026
     details: | 
      Kompleksowy rozwój i utrzymanie aplikacji, projektowanie
      oraz implementacja backendu i API, rozwój logiki biznesowej i
      integracji z zewnętrznymi usługami, zarządzanie bazą
      PostgreSQL, S3 Storage oraz workflow AI/LLM, wdrażanie,
      monitoring i utrzymanie aplikacji w środowisku Azure z
      wykorzystaniem Git oraz praktyk DevOps.
   - title: Stażysta ds. Tworzenia RESTful API w Spring Boot
     company: CodersPeak
     started: 08.2018
     ended: 11.2018
     details: |
       Stworzenie RESTful API przy użyciu technologii Spring Boot
       wraz z implementacją bazy danych MySQL. Komunikacja
       została zrealizowana przy pomocy protokołu bezpieczeństwa
       OAuth 2.0.

   
NON_COMMERCIAL:
  title: Projekty własne
  children:
    - title: GitHub Page
      description: Osobista strona internetowa stworzona z wykorzystaniem Jekyll i Bootstrap, prezentująca moje doświadczenie zawodowe, wykształcenie, umiejętności oraz realizowane projekty. Zawiera sekcję narzędzia, w której udostępniam różnorodne narzędzia i rozwiązania internetowe. 
      url: null
      details: /pl/personal-projects/github-page
      mockup: /assets/img/non-commercial/github-page-mockup.png
    - title: Trivia Tracker
      description: Aplikacja Next.js, Tailwind CSS i PostgreSQL, służąca do zapisywania wyników quizów PvP, śledzenia osiągnięć graczy, porównywania ich wyników i prowadzenia statystyk rozgrywek. 
      url: https://trivia-tracker-three.vercel.app/
      details: /pl/personal-projects/trivia-tracker
      mockup: /assets/img/non-commercial/trivia-tracker-mockup.png
    - title: TAL-LOST (MMORPG)
      description: Prototyp gry MMORPG, obejmujący aplikację kliencką opartą na Angularze oraz backend serwerowy Python Flask.
      url: https://tal-lost-client.onrender.com/
      details: /pl/personal-projects/tal-lost
      mockup: /assets/img/non-commercial/tal-lost-mockup.png
    - title: Terminal
      description: Własny lokalny serwer Linux działający 24/7, na którym hostuję autorskie aplikacje, bazy danych i usługi wspierające codzienne zarządzanie, automatyzację oraz inne projekty.
      url: null
      details: /pl/personal-projects/terminal
      mockup: null
    - title: Więcej w przygotowaniu...
      description: null
      url: null
      details: null
      mockup: null

# EDU
EDU:
  title: Edukacja
  children:
    - title: Ogólnie
      children:
      - title: Tytuł magistra
        started: 2020
        ended: 2023
        place: Uniwersytet Jagielloński w Krakowie
        subject: Informatyka Gier Komputerowych
      - title: Tytuł inżyniera
        started: 2015
        ended: 2018
        place: Wyższa Szkoła Ekonomii i Informatyki w Krakowie
        subject: Informatyka i ekonometria
    - title: Certyfikaty
      children:
      - issued: 09.2026
        expired: 
        title: The Complete Python Developer
        issued_by: Udemy
        id: UC-24cd4eb9-8def-4827-829a-7131d8dd4af5
        url: https://www.udemy.com/certificate/UC-24cd4eb9-8def-4827-829a-7131d8dd4af5
# INFORMATION
INFORMATION:
  - technologies: Technologie
    topics: Tematy
    buzzterms: Branżowe buzzwordy
    tools: Narzędzia

# ANALYTICS
ANALYTICS:
 title: Przegląd analityki
 description: Szybki przegląd języków programowania, kategorii oraz dodatkowych metryk na WakaTime.
 languages: Języki programowania
 categories: Kategorie
 os: Systemy operacyjne
 editors: Edytory
 powered_by: Dane dostarczone przez

---

{% include main/components/home.html %}
