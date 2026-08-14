# Домашнее задание: Загрузка системы (GRUB, LVM)

Курс: Administrator Linux. Professional (OTUS)

## Цель
- Включить отображение меню GRUB
- Попасть в систему без пароля несколькими способами
- Установить систему с LVM и переименовать VG с сохранением работоспособности

## Окружение
- Хост: mini-PC, Ubuntu 22.04.5 LTS
- Виртуализация: KVM/QEMU + libvirt (virt-install), консоль — VNC через SSH-туннель
- Гостевая ОС: Ubuntu Server 22.04.5 LTS, разметка диска — LVM (guided storage, "Use an entire disk" + LVM group)

## 1. Включение меню GRUB

По умолчанию Ubuntu Server скрывает меню (`GRUB_TIMEOUT_STYLE=hidden`, `GRUB_TIMEOUT=0`). Изменено в `/etc/default/grub`:

```
GRUB_TIMEOUT_STYLE=menu
GRUB_TIMEOUT=10
```

Применено командой `update-grub`.

![GRUB menu](screenshots/01-grub-menu.png)

## 2. Вход в систему без пароля — два метода

### Метод 1: ручная правка параметров ядра (`rw init=/bin/bash`)

В меню GRUB: выбрать пункт **Ubuntu** → нажать `e` → в строке `linux` заменить `ro` на `rw` и дописать `init=/bin/bash` → загрузка через `Ctrl+X`.

Система полностью пропускает `systemd` и запускает `/bin/bash` как `PID 1` напрямую из ядра. Никакой пароль не запрашивается, так как процесс аутентификации (login/PAM) вообще не вызывается.

![GRUB edit menu](screenshots/02-grub-edit.png)
![Root shell method 1](screenshots/03-root-shell-manual.png)

### Метод 2: Advanced options → Recovery mode → root shell

В меню GRUB: **Advanced options for Ubuntu** → выбрать пункт `(recovery mode)` → в Recovery Menu выбрать **root — Drop to root shell prompt**.

Загрузка идёт штатно через systemd, но останавливается на `rescue.target`/`emergency.target` — специальных таргетах, которые запускают единственный сервис (getty на `/bin/bash` с правами root) и не поднимают сетевые сервисы, авторизацию и т.д. Пароль не запрашивается, так как systemd в этом таргете запускает шелл напрямую от имени root, минуя login. Корневая ФС при этом монтируется в режиме read-only — для изменений нужно `mount -o remount,rw /`.

![Recovery menu](screenshots/04-recovery-menu.png)
![Root shell method 2](screenshots/05-root-shell-recovery.png)

### Сравнение методов

| Критерий | Метод 1 (`init=/bin/bash`) | Метод 2 (Recovery Mode) |
|---|---|---|
| Что загружается | Прямая подмена init-процесса | Штатный systemd, target `rescue`/`emergency` |
| Нужны спецпункты меню | Нет, достаточно любой строки `linux` | Да, требуется пункт recovery mode в GRUB |
| Корневая ФС | Монтируется как задано в fstab (обычно rw после правки) | По умолчанию read-only |
| Сеть/сервисы | Не поднимаются | Могут быть частично доступны через доп. пункты recovery-меню (network, fsck и т.д.) |
| Требуемые знания | Нужно знать синтаксис параметров ядра | Не требует правки командной строки, только навигация по меню |

## 3. Установка системы с LVM и переименование VG

Установка выполнена через Subiquity (guided storage, "Use an entire disk" + LVM). Получена группа томов `ubuntu-vg` с логическим томом `ubuntu-lv`.

![LVM guided storage](screenshots/06-guided-storage.png)
![LVM partition summary](screenshots/07-partition-summary.png)

### Переименование VG "на живую"

```bash
sudo vgrename ubuntu-vg data-vg
```

Так как `/etc/fstab` и запись `root` внутри `grub.cfg` используют UUID/lvmid (а не имя VG), переименование само по себе не ломает конфигурацию точки монтирования. Но:

- `update-initramfs`/`update-grub`/`grub-probe` определяют текущий root-девайс через `/proc/mounts`, где ядро "запомнило" старое имя устройства (`/dev/mapper/ubuntu--vg-ubuntu--lv`) с момента загрузки — оно не обновляется без перезагрузки.
- Из-за этого прямой `update-grub` после переименования завершался ошибкой `failed to get canonical path`.

Обходное решение (без перезагрузки, без потери данных):

```bash
# временный совместимый symlink на старое имя
sudo ln -s /dev/dm-0 /dev/mapper/ubuntu--vg-ubuntu--lv

# перегенерация initramfs и grub.cfg (используют временный symlink)
sudo update-initramfs -u -k all
sudo update-grub

# ручная замена старого имени на новое непосредственно в grub.cfg
sudo sed -i 's/ubuntu--vg-ubuntu--lv/data--vg-ubuntu--lv/g' /boot/grub/grub.cfg

# удаление временного symlink
sudo rm /dev/mapper/ubuntu--vg-ubuntu--lv

# удаление устаревшего udev-правила
sudo rm /etc/udev/rules.d/ubuntu--vg-ubuntu--lv.rules
sudo udevadm control --reload-rules
```

После перезагрузки таблица монтирования ядра стала актуальной (`root=/dev/mapper/data--vg-ubuntu--lv`), и все дальнейшие `update-grub`/`update-initramfs` работают уже без костылей.

![vgrename result](screenshots/08-vgrename.png)
![grub.cfg after fix](screenshots/09-grubcfg-fixed.png)
![boot after rename](screenshots/10-boot-after-rename.png)

### Проверка работоспособности после переименования

```bash
sudo vgs
sudo lvs
df -h /
cat /proc/cmdline
```

```
VG      #PV #LV #SN Attr   VSize  VFree
data-vg   1   1   0 wz--n- 18.22g 8.22g

LV        VG      Attr       LSize
ubuntu-lv data-vg -wi-ao---- 10.00g

/dev/mapper/data--vg-ubuntu--lv  9.8G  5.0G  4.4G  54% /

BOOT_IMAGE=/vmlinuz-5.15.0-187-generic root=/dev/mapper/data--vg-ubuntu--lv ro
```

Система загружается штатно, корень смонтирован через новое имя VG, следов старого имени в `/etc` и `/boot` не осталось (проверено `grep -rl 'ubuntu--vg' /etc/ /boot/`).

## Скриншоты

Полный список — в папке [screenshots](screenshots).
