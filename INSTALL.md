# Установка драйвера Deye на MultiPlus-II GX

Пошаговая установка `dbus-deye-battery` для одной конкретной системы. Все команды взяты из реальной установки 07.12.2026.

| | |
|---|---|
| Батарея | Deye SE-F12-C, LiFePO4, 230 А·ч, 16 элементов, порт PCS → BMS-Can |
| Инвертор | Victron MultiPlus-II GX 48/3000/35-32 |
| Venus OS | v3.86 (классическое меню Remote Console) |
| Python на GX | 3.12.16 |
| Версия драйвера | 0.8.3 (коммит `f02c5d6` + ветка `se-f12-c`) |
| IP GX в сети | 192.168.88.167 (свой IP смотрите в шаге 1.1) |

## Зачем это нужно

Venus OS не узнаёт Deye и показывает её как **LG Resu battery**. Из-за этого:

- **знак тока перевёрнут**: заряд показывается как `−` и Discharging, разряд как `+`. Стрелки на Overview и графики в VRM тоже идут не туда;
- аварии BMS расшифровываются по таблицам LG;
- к батарее применяется логика LG (контроль автомата), которая может переключать режим VE.Bus.

Драйвер читает CAN-кадры Deye сам и публикует батарею как Deye с правильным знаком тока и правильными авариями. Настройки DVCC, ESS и VE.Bus он **не меняет**.

## Где что происходит

- **GX** — компьютер внутри MultiPlus-II GX. На нём работает Venus OS (Linux). Remote Console — его экран в браузере. Драйвер ставится сюда.
- **Mac** — ноутбук с этим репозиторием. С него подключаемся к GX по SSH и копируем файлы.
- На GX всё своё хранится в **`/data`**: эта папка переживает обновления прошивки. Остальная файловая система при обновлении перезаписывается.

---

## 1. Доступ к GX по SSH

### 1.1. IP-адрес GX

Remote Console → Settings → **Wi-Fi** (или **Ethernet**, если GX подключён кабелем) → **IP address**.

### 1.2. Пользователь root (Remote Console)

Remote Console → Settings → **General**:

1. **Access level** → **User and installer**, пароль **`ZZZ`** (заглавные). В классическом меню буквы выбираются стрелками **↑ / ↓**, к следующей позиции **→**, подтверждение **Enter**.
2. На странице General выделите строку **Access level** (не заходя в неё) и удерживайте **«→» на клавиатуре** около 5 секунд, пока не появится **Superuser**. Мышь здесь не работает.
3. **Set root password**: пароль не короче 6 символов. **После каждого обновления Venus OS пароль сбрасывается**, его нужно задать заново.
4. **SSH on LAN** = **On**.

### 1.3. Вход (Terminal на Mac)

```sh
ssh root@192.168.88.167
```

Ожидаемо: приглашение `root@nanopi:~#` (`nanopi` — имя компьютера внутри MultiPlus-II GX).

`Connection refused` значит, что SSH on LAN выключен или Access level не Superuser.

---

## 2. Проверка GX перед установкой (только чтение)

На GX:

```sh
cat /opt/victronenergy/version
python3 --version
df -h /data
ip -details link show | grep -A1 '^[0-9]*: can'
for i in can0 can1; do echo "$i:"; dbus -y com.victronenergy.settings /Settings/Canbus/$i/Profile GetValue; done
ls /service | grep -i can
ls -la /data/rc.local; cat /data/rc.local 2>/dev/null
```

Что должно быть:

| Проверка | Ожидаемо | Если иначе |
|---|---|---|
| Venus OS | v3.86 | другая версия: драйвер проверен автором на v3.75, здесь на v3.86 |
| Python | 3.12.x | |
| `/data` | свободно больше 10 МБ | |
| CAN | `can0` в состоянии `UP` | |
| `can0` Profile | **`3`** (CAN-bus BMS LV, 500 кбит/с) | Remote Console → Settings → Services → BMS-Can port |
| `can1` | ошибка `AttributeError` | нормально: второго CAN у MultiPlus-II GX нет |
| CAN-служба | `can-bus-bms.can0` | стандартный драйвер, он и показывает «LG Resu» |
| `/data/rc.local` | `No such file` | если файл есть, установщик **не** допишет в него автозапуск, см. шаг 4 |

---

## 3. Копирование на GX (Terminal на Mac)

На GX нужны только папки `src` и `install`. Тесты, документация и `.git` не нужны.

Из папки проекта (на уровень выше репозитория):

```sh
cd ~/Documents/vi*_energy
ssh root@192.168.88.167 mkdir -p /data/dbus-deye-battery-0.8.3
scp -O -r dbus-deye-battery/src dbus-deye-battery/install root@192.168.88.167:/data/dbus-deye-battery-0.8.3/
```

- `vi*_energy` — потому что в имени папки `viсtron_energy` буква «с» **кириллическая**.
- `-O` — классический протокол scp, иначе scp на Mac может не договориться с GX.

Проверка на GX:

```sh
ls /data/dbus-deye-battery-0.8.3/src/deye_virtual_battery/version.py \
   /data/dbus-deye-battery-0.8.3/install/install.sh \
   /data/dbus-deye-battery-0.8.3/install/config.se-f12-c
```

---

## 4. Конфиг и установка (GX)

Конфиг этой системы лежит в репозитории: [`install/config.se-f12-c`](install/config.se-f12-c). От `config.example` он отличается только строками `MODEL=SE-F12-C` и `CELL_COUNT=16`. Его нужно положить на место **до** установки: тогда установщик оставит его и не возьмёт `config.example`.

```sh
mkdir -p /data/deye-virtual-battery
cp /data/dbus-deye-battery-0.8.3/install/config.se-f12-c /data/deye-virtual-battery/config
sh /data/dbus-deye-battery-0.8.3/install/install.sh
```

Ожидаемо в конце:

```
installed. version: 0.8.3
...
The adapter is running but NOT selected. It changes nothing until you
select it as the battery monitor / BMS in the GX menu.
```

Установщик:

- копирует код в `/data/deye-virtual-battery/src`, службу в `/data/deye-virtual-battery/service`;
- создаёт `/data/rc.local`, который после перезагрузки и обновления прошивки снова запускает службу;
- запускает драйвер. Он появляется на D-Bus как `com.victronenergy.battery.deye_lv`, но системой **не управляет**, пока его не выбрать (шаг 6).

Если `/data/rc.local` уже был, установщик напишет `append the contents of install/rc.local`. Тогда допишите вручную:

```sh
cat /data/dbus-deye-battery-0.8.3/install/rc.local >> /data/rc.local
```

Проверка конфига:

```sh
grep -E '^(CAN_INTERFACE|CELL_COUNT|MODEL|AUTO_DEVICE_INSTANCE)=' /data/deye-virtual-battery/config
```

Ожидаемо: `CAN_INTERFACE=can0`, `AUTO_DEVICE_INSTANCE=1`, `MODEL=SE-F12-C`, `CELL_COUNT=16`.

> При первой установке 07.12.2026 конфиг был поправлен уже после установки через `sed` с последующим `svc -t /service/deye-virtual-battery`. Результат тот же; файл `config.se-f12-c` убирает этот шаг.

---

## 5. Проверка, что драйвер читает Deye (GX)

```sh
sleep 20
for p in /Connected /Soc /Dc/0/Voltage /Dc/0/Current /Info/MaxChargeVoltage /Info/MaxChargeCurrent /Info/MaxDischargeCurrent; do printf '%s = ' $p; dbus -y com.victronenergy.battery.deye_lv $p GetValue; done
tail -n 15 /data/log/deye-virtual-battery/current
```

Результат 07.12.2026 (SOC 97 %, BMS запретила заряд после 100 %):

```
/Connected = 1
/Soc = 97.0
/Dc/0/Voltage = 53.3
/Dc/0/Current = 0.6
/Info/MaxChargeVoltage = 55.2
/Info/MaxChargeCurrent = 0.0
/Info/MaxDischargeCurrent = 230.0
```

- `MaxChargeVoltage` = 55,2 В, пока BMS запрещает заряд (CCL = 0). Когда заряд разрешён, драйвер передаёт запрос BMS (58,4 В), но не выше **57,2 В**. Лимит DVCC 56,8 В (шаг 6) ограничивает ещё сильнее.
- В логе ожидаемо: `pack series count: 16s (configured)`, `device instance 513`, `registered ... BmsInstance=-1` (драйвер ещё не выбран).

### Сравнение знака тока: три источника в один момент

```sh
dbus -y | grep battery
for s in $(dbus -y | grep -o 'com.victronenergy.battery[^ ]*'); do printf '%s  I=' $s; dbus -y $s /Dc/0/Current GetValue; done
```

Результат 07.12.2026:

| Служба | Что это | Ток |
|---|---|---|
| `socketcan_can0` | стандартный «LG Resu» | **−0,4 А** ❌ знак перевёрнут |
| `deye_lv` | этот драйвер | **+0,5 А** ✅ |
| `ttyUSB0` | BMV-700 через шунт (эталон) | **+0,6 А** ✅ |

Драйвер должен совпадать с BMV по знаку.

---

## 6. Переключение системы на драйвер (Remote Console)

1. Settings → System setup → **Battery monitor** → батарея **Deye** (номер 513). Не LG Resu и не BMV-700.
2. Settings → **DVCC** → **Controlling BMS** → та же **Deye**.
3. Settings → DVCC → **Limit managed battery charge voltage** = **Enabled**, **56,8 В**: Deye просит 58,4 В (3,65 В на элемент), это предел для LiFePO4.
4. Через минуту проверить:
   - **Overview**: при заряде стрелка батареи идёт внутрь, ток `+`; при разряде `−`;
   - VRM: графики батареи в правильную сторону;
   - **Notifications**: новых аварий нет.

---

## 7. Не сделано: передача CAN от стандартного драйвера

Стандартная служба `can-bus-bms.can0` (батарея «LG Resu») **продолжает работать** рядом с драйвером. По README автора логика LG в Venus привязывается к любой службе с product ID LG, а не только к выбранной. Чтобы её полностью отключить, нужна передача управления CAN:

```sh
/data/deye-virtual-battery/service/handoff-can-owner     # передать
/data/deye-virtual-battery/service/rollback-can-owner    # вернуть стандартному драйверу
```

`handoff` работает, только если драйвер выбран как BMS, данные свежие, разряд разрешён и на AC-out есть 180–260 В; при сбое он откатывается сам. Перед выполнением прочитать раздел *CAN keepalive ownership* в [README.md](README.md).

---

## 8. Закрыть доступ после установки

Remote Console → Settings → General:

- **SSH on LAN** = **Off**;
- **Access level** = **User**.

---

## 9. После обновления Venus OS

- Драйвер переживает обновление: код в `/data`, а `/data/rc.local` пересоздаёт службу.
- Пароль root сбрасывается. Для SSH снова выполните шаг 1.2.
- Проверить:
  ```sh
  cat /opt/victronenergy/version
  ls -la /service/deye-virtual-battery
  dbus -y com.victronenergy.battery.deye_lv /Connected GetValue
  tail -n 15 /data/log/deye-virtual-battery/current
  ```
- Remote Console: Battery monitor и Controlling BMS по-прежнему указывают на Deye.

---

## 10. Откат и удаление

**Быстрый откат без удаления** (Remote Console):

- Settings → System setup → Battery monitor = **LG Resu battery** (или **BMV-700**);
- Settings → DVCC → Controlling BMS = **LG Resu battery**.

Драйвер остаётся работать в фоне, но ничем не управляет.

**Полное удаление** (GX), **после** отката в Remote Console:

```sh
sh /data/dbus-deye-battery-0.8.3/install/uninstall.sh
```

Скрипт возвращает CAN стандартному драйверу (если была передача), останавливает и отключает службу. Вручную после него:

- удалить блок `deye-virtual-battery` из `/data/rc.local` (или весь файл, если в нём больше ничего нет);
- при желании удалить `/data/deye-virtual-battery`, `/data/dbus-deye-battery-0.8.3`, `/data/log/deye-virtual-battery`.

---

## 11. Обновление драйвера от автора

Ветки в этом форке:

- `main` повторяет репозиторий автора [vladyspavlov/dbus-deye-battery](https://github.com/vladyspavlov/dbus-deye-battery);
- `se-f12-c` — `main` плюс этот файл и `install/config.se-f12-c`.

```sh
git fetch https://github.com/vladyspavlov/dbus-deye-battery.git main
git switch main && git merge --ff-only FETCH_HEAD
git switch se-f12-c && git merge main
```

Перед установкой новой версии на GX:

1. Прочитать `CHANGELOG.md`: что изменилось и нет ли изменений в напряжениях, токах и установщике.
2. Сравнить `install/config.example` с `install/config.se-f12-c`: не появились ли новые параметры.
3. Повторить шаги 3–5 с новым номером версии в пути (`/data/dbus-deye-battery-<версия>`). Существующий `/data/deye-virtual-battery/config` установщик сохранит и сделает резервную копию старого кода.
