<img width="804" height="267" alt="Снимок1" src="https://github.com/user-attachments/assets/20c3d9e1-873b-44f6-8dc9-59f33a21389e" /># Devops_L11

# Практика: Создаем Cloud-native приложение для экспериментов  
1. Создаем само приложение  
2. Создаем юнит тесты для приложения  
3. Докеризируем: Создаем докерфайл для сборки контейнера  
4. Описываем CI-сценарии для Github Actions производящие lint, unit-test, build-test
5. Куберизируем: Создаем манифесты для запуска приложения и сервисов в кластере
6. Описываем CD-сценарии для Github Actions производящие docker build и push в Docker Hub
7. Устанавливаем ArgoCD и подключаем к GitHub
8. Проверяем весь CI/CD workflow в сборе

Перед созданием репо на гитхабе
1. Убедитесь, что ваш публичный ssh ключ добавлен в ваш профиль на гитхабе
<img width="633" height="305" alt="Снимок" src="https://github.com/user-attachments/assets/fb9d7dc0-eaa2-4256-be27-1c8c6ed59617" />
<img width="804" height="267" alt="Снимок1" src="https://github.com/user-attachments/assets/11148b68-f715-4a84-9722-7f0eb9981f85" />

Создаем репозиторий для приложения
![Uploading Снимок2.PNG…]()


Клонируем репо с гитхаба
![Uploading Снимок3.PNG…]()

