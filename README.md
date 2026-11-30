# mephi-session-project-2026
temp rep for session work
# MEPHI Session Project 2026

**Студент:** 265217  
**ОС:** РЕД ОС 8 (aarch64)  
**Гипервизор:** UTM на macOS (Apple Silicon)

## Выполненные задания

| Задание | Описание | Файлы |
|---------|----------|-------|
| 2.3 | Установка локального RPM-пакета | `dnf.out` |
| 3.1 | Создание файловой системы ext4 | ниже |
| 3.2 | Монтирование раздела по метке | `/etc/fstab` |
| 4.1 | Запуск nginx с автозагрузкой | `journalctl.out` |
| 4.2 | Журналирование nginx | `journalctl.out` |
| 5.1 | DAC: права доступа и ACL | `stat.out` |
| 5.2 | Capabilities вместо set-UID | `getcap.out` |
| 5.3 | SELinux Enforcing + контекст nginx | `getenforce.out`, `curl.out` |
| 6.1 | Запрет входа для кураторов | `/etc/passwd` |
| 6.2 | Политика паролей (90 дней, 12 символов) | `/etc/shadow`, `/etc/security/pwquality.conf` |
| 7.1 | Web-страница | `curl.out`, `mephi-screenshot.png` |
| 8.2-8.3 | GitHub репозиторий | Этот файл |

## Сетевая конфигурация

- **IP:** 192.168.64.8 (NAT через UTM)
- **Сеть:** Shared Network (virtio-net-pci)
- **Проверка связности:** `ping.out`

## Пользователи и группы

- **Разработчики:** user1 (5501), user2 (5502), user3 (5503) — группа `mephi-devs`
- **Кураторы:** curator1, curator2 — группа `curators` (GID 4444)
- **Оболочка кураторов:** `/sbin/nologin`

<img width="468" height="337" alt="image" src="https://github.com/user-attachments/assets/8af0ea0d-acb5-4a91-a216-86eae4e497f1" />
<img width="468" height="437" alt="image" src="https://github.com/user-attachments/assets/fcbada6c-3f47-4ff0-bb83-32fb9e7bf80c" />
<img width="468" height="411" alt="image" src="https://github.com/user-attachments/assets/a8692401-bae1-4ec9-858e-ea0a0b27c8b6" />
<img width="468" height="516" alt="image" src="https://github.com/user-attachments/assets/89044d1a-f26e-48de-af8f-63830a3bb236" />


