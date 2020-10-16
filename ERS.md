## Микроконтроллер
Используемая плата STM32F407 DevEBox.
Ссылка на даташит https://github.com/mcauser/MCUDEV_DEVEBOX_F407VGT6
**ЭТА ПЛАТА НЕ ВЫДАЕТ 5В!!!!!!!!!**
## Подключение

|Назначение| Пин|
|------------- |:------------------:|
|ERS серво| PA5|
|ERS ШИМ от пульта| PB3|
|RX UART логи от основной платы|PA10|
|GPIO Сигнальный светодиод ошибки записи лога на SD карту|PA8|
|GPIO Порт для переключения мультиплексора||
|ШИМ для управления двигателем||
|GPIO для пищалки||

## Передача телеметрии с борта на наземную аппаратуру
### Аппаратура
Подходящая аппаратура для реализации передачи телеметрии с борта на наземную аппаратуру:
* Приемник/передатчик AX5243 433 МГц (8 000м) [ссылка](https://aliexpress.ru/item/32796185657.html?spm=a2g0o.cart.0.0.2b683c00RKyaUM&mp=1&_ga=2.133244999.870827113.1602009853-1869451138.1577122689&_gac=1.220799466.1600521096.CjwKCAjw2Jb7BRBHEiwAXTR4jb8R0438IbnQGU7MnpwZQK-7S7Cvo84dSEaeHgDPCqFV-z5w2QVGZBoC4ScQAvD_BwE)
* Антенна [ссылка](https://aliexpress.ru/item/32793439745.html?spm=a2g0o.cart.0.0.d7603c00sEUI9A&mp=1&_ga=2.133244999.870827113.1602009853-1869451138.1577122689&_gac=1.220799466.1600521096.CjwKCAjw2Jb7BRBHEiwAXTR4jb8R0438IbnQGU7MnpwZQK-7S7Cvo84dSEaeHgDPCqFV-z5w2QVGZBoC4ScQAvD_BwE)
* USB адаптер [ссылка](https://aliexpress.ru/item/32800165617.html?spm=a2g0o.cart.0.0.d7603c00sEUI9A&mp=1&_ga=2.196059493.870827113.1602009853-1869451138.1577122689&_gac=1.116589940.1600521096.CjwKCAjw2Jb7BRBHEiwAXTR4jb8R0438IbnQGU7MnpwZQK-7S7Cvo84dSEaeHgDPCqFV-z5w2QVGZBoC4ScQAvD_BwE)
* Приемник/передатчик GT-38 433 МГц (1 200м) [ссылка](https://aliexpress.ru/item/4000046225156.html?spm=a2g0o.cart.0.0.3dac3c00hPYRqV&mp=1&_ga=2.74351835.870827113.1602009853-1869451138.1577122689&_gac=1.61402462.1600521096.CjwKCAjw2Jb7BRBHEiwAXTR4jb8R0438IbnQGU7MnpwZQK-7S7Cvo84dSEaeHgDPCqFV-z5w2QVGZBoC4ScQAvD_BwE)
* Приемник/передатчик HC-12 433 МГц (1 000м) [ссылка](https://aliexpress.ru/item/4001128929066.html?spm=a2g0o.productlist.0.0.1ea532e8lPXFWa&algo_pvid=1f27033d-9a1c-4563-a3e4-cdf23c75041b&algo_expid=1f27033d-9a1c-4563-a3e4-cdf23c75041b-13&btsid=0b8b15cb16020119474814161ec31c&ws_ab_test=searchweb0_0,searchweb201602_,searchweb201603_)

Ссылки по подключению:
* http://v-mishakov.ru/Arduino/radiomodul_cdsenet.html
* https://radiolaba.ru/microcotrollers/podklyuchenie-radiomoduley-hc-12-na-osnove-transivera-si4463.html
* https://mysku.ru/blog/china-stores/41423.html

### Инструменты визуализации данных
* WPF RealTimeGraphX https://github.com/royben/RealTimeGraphX/issues
* WPF SCICHART [ссылка](https://www.scichart.com/documentation/win/current/webframe.html#Tutorial%2006%20-%20Adding%20Realtime%20Updates.html)
### Инструмент для работы с картами 
* GMap.NET [ссылка](https://stackoverflow.com/questions/42973526/how-to-integrate-gmap-net-in-wpf-how-to-work-with-gmap-net-winforms-controls-in)
* Видео https://www.youtube.com/watch?v=O9QZqYaFAxs&ab_channel=%D0%A1%D0%BE%D0%B1%D0%BE%D0%BB%D1%8C
### Камера
https://www.youtube.com/watch?v=4ZBePhvjMW0&ab_channel=GalKremer
