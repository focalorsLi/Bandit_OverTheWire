# Мой прогресс в Bandit

## Пройденные уровни: 22 из 34

### Что я умею после этих уровней:

- Подключение по SSH с ключами и без
- Поиск файлов (find, locate, which)
- Работа с правами (chmod, suid, sgid)
- Анализ логов и больших файлов
- Кодирование (base64, hex, rot13)
- Работа с cron и заданиями по расписанию
- Переменные окружения
- Команды: grep, sort, uniq, strings, diff, md5sum, tar, gzip, bzip2, xxd
- Навигация по симлинкам
- Запуск команд с повышенными привилегиями

## Примеры команд, которые я использовал:

```bash
ssh -i private_key user@host -p 2220
find / -user banditXX -exec cat {} \; 2>/dev/null
strings file.bin | grep -E "[A-Za-z0-9]{32}"
cat /etc/cron.d/cronjob_banditXX
export PATH=/tmp:$PATH
