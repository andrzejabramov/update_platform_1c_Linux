````markdown
# Журнал обновления платформы 1С (update.md)

**Дата:** 2026-12-31  
**Цель:** Обновление платформы 1С с версии 8.3.27.2342 до 8.3.27.2490 на ВМ 1 (server-1c).

---

### Шаг 1: Подготовка и безопасность

**1. Проверка свободного места:**

```bash
df -h /opt
```
````

**Результат:**

```text
Filesystem      Size  Used Avail Use% Mounted on
/dev/vda1        99G   14G   82G  14% /
```

_(Места достаточно)_

**2. Остановка служб 1С:**
_Примечание: Использованы актуальные имена служб, выявленные в ходе диагностики._

```bash
sudo systemctl stop srv1cv8-8.3.27.2342@1cv8.service
sudo systemctl stop ras.service
```

**3. Проверка статуса и отсутствия процессов:**

```bash
sudo systemctl status srv1cv8-8.3.27.2342@1cv8.service
sudo systemctl status ras.service
ps aux | grep -E "ragent|rmngr|rphost|ras" | grep -v grep
```

**Результат:**

```text
○ srv1cv8-8.3.27.2342@1cv8.service - 1C:Enterprise Server 8.3 (8.3.27.2342) (1cv8)
     Loaded: loaded (/etc/systemd/system/srv1cv8-8.3.27.2342@.service; enabled; preset: enabled)
     Active: inactive (dead) since Thu 2026-12-31 16:41:05 UTC; 17min ago
   Duration: 1h 53min 9.965s
    Process: [PID] ExecStart=/opt/1cv8/x86_64/8.3.27.2342/ragent -d ${SRV1CV8_DATA} -port ${SRV1CV8_PORT} -regp>
   Main PID: [PID] (code=killed, signal=TERM)
        CPU: 4h 29min 1.151s

Dec 31 14:47:55 [SERVER_NAME] systemd[1]: Started srv1cv8-8.3.27.2342@1cv8.service - 1C:Enterprise Server 8.3 (8.>
Dec 31 16:41:05 [SERVER_NAME] systemd[1]: Stopping srv1cv8-8.3.27.2342@1cv8.service - 1C:Enterprise Server 8.3 (8>
Dec 31 16:41:05 [SERVER_NAME] systemd[1]: srv1cv8-8.3.27.2342@1cv8.service: Deactivated successfully.
Dec 31 16:41:05 [SERVER_NAME] systemd[1]: Stopped srv1cv8-8.3.27.2342@1cv8.service - 1C:Enterprise Server 8.3 (8.>
Dec 31 16:41:05 [SERVER_NAME] systemd[1]: srv1cv8-8.3.27.2342@1cv8.service: Consumed 4h 29min 1.151s CPU time, 9.>
lines 1-13/13 (END)

○ ras.service - 1C:Enterprise Remote Administration Service
     Loaded: loaded (/etc/systemd/system/ras.service; enabled; preset: enabled)
     Active: inactive (dead) since Thu 2026-12-31 16:41:05 UTC; 2min 25s ago
   Duration: 1h 53min 10.121s
    Process: [PID] ExecStart=/opt/1cv8/x86_64/8.3.27.2342/ras cluster --port=1545 localhost:1540 (code=exited, >
   Main PID: [PID] (code=exited, status=0/SUCCESS)
        CPU: 536ms

Dec 31 14:47:55 [SERVER_NAME] systemd[1]: Started ras.service - 1C:Enterprise Remote Administration Service.
Dec 31 14:48:00 [SERVER_NAME] ras[[PID]]: 1C:Enterprise 8.3 (x86-64)  (8.3.27.2342) Remote Administration Server st>
Dec 31 16:41:05 [SERVER_NAME] systemd[1]: Stopping ras.service - 1C:Enterprise Remote Administration Service...
Dec 31 16:41:05 [SERVER_NAME] ras[[PID]]: 1C:Enterprise 8.3 (x86-64)  (8.3.27.2342) Remote Administration Server st>
Dec 31 16:41:05 [SERVER_NAME] systemd[1]: ras.service: Deactivated successfully.
Dec 31 16:41:05 [SERVER_NAME] systemd[1]: Stopped ras.service - 1C:Enterprise Remote Administration Service.
lines 1-14/14 (END)
```

_(Обе службы остановлены успешно. Вывод ps aux пустой - процессы полностью остановлены)_

**4. Создание резервных копий:**

```bash
sudo cp -r /opt/1cv8 /opt/1cv8_backup_$(date +%F)
sudo cp /etc/apache2/apache2.conf /etc/apache2/apache2.conf.backup_$(date +%F)
```

**5. Проверка бэкапов:**

```bash
ls -lh /opt/ | grep 1cv8
ls -lh /etc/apache2/ | grep apache2.conf.backup
```

**Результат:**

```text
drwxr-xr-x 5 root root 4.0K Oct 10 19:04 1cv8
drwxr-xr-x 5 root root 4.0K Dec 31 17:17 1cv8_backup_2026-12-31
-rw-r--r-- 1 root root  11K Dec 31 17:17 apache2.conf.backup_2026-12-31
```

_(Бэкапы созданы успешно)_

---

### Шаг 2: Загрузка дистрибутива (ВАЖНОЕ ИЗМЕНЕНИЕ)

**Критическое уточнение:** Начиная с версии 8.3.20, компания "1С" **не выпускает отдельные deb/rpm пакеты** для Linux. Вместо этого используется единый самораспаковывающийся `.run`-дистрибутив. Попытки найти `.deb` файлы в архиве `.zip` не имеют смысла.

**1. Передача файла с локального Mac на сервер:**

```bash
# Выполняется в терминале Mac (НЕ на сервере!)
scp /Users/andrejabramov/Downloads/server64_with_all_clients_8_3_27_2490.zip server1c-a:~/
```

**Результат:**

```text
** WARNING: connection is not using a post-quantum key exchange algorithm.
** This session may be vulnerable to "store now, decrypt later" attacks.
** The server may need to be upgraded. See https://openssh.com/pq.html
server64_with_all_clients_8_3_27_2490.zip                  100% 3052MB  11.8MB/s   04:19
```

_(Передача ~3 Гб заняла 4 минуты 19 секунд)_

**2. Проверка файла на сервере:**

```bash
ls -lh ~/server64_with_all_clients_8_3_27_2490.zip
```

**Результат:**

```text
-rw-r--r-- 1 andrzejvod andrzejvod 3.0G Dec 31 18:12 /home/andrzejvod/server64_with_all_clients_8_3_27_2490.zip
```

**3. Распаковка архива на сервере:**

```bash
cd ~
unzip server64_with_all_clients_8_3_27_2490.zip
```

**Результат:**

```text
Archive:  server64_with_all_clients_8_3_27_2490.zip
  inflating: setup-full-8.3.27.2490-x86_64.run
  inflating: installAsRoot
  inflating: Liberica-Notice.txt
  inflating: LibericaJDK-8-9-10-licenses.pdf
  inflating: readme.htm
   creating: docs/
   creating: docs/ru/
  inflating: docs/ru/V8Update.htm
   creating: docs/en/
  inflating: docs/en/V8Update.htm
   creating: licenses/
  inflating: licenses/1CEnterprise_ru.htm
  inflating: licenses/1CEnterprise_en.htm
   creating: readme/
  inflating: readme/readme_hy.htm
  [... множественные readme файлы ...]
  inflating: all-clients-distr-8.3.27.2490-x86_64.run
```

_(В результате распаковки получен единый установщик `setup-full-8.3.27.2490-x86_64.run`, а НЕ .deb пакеты)_

---

### Шаг 3: Установка новой версии платформы

**1. Подготовка установщика:**

```bash
chmod +x ~/setup-full-8.3.27.2490-x86_64.run
~/setup-full-8.3.27.2490-x86_64.run --help
```

**Результат:**

```text
1С:Предприятие 8.3.27.2490
Использование:

 --help                                      Отображение списка разрешенных опций
 --version                                   Отображение информации о продукте
 --unattendedmodeui <unattendedmodeui>       Unattended Mode UI
                                             По умолчанию: none
                                             Разрешено: none minimal minimalWithDialogs
 --optionfile <optionfile>                   Installation option file
                                             По умолчанию:
 --debuglevel <debuglevel>                   Debug information level of verbosity
                                             По умолчанию: 2
                                             Разрешено: 0 1 2 3 4
 --mode <mode>                               Installation mode
                                             По умолчанию: gtk
                                             Разрешено: gtk xwindow text unattended
 --enable-components <enable-components>     Comma-separated list of components
                                             По умолчанию: client_full,langs,en,ru,advanced
                                             Разрешено: client_full client_thin client_thin_fib v8_install_deps desktop_icons server ws server_admin az ar hy bg hu el vi ka kk zh it es lv lt de pl pt_BR ro ru tr tk fr uk config_storage_server additional_admin_functions liberica_jre integrity_monitoring
 --disable-components <disable-components>   Comma-separated list of components
                                             По умолчанию: client_thin,client_thin_fib,v8_install_deps,desktop_icons,server,ws,server_admin,az,ar,hy,bg,hu,el,vi,ka,kk,zh,it,es,lv,lt,de,pl,pt_BR,ro,tr,tk,fr,uk,config_storage_server,additional_admin_functions,liberica_jre,integrity_monitoring
                                             Разрешено: client_full client_thin client_thin_fib v8_install_deps desktop_icons server ws server_admin az ar hy bg hu el vi ka kk zh it es lv lt de pl pt_BR ro ru tr tk fr uk config_storage_server additional_admin_functions liberica_jre integrity_monitoring
 --installer-language <installer-language>   Language selection
                                             По умолчанию: ru
                                             Разрешено: ar az bg de el en es fr hu hy it ka kk lt lv pl pt_BR ro ru tk tr uk vi zh_CN
```

**2. Установка в тихом (unattended) режиме:**
Для сохранения контроля и избежания интерактивных вопросов использован режим `unattended` с явным указанием необходимых компонентов (сервер, веб-модуль, администрирование):

```bash
sudo ~/setup-full-8.3.27.2490-x86_64.run --mode unattended --enable-components server,ws,server_admin
```

_(Команда выполнена без вывода, что нормально для unattended режима)_

**3. Проверка результатов установки:**

```bash
ls -la /opt/1cv8/x86_64/
ls -la /opt/1cv8/x86_64/8.3.27.2490/wsap24.so
systemctl list-unit-files | grep -i 1c
```

**Результат:**

```text
total 48
drwxr-xr-x  4 root root  4096 Dec 31 18:37 .
drwxr-xr-x  5 root root  4096 Oct 10 19:04 ..
drwxr-xr-x 10 root root 20480 Oct 10 19:06 8.3.27.2342
drwxr-xr-x 11 root root 20480 Dec 31 18:38 8.3.27.2490
-rw-r--r-- 1 root root 621800 Nov 15 19:24 /opt/1cv8/x86_64/8.3.27.2490/wsap24.so
srv1cv8-8.3.27.2342@.service                 indirect        enabled
```

_(Новая версия успешно установлена в `/opt/1cv8/x86_64/8.3.27.2490/`. Веб-модуль `wsap24.so` присутствует. Старая версия `8.3.27.2342` сохранена на диске. Служба для новой версии НЕ зарегистрировалась автоматически)_

**4. Регистрация службы systemd (Ручная корректировка):**
_Примечание: Установщик .run в режиме unattended не зарегистрировал службу systemd для новой версии автоматически. Выполнена ручная регистрация на основе шаблона старой версии._

```bash
sudo cp /etc/systemd/system/srv1cv8-8.3.27.2342@.service /etc/systemd/system/srv1cv8-8.3.27.2490@.service
sudo sed -i 's/8\.3\.27\.2342/8.3.27.2490/g' /etc/systemd/system/srv1cv8-8.3.27.2490@.service
sudo systemctl daemon-reload
systemctl list-unit-files | grep srv1cv8-8.3.27.2490
```

**Результат:**

```text
srv1cv8-8.3.27.2490@.service                 disabled        enabled
```

_(Служба успешно зарегистрирована и готова к запуску)_

---

### Шаг 4: Настройка веб-модуля Apache (В ПРОЦЕССЕ)

**1. Бэкап конфигурации перед изменением:**

```bash
sudo cp /etc/apache2/apache2.conf /etc/apache2/apache2.conf.before_ws_update
```

**2. Редактирование `/etc/apache2/apache2.conf`:**

```bash
sudo nano /etc/apache2/apache2.conf
```

Замена строки:

```apache
# Было:
LoadModule _1cws_module "/opt/1cv8/x86_64/8.3.27.2342/wsap24.so"
# Стало:
LoadModule _1cws_module "/opt/1cv8/x86_64/8.3.27.2490/wsap24.so"
```

**3. Проверка синтаксиса и перезапуск:**

```bash
sudo apache2ctl configtest
sudo systemctl restart apache2
sudo systemctl status apache2
apache2ctl -M | grep 1c
```

**Результат:**

```text
[Thu Dec 31 18:56:01.440025 2026] [so:warn] [pid [PID]:tid ...] AH01574: module _1cws_module is already loaded, skipping
Syntax OK
● apache2.service - The Apache HTTP Server
     Loaded: loaded (/usr/lib/systemd/system/apache2.service; enabled; preset: enabled)
     Active: active (running) since Thu 2026-12-31 18:56:01 UTC; 14ms ago
       Docs: https://httpd.apache.org/docs/2.4/
    Process: [PID] ExecStart=/usr/sbin/apachectl start (code=exited, status=0/SUCCESS)
   Main PID: [PID] (apache2)
      Tasks: 55 (limit: 14313)
     Memory: 8.0M (peak: 9.0M)
        CPU: 44ms
     CGroup: /system.slice/apache2.service
             ├─[PID] /usr/sbin/apache2 -k start
             ├─[PID] /usr/sbin/apache2 -k start
             └─[PID] /usr/sbin/apache2 -k start

Dec 31 18:56:01 [SERVER_NAME] systemd[1]: Starting apache2.service - The Apache HTTP Server...
Dec 31 18:56:01 [SERVER_NAME] apachectl[[PID]]: [Thu Dec 31 18:56:01.555413 2026] [so:warn] [pid [PID]:tid ...]
Dec 31 18:56:01 [SERVER_NAME] systemd[1]: Started apache2.service - The Apache HTTP Server.
lines 1-17/17 (END)
```

_(Примечание: Предупреждение "already loaded, skipping" не является критической ошибкой. Оно означает, что директива LoadModule встретилась в конфигурации дважды, и Apache безопасно проигнорировал дубликат. Главное — получен "Syntax OK" и статус "active (running)")._

````

### Шаг 5: Запуск и проверка работы новой версии

**1. Запуск служб новой версии:**
```bash
sudo systemctl start srv1cv8-8.3.27.2490@1cv8.service
sudo systemctl start ras.service
````

**2. Проверка запуска процессов и статуса службы:**

```bash
ps aux | grep -E "8.3.27.2490.*ragent|8.3.27.2490.*rmngr" | grep -v grep
sudo systemctl status srv1cv8-8.3.27.2490@1cv8.service
```

**Результат:**

```text
usr1cv8 [PID] 50.0  0.7 211956 94744 ? Rsl 19:08 0:00 /opt/1cv8/x86_64/8.3.27.2490/ragent -d /home/usr1cv8/.1cv8/1C/1cv8 -port 1540 -regport 1541 -range 1560:1591 -seclev 0 -pingPeriod 1000 -pingTimeout 5000

● srv1cv8-8.3.27.2490@1cv8.service - 1C:Enterprise Server 8.3 (8.3.27.2490) (1cv8)
     Loaded: loaded (/etc/systemd/system/srv1cv8-8.3.27.2490@.service; disabled; preset: enabled)
     Active: active (running) since Thu 2026-12-31 19:08:25 UTC; 66ms ago
   Main PID: [PID] (ragent)
      Tasks: 15 (limit: 14313)
     Memory: 17.2M (peak: 17.2M)
        CPU: 40ms
     CGroup: /system.slice/system-srv1cv8\x2d8.3.27.2490.slice/srv1cv8-8.3.27.2490@1cv8.service
             ├─[PID] /opt/1cv8/x86_64/8.3.27.2490/ragent -d /home/usr1cv8/.1cv8/1C/1cv8 -port 1540 -regport 15>
             └─[PID] /opt/1cv8/x86_64/8.3.27.2490/rmngr -port 1541 -host [CLUSTER_HOST] -range 1560:1591 -d /home/usr1cv>

Dec 31 19:08:25 [SERVER_NAME] systemd[1]: Started srv1cv8-8.3.27.2490@1cv8.service - 1C:Enterprise Server 8.3 (8.>
lines 1-12/12 (END)
```

_(Успех: процессы запущены из новой директории, служба активна)_

````

**3. Решение проблемы конфликта версий (Different client and server versions):**
При первой попытке входа возникла ошибка: `Different client and server versions (8.3.27.2342 - 8.3.27.2490)`.
Причина: Apache загружал старый модуль, так как директива `LoadModule` дублировалась в `apache2.conf` и `wsap24.load`, и приоритет имел файл со старым путем.

**Решение:**
```bash
# 1. Обновление версии в apache2.conf
sudo sed -i 's|8\.3\.27\.2342|8.3.27.2490|g' /etc/apache2/apache2.conf

# 2. Обновление версии в wsap24.load
sudo sed -i 's|8\.3\.27\.2342|8.3.27.2490|g' /etc/apache2/mods-available/wsap24.load

# 3. Финальная проверка отсутствия старых путей (кроме бэкапов)
sudo grep -rn "8.3.27.2342" /etc/apache2/ --exclude="*.backup*" --exclude="*.bak"
# (Результат: пустой вывод, старых путей нет)

# 4. Для идеальной чистоты конфигурации закомментировали дубликат в wsap24.load:
sudo sed -i 's/^LoadModule/#LoadModule/' /etc/apache2/mods-available/wsap24.load

# 5. Финальный перезапуск и проверка
sudo systemctl restart apache2
sudo apache2ctl configtest
````

**Результат:** Чистый `Syntax OK` без предупреждений. Служба `active (running)`.

**4. Финальная проверка в браузере:**
Веб-публикации (например, `https://bases.atotx.su/demo/`) открываются корректно, окно ввода логина/пароля 1С отображается. Ошибок в логах Apache нет.
**Обновление платформы успешно завершено.**

### Шаг 6: Очистка временных файлов

После успешного обновления были обнаружены и удалены временные установочные файлы из домашней директории, занимавшие более 6 Гб:

```bash
rm -f ~/server64_with_all_clients_8_3_27_2490.zip
rm -f ~/server64_8_3_27_2342.zip
rm -f ~/setup-full-8.3.27.2490-x86_64.run
rm -f ~/all-clients-distr-8.3.27.2490-x86_64.run
rm -f ~/installAsRoot
rm -rf ~/docs ~/licenses ~/readme
```

Результат: Освобождено ~6.1 Гб дискового пространства. В /opt/1cv8/x86_64/ оставлены только две версии: рабочая 8.3.27.2490 и резервная для отката 8.3.27.2342.
🎉 ИТОГ ОБНОВЛЕНИЯ
Дата завершения: 2026-12-31
Статус: ✅ УСПЕШНО ЗАВЕРШЕНО
Результат: Платформа 1С обновлена с версии 8.3.27.2342 до 8.3.27.2490. Веб-публикации работают корректно, конфигурация Apache оптимизирована, временные файлы удалены.

обновить тонкие клиенты на мак и на Windows, поднимать из образа ВМ xfce и обновлять конфигурации,

### ИТОГОВЫЕ УРОКИ И ПРОВЕРКИ ПЕРЕД ПЕРЕЗАГРУЗКОЙ СЕРВЕРА

**Дата:** 2027-01-01  
**Цель:** Закрепление критических настроек, без которых перезагрузка сервера приведет к сбою.

#### 1. Проблема монтирования диска и временных файлов

**Симптом:** При обновлении конфигураций или выгрузке дампов корневой раздел (`/dev/vda1`, 20 Гб) заполняется до 100%, процессы 1С падают с ошибкой "Недостаточно места на диске", хотя физический диск на 100 Гб присутствует.
**Причина:**

- Диск не был смонтирован в `/mnt` (ошибка `dependency` при hot-plug в облаке).
- Точка монтирования `/mnt/dt-files` существовала как обычная папка на корневом разделе, и все файлы писались туда, игнорируя большой диск.
- Конфигуратор 1С на клиентской ВМ пишет временные файлы и кэш в `~/.1cv8/`, который по умолчанию находится на корневом разделе.

**Примененное решение:**

1. Изменена точка монтирования в `/etc/fstab` с `/mnt/dt-files` на `/mnt` с добавлением опции `nofail`:
   `UUID=fff60f7c-... /mnt ext4 defaults,nofail 0 2`
2. Создана правильная структура на диске 100 Гб: `/mnt/dt-files/` и `/mnt/1c_data/`.
3. На клиентской ВМ (XFCE) директория `~/.1cv8/` перенесена на большой диск через символическую ссылку:
   ```bash
   mkdir -p /mnt/1c_data/.1cv8
   mv ~/.1cv8/* /mnt/1c_data/.1cv8/
   ln -s /mnt/1c_data/.1cv8 ~/.1cv8
   sudo chown -R andrzejvod:andrzejvod /mnt/1c_data/.1cv8
   ```
4. Старые дампы и архивы (октябрь-ноябрь 2026) удалены, освобождено ~50 Гб.

#### 2. Проблема автозагрузки старой версии платформы

**Симптом:** После перезагрузки сервера веб-клиент выдает ошибку:  
`Different client and server versions (8.3.27.2490 - 8.3.27.2342)`
**Причина:** При ручной регистрации службы новой версии через копирование `.service` файла, мы не отключили автозагрузку старой версии. При старте системы systemd автоматически поднял службу `srv1cv8-8.3.27.2342@1cv8.service`, так как она имела статус `enabled`.

**Примененное решение:**

```bash
# Остановка и отключение старой версии
sudo systemctl stop srv1cv8-8.3.27.2342@1cv8.service
sudo systemctl disable srv1cv8-8.3.27.2342@1cv8.service

# Запуск и включение новой версии
sudo systemctl start srv1cv8-8.3.27.2490@1cv8.service
sudo systemctl enable srv1cv8-8.3.27.2490@1cv8.service

# Перезапуск сопутствующих служб
sudo systemctl restart ras.service
sudo systemctl restart apache2
```

#### ✅ Финальный статус перед перезагрузкой ВМ 1 (server-1c):

- [x] Диск 100 Гб (`/dev/vdb`) корректно смонтирован в `/mnt` с опцией `nofail`.
- [x] Рабочие директории `/mnt/dt-files` и `/mnt/1c_data` принадлежат пользователю и находятся на большом диске.
- [x] На клиентской ВМ кэш 1С (`~/.1cv8/`) перенесен на диск 100 Гб через symlink.
- [x] Служба `srv1cv8-8.3.27.2490@1cv8.service` имеет статус `enabled`.
- [x] Служба `srv1cv8-8.3.27.2342@1cv8.service` имеет статус `disabled`.
- [x] Веб-публикации и тонкие клиенты корректно отображают версию платформы 8.3.27.2490.

**Готово к безопасной перезагрузке сервера.**

```

---
```
