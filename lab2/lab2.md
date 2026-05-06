# Лабораторная работа №2
## Межсетевое экранирование и сегментация сети (на примере iptables/nftables)

>**Выполнили студенты ИБ-21: Царев Станислав, Пуганов Роман, Охотников Дмитрий, Сибгатулин Тагир, Камалтдинов Тагир**

**Цель работы:** Получить навыки ручного конфигурирования файервола для защиты сегмента сети и сервера.

**Необходимые инструменты/среды:** Linux-машина с двумя сетевыми интерфейсами (роутер/файервол), две машины в разных сегментах (WAN и LAN).

---

Для начала были созданы и настроены 3 машины следующим образом (для этого был отредактирован файл /etc/network/interfaces):

debian1 - WAN (10.0.67.1), LAN (192.168.67.1), интерфейс для выхода в интернет

debian2 - WAN (10.0.67.10)

debian3 - LAN (192.168.67.10)

![deb1](pic/deb1.png "deb1")

![deb2](pic/deb2.png "deb2")

![deb3](pic/deb3.png "deb3")

**P.S. Чтобы в последующем не было проблем, советую сразу обновить все пакеты, а также установить необходимые программы для debian1 (iptables, ssh), debian2 (nmap, ssh, curl), debian3 (ssh, nginx).**

---

1. **Настроить Linux-машину как маршрутизатор между сетями "внешней" (NAT) и "внутренней" (DMZ/Trusted).**

    - Для начала необходимо настроить пересылку ip-пакетов на главной машине. Выполним следующие команды:

        echo "net.ipv4.ip_forward=1" | sudo tee -a /etc/sysctl.conf
    
        sudo sysctl -p
    
    - Проверим связность между сетями (на deb2 сделаем пинг до deb3):

    ![deb2_to_deb3](pic/deb2_to_deb3.png "deb2_to_deb3")

---

2. **Разработать политику безопасности: запретить все входящие соединения извне, кроме SSH на управляющий интерфейс.**

    - Создадим скрипт, который будет устанавливать политику безопасности (/home/user1/firewall.sh):

        #!/bin/bash  
  
        echo "=== Настройка файервола ==="  
  
        echo "Delete Rules"  
        sudo iptables -F  
        sudo iptables -t nat -F  
        sudo iptables -X  
  
        echo "Create new rules"  
        sudo iptables -P INPUT DROP        
        sudo iptables -P FORWARD ACCEPT  
        sudo iptables -P OUTPUT ACCEPT   
        sudo iptables -A INPUT -i lo -j ACCEPT  
        sudo iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT  
  
        echo "Allow SSH (port: 22)"  
        sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT  
  
        echo "Create Log"  
        sudo iptables -A INPUT -j LOG --log-prefix "[DROP-INPUT] " --log-level 4  
  
        echo "The Rules:"  
        sudo iptables -L INPUT -v -n --line-numbers  

    - Для проверки попробуем пропинговать и подключимся через ssh с debian2:

        ![ssh_deb2](pic/ssh_deb2.png "ssh_deb2")

        ![ping_deb2](pic/ping_deb2.png "ping_deb2")

        Как видно, мы смогли подключиться через ssh, но не смогли пропинговать

        ![ping_deb3](pic/ping_deb3.png "ping_deb3")

        При этом мы можем спокойно пинговать с debian3

---

3. **Разрешить внутренней сети выходить в интернет (SNAT/MASQUERADE).**

    - Обновим скрипт, устанавливающий политику безопасности, добавив следующие строки:

        sudo iptables -t nat -A POSTROUTING -o enp0s9 -j MASQUERADE  
        sudo iptables -A FORWARD -i enp0s8 -o enp0s9 -j ACCEPT

        (через интерфейс enp0s9 ВМ debian1 имеет доступ в интернет)

    - Проверим доступ к интернету у debian3 попробовав пропинговать google.com:

        ![google_ping_deb3](pic/google_ping_deb3.png "google_ping_deb3")

---

4. **Настроить проброс портов (DNAT) с внешнего интерфейса на внутренний веб-сервер.**

    - Установим веб сервер на debian3 (например nginx):

        sudo apt install nginx -y  
        systemctl status nginx          (Проверка)  
        echo "<h1>Serv debian3</h1>" | sudo tee /var/www/html/index.html         (Создаем тестовую страницу)  

    - Добавим DNAT правило в firewall.sh на debian1:

        sudo iptables -t nat -A PREROUTING -i enp0s3 -p tcp --dport 80 -j DNAT --to-destination 192.168.67.10:80  
        sudo iptables -A FORWARD -i enp0s3 -o enp0s8 -p tcp --dport 80 -j ACCEPT

    - При помощи curl попробуем подключиться к серверу debian3 через debian2:

        ![curl_deb2](pic/curl_deb2.png "curl_deb2")

        Видим текст, который отображен на веб странице в debian3

---

5. **Включить логирование пакетов, отклоненных правилами, и проанализировать логи.**

    - Убеждаемся, что в скрипте для политики безопасности происходит логирование:

        sudo iptables -A INPUT -j LOG --log-prefix "[DROP-INPUT] " --log-level 4
        sudo iptables -A FORWARD -j LOG --log-prefix "[DROP-FORWARD] " --log-level 4
    
    - Создадим файл /home/user1/readlog.sh, который будет выводить в терминал информацию о пакетах, отклоненных правилами:

        #!/bin/bash  
        sudo dmesg | grep "DROP-INPUT"  
        echo ""  
        sudo dmesg | grep "DROP-INPUT"  

    - Попробуем пропинговать debian1 с debian2 и проанализируем логи:

        ![deb1_log](pic/deb1_log.png "deb1_log")

        Отсюда мы видим, что был отклонен протокол ICMP от ip 10.0.67.10, что соотствествует попытке пропинговать debian1 с debian2.
    
---

6. **Провести тестирование политики с помощью сканирования из "внешней" сети.**

    - В debian2 при помощи nmap просканируем порты на debian1:

        nmap -F 10.0.67.1

        ![nmap1](pic/nmap1.png "nmap1")

        На картинке мы видим, что debian2 имеет доступ только к двум портам (для ssh и http, как мы и задавали в политике безопасности)

    - Проведем FIN-сканирование (позволяет обойти некоторые фаейрволы):

        sudo nmap -sF -p 1-1000 10.0.67.1

        ![nmap2](pic/nmap2.png "nmap2")

        На картинке мы видим, что nmap не может определить, открыт порт или заблокирован. Также мы видим, что на FIN пакеты не было получено никаких ответов. Это показывает, что фаервол хорошо настроен и не позволяет сторонним ПК просканировать сеть.

    - Проведем NULL-сканирование:

        sudo nmap -sN -p 1-1000 10.0.67.1

        ![nmap3](pic/nmap3.png "nmap3")

        Также не удалось найти никакой полезной информации

    - Проведем Агрессивное сканирование:

        sudo nmap -A 10.0.67.1

        ![nmap4](pic/nmap4.png "nmap4")

        *|_http-title: Site doesn't have a title (text/html).* - указывает, что на созданном нами сайте на debian3 нет заголовка title  

        *Device type: general purpose|router|storage-misc*  
        *Running (JUST GUESSING): Linux 4.X|5.X|6.X (93%),* *MikroTik RouterOS (90%)*  
        *Aggressive OS guesses: Linux 4.15 - 5.19 (93%), Linux 5.0 - 5.14 (93%)* - nmap не может точно определить версию операционной системы

        *TRACEROUTE*  
        *HOP RTT ADDRESS*  
        *1   0.90 ms 10.0.67.1* - атакующая машина напрямую подключена к жертве  

        Ни один из этих пунктов не дает информации, которая была бы полезна

---

7. **Скрипт настройки файервола и схема сети с правилами пропуска трафика.**

    - Скрипт находится здесь /home/user1/firewall.sh:

        #!/bin/bash

        echo "Delete rules"  
        sudo iptables -F  
        sudo iptables -t nat -F  
        sudo iptables -X  

        echo "Create new rules"  
        sudo iptables -P INPUT DROP  
        sudo iptables -P FORWARD ACCEPT  
        sudo iptables -P OUTPUT ACCEPT  
        sudo iptables -A INPUT -i lo -j ACCEPT  
        sudo iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT  
        sudo sysctl -w net.ipv4.ip_forward=1  

        echo "Allow SSH (port: 22)"  
        sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT  

        echo "Allow ICMP"  
        sudo iptables -A INPUT -i enp0s8 -p icmp -j ACCEPT  

        #3  
        #----------------  
        echo "Allow NAT for LAN"  
        sudo iptables -t nat -A POSTROUTING -o enp0s9 -j MASQUERADE  
        sudo iptables -A FORWARD -i enp0s8 -o enp0s9 -j ACCEPT  
        #----------------  

        #4  
        #----------------  
        echo "Create DNAT"  
        sudo iptables -t nat -A PREROUTING -i enp0s3 -p tcp --dport 80 -j DNAT --to-destination 192.168.67.10:80  
        sudo iptables -A FORWARD -i enp0s3 -o enp0s8 -p tcp --dport 80 -j ACCEPT  
        #----------------  
    
        echo "Create Log"  
        sudo iptables -A INPUT -j LOG --log-prefix "[DROP-INPUT] " --log-level 4  
        sudo iptables -A FORWARD -j LOG --log-prefix "[DROP-FORWARD] " --log-level 4  
    
        echo "The Rules:"  
        sudo iptables -L INPUT -v -n --line-numbers  
        sudo iptables -L FORWARD -v -n --line-numbers  
        sudo iptables -t nat -L POSTROUTING -v -n --line-numbers  

    - Схема сети:

        ![network](pic/network.png "network")
