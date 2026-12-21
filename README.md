# Devops_L11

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
<img width="745" height="559" alt="Снимок2" src="https://github.com/user-attachments/assets/2d291696-7869-4f03-a2a7-a79a52a74518" />

Клонируем репо с гитхаба  
<img width="768" height="307" alt="Снимок3" src="https://github.com/user-attachments/assets/fa541a89-2442-4178-87b4-8562901b06a8" />

Будущая структура каталогов  
<img width="410" height="220" alt="Снимок4" src="https://github.com/user-attachments/assets/baccbfc1-871b-439b-b8e0-5676a3294bce" />

Приложение server/application.py  
<img width="674" height="467" alt="Снимок5" src="https://github.com/user-attachments/assets/1db8a811-eb39-4607-8431-9b762b7be0d5" />


Юнит-тесты (это пишет сам разработчик)  
<img width="556" height="302" alt="Снимок6" src="https://github.com/user-attachments/assets/b570b773-9322-4ac0-ad6c-485a916f76bf" />

Файл с зависимостями для самих тестов requirements.txt  
<img width="502" height="67" alt="Снимок7" src="https://github.com/user-attachments/assets/6c44a401-9a5c-4360-878b-501d190fd502" />

Файл для сборки образа dockerfile (пишет сам разработчик с помощью devops инженера)  
<img width="657" height="473" alt="Снимок8" src="https://github.com/user-attachments/assets/072b360d-b788-4ccc-bf46-db3e44d8542f" />

Проверяем, что всё пушится в гитхаб  
Добавляем все созданные ранее файлы (dockerfile, requirements.txt ...)  
<img width="793" height="606" alt="Снимок9" src="https://github.com/user-attachments/assets/bb679e5e-0e53-4f48-bd76-8dd25fc35198" />

Переводим разработку в отдельную ветку dev
<img width="776" height="248" alt="Снимок10" src="https://github.com/user-attachments/assets/e3e59171-fb72-40ab-ae0b-a7f4ca7cdfc6" />

Защищаем ветку master от прямых изменений, теперь только merge-requests
<img width="1350" height="757" alt="Снимок11" src="https://github.com/user-attachments/assets/bbc2254f-0fce-4cc8-b9dd-3aec1584e8e8" />

Добавляем защиту на master
<img width="937" height="797" alt="Снимок12" src="https://github.com/user-attachments/assets/7544ca28-9d3c-4a22-beea-26eeb3f975ce" />


Теперь новая работа вносится только в dev  
git checkout dev  
...Работаем...  
git status  
git add <файлы>  
git commit-m <сообщение>  
git push  
Для переноса кода в master идём в гитхаб и производим merge/pull request > approve  

Пример: добавляем индексный файл, пушим, открываем pull/merge-request  
<img width="651" height="420" alt="Снимок13" src="https://github.com/user-attachments/assets/895caa98-c5de-40ae-9e7b-d6559488b9aa" />
<img width="635" height="183" alt="Снимок14" src="https://github.com/user-attachments/assets/d6e5e26f-c2b3-46b6-8838-ff5f8ec09798" />
<img width="863" height="733" alt="Снимок15" src="https://github.com/user-attachments/assets/33854f23-ec53-402f-9603-7b8d0d19a992" />
<img width="606" height="566" alt="Снимок16" src="https://github.com/user-attachments/assets/45385dfd-3498-43aa-988b-f0dd01a88344" />


# CI = Continuous Integration; Github Actions
Создаются в виде скриптов («пайплайн», workflow) из нескольких шагов  
Выполняются на отдельной vm на стороне github («shared runner»)  
Имееют доступ в наш репо  
Могут оставлять артефакты  

Добавляем CI-пайплайны (сценарии)– Github Actions
<img width="807" height="478" alt="Снимок17" src="https://github.com/user-attachments/assets/9a558a2e-4e5f-4d95-9e85-48c8cea5d9a6" />

Тестовый сценарий–посмотреть как работает runner на стороне GitHub
<img width="653" height="412" alt="Снимок18" src="https://github.com/user-attachments/assets/634d69f8-48cf-476d-9fcc-5a186c685a9f" />

Добавьте сценарии CI в гит  
<img width="758" height="376" alt="Снимок19" src="https://github.com/user-attachments/assets/33a8c51b-80a0-4140-bd4b-ffc02c20a38f" />
<img width="870" height="823" alt="Снимок20" src="https://github.com/user-attachments/assets/7c7603cc-dffb-4364-9be7-a752e0818b9a" />

Боевой сценарий– линтер > юнит-тесты > интеграционный тест .github/workflows/cicd.yml (это пишет devops-инженер)  
<img width="967" height="801" alt="Снимок21" src="https://github.com/user-attachments/assets/2981c268-de1e-41d6-b629-b08c6178a4a7" />

Добавляем новый сценарий в гит  
<img width="728" height="520" alt="Снимок22" src="https://github.com/user-attachments/assets/4db6a334-1328-4bbd-a6c3-a2112f72784e" />

Проверяем как отрабатывает новый сценарий  
<img width="582" height="447" alt="Снимок23" src="https://github.com/user-attachments/assets/b8bc4601-bb8b-483f-93e1-81719df1bc45" />
<img width="880" height="650" alt="Снимок24" src="https://github.com/user-attachments/assets/d8e94898-a33a-4b17-bcba-29cc237d4a92" />

Открываем последний прогон пайплайна и смотрим крайние ошибки, на которые ругается pylint и pytest  
Отлаживаем приложение, чтобы все тесты прошли успешно  
Например, если в организации не требуются комментарии для классов, то эти сигнатуры линтера можно отключить.  
Добавляем в пайплайне .github/workflows/cicd.yml на стадии линтера ключ-d и
перечисляем коды сигнатур для отключения:
<img width="744" height="224" alt="Снимок25" src="https://github.com/user-attachments/assets/690f1b88-dcf1-4005-a42c-9ddaa513af4d" />

Добавляем файл в новый коммит и пушим
<img width="743" height="346" alt="Снимок26" src="https://github.com/user-attachments/assets/d92f51bb-3d82-4f28-b02e-32815255a31e" />
<img width="645" height="307" alt="Снимок27" src="https://github.com/user-attachments/assets/00d85573-e4f1-4525-8572-b27efa05b1d3" />

# Куберизируем наше приложение; Создаём для приложения k8s-манифесты
Создаём отдельный каталог для манифестов
<img width="571" height="64" alt="Снимок28" src="https://github.com/user-attachments/assets/dfd79458-a451-459f-b1b3-c13d51237f20" />

Continuous Delivery:  
Добавляем публикацию докер-образа приложения в хранилище  
Зарегистрироваться в dockerHub и создать паблик-репо для образов  
Этот репо далее укажем как источник образа в k8s манифесте  
<img width="713" height="494" alt="Снимок29" src="https://github.com/user-attachments/assets/c1a8d5f5-413f-4d36-903e-57b955c79b82" />


Cоздаем K8s манифест  
<img width="583" height="869" alt="Снимок30" src="https://github.com/user-attachments/assets/ef36cf32-69af-4a5f-a2cf-dbe7888cccbb" />


Проверяем/запускаем minikube  
Применяем k8s-манифесты  
<img width="742" height="718" alt="Снимок31" src="https://github.com/user-attachments/assets/3842c96d-2a64-4fe9-a3f6-8143ca87eb25" />

Этот терминал оставляем открытым и запускаем новое консольное подключение  
<img width="869" height="229" alt="Снимок32" src="https://github.com/user-attachments/assets/c89aa010-1665-4d66-8198-df46021e0d79" />

В манифесте отметить полиси: IfNotPresent (в дальнейшем поменять обратно)  
minikube image build <каталог с докерфайлом>–t <название образа>  
<img width="872" height="344" alt="Снимок33" src="https://github.com/user-attachments/assets/07d8b797-1ad7-4fd7-9290-f3c1233767e4" />

Проверка  
<img width="895" height="400" alt="Снимок34" src="https://github.com/user-attachments/assets/0fac7604-f01e-4059-b6aa-b04906acf068" />

Сохраняем манифесты в github  
<img width="727" height="539" alt="Снимок35" src="https://github.com/user-attachments/assets/18e21fd6-e318-4acb-a30a-036db6d0c216" />


# CD =Continuous Deliveryand/or Deployment
Будем создавать хранилище докер-образов  
CD-служба будет брать из хранилища новые образы и разворачивать их в кластере k8s  

Continuous Delivery: 
Добавляем публикацию докер-образа приложения в хранилище  
Зарегистрироваться в dockerHub и создать паблик-репо для образов  
Добавляем свои учетные данные как Action Secrets на github  
Два секрета– DOCKER_USERNAME и DOCKER_TOKEN  
<img width="637" height="585" alt="Снимок36" src="https://github.com/user-attachments/assets/8594c2ff-ec93-4d33-81f2-e81f2f3b55d8" />
<img width="401" height="441" alt="Снимок37" src="https://github.com/user-attachments/assets/35e713ee-ae20-47b2-b0e8-a9af3197cbdf" />
<img width="381" height="421" alt="Снимок38" src="https://github.com/user-attachments/assets/1afdcafb-ba86-452d-b3ce-db14d8d97c75" />


Создаем пайплайн для сборки и публикации образа в Docker Hub
<img width="672" height="700" alt="Снимок39" src="https://github.com/user-attachments/assets/7b948d53-a6f9-4bdb-a0ba-47c6dfa1f679" />


Делаем коммит новых файлов в репо, создаем pull-request и выполняем merge в
master.  
Будет выполнен новый пайплайн release.yml  
Пример отработки пайплайна  
<img width="739" height="532" alt="Снимок40" src="https://github.com/user-attachments/assets/f13f67ea-0e09-46cc-a0df-64d0674b1651" />
<img width="856" height="415" alt="Снимок42" src="https://github.com/user-attachments/assets/11452dd9-f984-4ecc-bec7-de20f8df2588" />
<img width="554" height="380" alt="Снимок41" src="https://github.com/user-attachments/assets/ffa45ace-5f70-48ca-8536-4e72eeb63ca3" />

Видим, что пайплайн успешно положил новый образ в докерхаб  
<img width="873" height="582" alt="Снимок43" src="https://github.com/user-attachments/assets/a7b08325-2108-4868-8544-280d0dea4faa" />

Continuous Deployment:  
ArgoCD– инструмент непрерывной доставки в парадигме GitOps  
ArgoCD имеет свой CLI и работает декларативно через yml, также имеет WebUI  

Устанавливаем ArgoCD
создаем отдельное пространство имён  
скачиваем и устанавливаем всё из манифеста  
<img width="887" height="318" alt="Снимок44" src="https://github.com/user-attachments/assets/7e285739-c784-446e-a4f5-11e0f2001362" />

Подождать, пока все модули ArgoCD станут READY 1/1  
<img width="738" height="182" alt="Снимок45" src="https://github.com/user-attachments/assets/299ebb69-9b56-4c2c-87ce-026c800ae069" />

 Вытаскиваем стартовый админский пароль– он поторебуется для входа в интерфейс
 <img width="860" height="72" alt="Снимок46" src="https://github.com/user-attachments/assets/896149e8-57b3-42b4-a52d-6b3f333e38e7" />

Пробрасываем api-сервис ArgoCD наружу
<img width="856" height="43" alt="Снимок48" src="https://github.com/user-attachments/assets/36b9641d-8f74-45c0-8f84-dfb77cf5a5f2" />
<img width="858" height="447" alt="Снимок47" src="https://github.com/user-attachments/assets/db1d82fb-c850-4b2a-a2a1-158383492b20" />

Используем имя admin и пароль с предыдущего шага
<img width="826" height="995" alt="Снимок49" src="https://github.com/user-attachments/assets/5d173d19-fedc-4e78-8d7f-5aa37104025b" />
<img width="790" height="898" alt="Снимок50" src="https://github.com/user-attachments/assets/b28f371f-c302-49ff-a135-3a852935603a" />

Сгенерируем ключевую пару и(или) возьмем с вм приватный ключ
У этого ключа должен быть доступ до репо github
<img width="723" height="48" alt="Снимок51" src="https://github.com/user-attachments/assets/26660f15-f8e8-4ee0-b7ea-811b522d1761" />

Подключаем к ArgoCD наш GitHub репо с использованием приватного ключа
<img width="808" height="931" alt="Снимок52" src="https://github.com/user-attachments/assets/3af354a8-e5bb-4de3-99be-77cd340e3add" />
<img width="1421" height="338" alt="Снимок53" src="https://github.com/user-attachments/assets/16ad408e-49c9-49b8-8167-599371e5d12b" />

Подключаем манифесты приложения для контроля состояния
Выбираем репо, указываем ветку для отслеживания и путь к манифестам
Указываем реквизиты кластера k8s и пространство имен
<img width="791" height="942" alt="Снимок54" src="https://github.com/user-attachments/assets/0977c2c0-93fd-454c-9416-196338ddd92a" />
<img width="768" height="932" alt="Снимок55" src="https://github.com/user-attachments/assets/a6c4d02c-48b2-43be-8539-9a3f76bbeac0" />

Приложение установлено на контроль ArgoCD
<img width="760" height="613" alt="Снимок56" src="https://github.com/user-attachments/assets/045dc95a-06f0-4ffe-9689-b38db0bdb7c3" />
<img width="1483" height="822" alt="Снимок57" src="https://github.com/user-attachments/assets/befe71f8-00fc-4c23-b180-31d521984914" />

Проверка
1. Изменяем приложение- добавляем индексный файл (echo «Hello, v2» > index.html)- правим докерфайл
<img width="801" height="537" alt="Снимок58" src="https://github.com/user-attachments/assets/ba59b8a6-4ed2-478f-8c00-88273d3956d6" />

2. Сохраняем изменение в ветке dev
На стороне Github открывает Pull Request
<img width="1150" height="254" alt="Снимок59" src="https://github.com/user-attachments/assets/9baaa0cd-1fc5-4239-9366-41450c563a57" />

Проводим «код ревью» и после успешных тестов проводим Merge
<img width="1157" height="839" alt="Снимок60" src="https://github.com/user-attachments/assets/99bb8ac2-09e2-4ae5-9535-26da7f32de3a" />

На ветке master сработает пайплайн на релиз, новый образ будет
отправлен на DockerHub, манифест будет пропатчен
<img width="1361" height="619" alt="Снимок61" src="https://github.com/user-attachments/assets/ab8f715c-07d7-44ea-93fe-aaa544f314a0" />

ArgoCD подхватит изменения манифеста и синхронизирует состояние в k8s
<img width="497" height="54" alt="Снимок63" src="https://github.com/user-attachments/assets/fe0b7e82-f00b-449c-b352-4bcc67a80f7d" />
<img width="1453" height="617" alt="Снимок62" src="https://github.com/user-attachments/assets/1fec012b-fa5d-47d4-bac3-a5ff85650b77" />

