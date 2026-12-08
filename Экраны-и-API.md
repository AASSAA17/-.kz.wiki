## От экрана до сервера

| Где показать | Что показать | Точка входа в коде |
| --- | --- | --- |
| `/` и каталог | Найти площадку, задать фильтры, вернуться из карточки к прежней выдаче. | [src/main.jsx](https://github.com/AASSAA17/-.kz/blob/8245bd3dcd81a8ae82cf994c5d91690840050ea0/src/main.jsx) · [src/useCatalogState.js](https://github.com/AASSAA17/-.kz/blob/8245bd3dcd81a8ae82cf994c5d91690840050ea0/src/useCatalogState.js) |
| `/discover`, `/brief` | Подобрать место по ограничениям клиента. Для брифа показать общую стоимость и свободные варианты. | [src/Discovery.jsx](https://github.com/AASSAA17/-.kz/blob/8245bd3dcd81a8ae82cf994c5d91690840050ea0/src/Discovery.jsx) · [src/BriefSearch.jsx](https://github.com/AASSAA17/-.kz/blob/8245bd3dcd81a8ae82cf994c5d91690840050ea0/src/BriefSearch.jsx) |
| `/compare`, `/saved` | Сравнить до трёх площадок, собрать подборку и проверить заметки. | [src/Compare.jsx](https://github.com/AASSAA17/-.kz/blob/8245bd3dcd81a8ae82cf994c5d91690840050ea0/src/Compare.jsx) · [src/SavedSpaces.jsx](https://github.com/AASSAA17/-.kz/blob/8245bd3dcd81a8ae82cf994c5d91690840050ea0/src/SavedSpaces.jsx) |
| `/planner`, `/director` | Сравнить свободные часы на неделе, затем перейти от выбора площадки к плану съёмочного дня. | [src/Planner.jsx](https://github.com/AASSAA17/-.kz/blob/8245bd3dcd81a8ae82cf994c5d91690840050ea0/src/Planner.jsx) · [src/Director.jsx](https://github.com/AASSAA17/-.kz/blob/8245bd3dcd81a8ae82cf994c5d91690840050ea0/src/Director.jsx) |
| `/register`, `/login`, `/profile` | Открыть формы аккаунта и посмотреть свои заявки после входа. | [src/Auth.jsx](https://github.com/AASSAA17/-.kz/blob/8245bd3dcd81a8ae82cf994c5d91690840050ea0/src/Auth.jsx) |
| `/booking/:token` | На тестовой заявке открыть статус, историю, сообщения и карточку команды. | [src/BookingRoom.jsx](https://github.com/AASSAA17/-.kz/blob/8245bd3dcd81a8ae82cf994c5d91690840050ea0/src/BookingRoom.jsx) · [src/BookingConversation.jsx](https://github.com/AASSAA17/-.kz/blob/8245bd3dcd81a8ae82cf994c5d91690840050ea0/src/BookingConversation.jsx) |
| `/owner` | Мастер площадки, расписание, входящие заявки владельца. | [src/Owner.jsx](https://github.com/AASSAA17/-.kz/blob/8245bd3dcd81a8ae82cf994c5d91690840050ea0/src/Owner.jsx) · [src/OwnerCalendar.jsx](https://github.com/AASSAA17/-.kz/blob/8245bd3dcd81a8ae82cf994c5d91690840050ea0/src/OwnerCalendar.jsx) |
| `/admin` | Модерация карточек, операции студии, журнал, выгрузка. | [src/Admin.jsx](https://github.com/AASSAA17/-.kz/blob/8245bd3dcd81a8ae82cf994c5d91690840050ea0/src/Admin.jsx) · [src/StudioAudit.jsx](https://github.com/AASSAA17/-.kz/blob/8245bd3dcd81a8ae82cf994c5d91690840050ea0/src/StudioAudit.jsx) |
| `/team.html` | Локальная учебная доска и материалы по потоку задач. Совместные недельные доски открываются отдельно через GitHub Projects. | [public/team.html](https://github.com/AASSAA17/-.kz/blob/8245bd3dcd81a8ae82cf994c5d91690840050ea0/public/team.html) · [Недельные доски](https://github.com/AASSAA17/-.kz/wiki/%D0%9D%D0%B5%D0%B4%D0%B5%D0%BB%D1%8C%D0%BD%D1%8B%D0%B5-%D0%B4%D0%BE%D1%81%D0%BA%D0%B8) |

## Запросы, которые полезно узнать в коде

| Метод и путь | Назначение | Обработчик |
| --- | --- | --- |
| `GET /api/health` | Проверка, что API отвечает. | [Код](https://github.com/AASSAA17/-.kz/blob/8245bd3dcd81a8ae82cf994c5d91690840050ea0/server/app.mjs#L484) |
| `GET /api/locations` | Публичный каталог площадок. | [Код](https://github.com/AASSAA17/-.kz/blob/8245bd3dcd81a8ae82cf994c5d91690840050ea0/server/app.mjs#L525) |
| `GET /api/brief` | Подбор по структурированному брифу. | [Код](https://github.com/AASSAA17/-.kz/blob/8245bd3dcd81a8ae82cf994c5d91690840050ea0/server/app.mjs#L527) |
| `GET /api/locations/match` | Подбор площадок по заданным ограничениям. | [Код](https://github.com/AASSAA17/-.kz/blob/8245bd3dcd81a8ae82cf994c5d91690840050ea0/server/app.mjs#L549) |
| `GET /api/locations/availability` | Доступность площадок для условий подбора. | [Код](https://github.com/AASSAA17/-.kz/blob/8245bd3dcd81a8ae82cf994c5d91690840050ea0/server/app.mjs#L592) |
| `GET /api/locations/week` | Часы на неделю. | [Код](https://github.com/AASSAA17/-.kz/blob/8245bd3dcd81a8ae82cf994c5d91690840050ea0/server/app.mjs#L606) |
| `POST /api/bookings` | Проверка и запись новой заявки. | [Код](https://github.com/AASSAA17/-.kz/blob/8245bd3dcd81a8ae82cf994c5d91690840050ea0/server/app.mjs#L653) |
| `GET /api/profile/bookings` | История заявок текущего пользователя. | [Код](https://github.com/AASSAA17/-.kz/blob/8245bd3dcd81a8ae82cf994c5d91690840050ea0/server/app.mjs#L918) |
| `POST /api/assistant` | Ответ помощника из справочных карточек. | [Код](https://github.com/AASSAA17/-.kz/blob/8245bd3dcd81a8ae82cf994c5d91690840050ea0/server/app.mjs#L492) |
| `GET /api/admin/overview` | Сводка кабинета администратора. | [Код](https://github.com/AASSAA17/-.kz/blob/8245bd3dcd81a8ae82cf994c5d91690840050ea0/server/app.mjs#L1000) |
| `GET /api/owner/dashboard` | Данные кабинета вошедшего владельца. | [Код](https://github.com/AASSAA17/-.kz/blob/8245bd3dcd81a8ae82cf994c5d91690840050ea0/server/marketplace.mjs#L99) |

**Как показать связку.** В браузере откройте инструменты разработчика, вкладку Network и фильтр Fetch/XHR. Перейдите из каталога к выбору даты, выберите запрос расписания и сопоставьте ответ с часами в интерфейсе. Для демонстрации используйте учебную площадку.
