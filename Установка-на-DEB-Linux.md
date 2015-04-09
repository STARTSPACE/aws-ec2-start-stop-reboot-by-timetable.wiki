### ВНИМАНИЕ!
Данный порядок установки предполагает, что Вы настраиваете **задания для инстанций из одного региона**. Если Вам необходимо управлять инстанциями из разных регионов, то смотрите [FAQ Ru](https://github.com/STARTSPACE/aws-ec2-start-stop-reboot-by-timetable/wiki/FAQ-Ru).

Средствами [Консоли AWS](http://aws.amazon.com/ru/console/) или AWS CLI создайте инстанцию с операционной системой Ubuntu 14.04 (LTS). Подключиться к ней можно с использованием PuTTY или MobaXterm. Более подробно можно почитать на портале документации AWS, [Connect to Your Instance] (http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-connect-to-instance-linux.html)

Обновляем операционную систему и установленные утилиты
```
$ sudo apt-get update && sudo apt-get upgrade
```

Устанавливаем необходимые пакеты
```
$ sudo apt-get install libwww-perl libdatetime-perl
```

Устанавливаем Python PIP
```
$ curl "https://bootstrap.pypa.io/get-pip.py" -o "get-pip.py"
$ sudo python get-pip.py
```

Устанавливаем AWS CLI
```
$ sudo pip install awscli
```

Настраиваем AWS CLI
```
$ aws configure
```

Для настройки AWS CLI потребуется файл с учетной записью технического пользователя. Последовательно в строку консоли внесите следующие данные:
- ключ доступа (Access Key)
- секретный ключ (Security Key)
- регион (например ```eu-west-1``` или ```eu-central-1```)
- формат вывода данных - ПРОПУСТИТЬ (нажать ENTER)

Проверяем установку AWS CLI
```
$ aws ec2 describe-regions --output text
```

Вы должны получить примерно следующий ответ
```
REGIONS ec2.sa-east-1.amazonaws.com     sa-east-1
REGIONS ec2.eu-central-1.amazonaws.com  eu-central-1
REGIONS ec2.ap-northeast-1.amazonaws.com        ap-northeast-1
REGIONS ec2.eu-west-1.amazonaws.com     eu-west-1
REGIONS ec2.us-east-1.amazonaws.com     us-east-1
REGIONS ec2.us-west-1.amazonaws.com     us-west-1
REGIONS ec2.us-west-2.amazonaws.com     us-west-2
REGIONS ec2.ap-southeast-2.amazonaws.com        ap-southeast-2
REGIONS ec2.ap-southeast-1.amazonaws.com        ap-southeast-1
```

Устанавливаем Git
```
$ sudo apt-get install git
```

Создаем рабочие директории
```
$ mkdir ~/aws && mkdir ~/aws/automation && mkdir ~/tmp
```

Создаем директорию для логов
```
$ sudo mkdir /awslog
```

Создаем файл логов
```
$ sudo touch /awslog/automation-instances.log
```

Назначаем для директории логов права доступа
```
$ sudo chmod -R 777 /awslog
```

Устанавливаем комплект скриптов
```
$ git clone https://github.com/STARTSPACE/aws-ec2-start-stop-reboot-by-timetable.git ~/aws/automation
```

Устанавливаем права на исполнение файлов
```
$ find ~/aws/automation -type f -exec chmod +x {} \;
```

Устанавливаем правильный часовой пояс (мы используем московское время)
```
$ sudo dpkg-reconfigure tzdata
```

Назначаем приложение для редактирования заданий CRON (мы используем Nano)
```
$ crontab -e
```

Импортируем задания для CRON
```
$ crontab ~/aws/automation/import-cron-jobs-combined.sh
```

Перезапускаем инстанцию
```
$ sudo reboot
```

**На этом установка завершена**