# Инструкция к настройке и запуску каждого Playbook

---

## Подготовка инфраструктуры

- Должна быть управляющая машина(УМ) - в данном случае Controller  
- Должны быть управляемые сервера(УС) - в данном случае Node1/Node2  

----------------------------

Все машины должны находиться в одной сети  

---

## Настройка SSH

- На УС устанавливаются SSH-сервер  
- На УМ выполняется проверка SSH доступа к УС и вход под нужными пользователями  

---

## Установка Ansible

- На УМ устанавливается Ansible и создается директория проекта  

---

## Настройка "hosts"

- Создаётся файл "hosts" с описанием управляемых серверов:  
  - группы серверов - в данном случае nodes  
  - ip-адреса УС  
  - параметры подключения  

---

## Запуск Playbook

Далее все сценарии выполняются из директории проекта  

---

# Выполнение сценариев <br>

---

## Сценарий 1 - установка веб сервера <br>

<img width="975" height="350" alt="image" src="https://github.com/user-attachments/assets/adf2a0b8-b6ef-40fe-b796-d3e8cd66150d" /> <br>

Сценарий завершен успешно <br>

<img width="975" height="661" alt="image" src="https://github.com/user-attachments/assets/a480b018-ccd8-46e5-93e2-32ee37a1037b" /> <br>

Сервер запущен <br>

---

## Сценарий 2 - создание пользователя <br>

<img width="975" height="297" alt="image" src="https://github.com/user-attachments/assets/17cc5659-e701-4bba-aed5-be5252df7d52" /> <br>

Сценарий завершен успешно <br>

<img width="950" height="192" alt="image" src="https://github.com/user-attachments/assets/8fd0446b-c668-4d32-b103-6c550d0c8c39" /> <br>
<img width="266" height="41" alt="image" src="https://github.com/user-attachments/assets/0f9a157a-d1ff-435f-ae35-6d1f4a6d7ae8" /> <br>
<img width="275" height="39" alt="image" src="https://github.com/user-attachments/assets/e2927493-d551-4ca8-935b-1f3f4a035e40" /> <br>

---

## Сценарий 3 - обновление системы <br>

<img width="975" height="436" alt="image" src="https://github.com/user-attachments/assets/4ce584f6-3d04-425c-9cf7-c6d3c500753a" /> <br>

Сценарий завершен успешно <br>

---

## Сценарий 4 - резервное копирование <br>

<img width="975" height="404" alt="image" src="https://github.com/user-attachments/assets/f302c39a-0e8e-4268-be62-f1a0b6a2199f" /> <br>

Сценарий завершен успешно <br>

<img width="975" height="604" alt="image" src="https://github.com/user-attachments/assets/95e07357-b9b1-41e7-8197-3f7f509026f3" /> <br>

---

## Сценарий 5 - управление службами <br>

<img width="975" height="487" alt="image" src="https://github.com/user-attachments/assets/72e9691c-91b9-459e-996a-bcb5bac65b6c" /> <br>

nginx запущен <br>

<img width="975" height="419" alt="image" src="https://github.com/user-attachments/assets/93b62377-0020-4742-81a7-c91861820943" /> <br>

nginx отключен <br>

<img width="975" height="421" alt="image" src="https://github.com/user-attachments/assets/75babf9f-e5ef-4e2c-a898-75b3da5d54f3" /> <br>

nginx перезапущен <br>

---

## Сценарий 6 - настройка firewall <br>

<img width="975" height="860" alt="image" src="https://github.com/user-attachments/assets/efc6e965-ad70-4032-bfe0-aa89575a73b2" /> <br>

Успешное выполнение + сводка <br>

---

## Сценарий 7 - Установка и настройка БД <br>

<img width="975" height="632" alt="image" src="https://github.com/user-attachments/assets/f4660f04-a1a9-40da-be43-3d9250786457" /> <br>

Успешное выполнение <br>

<img width="975" height="350" alt="image" src="https://github.com/user-attachments/assets/31e4ab49-0b6c-437e-a413-526639d389b4" /> <br>

Сводка postgres с Node1 <br>

---

## Сценарий 8 - Клонирование и развертывание репозитория <br>

<img width="975" height="630" alt="image" src="https://github.com/user-attachments/assets/709ee485-e7ee-4a1f-83b0-ea485d23415d" /> <br>

Сценарий завершен успешно <br>

<img width="975" height="464" alt="image" src="https://github.com/user-attachments/assets/2fe7474b-2492-4065-a984-3ba665b095c9" /> <br>

Сайт развернут <br>

---

## Сценарий 9 - Замена строк <br>

<img width="975" height="430" alt="image" src="https://github.com/user-attachments/assets/1df5b566-670f-47b7-ac11-2f7c1a793589" /> <br>

Сценарий завершен успешно <br>

<img width="975" height="758" alt="image" src="https://github.com/user-attachments/assets/b89613f7-72b4-4bba-9883-4fcebfdb58db" /> <br>

index.html изменён <br>

# КТ2 - Docker
### Добавлен 10 сценарий для загрузки docker на сервера и запуска контейнеров
<img width="1136" height="884" alt="image" src="https://github.com/user-attachments/assets/8a667e8a-a5ea-44f9-80a3-1fe2e9ddf211" />

<img width="755" height="127" alt="image" src="https://github.com/user-attachments/assets/a80dd9a6-6eb1-4714-812c-810f7030c932" />
