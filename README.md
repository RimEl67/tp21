# TP 21 – Architecture Micro-services avec WebClient
# Par: Rim EL ABBASSI

Ce TP a pour objectif de mettre en place une architecture **microservices basée sur Spring Boot**, avec **Eureka Server** pour la découverte de services et **WebClient** pour la communication inter-services.

---

## Objectifs pédagogiques

- Mettre en place un **Eureka Server** (Service Registry)
- Enregistrer des microservices comme **Eureka Clients**
- Configurer les applications avec `application.yml`
- Appeler un microservice par son **nom Eureka**
- Utiliser **WebClient** pour la communication inter-services
- Tester progressivement une architecture microservices complète

---

## Architecture globale

L’architecture est composée de trois services :

- **Eureka Server**  
  - Port : `8761`
  - Rôle : registre de services

- **Service Client**
  - Port : `8081`
  - Gère les clients (CRUD)
  - Base de données


<img width="1068" height="455" alt="image" src="https://github.com/user-attachments/assets/abf3a7c0-ef1a-4cc0-aeb9-72fa91a9cfc2" />

<img width="1101" height="511" alt="image" src="https://github.com/user-attachments/assets/05233e6f-01be-40f3-b64b-d315a76e8cf5" />

<img width="1149" height="611" alt="image" src="https://github.com/user-attachments/assets/a1ccc99e-7589-49ce-9253-1b09ba850726" />

<img width="1154" height="546" alt="image" src="https://github.com/user-attachments/assets/b733a9cc-2bde-4b42-b953-a60a0d03ceb5" />

<img width="1164" height="557" alt="image" src="https://github.com/user-attachments/assets/707228bf-b46b-4b81-b169-9098aef46d3a" />

<img width="1334" height="533" alt="image" src="https://github.com/user-attachments/assets/ab6e5510-6206-4baf-8e6c-01da7eb15aab" />
