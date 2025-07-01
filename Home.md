экз

https://github.com/tretiakovalera/PM04/wiki

https://github.com/temiiiyo/kval/wiki

https://drive.google.com/file/d/1EayRPgHx8P00SWdR8C2YWK7pgda_SCFq/view?usp=sharing

https://clck.ru/3MtRTP

гайд

-------------------

**# команды установки ssh**

sudo apt update

sudo apt install openssh-server -y

sudo systemctl enable ssh

sudo systemctl start ssh

sudo systemctl status ssh

sudo systemctl enable --now ssh 

еще одна команда, чтоб дало доступ

для работы с putty

настройки ВМ -> тип подключения NAT -> жмем кнопку проброс портов -> там прописываем имя SSH, протокол TCP, порт хоста 2222, порт гостя 22

--------------------

**установочный образ системы**

sudo add-apt-repository ppa:cubic-wizard/release

sudo apt update

sudo apt install cubic -y

cubic

потом открываем интерфейс и колупаемся уже в нем

-----------------

логин и пароль чек

whoami текущ логин

passwd текущ пароль

--------------------

**создание группы юзеров**

sudo apt install gnome-system-tools

Настройки - Пользователи

Доб. пользователя - Установить пароль сейчас - добавить

Программа "Пользователи" - Управление группами - Добавить

------------------------------------------

**резервное копирование**

tar cvpzf backup.tgz –exclude=/proc –exclude=/lost+found –exclude=/backup.tgz –exclude=/mnt –exclude=/sys –exclude=/web /

--------------------------

**удаленный доступ**

настройки ВМ -> дисплей -> удаленный доступ -> там галка включить сервер остальное по дефолту, потом в cmd windows команда sshимя юзера@127.0.0.1 -p 2222

---------------------

**установка libre office**

sudo apt update

sudo apt install libreoffice-base

libreoffice --base

---------------------

**журнал мониторинга**

sudo app install logwatch

High --range today --service All --format text

--------------------------

**Установка драйверов**

Устройства - Подключить образ диска

Устройства - Общий буфер обмена - Двунаправленный

Устройства - Функция Drug - Двунаправленный

Проверка: свернуть развернуть окно

В меню (...) проверить что есть Libre Office

Если что-то не установлено, то установить через Software

Запустить терминал: Ctrl + Shift

---------------------------------

Низкое расширение, корректность работы:

На раб. столе настройки дисплея - поменять расширение на низкое - дробное масштабирование - Открыть приложение

Скрины панелей, стрелок и палитры, корректность работы

Сделать скрины меню, что при низком расш. и отсутствии масшт. все корректно отображается

------------------------

Композиция раб. стола:

Удалить ненужные прилож. из левого меню

Сделать скриншоты

------------------------

Отключение масштабирования:

Настройка дисплея - Выключить масшт. - поставить высокое разрешение

Сделать скрин (При высоком разрешении отсутствует масштабирование)

--------------------------

Отчет по приложению:

Со скринами расписать базовую работу программы

-------------------------

демонстрация сетевого соединения

ping -c 4 google.com 
или 
ip a

--------------------

установлено базовое ПО


sudo apt update && sudo apt install -y net-tools traceroute curl wget htop mc unzip build-essential gnome-system-monitor gparted vim nano software-properties-common

sudo apt install gdebi

если не работает


----------------

еще один удаленный доступ

sudo apt update

sudo apt install x11vnc -y

x11vnc -storepasswd

x11vnc -usepw -display :0

Качаем TightVNC на винду

192.168.1.15:5900

Вводим это только свои данные

----------------------------


