---
layout: main/main_containder
component: main_home
lang: en
permalink: /en/

# {page} ELEMENTS
TITLE: Home
META:
  description: Szymon Wilk aka WilkDev, software developer based in Kraków specializing in Python, backend systems, web applications, REST APIs, cloud services, and AI-powered solutions. Explore my projects, experience, education, and technical expertise.

#LANDING
LANDING:
  title: Hi, I'm Szymon, and I'm a software developer.
  context: |
   I build backend systems, web applications, APIs, and AI-powered solutions. Explore my projects, experience, and technical skills.

# ABOUT
ABOUT: 
  title: About Me
  context: |
   My name is Szymon, I'm a software developer based in Kraków, with experience building backend systems, web applications, APIs, and AI-powered solutions.

   My work spans Python development, REST APIs, databases, cloud services, frontend technologies, and LLM-based applications. I enjoy working across the stack and turning complex requirements into reliable, maintainable, and user-focused software.

   My academic background combines computer science and game development, giving me a strong technical foundation along with an interest in interactive applications, creative problem-solving, and user experience.

   I'm comfortable exploring new technologies and adapting to different projects, whether that's backend development, frontend work, full-stack applications, AI integration, or other software engineering challenges.


COMMERCIAL:
  title: Commercial projects
  children:
    - title: Full Stack Developer
      company: ArmsLength AI
      started: 12.2023
      ended: 04.2026
      details: |
       Comprehensive development and maintenance of
       applications, designing and implementing backend systems
       and APIs, developing business logic and integrations with
       external services, managing PostgreSQL databases, S3
       Storage, and AI/LLM workflows, deploying, monitoring, and
       maintaining applications in an Azure environment using Git
       and DevOps practices.
    - title: Intern for RESTful API Development in Spring Boot
      company: CodersPeak
      started: 08.2018
      ended: 11.2018
      details: |
       Creation of a RESTful API using Spring Boot technology, along
       with the implementation of a MySQL database.
       Communication was implemented using the OAuth 2.0
       security protocol.
       
NON_COMMERCIAL:
  title: Personal projects
  children:
    - title: GitHub Page
      description: Personal portfolio website built with Jekyll and Bootstrap, showcasing my professional experience, education, skills, and projects. It also features a Services section with various web-based examples, tools and utilities. 
      url: null
      details: /pl/personal-projects/github-page
      mockup: /assets/img/non-commercial/github-page-mockup.png
    - title: Trivia Tracker
      description: A Next.js application powered by Tailwind CSS and PostgreSQL for recording PvP quiz results, tracking player scores, comparing performance, and keeping match statistics. 
      url: https://trivia-tracker-three.vercel.app/
      details: /pl/personal-projects/trivia-tracker
      mockup: /assets/img/non-commercial/trivia-tracker-mockup.png
    - title: TAL-LOST (MMORPG)
      description: Prototype of MMORPG game, featuring an Angular-based client-side application and a Python Flask-powered server-side backend.
      url: https://tal-lost-client.onrender.com/
      details: /pl/personal-projects/tal-lost
      mockup: /assets/img/non-commercial/tal-lost-mockup.png
    - title: Terminal
      description: An always-on, self-hosted environment running locally deployed own applications, databases, and custom services for personal management, automation, and more... 
      url: null
      details: /pl/personal-projects/terminal
      mockup: null
    - title: And more in progress...
      description: null
      url: null
      details: null
      mockup: null
      

# EDU
EDU:
  title: Education
  children:
    - title: General
      children:
      - title: Master degree
        started: 2020
        ended: 2023
        place: Uniwersytet Jagielloński w Krakowie
        subject: Computer Science of Video Games
      - title: Bachelor degree
        started: 2015
        ended: 2018
        place: Wyższa Szkoła Ekonomii i Informatyki w Krakowie
        subject: Computer Science and Econometrics
    - title: Certificates
      children:
      - issued: 09.2026
        expired: 
        title: The Complete Python Developer
        issued_by: Udemy
        id: UC-24cd4eb9-8def-4827-829a-7131d8dd4af5
        url: https://www.udemy.com/certificate/UC-24cd4eb9-8def-4827-829a-7131d8dd4af5

# INFORMATION
INFORMATION:
  - technologies: Technologies
    topics: Topics
    buzzterms: Buzzterms
    tools: Tools

# ANALYTICS
ANALYTICS:
 title: Analytics Overview
 description: A quick breakdown of programming languages, categories, and additional metrics on WakaTime.
 languages: Programming Languages
 categories: Categories
 os: Operating Systems
 editors: Editors
 powered_by: Data powered by

---

{% include main/components/home.html %}