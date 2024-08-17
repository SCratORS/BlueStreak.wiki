1. [Включаем MQTT брокер в Sprut.Hub](https://wiki.spruthub.ru/%D0%9A%D0%B0%D0%BA_%D0%B2%D0%BA%D0%BB%D1%8E%D1%87%D0%B8%D1%82%D1%8C_MQTT_%D0%B1%D1%80%D0%BE%D0%BA%D0%B5%D1%80_%D0%B2_Sprut.hub)

2. В папке [build/Templates](https://github.com/SCratORS/BlueStreak/tree/main/build/Templates) берем шаблон и [добавляем его в Sprut.Hub](https://wiki.spruthub.ru/index.php?title=%D0%94%D0%BE%D0%B1%D0%B0%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5_%D0%BA%D0%B0%D1%81%D1%82%D0%BE%D0%BC%D0%BD%D1%8B%D1%85_%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D0%BE%D0%B2_%D0%B4%D0%BB%D1%8F_%D0%BB%D1%8E%D0%B1%D1%8B%D1%85_%D1%83%D1%81%D1%82%D1%80%D0%BE%D0%B9%D1%81%D1%82%D0%B2)

3. Включаем взаимодействие через MQTT:

3.1. Заходим на Web интерфейс устройства `http://IP-Адрес-устройства`

3.2. Идём в "Конфигурация сети", в пункте "Сервер взаимодействия" выбираем "MQTT".

3.3. В появившихся настройках MQTT указываем Адрес/Порт/Логин/Пароль вашего [MQTT-Брокера SprutHub](https://wiki.spruthub.ru/%D0%A1%D0%BE%D0%B7%D0%B4%D0%B0%D0%BD%D0%B8%D0%B5_%D0%BA%D0%BE%D0%BD%D1%82%D1%80%D0%BE%D0%BB%D0%BB%D0%B5%D1%80%D0%B0_MQTT#%D0%9F%D0%BE%D0%B4%D0%BA%D0%BB%D1%8E%D1%87%D0%B5%D0%BD%D0%B8%D0%B5_%D1%83%D1%81%D1%82%D1%80%D0%BE%D0%B9%D1%81%D1%82%D0%B2_MQTT_%D0%BA_Sprut.hub), а также включаем "Удержание сообщений"

4. Идём в "Дополнительно" и жмём "Сохранить настройки".